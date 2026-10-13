# Glossary

Canonical terminology used across this wiki. Where the project's own source or changelog coins a
term, that wording is preserved — in particular the distinction between an **interface gate** and
**access control**, which is the project's own and is load-bearing for reasoning about its
security.

## Contents

- [Components](#components)
- [Modes](#modes)
- [Configuration](#configuration)
- [Paths and files](#paths-and-files)
- [Rendering](#rendering)
- [Updater and operations](#updater-and-operations)
- [Security](#security)
- [Standards](#standards)
- [See also](#see-also)

---

## Components

| Term | Definition |
|---|---|
| **MD.Viewer** | The project: a self-hosted PHP Markdown viewer and file browser. Version 2.11.3 at the time of writing. |
| **viewer** | `md.php` (v2.18.0). The single PHP entry point that renders documents and, failing that, browses files. Entirely procedural — no classes. |
| **updater** | `updater.php` (v3.14.0). The companion self-update, backup, rollback, upload and API engine. Contains one class, `RawFileUpdater`. |
| **tracked file** | One of the eleven paths in `TRACKED_FILES` that the updater checks, downloads and backs up: `md.php`, `updater.php`, four `js/md/*.js`, three `css/md/*.css`, `README.md`, `LICENSE`. |
| **managed file** | A file whose first 1000 bytes contain a ` * Version: X.Y.Z` marker. `isManagedFile()` uses this to decide whether a file at a tracked path is recognisably MD.Viewer's, so the pre-write guard will not clobber something else. |
| **companion assets** | `css/md/*.css` and `js/md/*.js`. Required by the viewer; relocated from `assets/js`\|`assets/css` in updater v3.9.0. |
| **instance** | One deployed copy of the viewer. Because routing is naming-based, several instances can share a directory tree: `md.php`, `guide.php`, `api.php`. |
| **`tools/`** | Three PowerShell scripts in the repository — an engineering-process harness. Not tracked, not served, no runtime role. |

---

## Modes

| Term | Definition |
|---|---|
| **viewer mode** | The rendering mode entered when a Markdown file resolves, either from `?file=` or from `<scriptname>.md`. Produces the styled document page. |
| **file browser mode** (also **browser mode**) | The recursive Markdown listing shown when no file resolves. Always HTTP 200 — a refused `?file=` produces this mode plus an error banner, not a 4xx. |
| **clipboard preview mode** | `POST md_preview=1` with a `content` field. Renders the supplied text through the full pipeline and **writes nothing to disk**. 2 MB cap. |
| **raw download mode** | `GET ?file=…&download=1`. Answers with the file's bytes as an `application/octet-stream` attachment. 404 on validation failure. |
| **naming rule** | The routing convention: a script renders the Markdown file with the same base name — `pathinfo(__FILE__, PATHINFO_FILENAME) . '.md'`. `md.php` → `md.md`. |
| **two-phase bootstrap** | The `?update=true` sequence: phase 1 replaces `updater.php` itself and redirects to `?_phase=2` so the new code handles the remaining tracked files. |
| **one-file bootstrap** | Installing by uploading only `updater.php`, which then creates `.md.ini`, downloads all tracked files and creates the missing asset directories. |

---

## Configuration

| Term | Definition |
|---|---|
| **`.md.ini`** | The server-side configuration file next to `md.php`. Auto-created on first request; missing known keys are appended with their defaults on every load, so upgrading never requires manual edits. |
| **base `.md.ini`** / **installation-level config** | The `.md.ini` next to `md.php`. Holds every key. |
| **directory `.md.ini`** / **per-directory config** | An optional `.md.ini` inside the browse root. Only the three `DISABLE_*` keys are honoured. |
| **install-level key** | `BROWSE_DIR`, `API_KEY`, `ALLOW_UPDATE`, `ALLOW_RESTORE`, `ALLOW_CREATE_INDEX_PHP_LINK`. Ignored in a directory `.md.ini`, and each occurrence is reported to the PHP error log. |
| **per-directory key** | `DISABLE_UPLOAD`, `DISABLE_CLIPBOARD`, `DISABLE_SAVE_CLIPBOARD_TO_FILE`. The only keys a directory `.md.ini` may set. |
| **feature toggle** | One of the eighteen switches resolved by `feat()` — seventeen booleans plus `PARAGRAPH_BREAK_STYLE`. Overridable by cookie unless hard-locked. |
| **hard lock** | A feature toggle present in `.md.ini`. Its value is staged in `$GLOBALS['_MDV_INI_OVERRIDE']`, which `feat()` consults first, making it immune to cookies and the Settings panel. The panel still shows the switch. |
| **`feat()`** | The toggle resolver. Precedence: `.md.ini` override → cookie `mdv_feat_<NAME>` → compiled default. |
| **`MDV_CONFIG`** | `window.MDV_CONFIG`, the JSON object emitted in `<head>`. The only server→client configuration channel; carries every effective toggle plus `currentDir`, `allowUpdate`, `allowRestore`, `allowCreateIndexPhpLink` and `updaterUrl`. |
| **browse root** | The directory the viewer lists and reads: `BROWSE_DIR` when set and resolvable, otherwise the directory containing `md.php`. Also the base for `?file=` validation, the upload destination and the per-directory config chain. |
| **`BROWSE_DIR`** | Optional key selecting the browse root. Accepts an absolute path, a `DOCUMENT_ROOT`-relative path or an `md.php`-relative path; the first candidate that resolves to an existing readable directory wins. |
| **effective flags** | The result of `mdvEffectiveFlags()` / `effectiveFlags()`: the base `.md.ini` with every directory `.md.ini` from the browse root down to the relevant directory applied over it. Deeper wins. |
| **reader preference** | A browser-stored setting — theme, width, font size, line height, toolbar visibility, file-browser sort. Never reaches the server configuration. |
| **Settings panel** | The reader-facing dialog (`#settings-panel`) driven by `js/md/settings.js`. Eleven sections, three of them conditional on `ALLOW_*` flags. |

---

## Paths and files

| Term | Definition |
|---|---|
| **path validator** | `validateRequestedFile(string $file, string $baseDir): ?string`. The fourteen-layer gate on every `?file=` value; returns an absolute real path or `null`. |
| **directory validator** | `mdvDirSegments()` in `md.php` and `dirSegments()` in `updater.php`. The equivalent gate on the `dir` parameter. All three whitelists are kept byte-identical. |
| **the whitelist** | Layer 7 of the validator: `^[A-Za-z0-9._\-/ \p{L}\p{M}\p{Pd}]+$`. ASCII path characters, the space, Unicode letters, combining marks and dash punctuation. Widened in v2.16.0 (`\p{L}\p{M}` + space) and v2.18.0 (`\p{Pd}`). |
| **containment check** | Layer 12: the resolved real path must equal the base or start with `base + DIRECTORY_SEPARATOR`. Defeats symlink escape. |
| **denial banner** | The message `Access denied or file not found. Path validation failed.`, rendered inside the file browser page with HTTP 200. Deliberate non-disclosure: the viewer neither confirms nor denies the existence of anything outside the browse root. |
| **`uploads.md/`** | The fallback write destination when `BROWSE_DIR` is unset. Created on demand. |
| **`md.backup/`** | Backup root. Contains one directory per replaced local version, plus `.state/`. |
| **backup version directory** | `md.backup/{version}/`, written before a replacement. Named after the **local** version of `md.php` at the time, so it records what you had. |
| **pre-restore backup** | `md.backup/{version}-pre-restore/`, written before a rollback — which is why a rollback can always be rolled back. |
| **state file** | `md.backup/.state/{slug}.json`, holding `{etag, hash, updated_at}` per tracked file. Deleted by a restore so the next check does a full fetch. |
| **`.bak.Ymd-His` file** | The previous version of an upload target, renamed aside by `doUploadMd()`. Not a `.md`, so the browser does not list it. **Save to File does not create one** — it overwrites. |
| **`index.php` hard link** | An optional hard link to `md.php`, created by `index_create`, so the directory index serves the viewer. `index_create` answers 409 if a *regular* `index.php` exists. |
| **`MAX_SCAN_DEPTH`** | 3. Bounds both the browser's traversal and the number of slashes accepted in a `?file=` path. A document four directories below the browse root is invisible and unreachable. |
| **`MAX_FILES_SCAN`** | 10 000. Bounds the browser scan; exceeding it stops the traversal and logs. |
| **dot-directory skip** | The scanner skips any path matching `(^|[\\/])\.` — so dotfiles and anything under a dot-directory are never listed. |

---

## Rendering

| Term | Definition |
|---|---|
| **render pipeline** | The eleven ordered steps in viewer mode: `normalizeMarkdown` → `extractMeta` → strip first H1 → `parseSources` → `parseGlossaryTables` → `removeSourcesSection` → `collectHeadings` → `assignHeadingNumbers` → `renderTOC` → `renderMarkdown` → `applyGlossaryTooltipsToHtml` → `renderSourcesList`. |
| **inline pipeline** | The fourteen ordered passes inside `inlineMarkdown()`, using placeholder code points so later passes cannot corrupt earlier output. |
| **placeholder code points** | `U+FFFC` inline code span · `U+FFFD` generated image · `U+FFFE` **raw HTML tag** · `U+FFF9` masked emphasis character inside a link URL. |
| **`e()`** | The escape helper: `htmlspecialchars($value, ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')`. Used for all text and attribute output — except raw HTML spans, which are restored verbatim. |
| **raw HTML span** | Any match of `/<\/?[a-zA-Z][^>]*>/u` in the source, captured before the escape pass and restored afterwards **without escaping**. The project's principal security exposure. |
| **hero title** | The template's `<h1>`, built from `extractMeta()`. The document's own first H1 is stripped from the body in viewer mode so the title does not appear twice. Retained in clipboard preview mode. |
| **title split** | `SPLIT_TITLE_BY_COLON`: the first H1 is divided at its first colon — before becomes the title, after becomes the description and hero paragraph. |
| **heading number** | The `1.` / `1.1.` / `1.1.1.` prefix rendered in a `.heading-number` span. Suppressed for a heading `hasManualNumbering()` recognises. |
| **manual numbering** | A number the author already wrote, detected by `hasManualNumbering()`. Recognises `1. Title`, `2) Title`, `3: Title`, `2 Title`, `1.1 Sub`, `10.2.3. Deep`, `I. Intro`, `XIV. Chapter`. Does **not** match `2024 year`, `3D`, `5G`, `4K`, `№1 Title`, `Chapter 1`, or `Civic duty`. |
| **TOC threshold** | `renderTOC()` returns an empty string when fewer than two headings were collected. Since the H1 is stripped first, a document needs at least two headings *besides* its H1. The most common "where is my TOC?" cause. |
| **slug** | A heading's `id`, from `slugify()`: tags stripped, lower-cased, non-alphanumerics collapsed to hyphens. Duplicates get `-2`, `-3`. |
| **glossary table** | Any table with at least two columns and a non-empty first-column header. The heuristic is structural, not semantic — a data table counts. |
| **glossary term** | A first-column cell value in a glossary table. Matched across the whole document with Unicode-aware word boundaries, longest-term-first, suppressed inside `a`, `code`, `pre`, `script`, `style`, `th` and first-column cells. |
| **glossary alias** | `Base term (ALIAS)` in a first-column cell registers both spellings against one definition. |
| **`data-gterm`** | The attribute carrying a term's pointer, `tbl-{table}:{row}:{cols}`, resolved client-side to the definition cell `id="gd-tbl-{table}-{row}-{col}"`. |
| **source** | An entry in a recognised sources section, matching `N. **Title**` followed by `- URL: https://…`. |
| **sources section** | A heading named `Sources List`, `Sources`, `Источники` or `Список источников` at H1 or H2, optionally with a manual-number prefix. Stripped from the body and re-rendered as a styled list. |
| **source citation** | `[[1,2,3]]` in prose, resolved against the sources into linked superscripts. An unknown id renders visibly as `source-ref-missing`. |
| **universal pattern** | A node/relationship expression inside inline code — `(A)-[rel]->(B)` — rendered as a `.pattern-chain` visual. Governed by `UNIVERSAL_PATTERNS` and `CYPHER_PATTERNS`. |
| **pattern chain** | The rendered universal pattern: `.pattern-node`, `.pattern-rel`, `.pattern-line`, `.pattern-rel-label`, `.pattern-arrow`. |
| **Mermaid auto-repair** | The client-side pass in `md.js` that normalises common authoring mistakes — PlantUML-style class notes, literal `\n`, unclosed `<br>`, PlantUML `return`, unquoted parentheses — before parsing. Records the fix count in `data-mermaid-fixes`. |
| **paragraph gap** | The `<div class="paragraph-gap" aria-hidden="true">` spacer inserted between blocks under the default `PARAGRAPH_BREAK_STYLE=double-br`. |
| **copy control** | Any element with the `.copy-btn` class. One delegated handler in `md.js` serves code blocks, blockquotes and the document copy button; the last reads `data-copy-source` because it has no rendered block to copy. |
| **`.g-tooltip`** | The tooltip bubble class, shared by glossary tooltips and Settings-panel feature tooltips — one engine, one stylesheet, no extra CSS. |

---

## Updater and operations

| Term | Definition |
|---|---|
| **`RAW_BASE`** | `https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main`. The single source of truth for updates. Not configurable except by editing source. |
| **conditional GET** | A request carrying `If-None-Match: <etag>`. A `304` means unchanged and costs no download. |
| **ETag cache** | The stored ETag in a state file, enabling the conditional GET. |
| **SHA-256 check** | `hash_equals(localHash, remoteHash)` on a `200` response. A **change detector**, not an authenticity proof — it catches a CDN answering 200 for unchanged content. |
| **atomic write** | `tempnam($dir, '.upd_')` → `file_put_contents(LOCK_EX)` → `rename()` → `chmod 0644`. `rename()` is atomic on the same filesystem. |
| **pre-write guard** | `writeBlockedReason()`. Refuses to replace a file that is not a managed file, unless `force` is set. Never deletes or moves anything. |
| **force** / **force reinstall** | `&force=true` or `force=1`. Bypasses the ETag/SHA cache and permits overwriting non-managed files. Discards local modifications to tracked files. |
| **dry run** | `dry_run=1` on `action=install`. Stops after the conflict report: nothing is fetched, nothing is written. Every file reports `would_write`. |
| **rollback** / **restore** | Writing files back from a backup directory. `?restore=latest` picks the highest semver; `?restore=X.Y.Z` names one exactly. |
| **machine API** | The `API_KEY`-authenticated JSON interface: `status` (no network I/O), `conflicts` (never writes), `install` (POST only). Strictly JSON; PHP notices never reach the body. |
| **legacy actions** | The AJAX actions used by the Settings panel: `check`, `apply`, `restore`, `backups`, `version`, `index_status`, `index_create`, `index_remove`, `upload_md`, `save_clipboard`. |
| **`API_KEY`** | `mdv_` + 48 hex characters from `random_bytes(24)`. Generated by `updater.php` only — not by `md.php`. Accepted from `?api_key=`, a POST field, or `X-API-Key`. **A write credential for the web root.** |
| **conflict report** | The pre-install classification of each tracked path: `ok`, `exists` (with a `managed` flag), or `same_name_elsewhere` (with `existing_path` and `size_bytes`). |
| **conflict scan** | `indexTargetFileNames()`: indexes every file below the target directory by lower-case basename, skipping dot-directories, symlinks, `.git`, `md.backup`, `node_modules` and `vendor`, bounded at 20 000 files. |
| **envelope** | The machine API's response object: `ok`, `action`, `version`, `steps`, `files`, `conflicts`, `errors`, plus `updater_version`, `installed`, `counts` and `ini`. |
| **step** | An entry in `steps[]`: `{step, status, ms, detail}`. `step` is `scan` or `install:<path>`; status is `ok`, `dry-run`, `skip`, `warn` or `error`. Designed to be rendered as progress. |
| **`docRoot()`** | The updater's base directory: the directory containing `updater.php` when `md.php` is present there, otherwise `$_SERVER['DOCUMENT_ROOT']`. The v3.10.1 fix for subdirectory installs. |
| **version marker** | The ` * Version: X.Y.Z` comment in a file's first 1000 bytes. Load-bearing: it drives version reporting, the pre-write guard and backup directory naming. |
| **`localVersion()`** | Reads the version marker from a local file. Defaults to `md.php`. |

---

## Security

| Term | Definition |
|---|---|
| **interface gate** | A toggle that hides a control but does **not** restrict the underlying request. The three download/copy toggles are interface gates. The project's own term, from the v2.14.0/v2.15.0 changelogs. |
| **access control** | A server-side restriction that actually refuses a request: `ALLOW_UPDATE`, `ALLOW_RESTORE`, `ALLOW_CREATE_INDEX_PHP_LINK`, `DISABLE_UPLOAD`, `DISABLE_CLIPBOARD`, `DISABLE_SAVE_CLIPBOARD_TO_FILE`, `API_KEY`. |
| **three-level enforcement** | The pattern used for every sensitive capability: the `.md.ini` flag, a PHP guard, and client-side UI suppression. Hiding a button is never the only defence. |
| **raw HTML passthrough** | The behaviour whereby any `<tag …>` in Markdown reaches the page verbatim. CommonMark §6.10 fidelity without the host-application sanitisation that CommonMark assigns to the host. |
| **stored XSS** | Script persisted in a `.md` file — via upload or Save to File — and executed against every later reader. The reason `DISABLE_UPLOAD` defaults to `true`. |
| **reflected XSS** | Script supplied in a request and rendered back. `POST md_preview=1` is a reflected-XSS primitive on any host where `DISABLE_CLIPBOARD` is false. |
| **same-origin guard** | `sameOriginViolation()` / `requireSameOrigin()` (v3.11.0). Rejects a state-changing request whose `Origin` — and for mutating actions also `Referer` — names another host, with 403, before anything is read or written. Port-insensitive. Clients sending neither header are unaffected. |
| **supply-chain trust anchor** | For updates: TLS to `raw.githubusercontent.com`, plus the integrity of `main`, plus whoever holds write access to it. There is no signature and no pinned commit. |
| **non-disclosure denial** | Refusing a `?file=` with HTTP 200 and the browser page rather than a 4xx, so the response does not confirm or deny the existence of paths outside the browse root. |
| **extension-based whitelist** | The property that any `.md` inside the browse root is readable, including `README.md`. There is no per-document access control; excluding a file means moving it out of the browse root or into a dot-directory. |
| **isolated origin** | Serving documentation from its own hostname with no cookies in scope, so that an XSS payload has nothing to steal. The strongest available mitigation given the absence of sanitisation. |
| **DOM clobbering** | Shadowing JavaScript globals via unescaped `id`/`name` attributes. Relevant because raw HTML passes through. |
| **`securityLevel: 'loose'`** | Mermaid's permissive mode, used by `md.js`, which allows HTML in labels and enables click callbacks. An additional script-capable surface for untrusted diagram source. |

---

## Standards

| Term | Definition |
|---|---|
| **CommonMark** | The formal specification of Markdown by John MacFarlane. Defines two-phase parsing: block structure, then inline structure. §2.3 requires `U+0000` to be replaced with `U+FFFD`; §6.10 passes raw HTML through and assigns sanitisation to the host application. |
| **GFM** | GitHub Flavored Markdown, spec version **0.29-gfm (2019-04-06)**. A strict superset of CommonMark adding five extensions: tables (§4.10), task list items (§5.3), strikethrough (§6.5), autolinks (§6.9) and **disallowed raw HTML** (§6.11). |
| **disallowed raw HTML** | GFM §6.11: the literal text of `<title>`, `<textarea>`, `<style>`, `<xmp>`, `<iframe>`, `<noembed>`, `<noframes>`, `<script>` and `<plaintext>` is replaced with escaped text. The minimum viable defence MD.Viewer does not implement. |
| **ATX heading** | `# …` through `###### …`. Fully supported. |
| **setext heading** | A line underlined with `===` (level 1) or `---` (level 2). Detected by `collectHeadings()` but the body pass also emits the text as a paragraph, so it appears twice. |
| **fenced code block** | Three or more backticks or tildes, with an optional info string. A closing fence must be at least as long as the opening one and use the same character. MD.Viewer's stripping helpers accept both characters; the body renderer was verified to handle backticks only. |
| **info string** | The text after a fence's opening backticks. Becomes the visible uppercase language label and a `language-<info>` class. `mermaid` and `mmd` select diagram rendering. |
| **reference link** | `[text][key]` resolved against `[key]: url "title"`. Keys match case-insensitively; an empty key falls back to the text. **URLs are not protocol-filtered.** |
| **autolink literal** | A bare URL turned into a link — GFM §6.9. Not implemented. |
| **task list item** | `- [ ]` / `- [x]` — GFM §5.3. Implemented; checked items are `checked disabled`. |
| **thematic break** | `---`, `***`, `___`. All three supported. |
| **hard line break** | Two trailing spaces or a backslash. Under the default `PARAGRAPH_BREAK_STYLE=double-br` this yields `<br><br>`. |
| **HTML entity / numeric character reference** | `&amp;`, `&#169;`. CommonMark §6.2 requires decoding; MD.Viewer escapes instead, so the reference is displayed as literal text. |
| **backslash escape** | `\*` for a literal asterisk. CommonMark §6.1. Not implemented — use a code span. |
| **`\p{L}`, `\p{M}`, `\p{Pd}`, `\p{Po}`** | Unicode general categories: letters, combining marks, dash punctuation (26 characters), other punctuation. The validator's whitelist admits the first three; `%`, `?`, `*`, `:`, `"`, `\` and `/` are all `\p{Po}` and remain excluded. |

---

## See also

- [[Home]] — where to start
- [[Architecture]] — the code behind every term above, with line references
- [[Configuration Reference]] — every key and toggle
- [[Markdown Extensions Matrix]] — measured rendering behaviour
- [[Security Hardening Guide]] — the security terms in operational context
- [[Self-Updater Guide]] — the updater terms in operational context
- [[Machine API]] — the API vocabulary: envelope, steps, conflicts, statuses
- [CommonMark Spec](https://spec.commonmark.org/) · [GFM Spec 0.29-gfm](https://github.github.com/gfm/)
