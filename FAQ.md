# FAQ

Short answers to the questions that come up most, each linking to the page that explains it
properly.

## Contents

- [General](#general)
- [Installing and running](#installing-and-running)
- [Writing documents](#writing-documents)
- [Configuration](#configuration)
- [Security](#security)
- [Updating](#updating)
- [Limits and scale](#limits-and-scale)
- [See also](#see-also)

---

## General

### What exactly is MD.Viewer?

Two PHP files and seven assets that turn a folder of `.md` files into a documentation site.
`md.php` renders documents and browses files; `updater.php` handles updates, backups, uploads and
a JSON install API. No build step, no database, no framework, no Composer dependencies.
→ [[Home]]

### How is it different from MkDocs or docsify?

MkDocs and Docusaurus **build** static HTML from your Markdown; docsify renders it **in the
browser** from raw files. MD.Viewer renders it **on the server, per request**, from raw files —
so you get docsify's zero-build workflow with server-rendered HTML that works without
JavaScript and is indexable. The trade-off is no build-time optimisation, no full-text search
index and no versioning. → [[Comparison with Alternatives]]

### What is it genuinely better at than the alternatives?

Three things no mainstream competitor ships: a **self-updater with versioned backups and
rollback**, a **machine JSON API** so a control panel can drive installation, and
**per-directory `.md.ini`** overrides. Plus naming-convention routing — copy `md.php` to
`guide.php` and you have a second independent viewer with no configuration.
→ [[Comparison with Alternatives]]

### What is it worse at?

Sanitisation (none), nested lists (broken), syntax highlighting (absent), full-text search
(absent), versioned documentation (absent), and CommonMark conformance (not claimed). If any of
those is a requirement, use something else. → [[Markdown Extensions Matrix]],
[[Comparison with Alternatives]]

### Is it a CommonMark or GFM implementation?

No, and it does not claim to be. It is a regex-and-state-machine renderer covering a large useful
subset plus proprietary extras (heading numbering, source citations, glossary tooltips,
universal patterns). HTML entities, backslash escapes, autolinks, indented code, tilde fences and
nested lists all diverge. → [[Markdown Extensions Matrix]]

### Who maintains it, and under what license?

Mikhail Deynekin ([Deynekin.com](https://Deynekin.com)). MIT, with an attribution clause
requiring the copyright notice, the permission notice **and the repository link** in all copies
or substantial portions. Keep `LICENSE` in place when redistributing.

### Does it phone home?

The server contacts `raw.githubusercontent.com` **only during an update**. The reader's browser
contacts `cdn.tailwindcss.com`, `fonts.googleapis.com` / `fonts.gstatic.com`, and
`cdn.jsdelivr.net` (Mermaid, only when a diagram is present). All three can be self-hosted.
→ [[Performance and Caching]]

### Are there releases I can download?

No Git tags and no GitHub Releases. Versions live in a ` * Version: X.Y.Z` comment at the top of
each file, and the updater tracks the moving `main` branch. Download the branch archive, or pin a
commit SHA yourself. → [[Changelog and Versioning]]

---

## Installing and running

### What is the absolute minimum install?

`md.php`, `css/md/` (3 files), `js/md/` (4 files) and one `.md` document. `updater.php` is
optional. → [[Getting Started]]

### What PHP version do I need?

**8.3+ is documented.** It is *not enforced at runtime* — there is no `version_compare()` guard,
so an older runtime fails later and less clearly. `mbstring` is required for rendering; `curl` is
required by the updater and throws `RuntimeException('The cURL extension is required.')` without
it. → [[Installation and Deployment]]

### How do I test it in two minutes?

```bash
mkdir -p /tmp/mdv && cd /tmp/mdv
curl -sLO https://raw.githubusercontent.com/paulmann/MD.Viewer/main/md.php
printf '# Hello\n\nWorld.\n\n## Two\n\nx\n\n## Three\n\ny\n' > md.md
php -S localhost:8080
```

Open `http://localhost:8080/md.php`. → [[Getting Started]]

### Why is my page completely unstyled?

Almost always one of: `css/md/` or `js/md/` was not copied (note the `md/` subdirectory — assets
moved there in updater v3.9.0), or the reader's browser cannot reach `cdn.tailwindcss.com`.
→ [[Troubleshooting]]

### Does it work on shared hosting?

Yes — that is the one-file bootstrap's purpose. Upload only `updater.php`, request it once so it
creates `.md.ini` and an `API_KEY`, then either set `ALLOW_UPDATE = true` and open
`?update=true`, or drive `action=install` over the machine API. → [[Machine API]]

### Does it work on Windows / IIS?

Yes, with PHP via FastCGI. Two caveats: block `.ini` in request filtering or `.md.ini` may be
downloadable, and the `index.php` hard-link feature needs NTFS on the same volume.
→ [[Installation and Deployment]]

### Does it need a database?

No. Nothing anywhere in the project touches a database. Reader preferences live in browser
cookies and local storage; server configuration lives in `.md.ini`.

### Do I need `updater.php`?

Only if you want in-app updates, uploads, clipboard Save to File, `index.php` link management or
the machine API. The viewer works without it. If you do not use it, **blocking it at the web
server is the single best attack-surface reduction available**. → [[Security Hardening Guide]]

---

## Writing documents

### Why is there no table of contents?

Because the document has fewer than two headings *after* its H1. The first H1 is stripped from
the body before headings are collected, and `renderTOC()` returns nothing below two entries. A
document with one H1 and one H2 shows **no** TOC. → [[Authoring Guide]]

### Why does my title look truncated at a colon?

`SPLIT_TITLE_BY_COLON` divides the first H1 at its first colon: before → title, after →
description and hero paragraph. Set it to `false` in `.md.ini` if your titles contain meaningful
colons. → [[Authoring Guide]]

### Why do my nested lists render as literal text?

Nested lists are not supported. Indented children become a paragraph containing `- child` as
text. Flatten the list, or use headings and tables for hierarchy. The upstream README claims
nested-list support; testing contradicts it. → [[Markdown Extensions Matrix]]

### Why is there no syntax highlighting?

No highlighter is loaded anywhere in the project. Code renders as monospace on a dark slab with a
language label and a copy button. The README's mention of "syntax highlighting" among CDN
requirements is inaccurate. Add your own highlighter if you need one — and expect a `force`
update to revert the patch. → [[Performance and Caching]]

### My `~~~` code fences render as text.

Only backtick fences work in the body renderer. Use ```` ``` ````. Indented (4-space) code blocks
also render as paragraphs. → [[Markdown Extensions Matrix]]

### `&amp;` shows as the literal text `&amp;`.

HTML entities are escaped, not decoded. Type the character: `&`, `©`, `—`.
→ [[Markdown Extensions Matrix]]

### Backslash escapes don't work.

They are not implemented. Wrap the text in a code span instead: `` `*not emphasis*` ``.

### Bare URLs are not clickable.

Autolink literals and `<https://…>` are not supported. Write `[label](https://…)`.

### How do I make hover definitions for my terms?

Add any table with a non-empty first-column header. Its first-column values become terms matched
across the whole document. Use `Base term (ALIAS)` to register two spellings against one
definition. → [[Authoring Guide]]

### Why are tooltips appearing on random numbers and single letters?

The glossary heuristic is structural: a table like `| A | B |` registers `1` as a term, and every
standalone `1` elsewhere becomes a tooltip. Give data tables an empty first header, use
distinctive terms, or set `GLOSSARY_TOOLTIPS = false`. → [[Authoring Guide]]

### How do I do references and citations?

Write a `## Sources` section as `N. **Title**` followed by `- URL: https://…`, then cite with
`[[1,2]]`. The section is lifted out of the body and re-rendered as a styled list; each entry gets
`id="source-N"`. Recognised headings: `Sources List`, `Sources`, `Источники`,
`Список источников` — H1 or H2 only. → [[Authoring Guide]]

### Do footnotes work?

Yes — `[^id]` with `[^id]: text` definitions, rendered as a linked superscript with a 100-character
hover preview and a closing section with backlinks. Separate from the sources system.

### How many emoji shortcodes are there?

Exactly sixteen: `smile` `laughing` `joy` `heart` `thumbsup` `thumbsdown` `warning` `error`
`check` `x` `star` `fire` `bulb` `rocket` `link` `info`. The Settings panel tooltip's claim of
"all common GitHub-flavored emoji shortcodes" is inaccurate. Type the character for anything
else. → [[Features and Live Demo]]

### Can I use Mermaid?

Yes. ```` ```mermaid ```` or ```` ```mmd ```` blocks render via Mermaid 11, lazy-loaded from
jsDelivr only when a diagram is present, with an auto-repair pass and English-only console
diagnostics. Note it runs with `securityLevel: 'loose'`. → [[Features and Live Demo]]

### What is the "universal pattern" feature?

An inline code span containing brackets or arrows — `` `(User)-[auth]->(Server)` `` — renders as a
small inline diagram of nodes and a labelled relationship. A lightweight alternative to Mermaid
for one-liners. → [[Authoring Guide]]

### How do I preview without saving a file?

The **Preview Clipboard** button in the file browser, or `POST md.php` with `md_preview=1` and
`content`. Nothing is written to disk; the source is kept in `sessionStorage` while the preview is
open. → [[File Upload and Clipboard]]

### Why does the preview look slightly different from the published page?

Two deliberate differences: the first H1 is **retained** in preview mode (so it collects one more
heading and may show a TOC the saved file will not), and the preview has no file behind it, so it
gets neither the copy nor the download control. → [[File Browser and Routing]]

---

## Configuration

### Where is the configuration file?

`.md.ini`, next to `md.php`. Created automatically on the first request; missing known keys are
appended with their defaults on every load, so upgrading never requires manual edits.
→ [[Configuration Reference]]

### Why is there no `API_KEY` in my `.md.ini`?

`md.php` does not create one. **`updater.php` does**, on its first request. Request the updater
once, or add the key manually. Format: `mdv_` + 48 hex characters. → [[Machine API]]

### What are the safe defaults?

They are the shipped ones: `DISABLE_UPLOAD = true`, `DISABLE_CLIPBOARD = false`,
`DISABLE_SAVE_CLIPBOARD_TO_FILE = true`, `ALLOW_UPDATE = false`, `ALLOW_RESTORE = false`,
`ALLOW_CREATE_INDEX_PHP_LINK = true`. For a public site also set `DISABLE_CLIPBOARD = true` and
`ALLOW_CREATE_INDEX_PHP_LINK = false`. → [[Configuration Reference]]

### I changed a setting and nothing happened.

Six things to check, in order: key spelling; boolean syntax; whether you edited the `.md.ini`
*next to `md.php`* (not another one); whether a per-directory `.md.ini` overrides it; stale
OPcache; a cached page at the proxy. → [[Troubleshooting]]

### Can different folders have different settings?

Yes, but only for `DISABLE_UPLOAD`, `DISABLE_CLIPBOARD` and
`DISABLE_SAVE_CLIPBOARD_TO_FILE`. Any directory inside the browse root may carry its own
`.md.ini`; deeper wins. Install-level keys placed there are ignored and logged.
→ [[Configuration Reference]]

### Can a per-directory file enable updates?

**No.** `ALLOW_UPDATE`, `ALLOW_RESTORE`, `ALLOW_CREATE_INDEX_PHP_LINK`, `API_KEY` and `BROWSE_DIR`
are installation-level. A directory an anonymous visitor can write to must not be able to escalate
its own privileges. → [[Configuration Reference]]

### How do I stop readers from changing the rendering?

Put the toggle in `.md.ini`. It becomes a **hard lock**: `feat()` consults
`_MDV_INI_OVERRIDE` before any cookie. Be aware the panel still shows the switch and gives no
indication that it is locked. → [[Settings Panel]]

### What does `BROWSE_DIR` do?

Points the viewer at a directory other than its own — the directory it lists, the base for
`?file=`, the upload destination and the root of the per-directory config chain. Accepts absolute,
`DOCUMENT_ROOT`-relative or `md.php`-relative paths; the first that resolves wins.
→ [[Configuration Reference]]

### Why can't I open a document four folders deep?

`MAX_SCAN_DEPTH = 3`, which bounds both the browser scan and the number of slashes accepted in a
`?file=` path. Depth 0 is the browse root. Flatten the tree, or raise the constant in source and
re-apply the patch after every update. → [[File Browser and Routing]]

### Where do reader preferences live?

In the browser: cookies `mdv_feat_<NAME>` for feature toggles, plus browser storage for theme,
width, font size, line height, toolbar visibility and file-browser sort. Nothing reaches the
server's configuration. The sort preference is deliberately browser-only. → [[Settings Panel]]

---

## Security

### Is MD.Viewer safe to expose to the internet?

**For documents you control: yes, with hardening.** For documents untrusted users can write:
**no.** The renderer passes raw HTML through unescaped and sends no CSP, so
`<script>alert(1)</script>` in a `.md` file executes against every reader.
→ [[Security Hardening Guide]]

### What is the single most important thing to know?

> **Who can write a `.md` file into the browse root?**

That one question determines everything. MD.Viewer has no authentication and never has. If
strangers can write content, they can execute script on your origin. → [[Security Hardening Guide]]

### Is path traversal handled?

Yes, thoroughly. `validateRequestedFile()` has fourteen layers, including a post-symlink
extension re-check. Verified refused: `../etc/passwd`, `..%2f..%2fetc%2fpasswd`, `/etc/passwd`,
`docs/../md.php`, `....//....//etc/passwd`, `..\..\windows\win.ini`, `md.md%00.png`, `.md.ini`,
and 260-character names. Denials return **HTTP 200** with a banner, deliberately.
→ [[Architecture]], [[Security Hardening Guide]]

### Can I read `README.md` through `?file=`?

Yes — verified. The whitelist is **extension-based, not document-based**: any `.md` within depth 3
of the browse root is public. Move sensitive `.md` files out of the browse root or into a
dot-directory (which the scanner skips). → [[File Browser and Routing]]

### Are downloads dangerous?

No, and the design is careful: `application/octet-stream` with `X-Content-Type-Options: nosniff`
and an ASCII-scrubbed `filename` plus a `filename*` UTF-8 name. The v2.14.0 rationale: a `.md`
containing HTML or SVG, served as text under an author-chosen filename, is how a document becomes
a script. → [[File Browser and Routing]]

### Does hiding the download button stop downloads?

**No.** The three download/copy toggles are **interface gates, not access control** — the project's
own wording. `?file=…&download=1` still answers for any path the validator allows. Restricting
reads means restricting the browse root or adding authentication in front.
→ [[Configuration Reference]]

### Are uploads dangerous?

The filename validation is solid — `.md` only, `basename()` first, forbidden characters rejected,
200-char and 2 MB caps, `dir` traversal refused with 400. But uploaded content is rendered without
sanitisation, so **an enabled upload feature is a stored-XSS vector**. That is why
`DISABLE_UPLOAD = true` is the default. → [[File Upload and Clipboard]]

### Is the clipboard preview dangerous?

On a public host, yes: it lets an anonymous visitor render arbitrary text in your origin, and raw
HTML passes through. Set `DISABLE_CLIPBOARD = true` and rate-limit `POST /md.php`.
→ [[File Upload and Clipboard]]

### Are updates signed?

**No.** SHA-256 is a change detector, not an authenticity proof. No signature, no pinned commit,
no checksum manifest. Trust = TLS to `raw.githubusercontent.com` + whoever can push to `main`.
Keep `ALLOW_UPDATE = false` on production, or fork and repoint `RAW_BASE`.
→ [[Self-Updater Guide]]

### What does `ALLOW_UPDATE = true` on a public host actually permit?

Any visitor can replace all eleven tracked files in your web root with the current contents of
upstream `main` — remote code execution as the web user. **Not acceptable.**
→ [[Security Hardening Guide]]

### Is the machine API safe?

It is key-authenticated with `hash_equals()`, POST-only for `install`, strictly JSON, reads
parameters only from `$_GET`/`$_POST` (never cookies), and reports rather than overwrites foreign
files. But the key **is** a write credential for your web root. Send it as `X-API-Key`, never in a
query string, and make sure `.md.ini` is not downloadable. → [[Machine API]]

### Can someone trigger an update from another website?

No. The same-origin guard (v3.11.0) rejects a state-changing request whose `Origin` — and for
mutating actions also `Referer` — names another host, with 403, before anything is read or written.
Port-insensitive. CLI clients sending neither header are unaffected. → [[Self-Updater Guide]]

### Should I block `.md.ini`?

**Yes, immediately.** It sits in your web root and contains `API_KEY`. Also block `/md.backup/`
(every previous version of the source) and `/.state/`. Every sample configuration in
[[Installation and Deployment]] includes the denials. Verify:
`curl -sI https://host/.md.ini` must return 404.

### What headers should I add?

The app sends only `X-Content-Type-Options: nosniff` on downloads and the updater landing page.
Add at the edge: CSP (with `frame-ancestors 'none'`), `X-Content-Type-Options`, `X-Frame-Options`,
HSTS, `Referrer-Policy`, `Permissions-Policy`. Note that a strict `script-src 'self'` is only
possible after self-hosting Tailwind and Mermaid. → [[Security Hardening Guide]]

### Does CSP fix the XSS?

**Not while the CDNs are in play.** `cdn.tailwindcss.com` requires `'unsafe-inline'`, which permits
injected inline handlers. Self-hosting a compiled Tailwind sheet and a local Mermaid lets you drop
`'unsafe-inline'` — and then `script-src 'self'` does block injected `<script>` and `on*` handlers.
Even a weak CSP still stops clickjacking and limits exfiltration. → [[Performance and Caching]]

### Is there authentication?

No, and no authorisation. Put it in front: `auth_basic`, OAuth2 Proxy, Authelia, Authentik, or
your CDN's access controls. That is also the only way to make `DISABLE_UPLOAD = false` defensible.

### How do I report a security issue?

Not a public GitHub issue. Email `Mikhail@Deynekin.com` with a minimal reproduction, the affected
component versions and the configuration in force. The project has no published security policy;
treat disclosure as coordinated and private. → [[Security Hardening Guide]]

---

## Updating

### How do I update?

Three ways, in order of preference for production: `git pull` with a diff review; a shell script
that backs up outside the web root and downloads each tracked file; or the built-in updater with
`ALLOW_UPDATE = true` enabled temporarily. → [[Self-Updater Guide]]

### How do I roll back?

`updater.php?restore=latest` or `?restore=X.Y.Z`, with `ALLOW_RESTORE = true`. A rollback backs up
the current state to `{version}-pre-restore/` first, so a rollback can be rolled back. Files absent
from the backup are skipped, not deleted. Or restore from your own out-of-band backup.
→ [[Self-Updater Guide]]

### What gets backed up?

Every tracked file except `README.md` and `LICENSE`, into `md.backup/{localVersion}/`. Backups are
**never deleted** by the application — pruning is your job. → [[Self-Updater Guide]]

### What is a "force reinstall"?

`&force=true` / `force=1`: bypasses the ETag and SHA-256 cache so every file is re-downloaded, and
permits overwriting files at tracked paths that are not recognisably MD.Viewer's. Use it after a
failed partial update or local corruption. It **discards local modifications** to tracked files.

### Will an update break my `.md.ini`?

No. Missing keys are appended with their defaults on every load, and existing values are never
rewritten. Upgrading never requires manual config edits.

### Will an update touch my documents?

No. Your `.md` files, `.md.ini`, `uploads.md/` and `md.backup/` are not tracked.

### Will an update touch `guide.php` (my copied instance)?

No. Copies of `md.php` under other names are not in `TRACKED_FILES`. Re-copy them from the updated
`md.php` yourself. → [[File Browser and Routing]]

### Will an update revert my self-hosted Tailwind patch?

Yes. `md.php` and `js/md/md.js` are tracked. Keep local patches as an idempotent script and re-run
it after every update, or maintain a fork. → [[Performance and Caching]]

### The update succeeded but the page is unchanged.

Stale OPcache. `sudo systemctl reload php8.3-fpm`. Confirm what is on disk with
`action=status`. → [[Troubleshooting]]

### Can I track something other than `main`?

Only by editing `RAW_BASE` in `updater.php` — point it at a fork or a branch you control. There is
no UI for it, and a `force` update from upstream would revert the edit.
→ [[Changelog and Versioning]]

### Can I pin a version?

Not through the updater. Pin a commit SHA in your deployment pipeline and deploy from it, or fork
and control the branch `RAW_BASE` points at. → [[Changelog and Versioning]]

### What is the two-phase bootstrap?

`?update=true` phase 1 replaces `updater.php` itself and redirects to `?_phase=2`, so the **new**
updater handles the remaining files. Safe because `rename()` is atomic on the same filesystem and
PHP has already loaded the running script into memory. → [[Self-Updater Guide]]

---

## Limits and scale

### How many files can it browse?

Up to 10 000 examined per scan (`MAX_FILES_SCAN`), to a depth of 3 (`MAX_SCAN_DEPTH`). Exceeding
the file cap stops the scan and logs. Dotfiles, dot-directories, non-regular files, non-`.md`
extensions and symlink escapes are all skipped. → [[File Browser and Routing]]

### How large can a document be?

No explicit cap for files. The clipboard preview and uploads are capped at 2 MB. Practically,
200 KB is a sensible per-document ceiling: the pipeline is linear but with a large constant
(fourteen regex passes per inline segment, plus a character-by-character glossary tokenizer over
the generated HTML). → [[Performance and Caching]]

### Is there any caching?

**None in the application.** Every request re-reads `.md.ini` and re-renders. Caching is your
job: OPcache for the script, and a reverse proxy for responses. The app sends no `Cache-Control`
on viewer pages. → [[Performance and Caching]]

### Can I cache pages at a proxy?

Yes, and you should. Exclude `POST /md.php` (clipboard preview) and `?download=1` (already
`no-store`). Be aware reader toggles travel as cookies — either vary on them, or hard-lock the
toggles in `.md.ini` so one cached HTML serves everyone. → [[Performance and Caching]]

### Is there full-text search?

No. The file browser's search is a client-side filter over the scanned file table — filename and
directory only. For content search, use a static-site generator. → [[Comparison with Alternatives]]

### Can I have versioned documentation?

Not built in. There is no version selector and no per-version build. Versioning means separate
directories, each served by its own copied instance (`v1.php` / `v1.md`, `v2.php` / `v2.md`).

### Does it scale to many concurrent readers?

Server-side cost per request is small and OPcache-friendly (tens of milliseconds warm). The binding
constraints are the absent application cache and the third-party asset chain in the reader's
browser. A proxy cache solves the first; self-hosting solves the second.
→ [[Performance and Caching]]

### Is the file browser slow on a big tree?

It can be. It re-walks the tree on **every** request — there is no index — and it calls
`getRealPath()` per file. Network mounts make this much worse. Cache the browser page
aggressively; it is the most cacheable response the app produces. → [[Performance and Caching]]

### Can I serve more than one site from one install?

Yes, via the naming rule: copy `md.php` to `guide.php` and create `guide.md`. Each instance has its
own landing document and shares the assets, `.md.ini` and browse root. Copies are not tracked, so
re-copy them after updates. → [[File Browser and Routing]]

### What does it write to disk at runtime?

`.md.ini` (created and appended), `uploads.md/` or `BROWSE_DIR` (on upload/save), `md.backup/`
with `.state/` (on update/restore), an optional `index.php` hard link, and `.bak.Ymd-His` files
beside overwritten uploads. Nothing else — no cache directory, no session store, no log of its own.
→ [[Architecture]]

---

## See also

- [[Home]] — the starting point
- [[Getting Started]] — the five-minute install
- [[Troubleshooting]] — when an answer here was not enough
- [[Security Hardening Guide]] — required reading before a public deployment
- [[Markdown Extensions Matrix]] — the measured rendering reference
- [[Configuration Reference]] — every key and toggle
- [[Glossary]] — the terminology used in every answer above
