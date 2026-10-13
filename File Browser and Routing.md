# File Browser & Routing

MD.Viewer has no router. Routing is one naming convention plus one query parameter, and the
same URL serves four different response shapes depending on what it finds. This page
documents all four modes, the resolution order behind them, and the limits that govern what
can be listed and opened.

## Contents

- [The naming rule](#the-naming-rule)
- [Mode resolution order](#mode-resolution-order)
- [Viewer mode](#viewer-mode)
- [File browser mode](#file-browser-mode)
- [Clipboard preview mode](#clipboard-preview-mode)
- [Raw download mode](#raw-download-mode)
- [The `?file=` parameter and its validator](#the-file-parameter-and-its-validator)
- [`BROWSE_DIR`: publishing from another directory](#browse_dir-publishing-from-another-directory)
- [Multiple instances in one tree](#multiple-instances-in-one-tree)
- [URL normalisation](#url-normalisation)
- [Scan limits and what they mean](#scan-limits-and-what-they-mean)
- [Complete URL reference](#complete-url-reference)
- [See also](#see-also)

---

## The naming rule

> [!IMPORTANT]
> **A script renders the Markdown file with the same base name.**
> `pathinfo(__FILE__, PATHINFO_FILENAME) . '.md'`

| Script | Default document |
|---|---|
| `md.php` | `md.md` |
| `docs.php` | `docs.md` |
| `guide.php` | `guide.md` |
| `handbook.php` | `handbook.md` |

The lookup happens in the **browse root**, not necessarily next to the script — see
[`BROWSE_DIR`](#browse_dir-publishing-from-another-directory).

This convention replaces a routing table entirely. Rename a copy of `md.php` and you have
another independent viewer with its own landing document, sharing the same assets, the same
`.md.ini` and the same browse root.

---

## Mode resolution order

```mermaid
flowchart TD
    A["Request arrives"] --> B{"GET and<br/>download=1 ?"}
    B -- yes --> C["RAW DOWNLOAD mode<br/>validate ?file= → attachment<br/>or 404"]
    B -- no --> D{"POST and<br/>md_preview=1 ?"}
    D -- yes --> E["CLIPBOARD PREVIEW mode<br/>403 if DISABLE_CLIPBOARD<br/>400 if content empty"]
    D -- no --> F{"GET 'file'<br/>parameter present ?"}
    F -- yes --> G["validateRequestedFile()"]
    G -- "path" --> H["file_get_contents()"]
    G -- "null" --> I["errorMessage set"]
    H -- "string" --> J["VIEWER mode"]
    H -- "false" --> I
    F -- no --> K{"&lt;scriptname&gt;.md<br/>exists ?"}
    K -- yes --> H
    K -- no --> I
    I --> L["FILE BROWSER mode<br/>+ error banner"]
```

Three consequences worth internalising:

1. **A rejected `?file=` produces the file browser, not an error page**, and answers
   **HTTP 200**. The banner `Access denied or file not found. Path validation failed.` is
   rendered inside the browser section.
2. **`download=1` is evaluated first**, before configuration of per-directory flags and
   before mode selection, because it is a complete response on its own.
3. **Only GET resolves files.** The comment in the source is explicit: "Only process GET
   (read operation) — POST intentionally ignored for file access."

---

## Viewer mode

Entered when a Markdown file resolves. The pipeline is described in full in [[Architecture]];
the reader-visible results are:

| Page element | Derived from |
|---|---|
| `<title>` | First H1 before the colon (with `SPLIT_TITLE_BY_COLON`), else the first H1, else `Markdown Viewer` |
| Hero `<h1>` | Same value; the body's first H1 is stripped so it does not appear twice |
| Hero paragraph and `<meta name="description">` | Text after the colon, else the first paragraph |
| Table of contents | All collected headings, when there are at least two |
| Heading numbers | Hierarchical, skipping headings the author numbered by hand |
| Sources List | A recognised `## Sources` section, lifted out and restyled |
| Footnotes section | `[^id]` definitions, with backlinks |
| Toolbar | Copy, download, width, font size, theme, settings — per the feature toggles |

```bash
# Open a specific document
curl -s 'https://docs.example.com/md.php?file=guide/install.md' | grep -o '<title>[^<]*</title>'
```

```text
<title>Installation</title>
```

> [!NOTE]
> `?file=` paths are **relative to the browse root** and use forward slashes on every
> platform. Percent-encoding is decoded once by the validator, then re-tested for control
> characters — so encoding a traversal does not help.

---

## File browser mode

Entered when nothing resolves. The viewer scans the browse root recursively and renders a
searchable, sortable table.

### Columns

| Column | `data-sort` | Content | Sortable |
|---|---|---|---|
| File | `file` | Filename | yes |
| Dir | `dir` | Relative directory, or an em dash for the root | yes |
| Created | `created` | Formatted `ctime` | yes |
| Modified | `modified` | Formatted `mtime` | yes |
| Size | `size` | Human-readable bytes | yes |
| *(download)* | — | Per-row download control | **no** — a control has no order of its own |

The download column exists only when `FEATURE_DOWNLOAD_ICON` is on. The sort handler binds to
`th.sortable`, which is why that column is not marked sortable.

### Markup contract

```html
<section class="files-browser …">
  <h2 class="…">Markdown Files Browser</h2>
  <p class="…">Click any row to open the file in a new tab.</p>

  <button type="button" id="btn-upload-md" class="browser-action-btn browser-action-btn--upload">…Upload .md</button>
  <button type="button" id="btn-clipboard-preview" class="browser-action-btn browser-action-btn--clipboard">…Preview Clipboard</button>
  <input type="file" id="upload-md-input" accept=".md" style="display:none">

  <input type="text" id="files-search" placeholder="Search files and directories…">

  <table id="files-table" data-sort-default="modified" data-sort-dir-default="desc" …>
    …
    <tr class="file-row …" data-path="guide/install.md" data-file="install.md"
        data-dir="guide" data-created="1760000000" data-modified="1760003600" data-size="2048">
      …
      <a class="file-download-link" href="?file=guide%2Finstall.md&amp;download=1"
         download="install.md" onclick="event.stopPropagation()" …>…</a>
    </tr>
  </table>
  <div class="…">N file(s) found</div>
</section>
```

`data-file` and `data-dir` are lower-cased for case-insensitive client-side search. Rows are
click targets that open the file in a new tab, so the download anchor stops propagation to
avoid saving *and* opening.

### Behaviour

- **Search** filters rows client-side over the file name and directory.
- **Sorting** is client-side. Clicking a column header cycles the order; date columns sort
  newest-first on the first click (a v2.6.1 refinement of `md.js`).
- **Default order** is `modified` descending — the shipped default is authored once as
  `SORT_DEFAULT_KEY`/`SORT_DEFAULT_DIR` and rendered onto the table as data attributes.
- **Buttons** appear per the effective flags: `Upload .md` when `DISABLE_UPLOAD` is false,
  `Preview Clipboard` when `DISABLE_CLIPBOARD` is false.
- **Empty states**: `No .md files found in this directory tree.` and
  `Markdown file is empty.` are the two messages the table can carry.

> [!TIP]
> A reader's chosen sort order is stored **in the browser only**. The v2.17.0 change note is
> explicit that it never leaves the browser, so it is deliberately not an `.md.ini` key and
> cannot be a per-directory one. Do not look for a server-side sort setting.

---

## Clipboard preview mode

`POST md_preview=1` with a `content` field renders the supplied text through the full
pipeline and returns a complete viewer page. **Nothing is written to disk.**

```bash
curl -s -X POST 'https://docs.example.com/md.php' \
     --data-urlencode 'md_preview=1' \
     --data-urlencode 'content=# Draft

Some **Markdown** to check before saving.' \
     | grep -o '<title>[^<]*</title>'
```

```text
<title>Draft</title>
```

| Condition | Response |
|---|---|
| `DISABLE_CLIPBOARD = true` | **403** `Clipboard preview is disabled by server configuration.` |
| `content` missing, not a string, or blank after `trim()` | **400** `Empty content.` |
| Content longer than 2 MB | Silently truncated to `2 * 1024 * 1024` bytes, then rendered |
| Otherwise | **200**, full viewer page |

The rendered page differs from a normal document in three ways:

- The title is `<first heading> — Preview`, or `Clipboard Preview` when there is no heading.
- The description is fixed: `Clipboard Markdown preview`.
- The H1 is **not** stripped from the body (the strip only happens in the file-based viewer
  branch), and `$isClipboardPreview` is true, so the template shows either the Save to File
  bar or the badge `Clipboard Preview — saving disabled by server`.

Because the first H1 is retained, a clipboard preview collects one more heading than the
same content saved to a file — which can be the difference between a TOC appearing and not.

> [!WARNING]
> This endpoint lets **any anonymous visitor render arbitrary text in your page's origin**.
> Since raw HTML passes through unescaped, it is a reflected-XSS primitive. Set
> `DISABLE_CLIPBOARD = true` on any public host, or rate-limit `POST /md.php` at the edge.
> See [[Security Hardening Guide]].

---

## Raw download mode

`GET ?file=<path>&download=1` answers with the file's bytes instead of the viewer page.

```bash
curl -sD - -o doc.md 'https://docs.example.com/md.php?file=guide/install.md&download=1' \
  | grep -iE '^(HTTP|content-type|x-content|content-disposition|cache-control|content-length)'
```

```text
HTTP/1.1 200 OK
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="install.md"; filename*=UTF-8''install.md
Cache-Control: no-store
Content-Length: 2048
```

| Condition | Response |
|---|---|
| Method is not GET | Branch not entered — falls through to normal mode resolution |
| `download` is not exactly the string `1` | Branch not entered |
| `file` missing, not a string, or validation fails | **404**, `text/plain; charset=utf-8`, body `File not found.`, `Cache-Control: no-store` |
| Valid | **200**, attachment as above |

The validator is `validateRequestedFile()` **unchanged**, so the readable set is identical to
the viewer's. The v2.14.0 note states the intent directly: "the readable set does not widen
by a single path."

The filename handling is deliberate. An ASCII fallback is produced by replacing every
non-`\x20-\x7E` character with `_`, then scrubbing `"` and `\` so it cannot escape the quoted
parameter; if nothing printable remains it becomes `document.md`. The real name travels in
`filename*=UTF-8''…`, percent-encoded. Content type is opaque octets with `nosniff` because a
`.md` containing HTML or SVG, served as text under an author-chosen filename, is how a
document becomes a script.

Three toolbar/row controls lead here:

| Toggle | Control | Default |
|---|---|---|
| `FEATURE_DOWNLOAD_ICON` | Download icon on every browser row | on |
| `FEATURE_DOWNLOAD_BUTTON` | Download button in the document toolbar | on |
| `FEATURE_COPY_BUTTON` | Copy button in the document toolbar, left of download | on |

The copy button fetches this same request on click and puts the response body on the
clipboard, rather than embedding a second copy of the document in the page.

> [!IMPORTANT]
> All three are **interface gates, not access control** — the project's own wording. Turning
> them off hides the controls; it does not restrict the request. `?file=…&download=1` by hand
> still answers for any path the validator allows. Restricting reads requires restricting the
> browse root or putting authentication in front of the server.

---

## The `?file=` parameter and its validator

Every `?file=` value passes `validateRequestedFile(string $file, string $baseDir): ?string`,
which returns an absolute real path or `null`. Its fourteen layers are documented in
[[Architecture]]; the summary that matters for routing:

| Rule | Limit |
|---|---|
| Maximum length | 255 bytes (`MAX_FILE_PARAM_LENGTH`) |
| Maximum depth | 3 slashes (`MAX_SCAN_DEPTH`) |
| Required extension | `.md`, case-insensitive |
| Allowed characters | `A–Z a–z 0–9 . _ - /`, space, Unicode letters `\p{L}`, combining marks `\p{M}`, dashes `\p{Pd}` |
| Forbidden | NUL, control characters, absolute paths, `..` segments, everything outside the whitelist |
| Containment | `realpath()` must be inside `realpath(baseDir)` |
| Post-resolution checks | must be a regular file, and the resolved path's extension must still be `md` |

### Verified behaviour

```bash
for p in 'guide/install.md' '../etc/passwd' '/etc/passwd' '.md.ini' 'README.md' 'a%20b.md'; do
  printf '%-22s ' "$p"
  curl -s "https://docs.example.com/md.php?file=$p" \
    | grep -qo 'Access denied or file not found' && echo DENIED || echo ALLOWED
done
```

```text
guide/install.md       ALLOWED
../etc/passwd          DENIED
/etc/passwd            DENIED
.md.ini                DENIED
README.md              ALLOWED
a%20b.md               ALLOWED
```

> [!NOTE]
> `README.md` is allowed because the whitelist is **extension-based, not document-based**.
> Any `.md` inside the browse root is public. If `README.md` or any other `.md` in that tree
> is sensitive, move it out of the browse root or into a dot-directory (which the scanner
> skips).

### The character whitelist and non-Latin filenames

Layer 7 was ASCII-only until v2.16.0. The consequence was visible and confusing: a file whose
name or directory carried Cyrillic letters or a space was refused with
`Access denied or file not found` **while the file browser was listing that same file on the
same page**. The changelog records 17 of 556 paths under one browsed tree affected.

v2.16.0 widened the set to `\p{L}` and `\p{M}` plus the space. v2.18.0 added `\p{Pd}`, the
26-member Unicode dash-punctuation category, after a name written with an em dash
(`Промт v2 — мастер-отчёт.md`) was refused — 2 of 4186 names on one machine. The changelog
notes this is safe because `%`, `?`, `*`, `:`, `"`, `\` and `/` are all `\p{Po}`, not
`\p{Pd}`.

If a listed file cannot be opened, this is almost always the cause on an installation older
than v2.16.0. Update, or rename the file.

---

## `BROWSE_DIR`: publishing from another directory

By default the browse root is the directory containing `md.php`. `BROWSE_DIR` overrides that.

```ini
; .md.ini next to md.php
BROWSE_DIR = /var/www/markdown
```

Resolution order — first candidate that exists, is a directory and is readable wins:

```mermaid
flowchart LR
    V["BROWSE_DIR value"] --> A{"Absolute?<br/>/ or \\ or C:\"}
    A -- yes --> C1["Candidate 1:<br/>the value as-is"]
    A -- no --> C2
    C1 --> C2["Candidate 2:<br/>DOCUMENT_ROOT + value"]
    C2 --> C3["Candidate 3:<br/>__DIR__ + value"]
    C3 --> R{"First that realpath()s<br/>to a readable dir"}
    R -- found --> OK["browse root = that path"]
    R -- none --> FB["error_log + fall back<br/>to __DIR__"]
```

| Setting | Meaning |
|---|---|
| absent or empty | browse root = the directory containing `md.php` |
| `/var/www/markdown` | absolute |
| `/share/` | `DOCUMENT_ROOT . '/share/'` |
| `../content` | relative to `md.php` |
| longer than 255 bytes, or containing NUL | ignored + logged |

`BROWSE_DIR` affects everything path-shaped:

- the default-document lookup (`<scriptname>.md` is sought in the browse root)
- the base for `?file=` validation
- the file browser's scan root
- the destination for **Upload .md** and **Save to File**
- the root for the per-directory `.md.ini` chain

When it is unset, uploads and saves fall back to `uploads.md/` next to `md.php`.

> [!TIP]
> Separating code from content is the strongest reason to use `BROWSE_DIR`: an update
> replaces files in the install directory and never touches your documents, and a document
> deployment never touches the application.

---

## Multiple instances in one tree

Because routing is naming-based, one directory tree can host several independent viewers:

```text
/var/www/docs/
├── md.php          → md.md          (general landing page)
├── guide.php       → guide.md       (user guide)
├── api.php         → api.md         (API reference)
├── md.md  guide.md  api.md
├── css/md/…  js/md/…               (shared)
└── .md.ini                          (shared)
```

```bash
cd /var/www/docs
cp md.php guide.php
cp md.php api.php
printf '# User Guide\n\n## Introduction\n\nHello.\n\n## Next steps\n\nMore.\n' > guide.md
printf '# API Reference\n\n## Endpoints\n\nList.\n\n## Errors\n\nCodes.\n' > api.md
```

All three share the assets, the configuration and the browse root; each has its own landing
document. The header logo links to `?`, which resolves to the current script, so each
instance navigates home to itself.

> [!NOTE]
> Copies of `md.php` are **not tracked files**. The updater only manages the eleven paths in
> `TRACKED_FILES`, so `guide.php` and `api.php` will not be updated automatically — re-copy
> them from a freshly updated `md.php`.

---

## URL normalisation

A GET whose `REQUEST_URI` contains `//` is redirected once, with **301**, to the clean path:

```bash
curl -sI 'https://docs.example.com//guide/install.md' | head -3
```

```text
HTTP/1.1 301 Moved Permanently
Location: /guide/install.md
```

POST is deliberately left alone so a redirect cannot drop a request body.

The reason is subtle and worth knowing if you generate links programmatically. A page opened
at `//extensions/…` keeps the doubled slash, and every relative link built from it inherits
it — which turned a document link into a **protocol-relative URL** whose "host" was the first
path segment. v2.13.0 fixed it at the entry point rather than at every link builder.

---

## Scan limits and what they mean

| Constant | Value | Applies to | Effect of exceeding |
|---|---|---|---|
| `MAX_SCAN_DEPTH` | 3 | Browser scan **and** `?file=` depth | Deeper files are neither listed nor openable |
| `MAX_FILES_SCAN` | 10 000 | Browser scan | Scan stops, `error_log` records `reached max files limit` |
| `MAX_FILE_PARAM_LENGTH` | 255 | `?file=` and `dir` | Validation fails |
| `MDV_DIR_MAX_DEPTH` | 3 | Per-directory `.md.ini` chain | Deeper config files are not read |

> [!WARNING]
> `MAX_SCAN_DEPTH = 3` means a document at `a/b/c/d/file.md` — four directories below the
> browse root — is **invisible and unreachable**. Depth 0 is the browse root itself. If your
> tree is deeper, either flatten it or raise the constant in source (and re-apply the patch
> after every update, since `md.php` is a tracked file).

The scanner also skips:

- anything that is not a regular file
- dotfiles, and any file inside a dot-directory (`preg_match('#(^|[\\/])\.#', $subPathname)`)
- any extension other than `md` (case-insensitive)
- any path whose `realpath()` escapes the browse root — logged as `symlink escape detected`

That last rule is a real containment check performed per file, independent of the `?file=`
validator, so a symlink planted inside the tree cannot be used to list or open an outside
file.

---

## Complete URL reference

| URL | Mode | Requires |
|---|---|---|
| `md.php` | viewer (if `md.md` exists) or browser | — |
| `md.php?` | same; the header logo's home link | — |
| `md.php?file=guide/install.md` | viewer | validation passes |
| `md.php?file=guide/install.md&download=1` | raw download | validation passes |
| `md.php?file=bad` | browser + denial banner, HTTP 200 | — |
| `md.php` with `POST md_preview=1&content=…` | clipboard preview | `DISABLE_CLIPBOARD = false` |
| `docs.php`, `guide.php`, … | independent instances | a matching `.md` |
| `updater.php` | landing page | — |
| `updater.php?update=true` | direct update | `ALLOW_UPDATE = true` |
| `updater.php?update=true&force=true` | force reinstall | `ALLOW_UPDATE = true` |
| `updater.php?_phase=2` | second phase of a self-update | internal |
| `updater.php?restore=latest` | rollback to newest backup | `ALLOW_RESTORE = true` |
| `updater.php?restore=2.17.0` | rollback to a specific backup | `ALLOW_RESTORE = true` |
| `updater.php?api_key=…&action=status&format=json` | machine API | valid `API_KEY` |
| `updater.php?api_key=…&action=conflicts&format=json` | machine API | valid `API_KEY` |
| `updater.php?api_key=…&action=install&format=json` (POST) | machine API | valid `API_KEY` |
| `updater.php?action=upload_md` (POST, multipart) | upload | `DISABLE_UPLOAD = false` |
| `updater.php?action=save_clipboard` (POST) | save clipboard | `DISABLE_SAVE_CLIPBOARD_TO_FILE = false` |

---

## See also

- [[Architecture]] — the code path behind each mode, with the full validator
- [[Configuration Reference]] — `BROWSE_DIR` and every flag mentioned here
- [[File Upload and Clipboard]] — the two write paths reachable from the browser UI
- [[Markdown Extensions Matrix]] — what viewer mode does with the file it resolved
- [[Security Hardening Guide]] — why the clipboard endpoint and the open browse root matter
- [[Troubleshooting]] — "file listed but cannot be opened", "no TOC", "404 on download"
