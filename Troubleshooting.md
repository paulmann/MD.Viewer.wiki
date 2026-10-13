# Troubleshooting

Symptom-driven fixes for MD.Viewer. Every HTTP status code and error message quoted here was
produced by the code or observed by running it. Start with the [quick diagnosis](#quick-diagnosis)
if you do not know where to look.

## Contents

- [Quick diagnosis](#quick-diagnosis)
- [Installation and startup](#installation-and-startup)
- [Configuration](#configuration)
- [Page rendering](#page-rendering)
- [Document content](#document-content)
- [File browser and routing](#file-browser-and-routing)
- [Upload and clipboard](#upload-and-clipboard)
- [Updater and machine API](#updater-and-machine-api)
- [Performance](#performance)
- [Security-related symptoms](#security-related-symptoms)
- [HTTP status code reference](#http-status-code-reference)
- [Error message reference](#error-message-reference)
- [Log messages](#log-messages)
- [Getting help](#getting-help)
- [See also](#see-also)

---

## Quick diagnosis

Run this once and most problems identify themselves.

```bash
DIR=/var/www/html/docs          # your install directory
BASE=http://localhost:8080      # your base URL

echo "== 1. PHP =="
php -v | head -1
php -m | tr '\n' ' ' | grep -oE 'mbstring|curl' | tr '\n' ' '; echo

echo "== 2. Files present =="
cd "$DIR" && for f in md.php updater.php css/md/md.css css/md/settings.css \
  css/md/tooltips.css js/md/md.js js/md/settings.js js/md/tooltips.js js/md/upload.js; do
  [[ -f $f ]] && echo "  ok      $f" || echo "  MISSING $f"
done

echo "== 3. Versions =="
for f in md.php updater.php; do
  printf '  %-14s %s\n' "$f" "$(grep -m1 -oP '(?<=\* Version: )\S+' "$f" 2>/dev/null)"
done

echo "== 4. .md.ini =="
[[ -f .md.ini ]] && echo "  exists, $(stat -c '%A %U:%G' .md.ini)" || echo "  MISSING (web user cannot write here?)"
php -r 'var_dump(parse_ini_file(".md.ini", false, INI_SCANNER_TYPED));' 2>&1 | head -12

echo "== 5. Writability =="
for p in . md.backup uploads.md; do
  [[ -e $p ]] && { test -w "$p" && echo "  writable    $p" || echo "  NOT writable $p"; }
done

echo "== 6. HTTP =="
for u in "/md.php" "/.md.ini" "/updater.php?update=true"; do
  printf '  %-30s %s\n' "$u" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE$u")"
done

echo "== 7. Traversal refused? =="
curl -s "$BASE/md.php?file=../../../etc/passwd" | grep -qo 'Access denied or file not found' \
  && echo "  yes" || echo "  NO — investigate"

echo "== 8. Assets =="
for a in css/md/md.css js/md/md.js; do
  printf '  %-22s %s\n' "$a" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE/$a")"
done
```

Expected on a healthy install:

```text
== 1. PHP ==
PHP 8.3.14 (cli) (built: Oct  1 2026 08:22:31) (NTS)
mbstring curl
== 2. Files present ==
  ok      md.php
  …
== 3. Versions ==
  md.php         2.18.0
  updater.php    3.14.0
== 4. .md.ini ==
  exists, -rw-r----- www-data:www-data
array(7) { … }
== 5. Writability ==
  writable    .
== 6. HTTP ==
  /md.php                        200
  /.md.ini                       404
  /updater.php?update=true       403
== 7. Traversal refused? ==
  yes
== 8. Assets ==
  css/md/md.css          200
  js/md/md.js            200
```

Anything else — find the matching section below.

---

## Installation and startup

### Blank page or HTTP 500 on every request

**Most likely:** a missing PHP extension, or `display_errors` on with a fatal.

```bash
php -l md.php && php -l updater.php
tail -50 /var/log/php/*error*.log /var/log/apache2/error.log /var/log/nginx/error.log 2>/dev/null
```

```text
No syntax errors detected in md.php
```

| Cause | Fix |
|---|---|
| `mbstring` not loaded | `apt install php8.3-mbstring`, then reload PHP-FPM |
| PHP older than 8.3 | Upgrade. The requirement is **not enforced at runtime**, so you get a parse or behaviour error instead of a clear message |
| `open_basedir` excludes the install directory | Add it, plus the browse root and a temp dir |
| Permissions deny reading `md.php` | `chmod 0644`, `chown root:www-data` |
| A broken `.md.ini` | It degrades to defaults rather than failing — but `parse_ini_file` warnings can surface if `display_errors` is on |

### HTTP 404 for `md.php` itself

The script is not where the server thinks it is, or PHP is not wired up.

```bash
curl -sI http://localhost:8080/md.php | head -1
ls -la /var/www/html/docs/md.php
```

| Cause | Fix |
|---|---|
| Wrong document root | Point `root`/`DocumentRoot` at the install directory |
| PHP handler not registered | Apache: `a2enmod proxy_fcgi` + `SetHandler`; Nginx: the `location ~ \.php$` block; IIS: the FastCGI handler |
| `try_files` swallowing `.php` | Nginx: ensure the `location ~ \.php$` block precedes a catch-all |
| `.htaccess` `Require all denied` too broad | A `<FilesMatch "^\.">` rule must not match `md.php` — it matches names starting with a dot only |

### Styles and scripts missing; the page is unstyled HTML

```bash
for a in css/md/md.css css/md/settings.css css/md/tooltips.css \
         js/md/md.js js/md/settings.js js/md/tooltips.js js/md/upload.js; do
  printf '%-28s %s\n' "$a" "$(curl -s -o /dev/null -w '%{http_code}' "http://localhost:8080/$a")"
done
```

Any `404` means the directory was not copied. The paths are `css/md/` and `js/md/` — note the
`md/` subdirectory; assets were relocated from `assets/js` and `assets/css` in v3.9.0, so an old
layout will not work.

### The page renders but the browser console shows Tailwind or font errors

The reader's browser has no internet access. The page references `cdn.tailwindcss.com` and
`fonts.googleapis.com`. Self-host them — see [[Performance and Caching]].

### `.md.ini` never appears

The web-server user cannot write to the install directory. The application still runs (every key
falls back to its compiled default), which is why this is easy to miss.

```bash
ls -la /var/www/html/docs/.md.ini
sudo -u www-data touch /var/www/html/docs/.md.ini.probe && echo "write ok" && rm /var/www/html/docs/.md.ini.probe
```

```bash
sudo chown www-data:www-data /var/www/html/docs
sudo chmod 0755 /var/www/html/docs
```

> [!NOTE]
> `API_KEY` is written **only by `updater.php`**. If you have only ever requested `md.php`, the
> file exists but has no key. Request `updater.php` once.

---

## Configuration

### I edited `.md.ini` and nothing changed

| Cause | Check | Fix |
|---|---|---|
| Typo in the key name | `php -r 'var_dump(parse_ini_file(".md.ini",false,INI_SCANNER_TYPED));'` | Keys are case-sensitive as written; use the exact names from [[Configuration Reference]] |
| Value not a recognised boolean | Same command — is it `bool(true)`? | Use `true`/`false`, `on`/`off`, `yes`/`no`, `1`/`0` |
| You edited the wrong `.md.ini` | `find / -name '.md.ini' 2>/dev/null` | The one next to `md.php`. `updater.php` reads the one next to itself (v3.10.1) |
| A per-directory file overrides it | `find "$BROWSE_ROOT" -name '.md.ini'` | A deeper file wins for the three `DISABLE_*` keys |
| OPcache is stale | — | `sudo systemctl reload php8.3-fpm` |
| You are looking at a cached page | `curl -sI` for `X-Cache-Status` | Purge the proxy cache |

### A flag seems to be ignored

The three `DISABLE_*` flags are **per-directory**. In viewer mode the document's directory
governs; in browser mode the browse root governs.

```bash
find /var/www/markdown -name '.md.ini' -print -exec cat {} \;
```

Remember: `BROWSE_DIR`, `API_KEY`, `ALLOW_UPDATE`, `ALLOW_RESTORE` and
`ALLOW_CREATE_INDEX_PHP_LINK` are **ignored** in a directory file and each occurrence is written
to the PHP error log. If you put `ALLOW_UPDATE = true` in a subdirectory's `.md.ini`, it does
nothing — and the log says so.

### `BROWSE_DIR` seems to have no effect

```bash
grep -n 'BROWSE_DIR' /var/log/php/*error*.log | tail -5
```

```text
[MarkdownViewer] .md.ini BROWSE_DIR "/var/www/md" cannot be resolved to a readable directory; falling back to /var/www/html/docs
```

| Cause | Fix |
|---|---|
| The path does not exist | Create it |
| The web user cannot read it | `chmod 0755`, and check every parent directory's execute bit |
| It is a relative path resolving against the wrong base | Resolution order is: absolute as-is → `DOCUMENT_ROOT + value` → `__DIR__ + value`. Use an absolute path to be certain |
| Value over 255 bytes or containing a NUL | Shorten it; the log will say `ignored: value is too long or contains a null byte` |
| `key[]` array syntax in the INI | The code guards against it and treats the value as empty |

---

## Page rendering

### The table of contents is missing

> [!IMPORTANT]
> `renderTOC()` returns an empty string when **fewer than two headings** were collected — and
> collection happens *after* the first H1 is stripped from the body. A document needs at least
> two headings in addition to its H1.

```bash
grep -c '^#\{1,6\} ' md.md
```

| Heading count in the source | TOC? |
|---|---|
| 1 (just the H1) | no |
| 2 (H1 + one H2) | **no** |
| 3 or more | yes |

Also check `AUTO_TOC`: a cookie (`mdv_feat_AUTO_TOC=0`), a hard lock in `.md.ini`, or the
Settings panel switch.

```bash
grep -i 'AUTO_TOC' .md.ini
curl -s -H 'Cookie: mdv_feat_AUTO_TOC=1' "$BASE/md.php" | grep -c 'class="toc'
```

### Headings are not numbered

`AUTO_NUMBERING` is off, **or** the heading already carries manual numbering, which
`hasManualNumbering()` detects and respects. Recognised manual forms include `1. Title`,
`2) Title`, `3: Title`, `2 Title`, `1.1 Sub`, `10.2.3. Deep`, `I. Intro`, `XIV. Chapter`.

Not recognised (so these *will* get an automatic prefix): `2024 year`, `101 Title`, `3D`, `5G`,
`4K`, `№1 Title`, `Chapter 1`, `Civic duty`.

### The title looks wrong

`SPLIT_TITLE_BY_COLON` splits the first H1 at the **first colon**: before → title, after →
description and hero paragraph.

```markdown
# MD.Viewer: Configuration Reference
```

gives `<title>MD.Viewer</title>`. If your title legitimately contains a colon, either restructure
it or hard-lock the toggle off:

```ini
SPLIT_TITLE_BY_COLON = false
```

### The first heading appears twice — or not at all

In **viewer mode** the first H1 is stripped from the body and re-rendered as the hero title, so it
appears once, at the top. In **clipboard preview mode** it is retained, so a preview shows it in
the body *and* in the hero. That difference is by design.

### The whole page looks like unstyled HTML

Assets 404 (see above), or the Tailwind CDN is unreachable. Check the Network tab for
`cdn.tailwindcss.com`.

### `<html lang="ru">` on an English site

Hard-coded in the template. Patch it if it matters for your accessibility or SEO:

```bash
sed -i 's#<html lang="ru">#<html lang="en">#' md.php
grep -n '<html lang' md.php
```

```text
3597:<html lang="en">
```

> [!WARNING]
> `md.php` is a tracked file — a `force` update reverts this. Keep it as a patch script.

---

## Document content

### Nested lists render as literal text

**Expected.** Nested lists are not supported. Indented children become a paragraph containing
`- child` as literal text.

```markdown
- top
  - child        ← renders as the text "- child"
```

Flatten the list, or express hierarchy with headings or a table. See
[[Markdown Extensions Matrix]].

### Code is not highlighted

**Expected.** No syntax highlighter is loaded anywhere in the project. Code renders as monospace
on a dark slab with a language label and a copy button. The upstream README's mention of "syntax
highlighting" among CDN requirements is inaccurate.

### `~~~` fences and indented code render as text

**Expected.** Only backtick fences are handled by the body renderer. Use ```` ``` ````.

### `&amp;` shows as the literal text `&amp;`

**Expected.** HTML entities are escaped, not decoded. Type the literal character: `&`, `©`, `—`.

### `\*emphasis\*` still renders as emphasis

**Expected.** Backslash escapes are not implemented. Use a code span: `` `*emphasis*` ``.

### A bare URL is not clickable

**Expected.** Autolink literals and `<https://…>` are not supported. Write
`[label](https://…)`.

### A setext heading's text appears twice

**Expected divergence.** `Title` followed by `---` produces `<p>Title</p>` **and**
`<h2>Title</h2>`. Use ATX headings (`## Title`).

### Glossary tooltips appear on the wrong words

The glossary heuristic is structural: **any** table with ≥2 columns and a non-empty first-column
header becomes a glossary, and every first-column value becomes a term matched across the whole
document. A table of short or numeric values produces surprising tooltips — verified: a
`| A | B |` table made the cell `1` in another table a tooltip.

| Fix | How |
|---|---|
| Give data tables an empty first header | `\|  \| B \|` — then the table is not treated as a glossary |
| Use distinctive multi-word terms | Avoid single letters and numbers |
| Put the glossary in its own document | Isolate it from data tables |
| Disable the feature | `GLOSSARY_TOOLTIPS = false` |

### Tooltips do not appear at all

Check, in order:

1. `GLOSSARY_TOOLTIPS` — cookie, `.md.ini`, panel switch.
2. The table has **at least two columns** and a **non-empty first-column header**.
3. `css/md/tooltips.css` and `js/md/tooltips.js` both return 200.
4. The term occurrence is not inside `a`, `code`, `pre`, `script`, `style`, `th` or a
   first-column cell — all suppressed by design.
5. The term is bounded by non-letter, non-number characters (Unicode-aware word boundaries).

```bash
curl -s "$BASE/md.php?file=glossary.md" | grep -c 'glossary-term'
```

`0` means the parser found no terms; a positive count with no visible bubble means the JS or CSS
did not load.

### A Mermaid diagram shows as source text

| Cause | Check |
|---|---|
| No internet access to `cdn.jsdelivr.net` | Browser console: a failed dynamic `import()` |
| The diagram has a syntax error | The element gets `mermaid-error` and `data-mermaid-error="true"`; English diagnostics are in the console |
| The info string is not `mermaid` or `mmd` | Case-insensitive, trimmed; anything else renders as an ordinary code block |
| A Content-Security-Policy blocks the CDN | Add `https://cdn.jsdelivr.net` to `script-src`, or self-host |
| The fence uses tildes | Use backticks |

```bash
curl -s "$BASE/md.php?file=diagrams.md" | grep -c 'pre class="mermaid'
```

`0` means PHP did not classify the block as Mermaid. A positive count means the server side is
correct and the problem is client-side.

> [!TIP]
> The auto-repair pass fixes several common mistakes before parsing — PlantUML-style class notes,
> literal `\n`, unclosed `<br>`, PlantUML `return`, unquoted parentheses — and records the count
> in `data-mermaid-fixes`. Inspect that attribute to see whether a repair was attempted.

### Emoji shortcodes stay literal

Only sixteen exist: `smile` `laughing` `joy` `heart` `thumbsup` `thumbsdown` `warning` `error`
`check` `x` `star` `fire` `bulb` `rocket` `link` `info`. The Settings panel tooltip's claim of
"all common GitHub-flavored emoji shortcodes" is inaccurate. Type the character for anything
else.

### The Sources list did not render

| Requirement | Detail |
|---|---|
| Heading | `Sources List`, `Sources`, `Источники` or `Список источников` — **H1 or H2 only**, optional manual-number prefix, case-insensitive |
| Entry format | `N. **Title**` on one line, then `- URL: https://…` on the next |
| Title | Must be `**bold**` |
| URL | Must start with `http://` or `https://` |
| Toggle | `AUTO_FOOTNOTES_LINKS` |

`### Sources` (H3) is not recognised. A title that is not bold does not match.

### Inline citations show as `[[1]]`

The source list did not parse (above), or the id has no entry — in which case it renders as
`<span class="source-ref source-ref-missing">`, which is visible styling rather than literal
text. If you see literal `[[1]]`, the digits-only pattern did not match: `[[1,2]]` and
`[[ 1 , 2 ]]` are valid, `[[a]]` is not.

---

## File browser and routing

### "Access denied or file not found. Path validation failed."

The `?file=` value failed one of the validator's fourteen layers. Note the response is
**HTTP 200** with the file browser page — this is deliberate non-disclosure, not a bug.

| Likely cause | Check |
|---|---|
| The file does not exist | `ls "$BROWSE_ROOT/<path>"` |
| It is deeper than 3 directories | `MAX_SCAN_DEPTH = 3`; count the slashes |
| The name contains a character outside the whitelist | Allowed: `A–Z a–z 0–9 . _ - /`, space, Unicode letters, combining marks, dashes. **Not** allowed: `%`, `?`, `*`, `:`, `"`, `'`, backticks, brackets, parentheses, `#`, `+`, `=` |
| The extension is not `.md` | Case-insensitive, but it must be `.md` |
| The path is absolute or contains `..` | Use a relative path with forward slashes |
| The name is over 255 bytes | Shorten it |
| On a version older than 2.16.0, the name has non-Latin letters or a space | **Update.** This was the exact defect v2.16.0 fixed |
| On a version older than 2.18.0, the name has an em dash | **Update.** v2.18.0 added `\p{Pd}` |

> [!TIP]
> The classic symptom of the pre-v2.16.0 whitelist is: **the file is listed in the browser table
> on the same page, and clicking it produces this message.** That is a version problem, not a
> configuration problem.

### The file is listed but cannot be opened

Same as above, and almost always the character whitelist. Confirm the version:

```bash
grep -m1 -oP '(?<=\* Version: )\S+' md.php
```

```text
2.18.0
```

Below 2.16.0, update. Otherwise compare the filename against the allowed set.

### The file browser shows no files, but the directory has `.md` files

| Cause | Check |
|---|---|
| They are deeper than 3 levels | `find "$BROWSE_ROOT" -mindepth 4 -name '*.md'` |
| They are in a dot-directory | The scanner skips `(^|[\\/])\.` in the sub-path — `.hidden/x.md` is invisible |
| They start with a dot | Same rule |
| The extension is uppercase in an odd way | `mb_strtolower` handles `.MD`, so this is not it |
| `BROWSE_DIR` points elsewhere | Check the error log for a resolution failure |
| More than 10 000 entries were scanned | The log records `reached max files limit (10000)` |
| Symlinks escaping the root | The log records `symlink escape detected` |

```bash
find /var/www/markdown -maxdepth 3 -name '*.md' -not -path '*/.*' | wc -l
```

### `404 File not found.` on a download

The raw-download branch answers **404** with `text/plain` body `File not found.` when validation
fails — unlike viewer mode, which answers 200 with a banner. Same causes as above.

Also check the request shape: it must be `GET`, `download` must be exactly the string `1`, and
`file` must be present.

### The URL redirected and lost part of the path

A GET whose `REQUEST_URI` contains `//` is **301**-redirected once to the clean path (v2.13.0).
This is intentional: it prevents a doubled slash from turning a relative link into a
protocol-relative URL. If your link generation produces `//`, fix the generator — the redirect
preserves the query string.

POST is never redirected, so a form submission is unaffected.

### `index.php` serves something unexpected

If the hard link exists, `index.php` and `md.php` are **the same inode**:

```bash
stat -c '%h %i %n' index.php md.php 2>/dev/null
```

```text
2 1234567 index.php
2 1234567 md.php
```

A link count of 2 with matching inodes means it is the app's link. `index_create` refuses with
**409** if a *regular* `index.php` exists, so a pre-existing index file is never clobbered — but
if yours was replaced, check whether it was a regular file.

---

## Upload and clipboard

### `403 {"error":"File upload is disabled by server configuration (DISABLE_UPLOAD=true in .md.ini)."}`

Working as intended. Set `DISABLE_UPLOAD = false` — and read
[[Security Hardening Guide]] first, because uploaded Markdown is rendered without sanitisation.

Remember the flag is **per-directory**: a directory `.md.ini` can disable it for that subtree
even when the base file enables it.

### `403 {"error":"Save to File is disabled…"}` / `403 Clipboard preview is disabled…`

`DISABLE_SAVE_CLIPBOARD_TO_FILE = true` (the default) and `DISABLE_CLIPBOARD = true`
respectively.

### `400 {"error":"No file received."}` on upload

The multipart field is not named **`md_file`**. Not `file`, not `upload`, not `md`. The client
sends `fd.append('md_file', file, file.name)`.

### `400 Only .md files are allowed.` / `Filename contains forbidden characters…`

| Rejected | Reason |
|---|---|
| `notes.txt`, `notes.php` | Extension must be `.md` (case-insensitive; `.MD` is normalised to `.md`) |
| `.hidden.md` | Leading dot |
| `na<me>.md`, `a"b.md`, `a\|b.md`, `a?b.md`, `a*b.md`, `a:b.md` | `< > : " \| ? *` forbidden |
| A name over 200 characters | Too long |

Accepted: spaces, Unicode letters, `../evil.md` (which `basename()` reduces to `evil.md` — safe,
because the directory component is stripped before the traversal check runs).

### `400 Invalid dir parameter.`

The `dir` value had traversal segments, was absolute, contained a NUL, or exceeded 3 segments.
Use a plain relative path inside the browse root.

### `500 Could not save the file. Check directory permissions.` / `Could not write file…`

The web user cannot write the destination.

```bash
sudo -u www-data touch /var/www/html/docs/uploads.md/probe && echo ok && rm /var/www/html/docs/uploads.md/probe
sudo mkdir -p /var/www/html/docs/uploads.md
sudo chown www-data:www-data /var/www/html/docs/uploads.md
sudo chmod 0755 /var/www/html/docs/uploads.md
```

Also check `open_basedir` includes the destination.

### `500 File exceeds upload_max_filesize.`

PHP rejected the upload before the application saw it. The app's own cap is 2 MB; match PHP to it:

```ini
upload_max_filesize = 2M
post_max_size = 3M
```

### The uploaded file vanished

It was renamed to `<name>.bak.Ymd-His` when a file of that name already existed — and the `.bak`
file is not listed by the browser, because it is not a `.md`. Check:

```bash
ls -la /var/www/html/docs/uploads.md/
```

Note that **Save to File does not make a backup** — it overwrites. Only Upload does.

### The upload button is missing although `DISABLE_UPLOAD = false`

| Cause | Check |
|---|---|
| The page was rendered before you changed the flag | `MDV_CONFIG` is emitted per request — hard-reload |
| A per-directory `.md.ini` disables it | `MDV_CONFIG.disableUpload` in the page source tells you the effective value |
| You are in viewer mode, not browser mode | The buttons live in the **file browser** only |

```bash
curl -s "$BASE/md.php" | grep -o 'window.MDV_CONFIG = {[^}]*}' | tail -1 | tr ',' '\n' | grep -i disable
```

```text
"disableUpload":false
"disableClipboard":false
"disableSaveClipboardToFile":true
```

### Upload works from `curl` but not from the browser

The same-origin guard (v3.11.0) rejects a request whose `Origin` — and for mutating actions also
whose `Referer` — names a different host, with **403**. Serve the page and the endpoint from the
same origin. `curl` sends no `Origin`, which is why it works.

---

## Updater and machine API

### `403` on `?update=true`

`ALLOW_UPDATE = false` — the default. The 403 body is an HTML page whose heading reads **Access
denied** (its `<title>` is `MD.Viewer Updater`). Enable
it only on hosts you control, and disable it again afterwards. See [[Security Hardening Guide]].

### `403` on `?restore=latest`

`ALLOW_RESTORE = false`. Same reasoning.

### `403 {"ok":false,"error":"unauthorized"}` from the API

Wrong or missing `API_KEY`. A wrong key and an absent key produce the **identical** response by
design, so the endpoint cannot be used to probe.

```bash
grep -o 'mdv_[0-9a-f]*' /var/www/html/docs/.md.ini
```

### `403 {"ok":false,"error":"api_key_unavailable"}`

No `API_KEY` line in `.md.ini`. `md.php` does not create one — request `updater.php` once, or add
the key manually.

### `405 {"error":"method_not_allowed","detail":"install requires POST (dry_run included)"}`

`install` was sent as GET. Even a dry run requires POST.

### `400 {"error":"unknown_action","allowed":["status","conflicts","install"]}`

The action name is not one of the three. It is lower-cased and trimmed before matching, so case
is not the issue.

### The API returned 200 but the install did not happen

> [!IMPORTANT]
> **HTTP 200 does not mean success.** A completed `install` in which files failed still answers
> 200 with `ok: false` in the body. Check `ok`, then `errors[]`, then per-file `status`.

```bash
curl -s -X POST -H "X-API-Key: $KEY" "$BASE/updater.php?action=install&format=json" \
 | python3 -c '
import json,sys
d=json.load(sys.stdin)
print("ok:",d["ok"])
for e in d.get("errors",[]): print("  ERROR",e["path"],e["error"])
for f in d.get("files",[]):
    if f["status"] not in ("current","updated","created","force-updated","present"):
        print("  ",f["path"],f["status"],f.get("decision",""))
'
```

### `Existing <file> is not an MD.Viewer file — skipped (force to overwrite)`

The pre-write guard: the file at that tracked path lacks a ` * Version: X.Y.Z` marker in its
first 1000 bytes. This protects your own files from being clobbered. Use `force=1` only if you
are certain.

### `Target path <name> is a directory — skipped`

A directory sits where a tracked file belongs. Remove or rename it.

### `The cURL extension is required.`

`curl` is not loaded. `RawFileUpdater`'s constructor throws this.

```bash
php -m | grep -i curl || sudo apt install -y php8.3-curl
```

### `cURL error: …` during an update

No outbound HTTPS, DNS failure, or a TLS problem. The timeout is 15 s for both connect and
transfer.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main/md.php
```

```text
200
```

Anything else is a network or egress-filter problem on the host, not an application problem.

### `Downloaded content too small — aborting`

The payload was under 64 bytes — usually a proxy error page or a 404 body rather than the file.
Inspect what the host actually returns for the raw URL.

### The update succeeded but the page is unchanged

Stale OPcache. `sudo systemctl reload php8.3-fpm`, or set
`opcache.validate_timestamps = 1` with a short `revalidate_freq`.

Confirm what is actually on disk:

```bash
curl -s -H "X-API-Key: $KEY" "$BASE/updater.php?action=status&format=json" \
 | python3 -c 'import json,sys;[print(f"{f[\"path\"]:26} {f[\"version\"]}") for f in json.load(sys.stdin)["files"]]'
```

### `No backup versions found in md.backup/`

No update has ever run, so no backup exists. Run one update to create the first, or restore from
your own out-of-band backup.

### Restore reports many `skipped (not in backup)`

The backup predates those tracked files — for example, restoring a backup taken before
`tooltips.js` became tracked. The files were **left in place**, not deleted. Expected.

### My local patch was reverted by an update

`force` overwrites tracked files unconditionally, and a normal update overwrites any file whose
hash differs. Keep local modifications as a patch script and re-apply it after every update, or
maintain a fork and point `RAW_BASE` at it. See [[Installation and Deployment]].

---

## Performance

### Pages are slow

In order of likelihood:

1. **No OPcache.** `php -i | grep opcache.enable` — if `Off`, enable it. This is the largest
   single server-side win.
2. **The Tailwind CDN runtime.** It is render-blocking and generates CSS in the browser on every
   load. Self-host a compiled sheet.
3. **Browser mode over a large or network-mounted tree.** Every request re-walks it; there is no
   index. Cache the browser page at the proxy.
4. **No proxy cache at all.** The app sends no `Cache-Control` on viewer pages, so nothing is
   cached unless you configure it.
5. **A very large document.** The pipeline is linear but with a large constant — fourteen regex
   passes per inline segment, plus a character-by-character glossary tokenizer over the whole
   HTML.
6. **Mermaid.** ~1 MB, but only on pages that have a diagram.

Measure before optimising:

```bash
for i in 1 2 3; do curl -s -o /dev/null -w 'ttfb=%{time_starttransfer}s total=%{time_total}s\n' "$BASE/md.php"; done
```

See [[Performance and Caching]].

### The first request after a deploy is slow

OPcache recompilation. Warm it:

```bash
curl -s -o /dev/null "$BASE/md.php"; curl -s -o /dev/null "$BASE/md.php"
```

### Memory errors on a large document

Raise `memory_limit`. The pipeline holds the source, several intermediate strings and the
generated HTML simultaneously — expect several multiples of the document size.

---

## Security-related symptoms

### `curl https://host/.md.ini` returns the file

> [!CAUTION]
> Your `API_KEY` is downloadable. Fix this before anything else.

```nginx
location ~ /\. { deny all; return 404; }
```

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
```

Verify: `curl -s -o /dev/null -w '%{http_code}\n' https://host/.md.ini` → `404`.

### `https://host/md.backup/` lists old source files

Same class of problem — every previous version of `md.php` is downloadable.

```nginx
location ^~ /md.backup/ { deny all; return 404; }
location ~ /\.state    { deny all; return 404; }
```

### A `<script>` in a Markdown document executes

**Expected behaviour, and the most important thing to know about this software.** Raw HTML is
passed through unescaped by design. MD.Viewer is for documents the operator trusts. Mitigations,
in order of effectiveness: keep the content trusted; put it on an isolated origin with no shared
cookies; add authentication in front; sanitise at the edge; self-host the assets and deploy a
strict CSP. Full analysis in [[Security Hardening Guide]].

### `[text][ref]` with `[ref]: javascript:…` produced a live link

Also expected: reference-link URLs are escaped for attribute context but the **scheme is never
checked**. Inline links `[t](javascript:…)` are *not* affected, because those passes only match
`#…` or `https?://…`.

### `updater.php` discloses my versions publicly

The landing page is not gated by any flag. Block it at the edge if you do not use the browser
modes:

```nginx
location = /updater.php { deny all; return 404; }
```

Note this also disables uploads, clipboard saving and the machine API, which live in the same
file.

### A cross-site request was refused with 403

The same-origin guard (v3.11.0) working as intended. State-changing entry points reject a request
whose `Origin` — and for those actions also `Referer` — names another host. Host comparison is
port-insensitive. Clients sending neither header (CLI, server-to-server) are unaffected.

---

## HTTP status code reference

Every status the code can return, and what it means.

### `md.php`

| Code | Where | Meaning |
|---|---|---|
| **200** | viewer, browser, clipboard preview | Success — **including a refused `?file=`**, which renders the browser with a denial banner |
| **301** | doubled-slash normaliser | A GET whose `REQUEST_URI` contains `//`, redirected once to the clean path |
| **400** | clipboard preview | `content` missing, not a string, or blank → `Empty content.` |
| **403** | clipboard preview | `DISABLE_CLIPBOARD = true` → `Clipboard preview is disabled by server configuration.` |
| **404** | raw download | `?download=1` with a missing or invalid `file` → `text/plain`, `File not found.` |
| **500** | PHP itself | A fatal — e.g. the pre-v2.16.0 universal-pattern infinite loop on `<` inside inline code |

### `updater.php`

| Code | Where | Meaning |
|---|---|---|
| **200** | landing page, `?update=true` result, `?restore=` result, legacy actions, machine API | Completed. **For the machine API, per-file failures still return 200 with `ok:false`** |
| **400** | `?restore=X.Y.Z` | Version string outside `[a-zA-Z0-9.\-]` → "Invalid version" |
| **400** | machine API | Unknown action → `{"error":"unknown_action","allowed":[…]}` |
| **400** | `upload_md` / `save_clipboard` | Bad filename, `dir`, size or empty content |
| **403** | `?update=true` | `ALLOW_UPDATE = false` → HTML "Access denied" page |
| **403** | `?restore=` | `ALLOW_RESTORE = false` → HTML "Access denied" page |
| **403** | machine API | `unauthorized` (wrong/absent key) or `api_key_unavailable` (no key configured) — identical bodies for wrong vs absent, by design |
| **403** | any mutating action | Same-origin guard: cross-site `Origin`/`Referer` |
| **403** | `upload_md` / `save_clipboard` | The relevant `DISABLE_*` flag is set |
| **404** | `?restore=X.Y.Z` | No such backup directory → "Backup not found" |
| **404** | `action=restore` | Same, as JSON |
| **405** | machine API | `install` sent as GET → `install requires POST (dry_run included)` |
| **409** | `index_create` | A regular `index.php` already exists |
| **500** | `upload_md` | A PHP upload error, or the file could not be saved |
| **500** | `save_clipboard` | The file could not be written |
| **500** | machine API | An uncaught `Throwable` → `{"error":"internal_error"}` envelope |

---

## Error message reference

Exact strings, so you can search for them.

| Message | Source | Meaning |
|---|---|---|
| `Access denied or file not found. Path validation failed.` | `md.php` | `?file=` failed the validator. HTTP 200 with the browser page |
| `Invalid file parameter: expected string.` | `md.php` | `?file[]=` array syntax |
| `Failed to read file: <name>` | `md.php` | Validation passed but `file_get_contents` failed |
| `Failed to read default file: <name>` | `md.php` | Same for `<scriptname>.md` |
| `File not found.` | `md.php` | Raw-download validation failure. HTTP 404 |
| `Empty content.` | `md.php` / `updater.php` | Clipboard preview or save with no content. HTTP 400 |
| `Clipboard preview is disabled by server configuration.` | `md.php` | `DISABLE_CLIPBOARD = true`. HTTP 403 |
| `Markdown file is empty.` | `md.php` | The document resolved but is empty |
| `No .md files found in this directory tree.` | `md.php` | Browser mode with nothing to list |
| `Updates are disabled. Set ALLOW_UPDATE = true in .md.ini to enable.` | `updater.php` | HTTP 403 on `?update=true` |
| `No backup versions found in md.backup/. Run an update first to create a backup.` | `updater.php` | `?restore=latest` with no backups |
| `Version string contains invalid characters: …` | `updater.php` | HTTP 400 on `?restore=` |
| `No backup directory found for version X.Y.Z. Available backups are in md.backup/.` | `updater.php` | HTTP 404 |
| `File upload is disabled by server configuration (DISABLE_UPLOAD=true in .md.ini).` | `updater.php` | HTTP 403 |
| `Save to File is disabled by server configuration (DISABLE_SAVE_CLIPBOARD_TO_FILE=true in .md.ini).` | `updater.php` | HTTP 403 |
| `No file received.` | `updater.php` | The multipart field is not `md_file` |
| `Only .md files are allowed.` / `Only .md filenames are allowed.` | `updater.php` | Wrong extension (upload / save) |
| `Filename contains forbidden characters or patterns.` | `updater.php` | Upload filename rule |
| `Filename contains forbidden characters.` | `updater.php` | Save-to-file filename rule |
| `Filename too long (max 200 chars).` | `updater.php` | Both |
| `File too large (max 2 MB).` | `updater.php` | Upload payload |
| `Content too large (max 2 MB).` | `updater.php` | Save-to-file content |
| `Invalid dir parameter.` | `updater.php` | `dir` had traversal, was absolute, too deep, or held a NUL |
| `Could not save the file. Check directory permissions.` | `updater.php` | `move_uploaded_file` failed |
| `Could not write file. Check directory permissions.` | `updater.php` | `file_put_contents` failed |
| `The cURL extension is required.` | `updater.php` | Thrown by `RawFileUpdater` |
| `Cannot hash local file: <path>` | `updater.php` | `hash_file` failed |
| `Downloaded content too small — aborting` | `updater.php` | Payload under 64 bytes |
| `Cannot create directory: <path>` / `Cannot create temp file in: <path>` | `updater.php` | Atomic write prerequisites failed |
| `Failed to write temporary file.` / `Atomic replace (rename) failed.` | `updater.php` | Atomic write failed — usually permissions or a cross-device rename |
| `Existing <name> is not an MD.Viewer file — skipped (force to overwrite)` | `updater.php` | Pre-write guard |
| `Target path <name> is a directory — skipped` | `updater.php` | Pre-write guard |
| `Cannot read backup file` | `updater.php` | Restore could not read the backup |
| `Write failed — check permissions` | `updater.php` | Restore could not write |
| `version parameter required` | `updater.php` | `action=restore` with no version |
| `Backup not found: X.Y.Z` | `updater.php` | `action=restore` |
| `unauthorized` / `api_key_unavailable` | `updater.php` | Machine API authentication |
| `unknown_action` | `updater.php` | Machine API routing |
| `method_not_allowed` | `updater.php` | `install` without POST |
| `internal_error` | `updater.php` | An uncaught exception, logged as `MD.Viewer machine API error: …` |

---

## Log messages

The application writes to the PHP error log. Enable it:

```ini
log_errors = On
error_log = /var/log/php/mdviewer-error.log
display_errors = Off
```

| Prefix / message | Meaning | Action |
|---|---|---|
| `[MarkdownViewer] .md.ini BROWSE_DIR "…" cannot be resolved to a readable directory; falling back to …` | Misconfigured or unreadable `BROWSE_DIR` | Fix the path or its permissions |
| `[MarkdownViewer] .md.ini BROWSE_DIR ignored: value is too long or contains a null byte.` | Hostile or malformed value | Investigate who can write `.md.ini` |
| `[MarkdownViewer] scanMarkdownFiles: reached max files limit (10000)` | Tree too large | Prune, or raise `MAX_FILES_SCAN` in source |
| `[MarkdownViewer] scanMarkdownFiles: getRealPath() failed for: …` | A broken symlink | Remove it |
| `[MarkdownViewer] scanMarkdownFiles: symlink escape detected: …` | **A symlink pointing out of the browse root** | **Investigate immediately** — the file was skipped, but its presence is suspicious |
| Per-directory `.md.ini` contained an install-level key | Someone tried to escalate via a directory file | Review who can write in the browse root |
| A per-directory `.md.ini` value was unusable | Malformed or hostile value | Same |
| `MD.Viewer machine API error: …` | An uncaught exception in the API; the client got a 500 envelope | Read the message |

```bash
tail -f /var/log/php/mdviewer-error.log | grep --line-buffered MarkdownViewer
```

---

## Getting help

Collect this before asking anywhere:

```bash
{
  echo "=== versions ==="
  for f in md.php updater.php js/md/md.js js/md/settings.js js/md/tooltips.js \
           js/md/upload.js css/md/md.css css/md/settings.css css/md/tooltips.css; do
    printf '%-26s %s\n' "$f" "$(grep -m1 -oP '(?<=\* Version: )\S+' "$f" 2>/dev/null || echo '?')"
  done
  echo "=== php ==="
  php -v | head -1
  php -m | tr '\n' ' '
  echo; echo "=== server ==="
  curl -sI "$BASE/md.php" 2>/dev/null | grep -i '^server'
  echo "=== ini (values redacted) ==="
  grep -vE '^\s*;|^\s*$' .md.ini | sed -E 's/(API_KEY\s*=\s*).*/\1<redacted>/'
  echo "=== error log tail ==="
  tail -30 /var/log/php/*error*.log 2>/dev/null
} > /tmp/mdviewer-report.txt
```

> [!WARNING]
> **Redact `API_KEY` before sharing any report.** The command above does it for the `.md.ini`
> section, but check the log tail too.

Report issues at https://github.com/paulmann/MD.Viewer/issues. For a **security** problem, do not
open a public issue — email `Mikhail@Deynekin.com` with a minimal reproduction. The project has no
published security policy; treat disclosure as coordinated and private by default.

The most useful thing you can include is a **minimal Markdown document** that reproduces the
problem plus the **exact HTML** the viewer returned:

```bash
curl -s -X POST "$BASE/md.php" --data-urlencode 'md_preview=1' \
     --data-urlencode "content=$(cat minimal.md)" \
  | python3 -c 'import re,sys;h=sys.stdin.read();m=re.search(r"<article class=\"markdown-body\">(.*?)</article>",h,re.S);print(m.group(1) if m else h[:2000])'
```

---

## See also

- [[Configuration Reference]] — every key, its default and its exact effect
- [[Markdown Extensions Matrix]] — which rendering behaviours are divergences, not bugs
- [[File Browser and Routing]] — the validator's fourteen layers and the four modes
- [[Self-Updater Guide]] — updater failure modes in context
- [[Machine API]] — the JSON error vocabulary
- [[Security Hardening Guide]] — the security symptoms above, with full mitigations
- [[Performance and Caching]] — the measurement and tuning detail
- [[FAQ]] — shorter answers to the most common questions
