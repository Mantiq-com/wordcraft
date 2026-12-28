# Hosting WordCraft for the web

`wordcraft-web-<version>.zip` (from the GitHub release, or `packaging/web/package.sh`) holds a
static site in `wordcraft-web-<version>/`:

| File | What it is |
|---|---|
| `index.html` | The page. It loads everything through relative URLs. |
| `wordcraft-web-<hash>.js` | wasm-bindgen glue (generated, ES module) |
| `wordcraft-web-<hash>_bg.wasm` | The app, about 13 MB, or 5 MB with compression |
| `_headers`, `.htaccess` | Sample header rules for Netlify/Cloudflare Pages and Apache |

There is no server-side code. Upload the folder's contents anywhere that serves static files.

## Any path works

All URLs in `index.html` are relative (`public_url = "./"` in `apps/wordcraft-web/Trunk.toml`),
so the site works at a domain root (`https://example.com/`), under a prefix
(`https://example.com/tools/wordcraft/`) and from a CDN bucket. The asset names carry a content
hash, so they can be cached forever. Only `index.html` needs revalidation.

## Required server settings

- **MIME type:** serve `.wasm` as `application/wasm`. Browsers refuse to stream-compile it under
  any other type, and the app then loads slowly or not at all. Serve `.js` as `text/javascript`.
  Most hosts already do both. For nginx, check that `mime.types` has `application/wasm wasm;`.
- **Compression:** turn on gzip or Brotli for `.wasm`, `.js` and `.html`. That takes the
  download from about 13 MB to about 5 MB. You can also precompress (`brotli -k *.wasm`) and let
  the server send `Content-Encoding: br`.
- **Caching:** `Cache-Control: public, max-age=31536000, immutable` on the hashed `.wasm` and
  `.js` files, and `no-cache` on `index.html`.
- **HTTPS:** WebGPU (and the clipboard) only work in a secure context, which means `https://`
  or `http://localhost`. Over plain HTTP elsewhere, the app falls back to WebGL2.
- **No special isolation headers:** WordCraft doesn't use `SharedArrayBuffer`, so it doesn't
  need `Cross-Origin-Opener-Policy` or `Cross-Origin-Embedder-Policy`. If your site already sends
  COEP `require-corp`, also send `Cross-Origin-Resource-Policy: same-origin` (or `cross-origin`
  when the files live on a CDN) on the app's files.

nginx example:

```nginx
location /wordcraft/ {
    types { application/wasm wasm; text/javascript js; text/html html; }
    gzip on;
    gzip_types application/wasm text/javascript text/html;
    location ~* \.(wasm|js)$ { add_header Cache-Control "public, max-age=31536000, immutable"; }
    location ~* index\.html$ { add_header Cache-Control "no-cache"; }
}
```

Local test: `python3 -m http.server 8765` inside the folder, then open http://localhost:8765/.

## Embedding in a page (iframe)

```html
<iframe
  src="https://example.com/wordcraft/"
  title="WordCraft word processor"
  style="width: 100%; height: 720px; border: 0;"
  allow="fullscreen; clipboard-read; clipboard-write"
  allowfullscreen>
</iframe>
```

- The app fills the iframe and follows its size, so size the iframe and not the app.
- Keyboard shortcuts go to the iframe after the user clicks into it, as with any embedded app.
- **Cross-origin embeds** work. Preferences are kept in the iframe's `localStorage`. Browsers
  that partition or block third-party storage may forget them between visits, and the app
  then starts with defaults.
- **Local font import (optional).** For a cross-origin iframe, append `local-fonts` to the
  existing `allow` list. The example above becomes
  `allow="fullscreen; clipboard-read; clipboard-write; local-fonts"`.
  If the parent page sets a `local-fonts` directive in its `Permissions-Policy` response header,
  include both `self` and the WordCraft origin in its allowlist, for example
  `Permissions-Policy: local-fonts=(self "https://example.com")`.
  The default `self` policy allows same-origin frames.
  Local font import requires a secure context and a browser that supports `queryLocalFonts()`.
  The user must choose **Load System Installed Fonts…** and grant browser permission when prompted.
  [Local Font Access specification](https://wicg.github.io/local-font-access/#permissions-policy) ·
  [MDN `local-fonts` directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-fonts)
- **Sandboxed iframes** need at least
  `sandbox="allow-scripts allow-same-origin allow-downloads allow-popups"`. Without
  `allow-same-origin` there's no storage. Without `allow-downloads`, Save and Export (browser
  downloads) are blocked.
- Don't send `X-Frame-Options: DENY` or a `frame-ancestors` CSP that excludes the embedding page.

## The parent bridge (`?host=parent`)

A page framing WordCraft in a **same-origin** iframe can add `?host=parent` to the iframe's URL
(`https://example.com/wordcraft/?host=parent`) and have WordCraft hand its files over instead of
downloading them. The two sides talk `postMessage` with plain window messages that carry a `type`:

| Message | Direction | Fields |
|---|---|---|
| `wordcraft:ready` | app → page | `version`, `appVersion`: the app is running and listening; send a file now |
| `wordcraft:open` | page → app | `name`, `bytes` (an `ArrayBuffer` or `Uint8Array`): open like File › Open |
| `wordcraft:save` | app → page | `name`, `saveAs`, `bytes` (a transferred `ArrayBuffer`): every file the app would otherwise download (Save, Save As, Export as PDF, Export Page as PNG). The page stores it and reports failures itself. `saveAs` says whether the file becomes the document's file: `false` after Save (the page's own file, written under its name) and for copies (every export, and Save As to PDF, HTML, Markdown or plain text); `true` after Save As to a format that keeps everything (.docx, .odt, .rtf) and after Save of a `.md`, `.txt` or `.html` document, which goes to a new `.docx`. After `true` the next Save carries that name with `false` |
| `wordcraft:dirty` | app → page | `dirty`: unsaved changes appeared or went away |
| `wordcraft:failed` | app → page | `error`: the app couldn't start (no WebGPU or WebGL2, for example) |

In host mode the app opens no sample document, so the framing page should send the file to edit
and guard leaving the page while changes are unsaved. `&author=` on the iframe's URL names the
user for the comments and tracked changes the app creates. Opening `?host=parent` outside an
iframe gives the normal app with downloads.

## Same-document host mode (no iframe)

A host application can also run WordCraft from its own document: it loads the wasm-bindgen module
itself and gives WordCraft one of its own canvases, so there is no iframe and no `?host=parent`.
It opts in with `data-host="page"` on that canvas — the exact value `page` — and the canvas keeps
the id the app looks up (`id="wordcraft_canvas"`).

```html
<canvas id="wordcraft_canvas" data-host="page" style="width: 100%; height: 720px; display: block;"></canvas>
```

The page and the app then talk with DOM `CustomEvent`s on the canvas instead of `postMessage`.
The app dispatches the same messages it would post to a parent — `wordcraft:ready`,
`wordcraft:save`, `wordcraft:dirty`, `wordcraft:failed` — with the message fields (without the
`type`) as the event's `detail`, and it opens a document when the page dispatches a
`wordcraft:open` event with `detail: { name, bytes }`. Events do not bubble, so listen on the
canvas itself (two editors on one page can't hear each other).

Add the listeners before `init`: the app announces itself with `wordcraft:ready` while `init` is
still running, and a file sent in reply would otherwise be missed.

```js
import init from "./wordcraft-web-<hash>.js"; // the wasm-bindgen glue shipped with the app

const canvas = document.getElementById("wordcraft_canvas");

canvas.addEventListener("wordcraft:ready", async () => {
  // The app is listening; hand it a document now, if you have one.
  const bytes = await documentBytes(); // an ArrayBuffer or Uint8Array
  canvas.dispatchEvent(new CustomEvent("wordcraft:open", {
    detail: { name: "Report.docx", bytes },
  }));
});

// Every file WordCraft would otherwise download (Save, Save As, Export as PDF) arrives here.
canvas.addEventListener("wordcraft:save", (event) => {
  const { name, saveAs, bytes } = event.detail; // bytes is an ArrayBuffer
  // Store the file under `name`; `saveAs` says whether it becomes the document's file.
  // Report your own errors.
  storeFile(name, bytes, saveAs);
});
canvas.addEventListener("wordcraft:dirty", (event) => {
  unsaved = event.detail.dirty; // warn before leaving, as you like
});
canvas.addEventListener("wordcraft:failed", (event) => {
  showError(event.detail.error); // the app couldn't start
});

await init({ module_or_path: "./wordcraft-web-<hash>_bg.wasm" });
```

- Saves are not downloads in this mode: the `bytes` in `wordcraft:save` hold the saved document,
  and the host decides where the file goes.
- `?author=` on the page's URL still names the user for new comments and tracked changes.
- An unframed page that uses `?host=parent` keeps the normal app with downloads.
  `data-host="page"` turns this mode on only when `?host=parent` is absent: if `?host=parent` is
  present it takes precedence, so a same-origin framed page uses the parent bridge, while an
  unframed or cross-origin page gets no bridge and keeps normal downloads.

The messages and both transports are the shared contract of [`craft-web-host`](https://github.com/storytold/craft-libs/tree/main/crates/web-host) (storytold/craft-libs#420), the same for every Craft app: its README lists every message, including `saved`, with the compatibility notes. In `wordcraft:ready`, `version` is the contract's (`"1"`) and `appVersion` is this app's release. WordCraft reads bytes, so a host sends `bytes`, not a `File`.

### Trust and limits

- **Who is trusted.** In page host mode the page and WordCraft share one document, so any script on the page can drive the app: open files in it and receive what it saves. Use this mode only for a page you control. The iframe mode (`?host=parent`) answers only the parent window, on the page's own origin.
- **Files from the host are untrusted input.** An opened file goes through the same reading as one picked with File ▸ Open or dropped on the window, with the same format limits; before it is copied into the app's memory, its size is checked against the host open limit (512 MiB) and a larger file is refused, and a name is cut to 255 characters.
- **The event and message names are the interface.** `wordcraft:ready`, `wordcraft:open`, `wordcraft:save`, `wordcraft:dirty` and `wordcraft:failed`, and the fields they carry (the same as the `?host=parent` messages), stay stable; changing one is a breaking change.

### Driving it from the page (`window.wordcraft`)

Every WordCraft web build puts `window.wordcraft` on the page, from [`craft-web-api`](https://github.com/storytold/craft-libs/tree/main/crates/web-api) (storytold/craft-libs#413), the same shape in every Craft app. `wordcraft.request(method, params)` calls any method of the control channel the desktop app serves (`docs/control-protocol.md`), and `execute(command, params)`, `commands()`, `docInspect(params)`, `uiInspect(params)` and `screenshot(params)` are shortcuts for the common ones. Each returns a Promise that resolves with the method's result and rejects with an `Error`; a call the app does not answer within 30 seconds rejects. WordCraft's control requests cannot be withdrawn, so a call that times out in the page still runs when the app reaches it, as it does for a desktop client.

```js
const doc = await wordcraft.docInspect();                  // a summary of the open document
await wordcraft.execute("text.insert", { text: "Hello" });
const { data } = await wordcraft.screenshot();            // the canvas as PNG (base64)
```

The API is there in every mode, with or without a host. Opening a file, handing a saved or exported file to the page, the file name and the unsaved flag stay with the host messages above.

An embedding page gives the editor its own look with the `ui.hostTheme` command:

```js
await wordcraft.execute("ui.hostTheme", { light: { accent: "#885f1a" }, radius: 8, share: false });
```

Its fields are `{"light"?: {token: "#rrggbb"}, "dark"?: {..}, "radius"?: 0-16, "appearance"?: "light|dark|system", "community"?: bool, "share"?: bool, "save"?: bool, "hideTabs"?: [tab], "font"?: base64, "fontMedium"?: base64, "fontSemibold"?: base64}`. The tokens map onto the interface palette in camel case; an accent alone also tints the selection, checked buttons and the text on it. `community` and `share` say whether the community button and the Share button show, `save` whether the title bar shows Save and the AutoSave switch (Ctrl+S saves either way), `hideTabs` names ribbon tabs to hide (`"Zotero"` is accepted as a legacy alias for the renamed `"Citations"` tab), and the fonts are the regular, medium and semibold interface faces as TTF, OTF, WOFF or WOFF2 files. The look lasts for the visit and is never saved with the preferences; `{}` returns to WordCraft's own.

## Upstream update of 2026-12-28

The source for `host-theme-12` includes [upstream main at `9c2d5b45808661bb1cabfd844e313808d4531afa`](https://github.com/storytold/wordcraft/commit/9c2d5b45808661bb1cabfd844e313808d4531afa).
It still reports 0.22.0. The [v0.22.0 release](https://github.com/storytold/wordcraft/releases/tag/v0.22.0)
(`e059dd7ec2d5477a367195d7789ad085a39a8368`) has the same source tree as the upstream
base of [`host-theme-11`](https://github.com/Mantiq-com/wordcraft/releases/tag/host-theme-11).
Use the release tag and archive checksum to tell the builds apart.

| Fork change | What the page needs | When upstream can replace it |
| --- | --- | --- |
| `open_compared` | Upstream reads named documents from disk. The page supplies both documents as bytes. Compare must check the original's tracked-change protection before replacing the open document. | Compare and combine DOCX bytes, verify the saved revisions and refuse a protected original without changing the open document. |
| `Session::request_author` and the command handlers | Upstream signs edits with the session author. Each caller can sign a single command here. | Check authors in saved changes and comments and the next command's author after success and failure. |
| `ui.hostTheme`, font loading and ribbon controls | The page supplies fonts and colours and can hide Save, AutoSave, Share, community links and selected tabs. Upstream has no equivalent command. | Apply and clear these settings without changing the saved preferences. |

For the web ZIP, use `bash packaging/web/package.sh` with `CRAFT_FONTS_DIR` at
`c1db6d1a8ed772191241c3d185e2104be84d8691` and `CRAFT_I18N_DIR` at
`02f5956811881daad9ea25c87501671b1e140a97`. Set `CRAFT_FONTS_REQUIRED=1` and
`CRAFT_I18N_REQUIRED=1` so a missing input stops the build.

## Upstream update of 2026-12-23

The fork tracks [upstream main at `971dbbeb8b8025633370b8b4cd14901f5c057bb4`](https://github.com/storytold/wordcraft/commit/971dbbeb8b8025633370b8b4cd14901f5c057bb4),
which declares version 0.22.0. The latest stable release on 2026-12-23 was
[v0.21.0](https://github.com/storytold/wordcraft/releases/tag/v0.21.0)
(`261c6192c03d90fe6de6ca2ccd4beae37f865159`).

| Fork change | Why the browser still needs it | When to remove it |
| --- | --- | --- |
| `Session::request_author`, command handlers and MCP | Upstream uses the session author. The page signs each tracked edit and comment independently. | Verify the requested author in DOCX and restoration of the session author after successful and failed commands. |
| `open_compared` in `crates/engine/src/cmd/tools/compare.rs` | Upstream now lists the parameters of `review.combine` apart from those of `review.compare`. Both commands still open documents by path, and the frame receives bytes. | Compare and combine two in-memory DOCX files, then verify authors, insertions and deletions in the saved document. |
| `ui.hostTheme`, font loading and ribbon controls | Upstream has no page command to set and reset the palette, font and visible controls together. | Apply and clear all overrides on the same mounted editor. |

Two upstream changes alter the `wordcraft:save` messages that a framing page receives:

- File › Export, and the format list on File › Print, now save copies
  ([`90ffa3534`](https://github.com/storytold/wordcraft/commit/90ffa3534)). The file arrives with
  `saveAs: false`, also for `.docx`, `.odt` and `.rtf`, and its name always differs from the opened
  file's, as in `report (1).docx`. Store a file with another name as a new file, whatever `saveAs`
  says. In `host-theme-9` the same clicks on File › Export sent no file.
- Save of a document opened as `.md`, `.txt` or `.html` goes to a new `.docx` with `saveAs: true`
  ([`d0142adff`](https://github.com/storytold/wordcraft/commit/d0142adff)). Earlier builds sent the
  opened name back with a copy that had lost its formatting.

The app ignores a file that `wordcraft:open` brings while one of its dialogs is open, and the page
gets no message about it. This also holds for `host-theme-9`. The box "Get the Missing Fonts" opens
by itself for a document that names a font WordCraft can offer to download. To replace the open
document, a page can run the command `file.open` with the name as `path` and the bytes in base64 as
`data`. The command opens the file even then, and it answers.

The `host-theme-10` candidate was built from `e1b53f949a173e353edd7ee3ba590a047c6b2726`
with `bash packaging/web/package.sh`, Rust 1.99.1, Trunk 0.22.3, wasm-bindgen 0.2.129
and wasm-opt 133. The release inputs were craft-i18n
`02f5956811881daad9ea25c87501671b1e140a97` and craft-fonts
`b076417b5880bd4154bd22f00695b1d28c6bea83`, the commits that upstream's workflows use.
The ZIP includes all 13 font licenses. The build reports missing CJK interface glyphs
with these inputs, as it did for `host-theme-9`.

- `wordcraft-web-0.22.0.zip` SHA-256 `b6878fc51e1e48cb70a2ee0e7c064c8910131880440bee11a3486b1731a43bf6`
- `wordcraft-web-20b8e47d15caba19_bg.wasm` SHA-256 `498d5505830801116e6c0a023984700b168f7f7fbad255b185a5830e1196afbd`

In Chrome 159 the candidate ran in a same-origin sandboxed iframe with external
requests blocked. It passed creation, editing, undo, redo, Save As, ordinary save,
Ctrl+S, copies as PDF, ODT, RTF, HTML, Markdown and plain text, PDF export with and
without markup, review by two authors, comparison and combination from bytes, the
page's theme with a font of its own and its removal. It refused damaged bytes, an
unknown command, an edit to a protected document and forged messages.

`host-theme-9` ran the steps that create, edit, save and export files beside it. The
save messages described above were the only differences. `host-theme-9` also opened the
candidate's DOCX files and saved them again, and the candidate opened the results.
The table, picture, lists, heading, header, footer, tracked changes and comments
were kept both ways. No console error, page exception, external request, failed
request or policy violation occurred. LibreOffice opened the reviewed DOCX and the ODT
and RTF copies, and Poppler read the PDF.

### Native validation on the 2026-12-23 source

Each command ran on `e1b53f949` and on an unmodified checkout of `971dbbeb8`.
Formatting, assets, layers, language, translations, WebAssembly and the documentation
examples passed on both.

- `cargo nextest run --workspace --lib --bins --tests --no-fail-fast` passed 8,134 of
  8,139 tests here and 8,122 of 8,127 upstream. The same five tests failed on each
  checkout: `lao_text_extracts_correctly` and
  `lao_repeated_sara_am_raw_tounicode_has_no_extra_nikhahit` in `wordcraft-pdf`, and
  `symbol_thumbnails_read_in_the_strips_real_tiles`,
  `runtime_data_is_exempt_and_wording_is_not` and
  `with_the_self_update_off_a_check_finds_nothing_and_says_why` in
  `wordcraft-ui-egui`. All 12 tests added by the fork passed.
- `cargo clippy --workspace --all-targets --keep-going -- -D warnings` reported the
  same two needless borrows on both, at `crates/ui-egui/src/canvas/comment_mark.rs:59`
  and `:65`.

## Upstream update of 2026-12-14

The fork tracks [upstream main at `d7e82dd03fac450eab02ca8bd37d2ca13203079a`](https://github.com/storytold/wordcraft/commit/d7e82dd03fac450eab02ca8bd37d2ca13203079a).
The latest stable release on 2026-12-14 was [v0.21.0](https://github.com/storytold/wordcraft/releases/tag/v0.21.0)
(`261c6192c03d90fe6de6ca2ccd4beae37f865159`). The two branches have the
same version number. Use the commit to identify the source.

| Fork change | Why the browser still needs it | When to remove it |
| --- | --- | --- |
| `Session::request_author`, command handlers and MCP | Upstream uses the session author. The page signs each tracked edit and comment independently. | Verify the requested author in DOCX and restoration of the session author after successful and failed commands. |
| `open_compared` in `crates/engine/src/cmd/tools/compare.rs` | Upstream changed how it compares formatted runs but still opens both documents by path. The frame receives bytes. | Compare and combine two in-memory DOCX files, then verify authors, insertions and deletions in the saved document. |
| `ui.hostTheme`, font loading and ribbon controls | Upstream has no page command to set and reset the palette, font and visible controls together. | Apply and clear all overrides on the same mounted editor. |

The `host-theme-9` candidate was built from `7065793b7cd002c66de4501b794768a630a37f70`
with `bash packaging/web/package.sh`, Rust `1.102.0-nightly (cb1dc3302 2026-12-11)`,
Trunk 0.22.2, wasm-bindgen 0.2.129 and wasm-opt 133. The release inputs were
craft-i18n `02f5956811881daad9ea25c87501671b1e140a97` and craft-fonts
`b076417b5880bd4154bd22f00695b1d28c6bea83`. The ZIP includes all 13 font
licenses. The build reports missing CJK interface glyphs with these inputs.

- `wordcraft-web-0.21.0.zip` SHA-256 `52802afb0f16b55aec711b590714e546d32b220b1d08ffcbe3fccf26c2976f1e`
- `wordcraft-web-b5f97e6fee437182_bg.wasm` SHA-256 `211f857312062b5a6856b6ef02d9dc4e00d6caeec824d2494a6cca17533b9720`

In Chrome 159, the same-origin sandboxed iframe passed two runs with a
click in each loaded frame and external requests blocked. Creation, undo,
redo, Save As, ordinary save, review and comparison from bytes, PDF export,
read-only refusal, forged message rejection, theme changes and disposal
passed. The DOCX parts contained the requested authors and tracked changes.
`host-theme-8` (`e0d13971d4492e4d4a78796c1701c5e7139dc760`) opened both
saved documents. The candidate reopened its resaved comparison with both
changes intact. Without a click, Chrome reported a
`focus-without-user-activation` policy violation at startup in both builds.

### Native validation on the 2026-12-14 source

The candidate and an unmodified checkout of `d7e82dd03` passed formatting.
`cargo xtask ci` stopped at Clippy on both. The individual checks for assets,
layers, language, translations and WebAssembly passed on both.

- `cargo clippy --workspace --all-targets --keep-going -- -D warnings`
  reported the same 53 diagnostics, starting with
  `crates/validate/src/evidence_audit_tests.rs:1893`. The module declaration
  for `request_author` moves seven locations in `crates/engine/src/tests.rs`
  down one line.
- `cargo xtask test` stopped at the Lao PDF cases. The complete run with
  `cargo nextest run --workspace --lib --bins --tests --no-fail-fast` passed
  7,271 of 7,276 tests here and 7,260 of 7,265 upstream. All 11 tests added
  by the fork passed. The same five tests failed on each checkout.
  Lao text extraction lost characters at `crates/pdf/src/tests.rs:4866`
  and `:4900`, the equals sign was too small at
  `crates/ui-egui/src/previews/tests.rs:72`, and the update checks failed
  at `crates/ui-egui/src/i18n/audit.rs:413` and
  `crates/ui-egui/src/updates_ui.rs:222`.
- `cargo test --workspace --doc --no-fail-fast` passed three examples on
  each checkout. At `crates/validate/src/grades.rs:105` the compiler returned
  E0594 where the example requires E0596.

## Upstream update of 2026-12-11

The fork merges [upstream `main` at `56d7f3a0947cefc53e4d79c080929b76865f1523`](https://github.com/storytold/wordcraft/commit/56d7f3a0947cefc53e4d79c080929b76865f1523),
retrieved on 2026-12-11 at 02:56 UTC. The previous fork build, `host-theme-7`
(`b331ed696dc289b0ae2033ececc5d05463a898eb`), merged upstream `main` at
`5b2602c1749e15a1ca3c83fef5d2017aa4ab5b2c`. The latest stable release is
[v0.21.0](https://github.com/storytold/wordcraft/releases/tag/v0.21.0)
(`261c6192c03d90fe6de6ca2ccd4beae37f865159`), cut on a release branch. The
selected `main` commit also declares workspace version `0.21.0` and contains
later changes. The fork continues to track upstream `main`.

The merge conflicted only in `docs/mcp.md`. The `execute` row keeps the fork's
`author` note and takes upstream's new `insert_table` wording. Upstream's MCP
`execute` tool still sends `engine.execute` with the command and its
parameters; the fork's version adds `author` to the same request. Upstream
changed nothing under `apps/wordcraft-web`. In the browser build, File › Save
As › Browse now runs `file.saveAs` (`baef0db46f`), which the parent bridge
already answers.

The three extensions remain necessary, because upstream still has none of them
at the selected commit:

| Extension | Upstream at `56d7f3a` |
|---|---|
| Per-command `author` on `engine.execute` | `crates/engine/src/session.rs` has no per-request author, so commands sign with the session's author. |
| `data` and `originalData` on `review.compare` and `review.combine` | `crates/engine/src/cmd/tools/compare.rs` opens both documents from paths. |
| `ui.hostTheme` | `crates/ui-egui/src/app/commands.rs` has no host theme command, and `crates/ui-egui/src/theme/host.rs` does not exist. |

The requirements for removing each extension are unchanged; see
[Previous fork source and remaining extensions](#previous-fork-source-and-remaining-extensions).

### Build of the 2026-12-11 archive

`packaging/web/package.sh` built `wordcraft-web-0.21.0.zip` from
`e0d13971d4492e4d4a78796c1701c5e7139dc760` with Rust
`1.102.0-nightly (3839a756d 2026-12-08)`, Trunk `0.22.2`, wasm-bindgen
`0.2.129` (from `Cargo.lock`), `wasm-opt` version 133, craft-i18n
`02f5956811881daad9ea25c87501671b1e140a97` (`craft-i18n.rev`) and the release
workflow's craft-fonts `b076417b5880bd4154bd22f00695b1d28c6bea83`. The archive
holds 30 files (42 MB) and has SHA-256
`fb13248c26ca24c78c8b99f817cc9c13110d24986717cca3fa527b31515e1d3e`. It serves
`wordcraft-web-ca99eacfe9e14aca_bg.wasm`, SHA-256
`6ac8372f6505c622acc19e42759d6bfe14c1479170063b5e1a9f09f4cb9fd20d`. As with the
previous builds, the build warns that the pinned font input has no CJK
interface face.

### Native validation on the 2026-12-11 source

Each stage of `cargo xtask ci` ran separately, with the toolchain and inputs
above, on the fork and on unmodified upstream `56d7f3a`. The results are the
same on both:

- `cargo fmt --all -- --check`, `cargo xtask i18n-report`, `cargo xtask language`,
  `cargo xtask assets`, `cargo xtask layers` and `cargo xtask wasm` pass.
- `cargo clippy --workspace --all-targets --keep-going -- -D warnings` reports
  53 errors at the same places. None is in a line the fork adds. In
  `crates/engine/src/tests.rs`, the fork's added module declaration moves the
  reported lines down by one.
- `cargo test --workspace --doc --no-fail-fast` passes 3 doctests and fails 1.
  The `compile_fail` example on `grades::Findings` expects error E0596; this
  compiler reports E0594.
- `cargo nextest run --workspace --lib --bins --tests --no-fail-fast`, without
  the interface translation audit as in `cargo xtask test`, fails the same nine
  tests: two Lao PDF text extraction tests, four GPU rendering tests on a host
  without an adapter, `previews::tests::symbol_thumbnails_read_in_the_strips_real_tiles`,
  and two tests that expect the update check to go through its stub
  (`i18n::audit::runtime_data_is_exempt_and_wording_is_not` and
  `updates_ui::tests::with_the_self_update_off_a_check_finds_nothing_and_says_why`).
  The fork ran 7,108 tests and 7,099 passed; upstream ran 7,097 and 7,088
  passed. The 11 additional tests are the fork's own, and they pass.

Because `cargo xtask ci` stops at its first failing step, the full gate is not
green on either source.

### Browser validation on the 2026-12-11 source

Headless Chrome `158.0.8127.107` on Linux loaded the archive in a frame of a
parent page through the `?host=parent` bridge. The content policy allowed only
the page's own origin, and every other host name failed to resolve. These
checks passed:

- DOCX creation, undo and redo, Save As (6,962 bytes, `saveAs: true`), ordinary
  Save (9,012 bytes, `saveAs: false`), and reopening with the tracked change.
- In the saved DOCX, tracked insertions are signed by `Revision Assistant`,
  comments by `Review Assistant` and by the session author `Local Reviewer`. A
  failing authored command left the session's author unchanged.
- `review.compare` and `review.combine` accepted both documents as bytes and
  reported one change each. The compared DOCX holds insertions and deletions
  signed by `Compare Author`.
- PDF export (`%PDF-1.7`, 10,063 bytes), refusal of an edit in a read-only
  document, and spoofed messages being ignored.
- `ui.hostTheme` with a dark appearance, accent `#885f1a`, an 8 pt corner
  radius, a host TTF interface font, hidden community and Share buttons, and
  `hideTabs: ["Zotero", "Developer"]`, checked on a screenshot. `{}` restored
  the default appearance, buttons and tabs on a second screenshot.
- Disposal cleared the frame, and later requests were refused.
- The previous build, `host-theme-7`, opened the reviewed and the compared
  documents with their changes (1 and 2). The new build reopened the document
  that `host-theme-7` saved, with its 2 changes.

There were no external requests, console errors, page exceptions or missing
resources. These checks do not cover a host's storage, autosave
acknowledgements or permissions.

## Upstream update of 2026-12-03

The fork tracks [upstream `main` at `2094505e3aa3a1535b24ba4500ecf3fcd8c2cc9b`](https://github.com/storytold/wordcraft/commit/2094505e3aa3a1535b24ba4500ecf3fcd8c2cc9b),
retrieved on 2026-12-03. The latest stable release remains
[v0.19.1](https://github.com/storytold/wordcraft/releases/tag/v0.19.1)
(`5d658dc033f3139926839bffd6ae0eef558c210c`), cut from the pre-UI-port
branch. The selected main branch still declares workspace version `0.18.1`.
The three host extensions below remain necessary. The merge preserves
upstream's expanded comparison of notes and media while accepting document
bytes, and retains the host's Share button visibility with upstream's new
ribbon styling.

The local `wordcraft-web-0.18.1.zip` was built from
`1427800bef16aafb643632610082de60724ef7a8` using Rust
`1.102.0-nightly (852931e6d 2026-12-01)`, Trunk `0.22.2`,
wasm-bindgen `0.2.129`, craft-i18n `217f4130d7d3dbb21a160f23f6b0021918906cc0`
and the release workflow's craft-fonts `b076417b5880bd4154bd22f00695b1d28c6bea83`.
Its SHA-256 is `44dce79a1fc3c522b6acfb7aa5667ab2464e123cbdb632d44eea84527985df53`.
The served Wasm hash
`33877f3adb1c78dbc93870de46f6937ff5e31805a34184918224a80d463f3e3c`
matches the file inside that archive. The build warns about missing embedded
CJK interface faces in the pinned font input, as the previous build did.

Hosted Chrome checks under a same-origin content policy passed DOCX
creation, open, undo/redo, Save As and ordinary save, reopen, comparison and
combination by bytes, PDF export, read-only protection, origin/source
validation, and disposal. Tracked changes and comments in the saved DOCX XML
kept the requested per-command authors, and a failed authored command did
not change the session's author. The host's palette, radius, font, hidden
buttons and tabs were exercised, and the theme reset succeeded. Both this
build and `host-theme-5` opened each other's synthetic DOCX files including
tracked changes. No external requests, console errors, page exceptions or
missing resources were observed. The archive is not yet published.

`cargo xtask ci` passed formatting and stopped at the all-targets Clippy
gate under the current nightly: 39 unnecessary `.to_string()` diagnostics
and one empty line after a doc comment, all in engine tests. The reported
lines are identical to the selected upstream revision; no fork-only
test or assertion was changed to make the gate pass.

The native test stage (`cargo xtask test`) stopped at the two continuous-view
Page Up/Page Down failures. Re-running its workspace nextest selection with
`--no-fail-fast` completed 6,148 tests: 6,139 passed and nine failed, with six
skipped. All nine failures were reproduced on unmodified upstream
`2094505e3aa3a1535b24ba4500ecf3fcd8c2cc9b`: the two navigation tests, a
symbol thumbnail sizing assertion, four native GPU-rendering tests without
an available adapter, and two update-check tests. The latter expect a stub
call or a failed update check, whereas the local updater reports `Managed`.
The separate interface translation audit and later CI stages did not run.
The browser archive is a candidate; the full native gate is not green.

## Previous fork source and remaining extensions

This fork incorporates upstream `main` at
[`62391d8aa3884f0a04da5285e5f7f244c35fa1a0`](https://github.com/storytold/wordcraft/commit/62391d8aa3884f0a04da5285e5f7f244c35fa1a0),
retrieved on 2026-11-26 (`2026-11-26T18:56:09Z`). The latest stable release at retrieval is
[WordCraft v0.19.1](https://github.com/storytold/wordcraft/releases/tag/v0.19.1) at
`5d658dc033f3139926839bffd6ae0eef558c210c` (cut from pre-UI-port `09faec42ec`); this fork
continues tracking upstream `main` (post-UI-port, workspace version `0.18.1`) and retains
three extensions for embedded editing:

| Extension | Why it remains | Requirement for removal |
|---|---|---|
| Per-command `author` on `engine.execute` | The upstream [control handler](https://github.com/storytold/wordcraft/blob/62391d8aa3884f0a04da5285e5f7f244c35fa1a0/crates/ui-egui/src/control/handler.rs) executes with the session's author. `file.setAuthor` changes that shared setting. | An upstream command must sign its comments and tracked changes with the requested author, then restore the session's author and initials on success or error, including commands addressed to another document. |
| `data` and `originalData` on `review.compare` and `review.combine` | The upstream [comparison loader](https://github.com/storytold/wordcraft/blob/62391d8aa3884f0a04da5285e5f7f244c35fa1a0/crates/engine/src/cmd/tools/compare.rs) opens document paths. Browser hosts hold document bytes without a filesystem. | Both documents must be accepted as bytes with format-identifying names, preserving comparison options and tracked changes through save and reopen. |
| `ui.hostTheme` | The upstream [UI commands](https://github.com/storytold/wordcraft/blob/62391d8aa3884f0a04da5285e5f7f244c35fa1a0/crates/ui-egui/src/app/commands.rs) select WordCraft's appearance but do not accept a host palette, corner radius, hidden tabs/buttons or interface fonts. | Upstream must provide the host colours, fonts, radius, appearance, button visibility and hidden ribbon tabs described above, without saving them to preferences; resetting the theme must restore WordCraft's defaults. |

Retiring an extension requires the upstream web bundle to pass its embedding checks, including
open, edit, save and reopen, as well as the behaviour in the table. A source comparison or a
successful build alone does not establish that compatibility. Before releasing a fork update,
run the repository's full `cargo xtask ci` gate and qualify the resulting web bundle.

### Native validation on the selected source

With Rust `1.102.0-nightly (6c709eb42 2026-11-25)`, nextest `0.9.152`, `CRAFT_I18N_DIR` on
`craft-i18n` commit `e56d26244bbac099bfd42e23fb12f78a4be418a7` (`craft-i18n.rev`) and
`CRAFT_FONTS_DIR` on `craft-fonts` commit `baf0f2ccd1745893aa6337a35141ec12a23d4fc1`:

- `cargo fmt --all -- --check`, `cargo clippy --workspace --lib --bins -- -D warnings`,
  `cargo xtask assets`, `cargo xtask layers`, `cargo xtask wasm`, `cargo xtask language`,
  `cargo test --workspace --doc`, and `cargo xtask i18n-report` (1/1) all pass.
- Under nightly `1.102.0-nightly`, `cargo clippy --workspace --all-targets -- -D warnings`
  reports 39 `clippy::unnecessary_to_owned` errors solely in unchanged upstream
  `wordcraft-engine` test code; zero errors occur in fork-modified files.
- All targeted fork tests (`theme::host`, `request_author`, `compare` and `wordcraft-mcp`)
  pass.
- Running the full workspace nextest suite with `--no-fail-fast` completes 4,966 tests:
  4,960 passed, 6 failed, 6 skipped:
  - `wordcraft-engine` `tests::page_down_and_up_move_by_a_page_in_the_continuous_views`
  - `wordcraft-engine` `tests::page_down_and_up_never_stay_on_a_line_in_the_continuous_views`
  - Four `wordcraft-ui-egui` `egui_kittest::wgpu` tests
    (`objects::tests::a_dragged_shape_leaves_the_text_behind_it`,
    `objects::tests::a_level_line_dragged_by_its_middle_moves_and_stays_level`,
    `objects::tests::rotation_drag_turns_picture_pixels_live_and_commits_once_or_cancels`,
    `theme::legacy::tests::dark_interface_text_is_only_a_little_heavier_than_light_interface_text`),
    which fail with `No adapter found` on a headless host without a GPU adapter.
- An independent run of all six failing tests on the unmodified selected upstream commit
  `62391d8aa3884f0a04da5285e5f7f244c35fa1a0` reproduces all six failures identically
  (6 run, 0 passed, 6 failed). All assertions remain unchanged.

### Browser validation on the selected source

`packaging/web/package.sh` builds the browser app from source merge
`58031efa09e33ea49dfa3b272dcd1d535dacaa19` with Rust `1.102.0-nightly (6c709eb42 2026-11-25)`,
Trunk `0.22.2` and `wasm-bindgen` `0.2.129` (removing `.trunk-lock` before zipping). Its local
archive, `wordcraft-web-0.18.1.zip` (38 MB), has SHA-256
`5395cd61c508ebddf690ec337dbd2587f4f4c3529157d6566252cc8b3dce5e70` and serves
`wordcraft-web-feec29f759815884_bg.wasm` (SHA-256
`62e3ea7e84b5ca2daf347a5201cb8d156255927171992c11cdde46fc7bbd8f2a`).

Hosted headless Chrome (`158.0.8127.36`, Linux) checks through the real parent-page bridge
under a CSP blocking external connections passed DOCX creation, editing, undo/redo, Save As
(`6,945` bytes, `saveAs: true`), ordinary Save (`8,969` bytes, `saveAs: false`), and
reopening. Saved DOCX XML retains tracked insertions by `Revision Assistant` and comments by
`Review Assistant` and the session author `Local Reviewer` (confirming a failing authored
command restores the session author). `review.compare` and `review.combine` accept both
inputs as base64 bytes (`originalData` and `data`) and preserve tracked insertions/deletions
attributed to `Compare Author` through save (`7,049` bytes) and reopen. Reviewed and compared
documents round-trip in both directions with the published `host-theme-4` bundle.

`ui.hostTheme` apply (dark appearance, accent `#885f1a`, 8 pt corner radius, hidden Discord
and Share buttons, hidden `Citations` and `Developer` tabs via `hideTabs: ["Zotero", "Developer"]`,
and host TTF interface font) was visually verified in a screenshot, and `{}` reset completed
cleanly. PDF export returns `%PDF-1.7` (`10,042` bytes), and `review.restrict` (`readOnly`)
refuses edits. Origin/source spoofs are ignored, disposal clears the iframe `src` and rejects
later requests, and all runtime assets load from the host origin with zero console errors or
page exceptions. Protected-range per-command author behavior was not re-tested on this build;
assume the pre-existing requirement for a trusted command caller still applies. These synthetic
checks do not qualify authenticated application storage, autosave acknowledgements or
permissions.

### Previous validation on the 2026-11-21 main revision

The release package built from `f8ec9e59a1a850bc3dbd661450f863164741aab3` on upstream
`8a047c333b239e5c5d5c9d91e2dae2cc84185439` (`wordcraft-web-0.18.1.zip`, SHA-256
`ffb76e715b24e60b250aef6f3401e7cd67a4e558ba93b782313f4cc177d02da8`, published as
`host-theme-4`). Those results do not qualify the `62391d8a` source above.

### Previous validation on the 2026-11-17 main revision

The following results apply to upstream `211f62231d32502dce1c2015f603436d75099fbf`
and do not qualify the newer source above.

`cargo xtask ci` passes formatting and Clippy with the pinned font and
translation inputs. With nextest 0.9.150, the native stage stops after 1,986
passes, two failures and nine skipped tests. Another 3,085 tests and the later
gate stages do not run. A repeat gate reaches 1,987 passes with the same two
failures and nine skipped tests; 3,084 tests remain unrun.

Both failures are continuous-view Page Up/Page Down tests in
`crates/engine/src/tests.rs`. At line 13362, Draft view moves to paragraph 24
where the test expects paragraph 25, the position reached in Print Layout.
At line 13397, the third Page Up remains at offset 1 in the first paragraph
where the test requires the caret to move backward. The unmodified selected
upstream target reproduces both failures with the same toolchain and pinned
inputs: its `cargo xtask test` run reports 1,985 passes, two failures and nine
skipped tests before stopping. The assertions remain unchanged.

`packaging/web/package.sh` builds the browser app from source merge
`50ebd3874272e4eb8b571d8f3c56389019784a3c`. Its local archive,
`wordcraft-web-0.18.1.zip`, has SHA-256
`6e74d27d256188531e902251b521957a89fe8e2f1b3b96b55ba7c8f2891ff105`.
The tested page serves `wordcraft-web-dc187636931f4a47_bg.wasm`, and its
About dialog reports `0.18.1 (50ebd387)`.

Hosted DOCX creation, editing, undo/redo, ordinary Save, Save As and reopening
pass. Ordinary Save preserves the filename and clears the unsaved flag.
Comments and tracked insertions retain their requested authors in the saved
XML, and an unsuccessful command restores the session author. Compare and
Combine accept both inputs as document bytes. Reviewed and compared documents
retain their text, comments and tracked changes through a round trip from this
build to the published `host-theme-3` bundle and back.

Host theme apply/reset, PDF export and read-only command rejection pass.
Messages from another origin or source are ignored, and disposal unloads the
iframe and rejects later requests. Observed runtime assets come from the host
origin under a content policy that blocks external connections. These checks
use synthetic documents; authenticated storage, autosave acknowledgements and
application permissions remain unqualified. The earlier protected-range author
issue below has not been requalified on this revision.

The browser build reports two existing warnings: unused imports in
`crates/ui-egui/src/dialogs.rs:38` and the unused `system_arabic` parameter in
`crates/ui-egui/src/theme.rs:885`. Neither file changed from the previous fork
revision. No warning or test was suppressed.

### Previous validation on the 2026-11-15 main revision

The following results apply to upstream `bc0e51ee4db1f23940ac30fc626da02c09541adc`
and do not qualify the newer source above.

The native `cargo xtask ci` run on fork commit
[`2e2dae6c688dc63fa6ea474c3756f0724b2e6128`](https://github.com/Mantiq-com/wordcraft/commit/2e2dae6c688dc63fa6ea474c3756f0724b2e6128)
passed formatting and Clippy, then stopped at six `fit_one_page` test failures:
1,808 tests passed and nine were skipped. Nextest stopped before running another
3,169 tests. The later gate stages did not run. All six failures also occur on
the unmodified previous upstream commit with the same toolchain and pinned inputs.
Its `cargo xtask test` run reached five of them before stopping; a separate run
of `fit_one_page_bounds_fine_step_loop` reproduced the sixth. The assertions
remain unchanged.

The release web build passes hosted DOCX creation, editing, Save As and reopening.
Comments and tracked insertions retain their requested authors in the saved XML;
an unsuccessful command restores the session author. Comparison accepts both DOCX
inputs as bytes and preserves the changes after saving and reopening. Host theme
apply/reset and PDF export pass. The published `host-theme-3` bundle opens these
reviewed and compared documents, and a document it saves reopens in this build.
Messages from another origin or source are ignored, and disposing the bridge
unloads the frame. These synthetic checks do not qualify authenticated storage
or permissions in a consuming application.

The per-command author also affects document protection: an insertion refused
for the session author succeeds when the request names the author assigned to a
protected range. This occurs in both this build and `host-theme-3` and remains
unresolved. The command API therefore requires a trusted caller; authorship
metadata must not be treated as independent of document-protection checks.

Historical results from the earlier v0.18.1-based fork do not qualify this source.
That native gate passed formatting and Clippy with Rust 1.99.1 and nextest 0.9.150,
using the release's pinned font and language inputs. Two navigation tests failed
in both that fork and the unmodified upstream release:
`page_down_and_up_move_by_a_page_in_the_continuous_views` reaches paragraph 24 in
Draft instead of paragraph 25 in Print Layout, and
`page_down_and_up_never_stay_on_a_line_in_the_continuous_views` stops moving on its
third Page Up. Those assertions remained unchanged, and that gate stopped at those
failures. The current source still needs a complete gate and application qualification.

## Renderer selection and fallback flags

WordCraft renders with wgpu. It uses **WebGPU** when the browser has it and falls back to
**WebGL2** on its own. URL query flags override this, and they work on the iframe `src` too:

| Flag | Effect |
|---|---|
| *(none)* | WebGPU if available, otherwise WebGL2 |
| `?webgl` | Force the WebGL2 backend (useful when a WebGPU driver misbehaves) |

For example: `<iframe src="https://example.com/wordcraft/?webgl" ...>`.

A browser with neither WebGPU nor WebGL2 gets a message in place of the app.
