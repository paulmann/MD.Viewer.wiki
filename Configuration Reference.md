# Configuration Reference

All server-side behaviour is controlled by one INI file, `.md.ini`, placed next to
`md.php`. There is no database, no environment-variable interface and no admin UI that
writes to the server. This page documents every key the code reads, every feature toggle
the renderer resolves, and every hard-coded limit — with defaults, effects and examples.

## Contents

- [How configuration is loaded](#how-configuration-is-loaded)
- [Installation-level keys](#installation-level-keys)
- [Per-directory keys](#per-directory-keys)
- [Feature toggles](#feature-toggles)
- [Resolution precedence](#resolution-precedence)
- [Hard-coded limits](#hard-coded-limits)
- [Client-side preferences](#client-side-preferences)
- [Complete annotated `.md.ini`](#complete-annotated-mdini)
- [Recipes](#recipes)
- [See also](#see-also)

---

## How configuration is loaded

```mermaid
flowchart TD
    A["Request arrives at md.php or updater.php"] --> B{"Does .md.ini exist<br/>next to the script?"}
    B -- no --> C["Write the default template<br/>(updater.php also writes API_KEY)"]
    B -- yes --> D["parse_ini_file(path, false,<br/>INI_SCANNER_TYPED)"]
    C --> D
    D --> E["Append every known key that is missing,<br/>with its default, using FILE_APPEND | LOCK_EX"]
    E --> F["Copy feature keys into _MDV_INI_OVERRIDE<br/>(these become hard locks)"]
    F --> G["define ALLOW_UPDATE / ALLOW_RESTORE /<br/>ALLOW_CREATE_INDEX_PHP_LINK"]
    G --> H["Resolve BROWSE_DIR through three candidates<br/>→ define BROWSE_DIR"]
    H --> I["feat() resolves the 18 feature toggles"]
    I --> J["Determine the directory being shown<br/>→ walk its .md.ini chain<br/>→ define the three DISABLE_* flags"]
```

Facts worth relying on:

- **Auto-creation.** The first request to either script writes `.md.ini` if it is absent.
- **Auto-append.** On every load, missing known keys are appended with their defaults.
  Upgrading therefore never requires manual edits.
- **Only `updater.php` writes `API_KEY`.** A directory whose `.md.ini` was created by
  `md.php` alone has no key until the updater is first requested.
- **Typed parsing.** `INI_SCANNER_TYPED` means `true`/`false`/`on`/`off`/`yes`/`no` become
  booleans and numeric strings become integers. Values are then cast with `(bool)`.
- **Value hygiene.** A value is trimmed; one matching pair of surrounding quotes is
  stripped; a value containing a null byte, a newline, a carriage return, or exceeding
  255 bytes is discarded and reported to the PHP error log. An unreadable or malformed
  file is skipped with a log entry — it never breaks the page and never falls back to a
  more privileged default.
- **Parse failure is not fatal.** `parse_ini_file(...) ?: []` means a syntactically broken
  `.md.ini` degrades to "no keys set", i.e. all defaults.

> [!WARNING]
> Because a broken file degrades to defaults, and the defaults for `ALLOW_UPDATE` and
> `ALLOW_RESTORE` are `false` while `ALLOW_CREATE_INDEX_PHP_LINK` defaults to `true`, a
> syntax error silently re-locks the updater. Always validate after editing:
> ```bash
> php -r 'var_dump(parse_ini_file(".md.ini", false, INI_SCANNER_TYPED));'
> ```

---

## Installation-level keys

These keys are read **only** from the `.md.ini` next to `md.php`. If they appear in a
per-directory file they are ignored and a note is written to the PHP error log.

### Access-control keys

| Key | Type | Default | Effect when `true` | Effect when `false` |
|---|---|---|---|---|
| `ALLOW_UPDATE` | bool | `false` | `updater.php?update=true` runs; the Settings panel shows update controls; the landing page shows **Check & Apply Updates** and **↺ Force Reinstall All** | Those URLs answer **403**; the panel sections stay hidden |
| `ALLOW_RESTORE` | bool | `false` | `updater.php?restore=latest` and `?restore=X.Y.Z` run; the panel shows the backup list and restore controls; `action=backups` answers | Those URLs answer **403**; `action=backups` is guarded by `requireAllowRestore()` |
| `ALLOW_CREATE_INDEX_PHP_LINK` | bool | `true` | The panel's **Index File** section works; `index_create` / `index_remove` / `index_status` actions run | Section hidden; the three actions return `{disabled:true}` or refuse |

```ini
; Enable updates on a staging host only
ALLOW_UPDATE  = true
ALLOW_RESTORE = true
```

> [!CAUTION]
> `ALLOW_UPDATE = true` lets **anyone who can reach `updater.php`** replace all eleven
> tracked files in your web root with the current contents of the upstream `main` branch.
> There is no signature and no pinned commit. Enable it only on hosts you control, only
> for the duration of an update, and see [[Security Hardening Guide]].

### Interface keys

| Key | Type | Default | Effect when `true` | Effect when `false` |
|---|---|---|---|---|
| `DISABLE_UPLOAD` | bool | `true` | — | The **Upload .md** button appears in the file browser and `action=upload_md` is accepted |
| `DISABLE_CLIPBOARD` | bool | `false` | The **Preview Clipboard** button is hidden and `POST md_preview=1` answers **403** | Clipboard preview works |
| `DISABLE_SAVE_CLIPBOARD_TO_FILE` | bool | `true` | — | The **Save to File** bar appears in clipboard preview and `action=save_clipboard` is accepted |

Note the inverted polarity: these are *disable* flags, so `true` removes a capability.
Each is enforced at three independent levels — the `.md.ini` flag, a PHP guard, and
client-side UI suppression — so hiding a button is never the only defence.

```ini
; A trusted internal wiki where authors upload their own documents
DISABLE_UPLOAD                 = false
DISABLE_CLIPBOARD              = false
DISABLE_SAVE_CLIPBOARD_TO_FILE = false
```

> [!WARNING]
> Enabling upload or Save to File lets any visitor write a `.md` file into your browse
> root. Because MD.Viewer passes raw HTML through unescaped, a written `.md` is a
> **stored XSS** vector against every later reader. Keep both disabled unless the
> audience is already trusted with the server. See [[File Upload and Clipboard]].

### `API_KEY`

| | |
|---|---|
| Type | string |
| Default | none — generated on the first request to `updater.php` |
| Format | `mdv_` + 48 lowercase hexadecimal characters (`bin2hex(random_bytes(24))`) |
| Used by | The machine JSON API only (`status`, `conflicts`, `install`) |
| Accepted from | `?api_key=`, POST field `api_key`, or the `X-API-Key` request header |
| Not used for | The browser modes `?update=true` and `?restore=`, which use `ALLOW_UPDATE` / `ALLOW_RESTORE` |

```ini
API_KEY = mdv_9f2c1ab47de05c6f8a13b9d24e7f0c58a1b6d3e4927cf058
```

Set your own value before deploying if you want to automate a bootstrap without reading the
file back afterwards. A wrong or missing key answers **403** with
`{"error":"unauthorized"}`; if no key exists in `.md.ini` at all, the API answers **403**
with `api_key_unavailable`.

> [!CAUTION]
> `API_KEY` authorises `action=install`, which writes into your web root. Treat it as a
> server credential: keep it out of version control, out of shell history, and out of any
> URL that could land in a log or a `Referer` header. Prefer the `X-API-Key` header over
> the query string.

### `BROWSE_DIR`

| | |
|---|---|
| Type | string (path) |
| Default | empty — the viewer browses the directory containing `md.php` |
| Max length | 255 bytes |
| Rejected when | longer than 255 bytes, or containing a null byte |
| Effect | Sets the **browse root**: the directory listed by the file browser, the base for `?file=` resolution, and the destination for uploads and Save to File |

Resolution order — the first candidate that exists, is a directory and is readable wins:

1. The value as-is, when it is absolute (`/…`, `\…`, or `C:\…`)
2. `$_SERVER['DOCUMENT_ROOT'] . '/' . value`
3. `__DIR__ . '/' . value` (relative to `md.php`)

```ini
; Absolute
BROWSE_DIR = /var/www/markdown

; Relative to the document root
BROWSE_DIR = /share/

; Relative to md.php
BROWSE_DIR = ../content
```

If no candidate resolves, the value is ignored, a line is written to the error log
(`[MarkdownViewer] .md.ini BROWSE_DIR "…" cannot be resolved to a readable directory;
falling back to …`), and the viewer falls back to its own directory.

> [!TIP]
> `BROWSE_DIR` is the cleanest way to keep code and content apart: install the application
> in `/var/www/html/docs` and publish documents from `/var/www/markdown`, so an update
> never touches content and content never touches code.

---

## Per-directory keys

Any directory **inside the browse root** may carry its own `.md.ini`. The effective
settings for a document are the base file with every `.md.ini` found on the path from the
browse root down to the document's own directory applied over it — a deeper file always
wins over a shallower one.

```text
ext/mdviewer/.md.ini     base file — all keys
share/.md.ini            applies to everything below share/
share/sub/.md.ini        applies to share/sub/ and below, and wins
```

Only three keys are honoured in a directory file:

| Key | Default | Governs |
|---|---|---|
| `DISABLE_UPLOAD` | `true` | Whether **Upload .md** is allowed here, and where the upload lands |
| `DISABLE_CLIPBOARD` | `false` | Whether **Preview Clipboard** is active here |
| `DISABLE_SAVE_CLIPBOARD_TO_FILE` | `true` | Whether **Save to File** is allowed here, and where the file lands |

Rules enforced by the code:

- `BROWSE_DIR`, `API_KEY`, `ALLOW_UPDATE`, `ALLOW_RESTORE` and
  `ALLOW_CREATE_INDEX_PHP_LINK` are **ignored** in a directory file, and each occurrence is
  reported to the PHP error log.
- A directory `.md.ini` is read only when its `realpath()` is inside
  `realpath(BROWSE_DIR)`. A path that climbs out with `..` is refused before anything is
  opened.
- Values are parsed with the same strictness as the base file. An unusable value or an
  unreadable file is skipped with a log entry; it never breaks the page and never falls
  back to a privileged default.
- In viewer mode (`?file=sub/doc.md`) the **document's** directory governs. In file browser
  mode the **browse root** governs.
- Depth of the chain is capped at `MDV_DIR_MAX_DEPTH = 3` segments, matching the scan depth.
- Directory files are entirely optional. Without them, behaviour is exactly as before.

```ini
; share/public/.md.ini — let visitors drop documents into this one folder
DISABLE_UPLOAD                 = false
DISABLE_SAVE_CLIPBOARD_TO_FILE = false
```

> [!IMPORTANT]
> Per-directory files can only **relax or tighten the three `DISABLE_*` flags**. They can
> never grant update, restore or API access, and they can never move the browse root. That
> asymmetry is deliberate: a directory an anonymous visitor can write to must not be able
> to escalate its own privileges.

---

## Feature toggles

Eighteen rendering switches are resolved by `feat($name, $default)`. Each one can be:

1. **Hard-locked** by adding the key to `.md.ini` — the value is stored in
   `_MDV_INI_OVERRIDE` and beats everything else, including the Settings panel.
2. **Overridden per reader** by the cookie `mdv_feat_<NAME>`, which the Settings panel
   writes. Boolean toggles read `'1'`/`'0'`; the string toggle reads the raw value.
3. **Left at its compiled default.**

| Toggle | Type | Default | Settings panel label | Effect |
|---|---|---|---|---|
| `AUTO_NUMBERING` | bool | `true` | Auto Numbering | Prefixes headings with hierarchical numbers (`1.`, `1.1.`, `1.1.1.`) in both the body and the TOC. Skips headings that already carry manual numbering. |
| `AUTO_TOC` | bool | `true` | Auto TOC | Renders the `<nav class="toc">` "Table of content" block. Suppressed when fewer than two headings are collected. |
| `AUTO_FOOTNOTES_LINKS` | bool | `true` | Footnote Links | Renders the generated **Sources List** section from parsed sources. |
| `DOUBLE_LINE_BREAKS` | bool | `true` | Double Line Breaks | Inserts `<div class="paragraph-gap">` spacers between block elements. |
| `CYPHER_PATTERNS` | bool | `true` | Cypher Patterns | Enables the universal-pattern parser for inline code (legacy name, kept for compatibility). |
| `UNIVERSAL_PATTERNS` | bool | `true` | Universal Patterns | Enables the universal-pattern renderer; with `CYPHER_PATTERNS`, turns `(A)-[rel]->(B)` inside inline code into a `.pattern-chain` visual. |
| `FEATURE_IMAGES` | bool | `true` | Images | Renders `![alt](src "title")` as a lazy-loaded `<img>` with a fallback caption span. |
| `FEATURE_REF_LINKS` | bool | `true` | Ref Links | Resolves `[text][key]` against `[key]: url "title"` definitions. Unresolved keys render as a greyed `[text]` with a "Reference not found" title. |
| `FEATURE_TASK_LISTS` | bool | `true` | Task Lists | Renders `- [ ]` / `- [x]` as checkboxes; checked items are `checked disabled`. |
| `FEATURE_FOOTNOTES` | bool | `true` | Footnotes | Resolves `[^id]` against `[^id]: text` definitions, with a hover preview and a backlink section. |
| `FEATURE_SUBSUP` | bool | `true` | Sub / Sup | Renders `~x~` as `<sub>` and `^x^` as `<sup>`. |
| `FEATURE_EMOJI` | bool | `true` | Emoji | Expands the 16 supported shortcodes. |
| `SPLIT_TITLE_BY_COLON` | bool | `true` | Split Title | Splits the first H1 at the first colon: before → title, after → description. |
| `GLOSSARY_TOOLTIPS` | bool | `true` | Glossary Tooltips | Parses glossary tables and wraps term occurrences in `.glossary-term` spans. |
| `FEATURE_DOWNLOAD_ICON` | bool | `true` | File List: Show Download Icon | Adds a download control to every row of the file browser and an extra table column. |
| `FEATURE_DOWNLOAD_BUTTON` | bool | `true` | File: Show Download Button | Adds a download control to the document toolbar. |
| `FEATURE_COPY_BUTTON` | bool | `true` | File: Show Copy Button | Adds a copy control to the document toolbar, left of the download control. |
| `PARAGRAPH_BREAK_STYLE` | string | `'double-br'` | Paragraph Break | Accepted values: `double-br`, `single-space`, `margin`. Controls paragraph separation. |

`COOKIE_ACCEPT` is **not** a `feat()` toggle: it is `define`d to `false` unconditionally and
managed only through JavaScript and a cookie.

> [!IMPORTANT]
> The three download/copy toggles are **interface gates, not access control** — this is the
> project's own wording. Hiding a button does not restrict the request: `?file=…&download=1`
> keeps answering for any path the validator already allows. MD.Viewer has no
> authentication and never has. To actually restrict reads, restrict the browse root or put
> authentication in front of the server.

```ini
; A publication with hand-numbered chapters and no reader-facing download
AUTO_NUMBERING          = false
FEATURE_DOWNLOAD_ICON   = false
FEATURE_DOWNLOAD_BUTTON = false
FEATURE_COPY_BUTTON     = false
PARAGRAPH_BREAK_STYLE   = margin
```

---

## Resolution precedence

Highest wins:

| # | Source | Applies to | Notes |
|---|---|---|---|
| 1 | Nearest per-directory `.md.ini` | the three `DISABLE_*` flags only | Deeper file wins over shallower |
| 2 | Base `.md.ini` next to `md.php` | all keys | Feature keys here become hard locks |
| 3 | Cookie `mdv_feat_<NAME>` | the 18 feature toggles | Written by the Settings panel; never reaches the server config |
| 4 | Compiled default in `md.php` | everything | The values in the tables above |

`ALLOW_UPDATE`, `ALLOW_RESTORE`, `ALLOW_CREATE_INDEX_PHP_LINK`, `API_KEY` and `BROWSE_DIR`
have no cookie path at all — they are server-only by construction.

---

## Hard-coded limits

Constants defined in the source. They are **not** configurable through `.md.ini`.

| Constant | Value | Where | Purpose |
|---|---|---|---|
| `MAX_FILE_PARAM_LENGTH` | 255 | `md.php` | Maximum length of a `?file=` or `dir` value |
| `MAX_SCAN_DEPTH` | 3 | `md.php` | Maximum directory depth for the file browser, and maximum `/` count in a requested path |
| `MAX_FILES_SCAN` | 10 000 | `md.php` | Maximum files the browser will list; exceeding it logs and stops |
| `SORT_DEFAULT_KEY` | `'modified'` | `md.php` | Shipped default sort column of the file table |
| `SORT_DEFAULT_DIR` | `'desc'` | `md.php` | Shipped default sort direction (newest first) |
| `MDV_DIR_MAX_LENGTH` | 255 | both | Directory-value length cap |
| `MDV_DIR_MAX_DEPTH` | 3 | both | Per-directory config chain depth |
| Clipboard preview cap | 2 MB | `md.php` | `substr($raw, 0, 2 * 1024 * 1024)` — longer input is silently truncated |
| Upload size cap | 2 MB | `updater.php` | Larger uploads answer 400 `File too large (max 2 MB).` |
| Upload filename cap | 200 chars | `updater.php` | Longer names answer 400 `Filename too long (max 200 chars).` |
| `CONFLICT_SCAN_MAX_FILES` | 20 000 | `updater.php` | Bound on the pre-install conflict traversal |
| `CONFLICT_SCAN_SKIP_DIRS` | `.git`, `md.backup`, `node_modules`, `vendor` | `updater.php` | Directories never treated as conflicts |
| cURL timeout | 15 s | `updater.php` | `CURLOPT_TIMEOUT` and `CURLOPT_CONNECTTIMEOUT` |
| Minimum download size | 64 B | `updater.php` | A smaller payload aborts the update as `Downloaded content too small` |
| Render loop guard | PHP's limit (~30 s) | `md.php` | The v2.16.0 fix notes the parser previously hit this and answered HTTP 500 |

> [!NOTE]
> `MAX_SCAN_DEPTH = 3` bounds **both** the browser listing and the `?file=` validator.
> A document four directories below the browse root cannot be listed and cannot be opened
> by path. If your tree is deeper, that limit is the reason.

---

## Client-side preferences

These are stored in the browser and never reach the server. They are documented here
because they interact with the toggles above.

| Preference | Storage | Values |
|---|---|---|
| Theme | cookie / localStorage | light, dark, system |
| Page width | cookie | `reading` (narrow), `article` (medium), `wide` |
| Font size | cookie | stepped, with a reset control |
| Line height | cookie | stepped, with a reset control |
| Header toolbar visibility | cookie | independent switches per device type; `data-toolbar="width" \| "font"` |
| Paragraph break | cookie `mdv_feat_PARAGRAPH_BREAK_STYLE` | `double-br`, `single-space`, `margin` |
| File browser sort | browser only | column + direction |
| Feature toggles | cookies `mdv_feat_<NAME>` | see the toggle table |
| Clipboard source text | `sessionStorage` | held while a clipboard preview is open |

> [!TIP]
> The file browser's default sort is deliberately **not** an `.md.ini` key. The v2.17.0
> change note is explicit that a reader's sort order is a browser preference: it never
> leaves the browser, so it cannot be a server key and cannot be a per-directory one. The
> shipped default is authored once as `SORT_DEFAULT_KEY` / `SORT_DEFAULT_DIR` and rendered
> onto the table as `data-sort-default` / `data-sort-dir-default`.

---

## Complete annotated `.md.ini`

Every key the code understands, with its default. Copy this as a starting point.

```ini
; MD.Viewer server-side configuration
; Values here cannot be changed from the browser or the Settings panel.
; Missing keys are appended automatically on every load.

; ── Interface flags ────────────────────────────────────────────────
; Hide and refuse the "Upload .md" button in the file browser.
DISABLE_UPLOAD                 = true

; Hide and refuse the "Preview Clipboard" button.
DISABLE_CLIPBOARD              = false

; Hide and refuse "Save to File" inside the clipboard preview.
DISABLE_SAVE_CLIPBOARD_TO_FILE = true

; ── Access control (installation-level only) ───────────────────────
; Allow updater.php?update=true and the panel's update controls.
ALLOW_UPDATE                   = false

; Allow updater.php?restore=latest|X.Y.Z and the panel's backup list.
ALLOW_RESTORE                  = false

; Allow creating and removing the index.php hard link.
ALLOW_CREATE_INDEX_PHP_LINK    = true

; Credential for the machine JSON API. Generated by updater.php on
; first run as 'mdv_' + 48 hex characters. Set your own to automate.
; API_KEY = mdv_replace_me

; ── Content location ───────────────────────────────────────────────
; Directory the viewer lists and reads. Absolute, DOCUMENT_ROOT-relative
; or md.php-relative; the first that resolves wins. Empty = md.php's
; own directory. Uploads and Save to File write here too.
; BROWSE_DIR = /var/www/markdown

; ── Rendering feature toggles (uncomment to hard-lock) ─────────────
; AUTO_NUMBERING          = true
; AUTO_TOC                = true
; AUTO_FOOTNOTES_LINKS    = true
; DOUBLE_LINE_BREAKS      = true
; CYPHER_PATTERNS         = true
; UNIVERSAL_PATTERNS      = true
; FEATURE_IMAGES          = true
; FEATURE_REF_LINKS       = true
; FEATURE_TASK_LISTS      = true
; FEATURE_FOOTNOTES       = true
; FEATURE_SUBSUP          = true
; FEATURE_EMOJI           = true
; SPLIT_TITLE_BY_COLON    = true
; GLOSSARY_TOOLTIPS       = true
; FEATURE_DOWNLOAD_ICON   = true
; FEATURE_DOWNLOAD_BUTTON = true
; FEATURE_COPY_BUTTON     = true
; PARAGRAPH_BREAK_STYLE   = double-br
```

---

## Recipes

### Read-only public documentation

```ini
DISABLE_UPLOAD                 = true
DISABLE_CLIPBOARD              = true
DISABLE_SAVE_CLIPBOARD_TO_FILE = true
ALLOW_UPDATE                   = false
ALLOW_RESTORE                  = false
ALLOW_CREATE_INDEX_PHP_LINK    = false
```

No write path of any kind is reachable, and the Settings panel hides every maintenance
section.

### Internal team wiki with contributions

```ini
DISABLE_UPLOAD                 = false
DISABLE_CLIPBOARD              = false
DISABLE_SAVE_CLIPBOARD_TO_FILE = false
ALLOW_UPDATE                   = false
ALLOW_RESTORE                  = false
BROWSE_DIR                     = /var/www/team-docs
```

> [!WARNING]
> Only do this behind authentication at the web-server level, and only where every
> contributor is trusted with the server. Uploaded Markdown is rendered with raw HTML
> intact — see [[Security Hardening Guide]].

### Staging host where you actually test updates

```ini
ALLOW_UPDATE  = true
ALLOW_RESTORE = true
```

Pair this with a real backup of the directory. `ALLOW_RESTORE` makes
`md.backup/{version}-pre-restore/` rollback possible, which is the reason to enable both
together.

### Publication with hand-numbered chapters

```ini
AUTO_NUMBERING        = false
SPLIT_TITLE_BY_COLON  = false
PARAGRAPH_BREAK_STYLE = margin
GLOSSARY_TOOLTIPS     = true
```

### Locking the reader experience

Hard-locking a toggle in `.md.ini` removes it from reader control entirely — the Settings
panel still shows the switch, but the cookie it writes is ignored:

```ini
AUTO_TOC       = true
AUTO_NUMBERING = true
FEATURE_EMOJI  = false
```

---

## See also

- [[Settings Panel]] — what the reader can change, and how hard locks win
- [[Configuration Reference]] keys in action: [[File Browser and Routing]], [[Authoring Guide]]
- [[Security Hardening Guide]] — which flags are security controls and which are cosmetics
- [[Self-Updater Guide]] — `ALLOW_UPDATE`, `ALLOW_RESTORE` and `API_KEY` in context
- [[Machine API]] — the exact 403/400/405 responses these keys produce
- [[Troubleshooting]] — configuration-related failures
