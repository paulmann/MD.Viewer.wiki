# File Upload & Clipboard Preview

MD.Viewer has exactly two ways for a visitor to put content into it, and one way to render
content without storing it at all. All three live behind server-side flags that default to the
safe setting. This page documents what each one does, the exact validation applied, where files
land, and how to drive them without a browser.

## Contents

- [The three write-ish features](#the-three-write-ish-features)
- [Clipboard preview](#clipboard-preview)
- [Save to File](#save-to-file)
- [Upload .md](#upload-md)
- [Where files are written](#where-files-are-written)
- [Filename validation](#filename-validation)
- [The `dir` parameter and per-directory flags](#the-dir-parameter-and-per-directory-flags)
- [Driving the endpoints from a script](#driving-the-endpoints-from-a-script)
- [Security considerations](#security-considerations)
- [Troubleshooting these features](#troubleshooting-these-features)
- [See also](#see-also)

---

## The three write-ish features

| Feature | Endpoint | Writes to disk? | Flag | Default |
|---|---|---|---|---|
| **Clipboard preview** | `POST md.php` with `md_preview=1` | **no** | `DISABLE_CLIPBOARD` | enabled (`false`) |
| **Save to File** | `POST updater.php?action=save_clipboard` | yes | `DISABLE_SAVE_CLIPBOARD_TO_FILE` | **disabled** (`true`) |
| **Upload .md** | `POST updater.php?action=upload_md` (multipart) | yes | `DISABLE_UPLOAD` | **disabled** (`true`) |

All three appear in the **file browser** UI: `Preview Clipboard` is a button in the browser
header; `Upload .md` sits beside it; **Save to File** appears as a bar inside the clipboard
preview once it is open.

Each is enforced at three independent levels, so hiding a control is never the only defence:

```mermaid
flowchart LR
    A[".md.ini flag<br/>(server, authoritative)"] --> D["Request refused"]
    B["PHP guard<br/>(reads .md.ini independently)"] --> D
    C["Client-side suppression<br/>(MDV_CONFIG in the page)"] --> E["Control hidden<br/>handler early-returns"]
```

The client layer is convenience, not security: `js/md/upload.js` early-returns when
`MDV_CONFIG.disableUpload` is true, and the buttons are not rendered at all when disabled. The
PHP layer re-reads `.md.ini` for every request and answers **403** regardless of what the
browser was told.

---

## Clipboard preview

Renders arbitrary Markdown through the full pipeline and returns a complete viewer page.
**Nothing is written to disk.**

### Request

```http
POST /md.php HTTP/1.1
Content-Type: application/x-www-form-urlencoded

md_preview=1&content=%23+Draft%0A%0ASome+**text**.
```

| Field | Required | Notes |
|---|---|---|
| `md_preview` | yes | Any non-empty value; tested with `!empty()` |
| `content` | yes | The Markdown source |

### Responses

| Condition | Status | Body |
|---|---|---|
| `DISABLE_CLIPBOARD = true` | **403** | `Clipboard preview is disabled by server configuration.` |
| `content` missing, not a string, or blank after `trim()` | **400** | `Empty content.` |
| Otherwise | **200** | Full viewer page |

Content longer than **2 MB** is silently truncated (`substr($raw, 0, 2 * 1024 * 1024)`) and then
rendered — it is not rejected.

### How the preview page differs

| Aspect | Normal viewer page | Clipboard preview |
|---|---|---|
| Title | First H1 (colon-split) | `<first heading> — Preview`, or `Clipboard Preview` |
| Description | Derived from content | Fixed: `Clipboard Markdown preview` |
| First H1 in the body | **Stripped** | **Retained** |
| Heading count for the TOC | One fewer | One more — so a preview may show a TOC the saved file will not |
| Copy / download controls | Present per the toggles | Absent — there is no file behind it |
| Save to File bar | — | Shown when `DISABLE_SAVE_CLIPBOARD_TO_FILE = false`, otherwise the badge `Clipboard Preview — saving disabled by server` |

### Client-side behaviour

`js/md/upload.js` and the browser UI keep the pasted source in **`sessionStorage`** while the
preview is open, so a reload does not lose it. Nothing is persisted beyond the tab session.

### Try it

```bash
curl -s -X POST 'http://localhost:8080/md.php' \
     --data-urlencode 'md_preview=1' \
     --data-urlencode 'content=# Draft title

A **preview** with a list:

- one
- two' \
     -o preview.html -w 'HTTP %{http_code}, %{size_download} bytes\n'
```

```text
HTTP 200, 46812 bytes
```

```bash
grep -o '<title>[^<]*</title>' preview.html
```

```text
<title>Draft title — Preview</title>
```

> [!WARNING]
> This endpoint lets **any anonymous visitor render arbitrary text in your page's origin**, and
> the renderer passes raw HTML through unescaped. It is a reflected-XSS primitive. On any host
> reachable by people you do not trust, set `DISABLE_CLIPBOARD = true` and rate-limit
> `POST /md.php` at the edge. See [[Security Hardening Guide]].

> [!TIP]
> On `localhost` the preview is the fastest authoring loop there is: paste, render, inspect the
> real output, iterate — no file writes, no cache to defeat. See [[Authoring Guide]].

---

## Save to File

Writes the clipboard preview's content to a `.md` file. Enabled by setting
`DISABLE_SAVE_CLIPBOARD_TO_FILE = false`.

### Request

```http
POST /updater.php?action=save_clipboard HTTP/1.1
Content-Type: application/x-www-form-urlencoded

content=%23+Saved&filename=notes.md&dir=docs
```

| Field | Required | Notes |
|---|---|---|
| `content` | yes | Markdown source; empty → 400; over 2 MB → 400 |
| `filename` | yes | Must end in `.md`; validated as below |
| `dir` | no | Directory below the browse root; validated as below |

### Responses

| Condition | Status | Body |
|---|---|---|
| `DISABLE_SAVE_CLIPBOARD_TO_FILE = true` | **403** | `{"error":"Save to File is disabled by server configuration (DISABLE_SAVE_CLIPBOARD_TO_FILE=true in .md.ini)."}` |
| `content` empty | **400** | `{"error":"Empty content."}` |
| `content` over 2 MB | **400** | `{"error":"Content too large (max 2 MB)."}` |
| Filename not `.md` | **400** | `{"error":"Only .md filenames are allowed."}` |
| Filename forbidden characters | **400** | `{"error":"Filename contains forbidden characters."}` |
| Filename over 200 chars | **400** | `{"error":"Filename too long (max 200 chars)."` |
| `dir` invalid | **400** | `{"error":"Invalid dir parameter."}` |
| Write failed | **500** | `{"error":"Could not write file. Check directory permissions."}` |
| Success | **200** | `{"success":true,"filename":"notes.md","path":"docs\/notes.md"}` |

> [!IMPORTANT]
> **Save to File overwrites without making a backup.** It writes with
> `file_put_contents($dest, $content, LOCK_EX)` — atomic enough against concurrent writers, but
> an existing file at that path is simply replaced. Upload behaves differently: it renames the
> existing file to `<name>.bak.Ymd-His` first. If you rely on Save to File, back up the browse
> root yourself.

Verified:

```bash
curl -s -X POST 'http://localhost:8080/updater.php?action=save_clipboard' \
     --data-urlencode 'content=# Saved from clipboard' \
     --data-urlencode 'filename=notes.md'
```

```text
{"error":"Save to File is disabled by server configuration (DISABLE_SAVE_CLIPBOARD_TO_FILE=true in .md.ini)."}
```

---

## Upload .md

A multipart file upload, driven from the **Upload .md** button in the file browser. Enabled by
setting `DISABLE_UPLOAD = false`.

### Request

```http
POST /updater.php?action=upload_md HTTP/1.1
Content-Type: multipart/form-data; boundary=----X

------X
Content-Disposition: form-data; name="md_file"; filename="guide.md"
Content-Type: text/markdown

# Guide
------X
Content-Disposition: form-data; name="dir"

docs
------X--
```

> [!IMPORTANT]
> The file field is named **`md_file`**, not `file`. Sending any other name answers
> `400 {"error":"No file received."}` even when a file was attached. The client
> (`js/md/upload.js`) appends `fd.append('md_file', file, file.name)`.

### Processing order

```mermaid
flowchart TD
    A["POST action=upload_md"] --> B["Re-read .md.ini<br/>next to md.php"]
    B --> C["requestDirSegments()<br/>validate 'dir'"]
    C --> D["effectiveFlags(baseIni, root, segments)"]
    D --> E{"DISABLE_UPLOAD for<br/>that directory ?"}
    E -- yes --> F["403 'File upload is disabled…'"]
    E -- no --> G{"$_FILES['md_file'] present ?"}
    G -- no --> H["400 'No file received.'"]
    G -- yes --> I{"upload error code<br/>== UPLOAD_ERR_OK ?"}
    I -- no --> J["500 + mapped PHP upload error"]
    I -- yes --> K["basename(name)"]
    K --> L{"Ends with .md ?"}
    L -- no --> M["400 'Only .md files are allowed.'"]
    L -- yes --> N{"Forbidden chars,<br/>traversal, leading dot ?"}
    N -- yes --> O["400 'Filename contains forbidden<br/>characters or patterns.'"]
    N -- no --> P{"Length > 200 ?"}
    P -- yes --> Q["400 'Filename too long (max 200 chars).'"]
    P -- no --> R{"Size > 2 MB ?"}
    R -- yes --> S["400 'File too large (max 2 MB).'"]
    R -- no --> T["Resolve destination:<br/>dir → BROWSE_DIR → uploads.md/"]
    T --> U{"Target exists ?"}
    U -- yes --> V["rename to &lt;name&gt;.bak.Ymd-His"]
    U -- no --> W
    V --> W["move_uploaded_file()"]
    W -- fail --> X["500 'Could not save the file.<br/>Check directory permissions.'"]
    W -- ok --> Y["200 {success, filename, path}"]
```

### PHP upload error mapping

When `$_FILES['md_file']['error']` is not `UPLOAD_ERR_OK`, the response is **500** with the
mapped message:

| Constant | Message |
|---|---|
| `UPLOAD_ERR_INI_SIZE` | `File exceeds upload_max_filesize.` |
| `UPLOAD_ERR_FORM_SIZE` | `File exceeds MAX_FILE_SIZE.` |
| `UPLOAD_ERR_PARTIAL` | `File was only partially uploaded.` |
| `UPLOAD_ERR_NO_FILE` | `No file was uploaded.` |
| `UPLOAD_ERR_NO_TMP_DIR` | `Missing temporary folder.` |
| `UPLOAD_ERR_CANT_WRITE` | `Failed to write to disk.` |
| `UPLOAD_ERR_EXTENSION` | `Upload stopped by extension.` |
| anything else | `Upload error <code>` |

> [!NOTE]
> `UPLOAD_ERR_INI_SIZE` is decided by PHP **before** your code runs, using `upload_max_filesize`
> and `post_max_size`. The application's own 2 MB cap only applies to files PHP accepted. Set
> both to match:
> ```ini
> upload_max_filesize = 2M
> post_max_size = 3M
> ```

### Verified behaviour

```bash
up() { curl -s -X POST 'http://localhost:8080/updater.php?action=upload_md' \
         -F "md_file=@$1;filename=$2" ${3:+-F "dir=$3"}; echo; }

printf '# Ok\n' > /tmp/ok.md
printf '<?php echo 1;' > /tmp/bad.php

up /tmp/ok.md   ok.md
up /tmp/bad.php bad.php
up /tmp/ok.md   .hidden.md
up /tmp/ok.md   ok.md docs
up /tmp/ok.md   esc.md ../../etc
```

```text
{"success":true,"filename":"ok.md","path":"uploads.md\/ok.md"}
{"error":"Only .md files are allowed."}
{"error":"Filename contains forbidden characters or patterns."}
{"success":true,"filename":"ok.md","path":"docs\/ok.md"}
{"error":"Invalid dir parameter."}
```

---

## Where files are written

Destination resolution is identical for upload and Save to File:

```mermaid
flowchart TD
    A["Request"] --> B{"'dir' parameter<br/>present and valid ?"}
    B -- yes --> C["dirInRoot(ini, segments)<br/>the directory being viewed<br/>(created if missing)"]
    B -- no --> D["destinationDir(ini)"]
    D --> E{"BROWSE_DIR set<br/>and resolvable ?"}
    E -- yes --> F["BROWSE_DIR"]
    E -- no --> G["uploads.md/ next to md.php<br/>(created if missing)"]
```

| Configuration | Destination |
|---|---|
| `dir=docs` supplied | `<browse root>/docs/` |
| No `dir`, `BROWSE_DIR = /var/www/markdown` | `/var/www/markdown/` |
| No `dir`, no `BROWSE_DIR` | `<install dir>/uploads.md/` |

The client supplies `dir` automatically: since v2.9.0, `upload.js` appends
`MDV_CONFIG.currentDir` whenever it is a non-empty string, so an upload made while viewing a
subdirectory lands **in that subdirectory**, and that directory's own `.md.ini` decides whether
the action is allowed. An unknown directory keeps the previous request shape (no `dir`).

The success response reports the path relative to the install:

```json
{"success": true, "filename": "guide.md", "path": "docs/guide.md"}
```

`uploads.md/` and any missing target directory are created on demand. Directories are created
`0755`.

> [!TIP]
> If you want uploads to land somewhere predictable and away from the application, set
> `BROWSE_DIR`. If you want them isolated from your published documents, do **not** set
> `BROWSE_DIR` and let them accumulate in `uploads.md/` — which the file browser also lists, so
> they are immediately visible.

---

## Filename validation

Upload and Save to File apply the same rules. `basename()` runs **first**, which strips any
directory component a browser or attacker may have included.

| Rule | Check | Response |
|---|---|---|
| Basename only | `basename((string)$raw)` applied before any check | traversal is silently removed |
| Extension | must match `/\.md$/i` | 400 |
| Extension normalisation | `preg_replace('/\.md$/i', '.md', …)` | `.MD` → `.md` |
| No path separators | `str_contains($raw, '/')` or `'\\'` | 400 |
| No traversal | `str_contains($raw, '..')` | 400 |
| No NUL | `str_contains($raw, "\x00")` | 400 |
| No control or shell-special characters | `preg_match('/[\x00-\x1f<>:"\|?*]/', $raw)` | 400 |
| No leading dot | `preg_match('/^\./', $raw)` | 400 |
| Length | `> 200` characters | 400 |
| Size (upload) | `> 2 * 1024 * 1024` bytes | 400 |
| Size (save) | `strlen($content) > 2 MB` | 400 |

Verified matrix:

| Filename sent | Outcome | Why |
|---|---|---|
| `ok.md` | 200, written | valid |
| `OK.MD` | 200, written as `OK.md` | extension normalised |
| `with space.md` | 200, written | space is allowed |
| `док.md` | 200, written | Unicode allowed; JSON-escaped in the response |
| `bad.php` | 400 | wrong extension |
| `.hidden.md` | 400 | leading dot |
| `na<me>.md` | 400 | `<` and `>` forbidden |
| `a"b.md`, `a\|b.md`, `a?b.md`, `a*b.md`, `a:b.md` | 400 | forbidden characters |
| 201 characters + `.md` | 400 | too long |
| `../evil.md` | **200**, written as `evil.md` | `basename()` removed the traversal before the `..` check ran |
| `a/b.md` | **200**, written as `b.md` | same |

> [!NOTE]
> The `../evil.md` → `evil.md` result is **safe**, not a bypass: `basename()` runs first, so by
> the time the `str_contains($raw, '..')` check executes there is no path left to traverse. The
> file lands in the intended destination directory under its base name. The `..` check is a
> second line of defence behind the first, not the first.

### Existing files

| Action | Behaviour when the target exists |
|---|---|
| **Upload** | Renamed to `<name>.bak.Ymd-His`, then the new file is written |
| **Save to File** | **Overwritten** with `LOCK_EX`; no backup |

```bash
ls -la uploads.md/
```

```text
-rw-r--r-- 1 www-data www-data  24 Oct 16 09:41 ok.md
-rw-r--r-- 1 www-data www-data  18 Oct 16 09:40 ok.md.bak.20261016-094012
```

> [!TIP]
> The `.bak.Ymd-His` files are **not** `.md` files, so the file browser does not list them and
> `?file=` will not serve them. They are invisible in the UI — remember to prune them, and
> remember they exist if you are auditing what an uploader can leave behind.

---

## The `dir` parameter and per-directory flags

`dir` names a directory below the browse root. It is validated by `requestDirSegments()` with
the same rules as the path validator, then `effectiveFlags()` walks the `.md.ini` chain from the
browse root down to it.

| `dir` value | Result |
|---|---|
| absent | The browse root governs; destination is `BROWSE_DIR` or `uploads.md/` |
| `docs` | `<browse root>/docs/`; that directory's `.md.ini` governs |
| `docs/sub` | `<browse root>/docs/sub/`; the deepest `.md.ini` wins |
| `../../etc` | **400** `Invalid dir parameter.` |
| `/tmp` | **400** `Invalid dir parameter.` |
| `a\0b` | **400** — NUL rejected before anything is read |
| deeper than 3 segments | **400** — `MDV_DIR_MAX_DEPTH` |

Guarantees enforced by the code:

- A directory is used only when its `realpath()` is inside `realpath(BROWSE_DIR)`. A path that
  climbs out with `..` is refused **before anything is read or written**.
- Only `DISABLE_UPLOAD`, `DISABLE_CLIPBOARD` and `DISABLE_SAVE_CLIPBOARD_TO_FILE` are read from
  a directory `.md.ini`. Install-level keys found there are ignored and logged.
- A missing target directory is created.

This is what makes a **contribution inbox** possible: one subdirectory where visitors may drop
documents, while the rest of the tree stays read-only.

```ini
; share/public/.md.ini
DISABLE_UPLOAD                 = false
DISABLE_SAVE_CLIPBOARD_TO_FILE = false
```

```ini
; .md.ini next to md.php — everything else stays locked
DISABLE_UPLOAD                 = true
DISABLE_SAVE_CLIPBOARD_TO_FILE = true
DISABLE_CLIPBOARD              = true
ALLOW_UPDATE                   = false
ALLOW_RESTORE                  = false
```

> [!CAUTION]
> A directory that anonymous visitors can write to is a directory where anyone can plant a
> stored-XSS document, because the renderer passes raw HTML through. Only open a contribution
> inbox behind authentication, on an isolated origin, with the documents reviewed before they
> are linked from anywhere. See [[Security Hardening Guide]].

---

## Driving the endpoints from a script

### Upload

```bash
curl -s -X POST 'https://docs.example.com/updater.php?action=upload_md' \
     -F 'md_file=@./guide.md;type=text/markdown' \
     -F 'dir=docs' | python3 -m json.tool
```

```json
{
    "success": true,
    "filename": "guide.md",
    "path": "docs/guide.md"
}
```

### Save to File

```bash
curl -s -X POST 'https://docs.example.com/updater.php?action=save_clipboard' \
     --data-urlencode 'content=# Generated

Written by a script.' \
     --data-urlencode 'filename=generated.md' \
     --data-urlencode 'dir=reports' | python3 -m json.tool
```

### Clipboard preview

```bash
curl -s -X POST 'https://docs.example.com/md.php' \
     --data-urlencode 'md_preview=1' \
     --data-urlencode "content=$(cat draft.md)" \
     -o preview.html -w 'HTTP %{http_code} %{size_download}B\n'
```

### A publishing helper

```bash
#!/usr/bin/env bash
# publish.sh <file.md> [dir]  — upload a document and report the resulting URL
set -euo pipefail
BASE=${BASE:-https://docs.example.com}
SRC=$1; DIR=${2:-}

[[ -f $SRC ]] || { echo "no such file: $SRC" >&2; exit 1; }
[[ $(stat -c%s "$SRC") -le 2097152 ]] || { echo "over 2 MB" >&2; exit 1; }

args=(-F "md_file=@$SRC;type=text/markdown")
[[ -n $DIR ]] && args+=(-F "dir=$DIR")

resp=$(curl -fsS -X POST "$BASE/updater.php?action=upload_md" "${args[@]}")
path=$(printf '%s' "$resp" | python3 -c 'import json,sys; print(json.load(sys.stdin).get("path",""))')

if [[ -n $path ]]; then
  echo "uploaded: $BASE/md.php?file=$path"
else
  echo "FAILED: $resp" >&2; exit 1
fi
```

```bash
BASE=https://docs.example.com ./publish.sh guide.md docs
```

```text
uploaded: https://docs.example.com/md.php?file=docs/guide.md
```

> [!NOTE]
> These endpoints are subject to the same-origin guard: a request carrying an `Origin` header
> that names a different host is answered **403** before anything is read or written. `curl`
> sends no `Origin`, so it is unaffected. A browser page on another site cannot call them.

---

## Security considerations

### What is genuinely enforced

- `.md` is the **only** writable extension, so uploaded content can never become executable
  server-side code.
- `basename()` plus separator, traversal and control-character rejection make the filename
  unusable as a path.
- The 2 MB cap and 200-character name cap bound resource use.
- `move_uploaded_file()` is used for uploads, so a request cannot point the handler at an
  arbitrary local file.
- The `dir` parameter cannot escape the browse root.
- Per-directory `.md.ini` can only relax or tighten the three `DISABLE_*` flags — never grant
  update, restore or API access.
- Every flag is checked server-side on every request, independently of what the page told the
  browser.
- Cross-site requests are refused.

### What is not

> [!CAUTION]
> **Uploaded content is rendered without sanitisation.** Raw HTML in a `.md` file passes through
> to the page verbatim, so an enabled upload feature is a stored-XSS vector against every later
> reader of that document. There is no content scanning, no allowlist, no virus check and no
> moderation queue.

| Residual risk | Mitigation |
|---|---|
| Stored XSS via an uploaded document | Keep `DISABLE_UPLOAD = true`; if you must enable it, require authentication, isolate the origin, sanitise at the edge |
| Anonymous content injection | Same |
| Disk exhaustion by repeated uploads | Rate-limit `POST /updater.php`; cap the directory size; prune `.bak.*` files |
| Overwriting a published document | Upload keeps a `.bak`; Save to File does **not** — prefer upload for anything that matters |
| Filename collision attacks | Leading-dot and control-character rejection; but a valid name still overwrites — check before publishing |
| Uploading a document that phishes readers | Content moderation is entirely your responsibility |

### Recommended posture

| Deployment | `DISABLE_UPLOAD` | `DISABLE_CLIPBOARD` | `DISABLE_SAVE_CLIPBOARD_TO_FILE` |
|---|---|---|---|
| Public documentation | `true` | `true` | `true` |
| Internal docs, no auth | `true` | `true` | `true` |
| Internal docs behind SSO, trusted team | `false` | `false` | `false` |
| Public docs with a moderated contribution inbox | `false` **in one subdirectory only** | `true` | `false` in that subdirectory only |
| Internet-facing with anonymous uploads | **never** | — | — |

```bash
# Confirm the write paths are closed
for a in upload_md save_clipboard; do
  printf '%-18s %s\n' "$a" "$(curl -s -o /dev/null -w '%{http_code}' -X POST "https://docs.example.com/updater.php?action=$a")"
done
printf '%-18s %s\n' "md_preview" "$(curl -s -o /dev/null -w '%{http_code}' -X POST https://docs.example.com/md.php -d 'md_preview=1&content=x')"
```

```text
upload_md          403
save_clipboard     403
md_preview         200
```

`md_preview` returning 200 is expected — `DISABLE_CLIPBOARD` defaults to `false`. Set it to
`true` on a public host if you do not want an anonymous render endpoint.

---

## Troubleshooting these features

| Symptom | Cause | Fix |
|---|---|---|
| `403 {"error":"File upload is disabled…"}` | `DISABLE_UPLOAD = true` | Intended default. Set to `false` only where the audience is trusted |
| `403 {"error":"Save to File is disabled…"}` | `DISABLE_SAVE_CLIPBOARD_TO_FILE = true` | Same |
| `403 Clipboard preview is disabled…` | `DISABLE_CLIPBOARD = true` | Same |
| `400 {"error":"No file received."}` | The multipart field is not named `md_file` | Rename the field |
| `400 Only .md files are allowed.` | Wrong extension | Upload a `.md` |
| `400 Filename contains forbidden characters…` | Leading dot, or one of `< > : " \| ? *`, or a control character | Rename |
| `400 Filename too long (max 200 chars).` | Name over 200 characters | Shorten |
| `400 File too large (max 2 MB).` | Payload over the app's cap | Split the document |
| `500 File exceeds upload_max_filesize.` | PHP rejected it before the app saw it | Raise `upload_max_filesize` and `post_max_size` |
| `500 Missing temporary folder.` | `upload_tmp_dir` missing or unwritable | Create it; check `open_basedir` |
| `500 Could not save the file. Check directory permissions.` | Web user cannot write the destination | Fix ownership of `uploads.md/` or `BROWSE_DIR` |
| `400 Invalid dir parameter.` | `dir` had traversal, was absolute, too deep, or contained a NUL | Use a plain relative path within 3 levels |
| Upload succeeds but the file does not appear in the browser | It landed in a directory deeper than `MAX_SCAN_DEPTH`, or in a dot-directory | Move it up; dot-directories are skipped |
| Upload lands in the wrong directory | `BROWSE_DIR` is set, or the client sent `dir` | Check `MDV_CONFIG.currentDir` in the page source and `.md.ini` |
| Button is visible but the request 403s | A per-directory `.md.ini` disables it for that directory | Check the `.md.ini` chain from the browse root down |
| Button is missing although the flag is `false` | The page was rendered before the flag changed, or `MDV_CONFIG` is cached | Hard-reload; `MDV_CONFIG` is emitted per request |
| Upload works from `curl` but not the browser | The same-origin guard rejected a cross-site `Origin` | Serve the page and the endpoint from the same origin |

---

## See also

- [[Configuration Reference]] — the three `DISABLE_*` flags and per-directory overrides
- [[File Browser and Routing]] — where the buttons live, and the clipboard preview page shape
- [[Security Hardening Guide]] — why uploads are the stored-XSS path, and how to contain it
- [[Authoring Guide]] — previewing documents while you write
- [[Machine API]] — the other `updater.php` interface, and its different credential
- [[Architecture]] — `doUploadMd()`, `doSaveClipboard()`, `destinationDir()` and `dirInRoot()`
- [[Troubleshooting]] — the same failures in site-wide symptom order
