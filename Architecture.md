# Architecture

MD.Viewer is two PHP scripts and seven asset files. There is no framework, no autoloader,
no Composer manifest, no database and no build step. This page describes how a request
becomes a page, how the modules fit together, where state lives, and which function does
what — with enough detail to modify or audit the code.

## Contents

- [System overview](#system-overview)
- [Component inventory](#component-inventory)
- [Request lifecycle in `md.php`](#request-lifecycle-in-mdphp)
- [The four request modes](#the-four-request-modes)
- [Configuration resolution](#configuration-resolution)
- [The rendering pipeline](#the-rendering-pipeline)
- [The inline pipeline and its placeholders](#the-inline-pipeline-and-its-placeholders)
- [Path validation](#path-validation)
- [File browser scanning](#file-browser-scanning)
- [Client-side modules](#client-side-modules)
- [The updater](#the-updater)
- [State on disk](#state-on-disk)
- [Function index](#function-index)
- [Design decisions worth knowing](#design-decisions-worth-knowing)
- [See also](#see-also)

---

## System overview

```mermaid
flowchart TB
    subgraph Client["Browser"]
        UI["Reader UI<br/>toolbar · settings panel"]
        MDJS["js/md/md.js<br/>Mermaid · copy · sorting"]
        SETJS["js/md/settings.js<br/>cookies · updater AJAX"]
        TTJS["js/md/tooltips.js<br/>glossary bubbles"]
        UPJS["js/md/upload.js<br/>upload dialog"]
    end

    subgraph Server["Web server + PHP 8.3"]
        MD["md.php<br/>viewer · browser · renderer"]
        UP["updater.php<br/>update · backup · upload · API"]
        INI[(".md.ini<br/>install level")]
        DINI[(".md.ini<br/>per directory")]
        DOCS[(".md documents<br/>browse root")]
        BAK[("md.backup/<br/>{version}/ · .state/")]
        UPL[("uploads.md/")]
    end

    subgraph External["Third-party origins"]
        TW["cdn.tailwindcss.com"]
        GF["fonts.googleapis.com<br/>fonts.gstatic.com"]
        MM["cdn.jsdelivr.net<br/>mermaid@11"]
        GH["raw.githubusercontent.com<br/>/paulmann/MD.Viewer/refs/heads/main"]
    end

    UI -->|"GET md.php"| MD
    UI -->|"POST md_preview=1"| MD
    UI -->|"GET ?file=…&amp;download=1"| MD
    MD --> INI
    MD --> DINI
    MD --> DOCS
    MD -.->|"HTML references"| TW
    MD -.-> GF
    MD -.-> MM
    SETJS -->|"AJAX actions"| UP
    UPJS -->|"multipart upload_md"| UP
    UP --> INI
    UP --> BAK
    UP --> UPL
    UP -->|"cURL HTTPS<br/>ETag + SHA-256"| GH
```

Solid arrows are requests the application makes or receives. Dashed arrows are asset
references the **reader's browser** resolves — the server never fetches Tailwind, Fonts or
Mermaid.

---

## Component inventory

| File | Version | Lines | Role |
|---|---|---|---|
| `md.php` | 2.18.0 | 4709 | Entry point: routing, configuration, validation, rendering, HTML template |
| `updater.php` | 3.14.0 | 2799 | Entry point: updates, backups, restore, upload, clipboard save, index link, machine API |
| `js/md/md.js` | 2.7.0 | — | Mermaid lazy-load and auto-repair, delegated copy handler, table sorting |
| `js/md/settings.js` | 2.11.0 | — | Settings panel state, feature cookies, updater AJAX |
| `js/md/tooltips.js` | 2.4.5 | — | Glossary and feature tooltip engine |
| `js/md/upload.js` | 2.9.1 | — | Upload dialog and multipart POST |
| `css/md/md.css` | 2.2.2 | — | Document typography, code blocks, tables, dark mode |
| `css/md/settings.css` | 2.9.0 | — | Settings panel chrome |
| `css/md/tooltips.css` | 2.4.5 | — | Tooltip bubble |
| `README.md` | 2.11.3 | — | Upstream documentation (tracked, never backed up) |
| `LICENSE` | 1.0.0 | — | MIT + attribution clause (tracked, never backed up) |

`md.php` is **entirely procedural** — no classes. `updater.php` contains exactly one class,
`final class RawFileUpdater`, plus procedural helpers. Both files begin with a long docblock
that doubles as a release changelog; the updater reads ` * Version: X.Y.Z` from the first
1000 bytes of each tracked file to report versions, which is why that comment is
load-bearing and must not be reformatted.

`tools/` holds three PowerShell scripts (`Invoke-ProjectDoctrine.ps1`,
`Test-DoctrineFalsifiability.ps1`, `Test-ViewerRobustness.ps1`) — an engineering-process
harness. They are **not** in `TRACKED_FILES`, are never served by the application, and play
no part in the runtime.

---

## Request lifecycle in `md.php`

```mermaid
flowchart TD
    A["HTTP request"] --> B{"GET and REQUEST_URI<br/>contains '//' ?"}
    B -- yes --> C["301 → clean path<br/>exit"]
    B -- no --> D["Load or create .md.ini<br/>next to md.php"]
    D --> E["Append missing install-level keys<br/>FILE_APPEND | LOCK_EX"]
    E --> F["Copy feature keys into<br/>_MDV_INI_OVERRIDE (hard locks)"]
    F --> G["define ALLOW_UPDATE ·<br/>ALLOW_RESTORE ·<br/>ALLOW_CREATE_INDEX_PHP_LINK"]
    G --> H["Resolve BROWSE_DIR through<br/>3 candidates → define BROWSE_DIR"]
    H --> I["feat() resolves 17 bool +<br/>1 string feature toggle"]
    I --> J{"GET and download=1 ?"}
    J -- yes --> K["validateRequestedFile()"]
    K -- null --> K1["404 text/plain<br/>'File not found.'"]
    K -- path --> K2["octet-stream attachment<br/>+ nosniff + no-store<br/>exit"]
    J -- no --> L["mdvRequestedDir → mdvDirSegments →<br/>mdvEffectiveFlags → define DISABLE_*"]
    L --> M{"POST and md_preview=1 ?"}
    M -- yes --> N{"DISABLE_CLIPBOARD ?"}
    N -- yes --> N1["403 exit"]
    N -- no --> N2{"content empty or<br/>not a string ?"}
    N2 -- yes --> N3["400 'Empty content.'"]
    N2 -- no --> N4["truncate to 2 MB →<br/>run render pipeline →<br/>goto render_page"]
    M -- no --> O{"GET 'file' present ?"}
    O -- yes --> P["validateRequestedFile(file, baseDir)"]
    P -- null --> Q["errorMessage =<br/>'Access denied or file not found.<br/>Path validation failed.'"]
    P -- path --> R["file_get_contents"]
    O -- no --> S{"<scriptname>.md exists ?"}
    S -- yes --> R
    S -- no --> Q
    R -- false --> Q
    R -- string --> T["mode = viewer"]
    Q --> U["mode = browser"]
    T --> V["normalizeMarkdown → extractMeta →<br/>strip first H1 → parseSources →<br/>parseGlossaryTables → removeSourcesSection →<br/>collectHeadings → assignHeadingNumbers →<br/>renderTOC → renderMarkdown →<br/>applyGlossaryTooltipsToHtml → renderSourcesList"]
    U --> W["scanMarkdownFiles(depth≤3, files≤10000)<br/>→ renderFilesTable"]
    V --> X["render_page: HTML template"]
    W --> X
    N4 --> X
    X --> Y["Response"]
```

Two structural details matter when reading the code:

- **The clipboard branch uses `goto render_page`.** It sets the same variables the viewer
  branch sets (`$title`, `$desc`, `$toc`, `$rend`, `$srcList`, `$mode`, `$isClipboardPreview`)
  and then jumps into the shared template. There is one template, not three.
- **Mode is decided by data, not by URL shape.** If both `$markdown` and `$currentFilePath`
  are non-null the mode is `viewer`; otherwise `browser`. An invalid `?file=` therefore
  produces the browser *plus* an error banner, with status 200.

### The doubled-slash normaliser

```php
if (($_SERVER['REQUEST_METHOD'] ?? 'GET') === 'GET') {
    $requestUri = (string)($_SERVER['REQUEST_URI'] ?? '');
    if (str_contains($requestUri, '//')) {
        $cleanUri = preg_replace('#//+#', '/', parse_url($requestUri, PHP_URL_PATH) ?? '/');
        // query string travels inside REQUEST_URI, so nothing is lost
        header('Location: ' . $cleanUri, true, 301);
        exit;
    }
}
```

Added in v2.13.0. A page opened at `//extensions/…` keeps the doubled slash, and every
relative link built from it inherits it — which turned a document link into a
protocol-relative URL whose "host" was the first path segment. POST is deliberately left
alone so a redirect cannot drop a body.

---

## The four request modes

| Mode | Trigger | Response | Failure |
|---|---|---|---|
| **Viewer** | `?file=<valid path>` or `<scriptname>.md` exists | Full styled document page | — |
| **File browser** | Neither resolves | Recursive Markdown listing with an optional error banner | HTTP 200 always |
| **Clipboard preview** | `POST md_preview=1&content=…` | Document page rendered from the POST body; nothing written to disk | 403 if `DISABLE_CLIPBOARD`; 400 if content empty |
| **Raw download** | `GET ?file=…&download=1` | `application/octet-stream` attachment | 404 `File not found.` |

The raw-download branch runs **before** configuration of the per-directory flags and before
mode selection, because it is a complete response on its own. It reuses
`validateRequestedFile()` unchanged, so the readable set is identical to the viewer's — a
documented design intention from v2.14.0: "the readable set does not widen by a single
path."

Download response headers, verified:

```http
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="док.md"; filename*=UTF-8''%D0%B4%D0%BE%D0%BA.md
Cache-Control: no-store
Content-Length: 281
```

The filename is deliberately announced as opaque octets rather than text. The v2.14.0 note
explains why: a `.md` whose content is HTML or SVG, served under a filename chosen by the
document's own author, is how a text file becomes a script in the browser's eyes. An ASCII
fallback is scrubbed of `"` and `\` so it cannot escape the quoted parameter, and the real
name travels in `filename*`.

---

## Configuration resolution

```mermaid
flowchart LR
    subgraph Install["Installation level — .md.ini next to md.php"]
      IK["BROWSE_DIR · API_KEY ·<br/>ALLOW_UPDATE · ALLOW_RESTORE ·<br/>ALLOW_CREATE_INDEX_PHP_LINK"]
      FK["18 feature toggles<br/>(if present)"]
      DK["DISABLE_* defaults"]
    end
    subgraph PerDir["Per directory — inside the browse root"]
      D1["browseRoot/.md.ini"]
      D2["browseRoot/sub/.md.ini"]
      D1 --> D2
    end
    CK["Cookie mdv_feat_NAME<br/>(written by the Settings panel)"]
    DF["Compiled default in md.php"]

    FK -->|"beats everything<br/>_MDV_INI_OVERRIDE"| EFF
    CK -->|"only if not in .md.ini"| EFF
    DF --> EFF["Effective configuration"]
    D2 -->|"deeper wins"| EFF
    IK --> EFF
    DK --> EFF
```

Precedence, highest first:

1. Nearest per-directory `.md.ini` (the three `DISABLE_*` keys only)
2. Base `.md.ini` (all keys; feature keys become hard locks)
3. Cookie `mdv_feat_<NAME>`
4. Compiled default

The resolver itself:

```php
function feat(string $name, bool|string $default): bool|string
{
    if (isset($GLOBALS['_MDV_INI_OVERRIDE'][$name])) {
        return $GLOBALS['_MDV_INI_OVERRIDE'][$name];   // .md.ini wins
    }
    $key = 'mdv_feat_' . $name;
    if (!isset($_COOKIE[$key])) {
        return $default;
    }
    $val = $_COOKIE[$key];
    if (is_bool($default)) {
        return $val === '1';
    }
    return $val !== '' ? $val : $default;              // string toggle
}
```

PHP cannot redefine a constant, so `.md.ini` overrides are staged in a global map that
`feat()` consults first. That is the whole hard-lock mechanism.

### `BROWSE_DIR` resolution

```mermaid
flowchart TD
    A["Read BROWSE_DIR from .md.ini"] --> B{"Array value?<br/>(INI key[] syntax)"}
    B -- yes --> Z["Treat as empty"]
    B -- no --> C["trim, strip one matching<br/>pair of quotes"]
    C --> D{"> 255 bytes or<br/>contains NUL ?"}
    D -- yes --> E["error_log + treat as empty"]
    D -- no --> F{"Empty ?"}
    F -- yes --> G["BROWSE_DIR = ''<br/>→ baseDir = __DIR__"]
    F -- no --> H["Candidate 1: value as-is,<br/>if absolute (/, \\, C:\\)"]
    H --> I["Candidate 2: DOCUMENT_ROOT + value"]
    I --> J["Candidate 3: __DIR__ + value"]
    J --> K{"First candidate where realpath()<br/>is a readable directory"}
    K -- found --> L["BROWSE_DIR = that realpath"]
    K -- none --> E
```

### Per-directory chain

`mdvRequestedDir()` determines the directory in play: the directory of `?file=…` in viewer
mode, the browse root otherwise. `mdvDirSegments()` validates it with the same rules as the
path validator. `mdvEffectiveFlags()` then starts from the base `.md.ini` and applies every
directory `.md.ini` from the browse root downward, so a deeper file wins.

Guarantees enforced by the code:

- A directory `.md.ini` is read only when its `realpath()` is inside `realpath(BROWSE_DIR)`.
- Install-level keys found in a directory file are ignored **and logged**.
- Values are parsed as strictly as in the base file; an unusable value or unreadable file is
  skipped with a log entry, never a fatal error, and never a fallback to a more privileged
  default.
- The chain depth is capped at `MDV_DIR_MAX_DEPTH = 3` segments.

---

## The rendering pipeline

Viewer mode runs eleven steps in a fixed order. The order is load-bearing: sources and
glossary must be parsed before the sources section is removed, and headings must be
collected after code blocks are stripped so a `#` inside a fence is not a heading.

```mermaid
flowchart TD
    A["Raw file contents"] --> B["normalizeMarkdown()<br/>CRLF/CR → LF, strip BOM,<br/>strip zero-width chars"]
    B --> C["extractMeta()<br/>→ title + description"]
    C --> D["Strip the first H1 from the body<br/>(regex tolerating BOM/zero-width prefixes)"]
    D --> E["parseSources()<br/>N. **Title** / - URL: https://…"]
    E --> F["parseGlossaryTables()<br/>if GLOSSARY_TOOLTIPS"]
    F --> G["removeSourcesSection()<br/>code blocks protected first"]
    G --> H["collectHeadings()<br/>level · text · slug · manual_number"]
    H --> I["assignHeadingNumbers()<br/>if AUTO_NUMBERING"]
    I --> J["renderTOC()<br/>if AUTO_TOC and count ≥ 2"]
    J --> K["renderMarkdown()<br/>block state machine"]
    K --> L["applyGlossaryTooltipsToHtml()<br/>tokenizer over the HTML"]
    L --> M["renderSourcesList()<br/>if AUTO_FOOTNOTES_LINKS"]
    M --> N["Template: hero h1 + desc,<br/>TOC slot, article, sources"]
```

`extractMeta()` derives the title from the first H1 (with `SPLIT_TITLE_BY_COLON` splitting at
the first colon into title and description) and otherwise falls back to the first paragraph.
The template then renders that title as the hero `<h1>`, which is why the body's own first H1
is removed first — otherwise the title would appear twice.

`renderTOC()` early-returns `''` when `count($headings) < 2`. Since the H1 was already
stripped, a document needs at least two further headings for a TOC.

`renderMarkdown()` is a line-scanning state machine handling: fenced code (length-aware),
tables (with alignment detection), task lists, ordered and unordered lists, blockquotes,
headings (ATX and setext), thematic breaks, footnotes, and paragraphs — delegating all
inline content to `inlineMarkdown()`.

---

## The inline pipeline and its placeholders

`inlineMarkdown()` protects already-processed content with four private-use-area code points
so that later regex passes cannot corrupt earlier output:

| Code point | Holds | Captured at | Restored at | Escaped on restore |
|---|---|---|---|---|
| `U+FFFC` | inline code span text | step 1 | step 12 | yes, via `e()` — unless a universal pattern matches |
| `U+FFFD` | a generated `<img …>` | step 2 | step 11 | n/a — attributes built with `e()` |
| `U+FFFE` | **a raw HTML tag** | step 2b | step 11b | **no — verbatim** |
| `U+FFF9` | `_`, `*`, `~` masked inside a link URL | step 2a | final `strtr` | n/a — re-inserted literally |

Full order:

```mermaid
flowchart LR
    S1["1 code spans<br/>→ U+FFFC"] --> S2["2 images<br/>→ U+FFFD"]
    S2 --> S2a["2a mask _ * ~<br/>in link URLs<br/>→ U+FFF9"]
    S2a --> S2b["2b raw HTML tags<br/>→ U+FFFE"]
    S2b --> S3["3 e() escape<br/>everything left"]
    S3 --> S4["4 strong em<br/>del mark"]
    S4 --> S5["5 sub sup"]
    S5 --> S6["6 emoji"]
    S6 --> S7["7 anchor +<br/>relative links"]
    S7 --> S8["8 absolute<br/>https? links"]
    S8 --> S9["9 reference<br/>links"]
    S9 --> S10["10 source<br/>citations [[n]]"]
    S10 --> S11["11 footnote<br/>refs [^id]"]
    S11 --> S12["12 restore<br/>images"]
    S12 --> S13["11b restore<br/>raw HTML"]
    S13 --> S14["13 restore code<br/>spans / patterns"]
    S14 --> S15["14 unmask<br/>URL chars"]
```

Step 2b is the security-relevant one:

```php
// ── 2b. Protect inline HTML tags ─────────────────────────────────
$rawHtmlSpans = [];
$text = (string) preg_replace_callback(
    '/<\/?[a-zA-Z][^>]*>/u',
    static function (array $m) use (&$rawHtmlSpans): string {
        $rawHtmlSpans[] = $m[0];
        return "\u{FFFE}" . (count($rawHtmlSpans) - 1) . "\u{FFFE}";
    },
    $text,
);
```

and its restore:

```php
if ($rawHtmlSpans !== []) {
    $escaped = (string) preg_replace_callback(
        '/\x{FFFE}(\d+)\x{FFFE}/u',
        static fn(array $m): string => $rawHtmlSpans[(int) $m[1]] ?? '',
        $escaped,
    );
}
```

The intent is CommonMark §6.10 fidelity — inline HTML should survive. The consequence is that
nothing sanitises it. Step 2's image handling shows the contrast: images are extracted before
escaping precisely so the generated tag is not escaped, but every attribute going into it
passes through `e()`. Raw HTML gets no equivalent treatment.

> [!IMPORTANT]
> This is the single most important line pair in the codebase from a security standpoint.
> See [[Security Hardening Guide]] for verified payloads and mitigations.

Two other details in the inline pipeline:

- **Images before links.** Extracting images first is what makes `[![badge](img)](url)` work
  — the link handler can no longer see a `<img…>` inside its own text and double-wrap it.
  This was the documented fix in v2.2.4.
- **URL emphasis masking.** `_`, `*` and `~` inside a link target are replaced with
  `\uFFF9X\uFFF9` sentinels before emphasis processing, then restored at the very end — after
  every link handler has run. Without this, a URL containing underscores would be mangled by
  the `*em*`/`_em_` passes.

---

## Path validation

`validateRequestedFile(string $file, string $baseDir): ?string` returns an absolute real path
or `null`. It is the only gate for `?file=`, and it is reused unchanged by the raw-download
branch.

```mermaid
flowchart TD
    A["?file= value"] --> L1["1 non-empty, ≤255 bytes"]
    L1 --> L2["2 no NUL byte"]
    L2 --> L3["3 no control chars \\x00-\\x1F\\x7F"]
    L3 --> L4["4 urldecode, re-test control chars"]
    L4 --> L5["5 not absolute: / \\ // or C:"]
    L5 --> L6["6 normalise separators,<br/>reject '..' segment or trailing"]
    L6 --> L7["7 whitelist<br/>A-Z a-z 0-9 . _ - / space<br/>plus Unicode L, M and Pd"]
    L7 --> L8["8 depth ≤ 3 slashes"]
    L8 --> L9["9 ends with .md"]
    L9 --> L10["10 realpath(baseDir) is a dir"]
    L10 --> L11["11 realpath(base+path) resolves"]
    L11 --> L12["12 containment: equals base<br/>or starts with base+/"]
    L12 --> L13["13 is_file()"]
    L13 --> L14["14 extension of the<br/>RESOLVED path is md"]
    L14 --> OK["return realpath"]
    L1 & L2 & L3 & L4 & L5 & L6 & L7 & L8 & L9 & L10 & L11 & L12 & L13 & L14 -.->|"any failure"| NO["return null"]
```

Layer 7 is a **whitelist**, and its history is instructive. It was ASCII-only until v2.16.0,
which meant a file whose name or directory carried Cyrillic letters or a space was refused
while the file browser was listing it on the same page — 17 of 556 paths under one browsed
tree. v2.16.0 widened it to `\p{L}` (letters), `\p{M}` (combining marks) and the space.
v2.18.0 added `\p{Pd}` (the 26-member Unicode dash-punctuation category) after an em dash in
a filename was refused — 2 of 4186 names on one machine. The changelog is explicit that the
widening is safe because `%`, `?`, `*`, `:`, `"` , `\` and `/` are all `\p{Po}`, not `\p{Pd}`.

Layer 14 exists to defeat a symlink named `x.md` that points outside the tree: layer 12
already checks containment on the resolved path, and layer 14 re-checks the extension after
resolution so the two cannot disagree.

The same rule is duplicated in `mdvDirSegments()` (for the per-directory config chain) and in
the updater's `dirSegments()` (for the `dir` upload parameter). All three were widened
together in both releases, on the stated principle that the config reader and the path
validator must agree — otherwise a Cyrillic directory would be readable while its `.md.ini`
stayed unreachable and its flags were silently skipped.

---

## File browser scanning

`scanMarkdownFiles($baseDir, MAX_SCAN_DEPTH, MAX_FILES_SCAN)` uses
`RecursiveDirectoryIterator` with `LEAVES_ONLY` and `CATCH_GET_CHILD`, then filters:

| Rule | Implementation |
|---|---|
| Regular files only | `$file->isFile()` |
| Depth ≤ 3 | `$iterator->getDepth() > $maxDepth` — note this is the *iterator's* depth, not the directory iterator's |
| Skip dotfiles and dot-directories | `preg_match('#(^|[\\/])\.#', $iterator->getSubPathname())` |
| `.md` only, case-insensitive | `mb_strtolower($file->getExtension()) !== 'md'` |
| Symlink containment | resolve `getRealPath()`, verify it equals the base or starts with `base + /`; log `symlink escape detected` otherwise |
| Total cap | 10 000 files, then `error_log` and break |

Results are normalised to forward-slash relative paths and sorted by `strcmp` on the path.
Each row carries `file`, `dir`, `path`, `created` (`getCTime`), `modified` (`getMTime`) and
`size`.

`renderFilesTable()` emits:

```html
<table id="files-table" data-sort-default="modified" data-sort-dir-default="desc" …>
```

with sortable columns `File · Dir · Created · Modified · Size` (each `th` carrying
`data-sort="…"` and a `.sort-ind` span) and, when `FEATURE_DOWNLOAD_ICON` is on, a
non-sortable download column. Every row carries `data-path`, `data-file`, `data-dir`,
`data-created`, `data-modified` and `data-size` for the client-side sort and search; rows are
`cursor-pointer` and open the file in a new tab. The download anchor carries
`onclick="event.stopPropagation()"` so clicking it does not also trigger the row.

The default sort is authored once as `SORT_DEFAULT_KEY` / `SORT_DEFAULT_DIR` and rendered
onto the table as data attributes — v2.17.0's point being that the table carries the value it
is ordered by rather than a second copy of it. A reader's override is a browser preference and
never a server key.

---

## Client-side modules

```mermaid
flowchart TD
    CFG["window.MDV_CONFIG<br/>(emitted in head)"] --> MDJS
    CFG --> SETJS
    CFG --> UPJS
    CFG --> TTJS
    MDJS["md.js"] --> M1["Lazy-import Mermaid 11<br/>only if pre.mermaid exists"]
    MDJS --> M2["Auto-repair diagram source<br/>+ English console diagnostics"]
    MDJS --> M3["One delegated .copy-btn handler<br/>for code · quote · document copy"]
    MDJS --> M4["File-table sorting + search<br/>date columns newest-first on first click"]
    SETJS["settings.js"] --> S1["Render feature toggles<br/>write mdv_feat_* cookies"]
    SETJS --> S2["Updater AJAX: check · apply ·<br/>restore · backups · index"]
    SETJS --> S3["Reader preferences<br/>theme · width · font · line height"]
    TTJS["tooltips.js"] --> T1[".g-tooltip bubble engine<br/>viewport-aware placement"]
    TTJS --> T2["Resolve data-gterm →<br/>td#gd-tbl-N-row-col"]
    TTJS --> T3["Touch support,<br/>2 s grace period"]
    UPJS["upload.js"] --> U1["Upload dialog → multipart<br/>action=upload_md + dir"]
    UPJS --> U2["Early-return when<br/>MDV_CONFIG.disableUpload"]
    UPJS --> U3["Keep the real host<br/>in generated URLs"]
```

`window.MDV_CONFIG` is the only server→client configuration channel. Observed keys:
`cookieAccept`, `autoNumbering`, `autoToc`, `autoFootnotes`, `doubleLineBreaks`,
`cypherPatterns`, `universalPatterns`, `featureImages`, `featureRefLinks`,
`featureTaskLists`, `featureFootnotes`, `featureSubSup`, `featureEmoji`,
`splitTitleByColon`, `glossaryTooltips`, `featureDownloadIcon`, `featureDownloadButton`,
`featureCopyButton`, `paragraphBreak`, `disableUpload`, `disableClipboard`,
`disableSaveClipboardToFile`, `currentDir`, `allowUpdate`, `allowRestore`,
`allowCreateIndexPhpLink`, `updaterUrl`.

The copy control is worth noting as a design decision: v2.15.0/v2.15.1 gave the document copy
button the **same `.copy-btn` class** as the code and quote controls, so the single delegated
handler in `md.js` serves all three. It reads `data-copy-source` when the control has no
rendered block to copy — the document button points at `?file=…&download=1` rather than
embedding a second copy of the document in the page.

Mermaid's client-side repair pass converts PlantUML-style class notes, literal `\n`, unclosed
`<br>`, PlantUML `return` and unquoted parentheses into valid Mermaid, records the fix count
in `data-mermaid-fixes`, and preserves the original in `data-mermaid-source`.

---

## The updater

```mermaid
flowchart TD
    R["Request to updater.php"] --> A{"format=json or<br/>api_key sent ?"}
    A -- yes --> B["handleJsonApi()<br/>requireSameOrigin(json:true)"]
    B --> C{"API_KEY valid ?"}
    C -- no --> C1["403 unauthorized /<br/>api_key_unavailable"]
    C -- yes --> D{"action"}
    D -- status --> D1["jsonApiStatus<br/>no network I/O"]
    D -- conflicts --> D2["jsonApiConflicts<br/>never writes"]
    D -- install --> D3{"POST ?"}
    D3 -- no --> D4["405"]
    D3 -- yes --> D5["jsonApiInstall<br/>dry_run / force honoured"]
    D -- other --> D6["400 unknown action"]
    A -- no --> E{"URL mode ?"}
    E -- "?update=true" --> F["requireAllowUpdate<br/>→ 403 if false"]
    F --> G["Phase 1: update updater.php itself"]
    G --> H{"Changed ?"}
    H -- yes --> I["302 to ?_phase=2<br/>force flag preserved"]
    H -- no --> J["Phase 2: all tracked files"]
    I --> J
    E -- "?restore=…" --> K["requireAllowRestore<br/>→ 403 if false"]
    K --> L["Resolve version<br/>(latest = highest semver in md.backup/)"]
    L --> M["Back up current to<br/>{version}-pre-restore/"]
    M --> N["Invalidate .state/ cache,<br/>write files back"]
    E -- "no params" --> O["Landing page:<br/>tracked files + versions,<br/>buttons per enabled flag"]
    E -- "AJAX action=" --> P["check · apply · restore ·<br/>backups · version ·<br/>index_* · upload_md ·<br/>save_clipboard"]
    P --> Q["requireSameOrigin(strict)<br/>for mutating actions"]
```

`RawFileUpdater` is the only class:

| Member | Behaviour |
|---|---|
| `localHash()` | `hash_file('sha256', …)`, or `null` when the file is absent |
| `check()` | conditional GET → `current` on 304; on 200 compare SHA-256, save state if equal, otherwise return `outdated`/`missing` **carrying the body** so `apply()` need not re-download |
| `apply()` | pre-write guard → check → backup → `atomicReplace()` → save state |
| `backupTo()` | copy to `md.backup/{version}/{relative-path}` |
| `conditionalGet()` | cURL with `If-None-Match`, `VERIFYPEER=true`, `FOLLOWLOCATION`, 15 s timeouts, transparent gzip |
| `loadState()` / `saveState()` | `md.backup/.state/{slug}.json` = `{etag, hash, updated_at}`; JSON parse errors degrade to `[]` |
| `atomicReplace()` | `tempnam($dir,'.upd_')` → `file_put_contents(LOCK_EX)` → `rename()` → `chmod 0644` |

`docRoot()` resolves to **the directory containing `updater.php`** when `md.php` is present
there, otherwise `$_SERVER['DOCUMENT_ROOT']`. That is the v3.10.1 fix: an install in a
subdirectory previously read a different `.md.ini` from the one the installer wrote, so the
panel's settings and the API key did not match.

Self-update is safe because `rename()` is atomic on the same filesystem and PHP has already
loaded the running script into memory/opcache — the new version takes effect from the next
request. That is exactly why the two-phase redirect exists.

---

## State on disk

```text
<install dir>/
├── md.php  updater.php  README.md  LICENSE
├── .md.ini                     ← created on first request; auto-appended
├── css/md/{md,settings,tooltips}.css
├── js/md/{md,settings,tooltips,upload}.js
├── <scriptname>.md             ← the default document
├── index.php                   ← optional hard link, created on request
├── uploads.md/                 ← created on first upload when BROWSE_DIR is unset
│   └── <name>.md.bak.Ymd-His   ← previous version of an overwritten upload
└── md.backup/
    ├── 2.18.0/                 ← one directory per local version replaced
    │   ├── md.php
    │   ├── updater.php
    │   └── js/md/… css/md/…
    ├── 2.18.0-pre-restore/     ← created before each rollback
    └── .state/
        └── {slug}.json         ← {etag, hash, updated_at} per tracked file
```

Nothing else is written. There is no cache directory, no session store, no log file of its
own — diagnostics go to the PHP error log with a `[MarkdownViewer]` prefix.

---

## Function index

### `md.php`

| Group | Functions (line) |
|---|---|
| Configuration | `feat` 512 |
| Validation | `validateRequestedFile` 661 · `mdvInsideRoot` 785 · `mdvDirSegments` 801 · `mdvReadDirIni` 857 · `mdvEffectiveFlags` 926 · `mdvRequestedDir` 981 |
| Browser | `scanMarkdownFiles` 1120 · `formatFileSize` 1221 · `formatDateTime` 1232 · `renderFilesTable` 1240 |
| Utilities | `e` 1337 · `toStr` 1342 · `stripCodeBlocks` 1028 · `restoreCodeBlocks` 1101 · `slugify` 1675 · `cleanMetaText` 1516 · `getHeadingClasses` 2860 · `resolveParagraphGlue` 2872 |
| Parsing | `normalizeMarkdown` 1353 · `extractMeta` 1407 · `extractFirstH1` 1475 · `parseSources` 1543 · `hasManualNumbering` 1594 · `parseReferenceLinks` 1703 · `parseFootnotes` 1755 · `parseUniversalPattern` 1810 · `renderUniversalElements` 1888 · `emojiMap` 1915 |
| Inline | `inlineMarkdown` 1956 |
| Tables | `isTableLine` 2221 · `parseTableRow` 2222 · `isAlignmentSeparator` 2223 · `parseTableAlignments` 2224 · `renderTable` 2226 |
| Headings/TOC | `collectHeadings` 2267 · `assignHeadingNumbers` 2357 · `renderTOC` 2386 |
| Code/Mermaid | `isMermaidLanguage` 2402 · `renderCopyButton` 2409 · `normalizeMermaidLine` 2430 · `normalizeMermaidSource` 2486 · `renderCodeBlock` 2505 |
| Sources | `renderSourcesList` 2532 |
| Glossary | `glossaryPlainText` 2570 · `expandGlossaryAliases` 2588 · `parseGlossaryTables` 2626 · `applyGlossaryTooltipsToHtml` 2724 |
| Footnotes | `renderFootnotes` 2820 |
| Top level | `renderMarkdown` 2912 · `removeReferenceLinkDefinitions` 3319 · `removeFootnoteDefinitions` 3369 · `removeSourcesSection` 3449 · main dispatch 3476 · `render_page:` label 3517 |

### `updater.php`

| Group | Functions (line) |
|---|---|
| Paths & config | `docRoot` 436 · `readIni` 453 · `localPath` 567 · `browseDirValue` 581 · `resolveBrowseDir` 616 · `destinationDir` 657 · `writeRoot` 936 · `backupRoot` 1013 · `backupDir` 1018 · `stateDir` 1024 · `stateFile` 1029 · `rawUrl` 1036 |
| Guards | `requireAllowUpdate` 543 · `requireAllowRestore` 551 · `requireAllowIndexLink` 559 · `insideRoot` 731 · `dirSegments` 748 · `dirIniValues` 808 · `effectiveFlags` 877 · `requestDirSegments` 957 · `dirInRoot` 991 · `hostFromUrl` 2087 · `requestHost` 2097 · `sameOriginViolation` 2114 · `requireSameOrigin` 2139 |
| Versioning & I/O | `extractVersion` 1041 · `localVersion` 1049 · `backupFile` 1060 · `atomicWrite` 1070 · `makeUpdater` 1080 · `mdViewerVersion` 1150 |
| Machine API | `jsonError` 1090 · `generateApiKey` 1105 · `apiKeyFromRequest` 1111 · `jsonApiRequested` 1123 · `apiParam` 1133 · `isTruthy` 1141 · `installManifest` 1157 · `isManagedFile` 1170 · `writeBlockedReason` 1187 · `indexTargetFileNames` 1207 · `detectInstallConflicts` 1262 · `conflictCounts` 1302 · `conflictSummary` 1313 · `installDecision` 1332 · `apiStep` 1364 · `elapsedMs` 1370 · `jsonApiSend` 1399 · `handleJsonApi` 1416 · `jsonApiDispatch` 1446 · `jsonApiStatus` 1512 · `jsonApiConflicts` 1557 · `jsonApiInstall` 1585 |
| Actions | `doVersion` 2209 · `doBackups` 2215 · `doCheck` 2245 · `doApply` 2302 · `doRestore` 2352 · `indexPath` 2412 · `indexIsLinked` 2421 · `doIndexStatus` 2429 · `doIndexCreate` 2447 · `doIndexRemove` 2476 · `doUploadMd` 2491 · `doSaveClipboard` 2591 |
| Output | `outputUpdatePage` 1965 · browser-mode dispatcher 1744–1960 |

---

## Design decisions worth knowing

These recur in the changelog and explain a lot of the code's shape.

| Decision | Rationale in the project's own words |
|---|---|
| Naming-convention routing instead of a router | Multiple independent viewer instances share one directory tree with no extra routing |
| Browser mode instead of 404 | A missing default document is an invitation to browse, not an error |
| `.md.ini` with auto-append | "Upgrading never requires manual `.md.ini` edits" |
| Interface gates ≠ access control | Stated explicitly in v2.14.0/v2.15.0: hiding a control does not restrict the request |
| Downloads as `application/octet-stream` | "a `.md` is text, and sending it as one under a filename chosen by the file's own author is how it would become a script in the browser's eyes" |
| One delegated copy handler | "No second handler anywhere" (v2.15.1) |
| Three identical path whitelists kept in sync | "one rule in three places" — widened together in v2.16.0 and v2.18.0 |
| Sort default authored once, rendered as data attributes | "the table carries the value it is ordered by instead of a second copy of it" |
| Reader's sort order is browser-only | "it never leaves the browser, so it is not an `.md.ini` key and cannot be a per-directory one" |
| Per-directory files can only touch `DISABLE_*` | A directory an anonymous visitor can write to must not escalate its own privileges |
| Two-phase self-update | The running script is already in memory; `rename()` is atomic; the new code handles the rest |
| Never delete, never silently overwrite | Local files absent from remote are kept; foreign files at tracked paths are skipped and reported |
| English-only diagnostics | Mermaid repair messages are deliberately not localised |

---

## See also

- [[File Browser and Routing]] — the four modes from a user's perspective
- [[Configuration Reference]] — every key and toggle named above
- [[Markdown Extensions Matrix]] — what each render pass actually produces
- [[Self-Updater Guide]] — the updater in operational detail
- [[Machine API]] — the JSON interface, envelope and status codes
- [[Security Hardening Guide]] — the security consequences of this design
- [[Performance and Caching]] — where the cost is, given there is no cache layer
- [[Glossary]] — canonical names for every term used here
