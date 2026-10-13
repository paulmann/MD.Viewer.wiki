# Changelog & Versioning

MD.Viewer versions its **files**, not its releases. There are no Git tags and no GitHub Releases;
each tracked file carries its own version in a header comment, and the updater reads that comment
to report what is installed. This page explains the scheme, gives the reconstructed release
history, and states the compatibility expectations that follow from it.

## Contents

- [The versioning model](#the-versioning-model)
- [Current versions](#current-versions)
- [Where versions live](#where-versions-live)
- [How the updater reads versions](#how-the-updater-reads-versions)
- [Project version vs component versions](#project-version-vs-component-versions)
- [Release history](#release-history)
- [Security-relevant changes](#security-relevant-changes)
- [What the changelog style tells you](#what-the-changelog-style-tells-you)
- [Compatibility and upgrade expectations](#compatibility-and-upgrade-expectations)
- [Pinning and tracking](#pinning-and-tracking)
- [See also](#see-also)

---

## The versioning model

| Property | Value |
|---|---|
| Git tags | **none** |
| GitHub Releases | **none** |
| Version location | A ` * Version: X.Y.Z` comment in the first 1000 bytes of each file |
| Version granularity | **per file**, not per release |
| Scheme | Semantic-looking `MAJOR.MINOR.PATCH`, incremented independently per component |
| Track | The moving `main` branch — `refs/heads/main`, no pinning |
| Total commits | 157 as of commit `85d3f54` |
| First commit | 2026-06-16 |
| Commit message convention | Early history uses Conventional Commits (`feat:`, `fix:`, `docs:`); from v2.9.5 onward, messages are prose summaries naming each component's new version |

> [!IMPORTANT]
> Because there are no tags, **there is no way to install "version 2.11.3" from Git**. You
> install whatever `main` currently is. If you need reproducibility, pin a commit SHA yourself
> and deploy from it — see [Pinning and tracking](#pinning-and-tracking).

---

## Current versions

Verified from the file headers and cross-checked against the machine API's `action=status`
response.

| File | Version | Tracked | Backed up |
|---|---|---|---|
| `md.php` | **2.18.0** | yes | yes |
| `updater.php` | **3.14.0** | yes | yes |
| `js/md/md.js` | 2.7.0 | yes | yes |
| `js/md/settings.js` | 2.11.0 | yes | yes |
| `js/md/tooltips.js` | 2.4.5 | yes | yes |
| `js/md/upload.js` | 2.9.1 | yes | yes |
| `css/md/md.css` | 2.2.2 | yes | yes |
| `css/md/settings.css` | 2.9.0 | yes | yes |
| `css/md/tooltips.css` | 2.4.5 | yes | yes |
| `README.md` | 2.11.3 | yes | **no** |
| `LICENSE` | 1.0.0 | yes | **no** |

`tools/*.ps1` are **not** tracked and carry no version.

```bash
cd /var/www/html/docs
for f in md.php updater.php js/md/md.js js/md/settings.js js/md/tooltips.js \
         js/md/upload.js css/md/md.css css/md/settings.css css/md/tooltips.css \
         README.md LICENSE; do
  printf '%-26s %s\n' "$f" "$(grep -m1 -oP '(?<=\* Version: )\S+' "$f" 2>/dev/null || echo '?')"
done
```

```text
md.php                     2.18.0
updater.php                3.14.0
js/md/md.js                2.7.0
js/md/settings.js          2.11.0
js/md/tooltips.js          2.4.5
js/md/upload.js            2.9.1
css/md/md.css              2.2.2
css/md/settings.css        2.9.0
css/md/tooltips.css        2.4.5
README.md                  2.11.3
LICENSE                    1.0.0
```

Or ask the running instance:

```bash
curl -s -H "X-API-Key: $KEY" "$BASE/updater.php?action=status&format=json" \
 | python3 -c 'import json,sys;d=json.load(sys.stdin);print("md.php",d["version"],"| updater",d["updater_version"]);[print(" ",f["path"],f["version"]) for f in d["files"]]'
```

---

## Where versions live

Every tracked file begins with a header comment. For PHP:

```php
<?php
/**
 * Markdown Viewer
  * Version: 2.18.0
 * Author: Mikhail Deynekin
 * Site: https://Deynekin.com
 * Email: Mikhail@Deynekin.com
 *
 v2.18.0: a dash is not a hyphen.
 * …
 */
```

For Markdown:

```markdown
<!--
 * MD.Viewer — Documentation
 * Version: 2.11.3
-->
```

For JS and CSS the same ` * Version: X.Y.Z` line appears in the leading block comment.

> [!CAUTION]
> **That comment is load-bearing.** `extractVersion()` reads the first 1000 bytes of a file and
> matches ` * Version: X.Y.Z`. It is used for:
>
> - the version reported by `action=status` and the Settings panel badge
> - the **pre-write guard** — `isManagedFile()` decides whether a file at a tracked path is
>   recognisably MD.Viewer's by whether this marker exists. Remove it and the updater will refuse
>   to overwrite your file without `force=1`
> - the backup directory name, via `localVersion('md.php')`
>
> If you patch a tracked file, **keep the marker** and consider bumping it (for example
> `2.18.0-local.1`) so you can tell your build from upstream at a glance. Note that a bumped
> version makes your file differ from upstream, so the next update will replace it.

---

## How the updater reads versions

```php
function extractVersion(string $content): string   // matches " * Version: X.Y.Z"
function localVersion(string $file = 'md.php'): string
{
    $path = localPath($file);
    if (!is_file($path)) return '';
    $head = (string) @file_get_contents($path, false, null, 0, 1000);
    return extractVersion($head);
}
```

Only the **first 1000 bytes** are read, which is why the header comment must stay near the top.

Version *comparison* for backups and `?restore=latest` uses PHP's `version_compare()`:

```php
usort($available, fn($a, $b) => version_compare($b, $a));   // descending
$resolvedVersion = $available[0];                            // highest wins
```

`version_compare()` understands `X.Y.Z` with optional suffixes, so `2.18.0` sorts above `2.9.5`
correctly (a naive string sort would not). Suffixes you invent — `2.18.0-local.1` — are handled by
`version_compare`'s rules for arbitrary strings; test before relying on them for
`?restore=latest` selection.

The restore version parameter is validated against `/^[a-zA-Z0-9.\-]+$/` before it is ever used
to build a path, which is what makes `?restore=../../etc` impossible.

---

## Project version vs component versions

Three numbers are in play and they are easy to confuse:

| Number | Where it appears | Meaning |
|---|---|---|
| **2.11.3** | `README.md` header, the README badge row | The **documentation/project** version — a label for the current coherent set of components |
| **2.18.0** | `md.php` header | The viewer's version |
| **3.14.0** | `updater.php` header | The updater's version |

The project version is *not* the version of `md.php`. It tracks the README, and the README tracks
the set. A commit message makes the relationship explicit:

```text
v2.18.0 (md.php) / v3.14.0 (updater) / v2.11.3 (README): a dash is not a hyphen
```

> [!NOTE]
> When you say "I am running MD.Viewer 2.11.3", the precise statement is: *README v2.11.3,
> md.php v2.18.0, updater.php v3.14.0*. When reporting a bug, give all three — plus the asset
> versions if the problem is client-side.

---

## Release history

Reconstructed from `git log` and the prose changelogs in the file headers. Only substantive
commits are listed; the history also contains many small `Update md.js` / `Update README.md`
commits (58 of 157) that are not separately versioned.

### md.php

| Version | Theme | Notes |
|---|---|---|
| **2.18.0** | *a dash is not a hyphen* | Layer 7 of the whitelist adds `\p{Pd}` (26 Unicode dash-punctuation characters). An em dash in a filename was refused while the browser listed it — 2 of 4186 names on one machine. Applied to all three copies of the rule |
| **2.17.0** | Choose the default file sort | `SORT_DEFAULT_KEY = 'modified'`, `SORT_DEFAULT_DIR = 'desc'`, rendered onto the table as `data-sort-default` / `data-sort-dir-default`. A reader's override stays in the browser and is deliberately not a server key |
| **2.16.0** | *open Cyrillic paths, end the render loop on "<"* | Two defects found by serving the viewer rather than reading it. (1) Inline code containing `<` not followed by `-` (`` `--basetemp=<path>` ``, `` `<T>` ``) hung `parseUniversalPattern()` until the 30 s limit and answered HTTP 500 with an empty body. (2) Layer 7 was ASCII-only, refusing 17 of 556 paths under one browsed tree. Whitelist widened to `\p{L}`, `\p{M}` and the space |
| **2.15.1** | One home for copying | The document copy control carries the same `.copy-btn` class as the code and quote controls, so the single delegated handler in `md.js` serves it. "No second handler anywhere" |
| **2.15.0** | Copy the source `.md` | `FEATURE_COPY_BUTTON` (default on). Fetches `?file=…&download=1` on click rather than embedding a second copy of the document. Explicitly an interface gate, not access control |
| **2.14.0** | Download the source `.md` | `FEATURE_DOWNLOAD_ICON` and `FEATURE_DOWNLOAD_BUTTON` (both default on), plus the `download=1` branch answering `application/octet-stream` with `nosniff` |
| **2.13.0** | Normalise a doubled slash | A GET whose path contains `//` is 301-redirected once. Prevents a relative link becoming a protocol-relative URL whose host was the first path segment |
| **2.12.0** | Per-directory `.md.ini` | The three `DISABLE_*` flags become per-directory; install-level keys in a directory file are ignored and logged |
| **2.11.0** | Documentation alignment | `.md.ini` key reference and generated template state that Upload and Save to File write into `BROWSE_DIR` when configured |
| **2.10.0** | `BROWSE_DIR` | Optional key selecting the directory the viewer browses; absolute, `DOCUMENT_ROOT`-relative or `md.php`-relative; first resolvable candidate wins |
| **2.9.5** | Relative asset URLs | Asset and updater URLs are relative to the served directory |
| **2.8.3** | Toolbar layout | Font toolbar horizontal layout, no size label |
| **2.8.2** | `ALLOW_CREATE_INDEX_PHP_LINK` | New constant |
| **2.8.1** | `ALLOW_RESTORE` | New constant plus `.md.ini` entries |
| **2.5.1** | Feature toggle resolver | `feat()` introduced: `.md.ini` override → cookie → default |
| **2.4.0** | Glossary tooltips | `parseGlossaryTables()` and the tooltip data attributes |
| **2.2.8** | Lone-backtick artifact | Removes a stray `` ` `` left between adjacent code-span placeholders by a ```` ```lang ```` source pattern |
| **2.2.7** | Refactor | `removeReferenceLinkDefinitions()` extracted from `renderMarkdown()` |
| **2.2.5** | Setext headings | "Fixed setext heading rendering (sync with `collectHeadings()`)" |
| **2.2.4** | Images before escaping | Images extracted into placeholders before `e()`, fixing `[![badge](img)](url)` corruption and spurious `<br>` between consecutive badges |

### updater.php

| Version | Theme | Notes |
|---|---|---|
| **3.14.0** | *a dash is not a hyphen* | `dirSegments()` widened in step with `md.php` 2.18.0 |
| **3.13.0** | Cyrillic paths | Widened in step with `md.php` 2.16.0 |
| **3.12.0** | Per-directory `.md.ini` | `upload_md` and `save_clipboard` accept `dir`; that directory's `DISABLE_*` flags govern; traversal answered 400 before anything is read or written |
| **3.11.0** | Refuse cross-site state changes | Every mutating entry point rejects a request whose `Origin` (and for these actions `Referer`) names another host, with 403. Read-only checks `Origin` alone. Host comparison made **port-insensitive** |
| **3.10.1** | Resolve next to `updater.php` | `.md.ini`, `md.php` and companions resolve in the directory containing `updater.php`, not `DOCUMENT_ROOT` — fixing subdirectory installs where the panel's settings and the API key disagreed |
| **3.10.0** | Uploads follow `BROWSE_DIR` | Uploaded and saved documents land in the browsed directory instead of `uploads.md/` |
| **3.9.0** | Machine JSON API | `?api_key=…&action=status\|conflicts\|install&format=json`; pre-write conflict report with dry run and force; `API_KEY` auto-created; **assets relocated from `assets/js`\|`assets/css` to `js/md`\|`css/md`** |
| **3.8.2** | Guard `doBackups()` | `requireAllowRestore()` added — closes an information leak |
| **3.8.1** | Guard the index-link actions | `ALLOW_CREATE_INDEX_PHP_LINK` |
| **3.8.0** | One-file install | `readIni()` creates `.md.ini`; landing page; full auto-append of missing keys |
| **3.7.0** | `&force=true` | Fix version display for all files; file links in HTML output |
| **3.6.0** | `ALLOW_RESTORE` | New flag plus the direct `?restore=latest\|[version]` browser mode |
| **3.5.0** | `TRACKED_FILES` expanded | Adds `settings.js`, `settings.css`, `upload.js`, `README.md`, `LICENSE` |
| **3.4.0** | `ALLOW_UPDATE` | New flag plus the direct `?update=true` mode with two-phase self-update |
| **3.3.0** | `save_clipboard` | New action; `uploads.md/` directory for both upload and save |
| **3.2.1** | Upload checks the flag | `upload_md` reads `DISABLE_UPLOAD` from `.md.ini` |
| **3.2.0** | `upload_md` | `.md` upload with filename sanitisation |
| **3.1.1** | Refuse to clobber an index | `index_create` returns **409** if a regular `index.php` exists |
| **3.1.0** | `index.php` hard-link management | `index_status` / `index_create` / `index_remove` |
| **3.0.1** | Self-update | `updater.php` added to `TRACKED_FILES` |
| **3.0.0** | `RawFileUpdater` | ETag + SHA-256 conditional updates |
| **2.1.0** | Backups | Backup-before-replace, restore-from-backup |
| **2.0.0** | Raw requests | Raw Range requests, no GitHub API, no tokens |

### Client assets

| Version | Component | Notes |
|---|---|---|
| **md.js 2.7.0** | File sorting | Ships the default sort; reads `data-sort-default` / `data-sort-dir-default` |
| **md.js 2.6.1** | Date sorting | Date columns sort newest-first on the first click |
| **md.js 2.6.0** | Copy consolidation | Serves the document copy control through the one delegated `.copy-btn` handler |
| **md.js 2.5.3** | URL host | Keeps the real host in generated URLs (with `upload.js` 2.9.1) |
| **settings.js 2.11.0** | Sort preference | File-browser sort default choice |
| **settings.js 2.10.1 / 2.10.0 / 2.9.0** | Copy / download toggles | Panel entries for the new feature toggles |
| **settings.js 2.8.5** | Scope fix | Hoists index functions out of block scope |
| **settings.js 2.8.4** | TDZ crash | "fix TDZ crash; Header Toolbar now works" |
| **settings.js 2.8.3** | Conditional section | Backup & Restore hidden when `ALLOW_RESTORE = false` |
| **settings.js 2.8.2** | Tooltips | Descriptions for all Features |
| **settings.js 2.8.1** | Conditional section | Index File hidden when `allowCreateIndexPhpLink = false` |
| **settings.css 2.9.0** | Sort UI | Styles for the sort preference controls |
| **settings.css 2.8.1** | Overlay | Removes `backdrop-filter` blur from the overlay |
| **tooltips.js / tooltips.css 2.4.5** | Z-index and re-append | Raises the tooltip z-index to 10100 (above the settings panel's 10001); re-appends the tip to `body` on every `showTip()` |
| **tooltips.js / tooltips.css 2.4.4** | Static tooltips | `data-sp-tip` inline tooltips for the Settings panel |
| **upload.js 2.9.1 / 2.9.0** | `dir` parameter | Carries `MDV_CONFIG.currentDir` as `dir`; keeps the real host in generated URLs |

---

## Security-relevant changes

Extracted from the history, newest first. If you are auditing an old installation, this is the
list that matters.

| Version | Change | Why it matters |
|---|---|---|
| `md.php` 2.18.0, `updater.php` 3.14.0 | Whitelist adds `\p{Pd}` | Availability, not security — but it changes what paths are accepted |
| `md.php` 2.16.0 | Whitelist adds `\p{L}`, `\p{M}`, space; universal-pattern loop guard | Fixes an **unauthenticated HTTP 500 / resource-exhaustion** bug: any document containing `<` inside inline code hung the parser until the 30 s limit |
| `updater.php` 3.12.0 | `dir` parameter validated; per-directory flags | Traversal in `dir` answered 400 before anything is read or written |
| `updater.php` 3.11.0 | Same-origin guard on all mutating actions | **CSRF mitigation** for update, restore, upload, save and index actions |
| `updater.php` 3.10.1 | Config resolved next to `updater.php` | Fixes a subdirectory install reading the wrong `.md.ini` — i.e. the wrong flags and the wrong API key |
| `md.php` 2.14.0 | Downloads as `application/octet-stream` + `nosniff` | Prevents a `.md` containing HTML/SVG from being rendered as a document under an author-chosen filename |
| `md.php` 2.13.0 | Doubled-slash 301 normalisation | Prevents a relative link becoming a protocol-relative URL to an attacker-chosen host |
| `updater.php` 3.9.0 | Machine API with `API_KEY`, conflict report, `dry_run` | Adds an authenticated install path and a way to inspect before writing |
| `updater.php` 3.8.2 | `doBackups()` guarded | **Closes an information leak** — backup versions were listable without `ALLOW_RESTORE` |
| `updater.php` 3.8.1 | Index-link actions guarded | Adds `ALLOW_CREATE_INDEX_PHP_LINK` enforcement |
| `updater.php` 3.6.0 / 3.4.0 | `ALLOW_RESTORE` / `ALLOW_UPDATE` | The flags that make update and restore opt-in. **Before these, the direct URL modes were ungated** |
| `updater.php` 3.2.1 | `upload_md` reads `DISABLE_UPLOAD` | Server-side enforcement of the upload flag |
| `updater.php` 3.1.1 | `index_create` returns 409 | Will not clobber a regular `index.php` |
| `md.php` 2.2.4 | Images extracted before escaping | Attribute-escaping images, fixing a markup-corruption class of bug |

> [!CAUTION]
> **Nothing in this history adds HTML sanitisation.** The raw-HTML passthrough and the
> unfiltered reference-link scheme are present in every version, including the current one. See
> [[Security Hardening Guide]].

### Minimum advisable version

If you are running anything older than **`md.php` 2.16.0** and **`updater.php` 3.11.0**, update:
2.16.0 closes an unauthenticated 500/resource-exhaustion path, and 3.11.0 is the first version
with a cross-site guard on mutating actions.

---

## What the changelog style tells you

The header docblocks are unusually informative, and reading them is the best way to understand
the code. Two examples, verbatim:

> *v2.16.0: two reader-visible defects, both found by serving the viewer rather than by reading
> it.*

> *FIX: a document whose inline code contains "<" not followed by "-" (shapes such as
> `--basetemp=<path>` or `<T>`) never finished rendering. The arrow branch of
> `parseUniversalPattern()` entered on that character without advancing the index, so the loop
> ran until the 30 s PHP limit and the request answered HTTP 500 with an empty body. No attacker
> is needed: any document that is expected to contain angle brackets triggered it.*

And on the v2.18.0 whitelist change:

> *The set adds `\p{Pd}`, the Unicode "dash punctuation" category: 26 members, every one of them
> a dash, and no ASCII the path cares about — '%', '?', '*', ':', '"', '\\' and '/' are all
> `\p{Po}`, not `\p{Pd}`. This is still a whitelist.*

Each entry states the symptom, the mechanism, the observed incidence, and why the fix does not
weaken the surrounding guarantee. Several also state explicitly what a change does **not** do —
for instance that the download toggles are "interface gates rather than access control", and that
"forbidding the read outright would need a new installation-level key."

```bash
# Read the changelog for any component without opening an editor
head -140 md.php
head -110 updater.php
```

---

## Compatibility and upgrade expectations

| Concern | Expectation |
|---|---|
| `.md.ini` across upgrades | **Safe.** Missing keys are appended automatically on every load; existing values are never rewritten |
| Document syntax across upgrades | **Mostly safe.** Renderer changes have been fixes, not syntax removals. Setext headings and the universal-pattern parser are the two areas that have changed behaviour |
| DOM/CSS contracts | The class names and `data-*` attributes documented in [[Architecture]] and [[Features and Live Demo]] are stable enough to style against, but they are not a published API |
| Machine API envelope | Stable since 3.9.0: `ok`, `action`, `version`, `steps`, `files`, `conflicts`, `errors` |
| Asset paths | **Changed in 3.9.0** from `assets/js`\|`assets/css` to `js/md`\|`css/md`. A pre-3.9.0 layout will not work with current files |
| Backup directory layout | Stable since 2.1.0 |
| Copies of `md.php` under other names | **Not tracked.** Re-copy them from the updated `md.php` after every upgrade |
| Local patches to tracked files | **Reverted by updates.** Keep them as a patch script |

> [!TIP]
> The safest upgrade habit: read `head -140` of the *incoming* `md.php` before you apply it. The
> changelog is at the top of the file, so you are reading the release notes before the code
> replaces itself.

---

## Pinning and tracking

Because `RAW_BASE` points at a moving branch, "latest" is a moving target. Three ways to take
control.

### 1. Do not use the built-in updater

Update from a shell, with a diff review and an out-of-band backup. This is the recommended
production posture and needs no code changes. See [[Self-Updater Guide]].

### 2. Pin a commit SHA in your deployment

```bash
SHA=$(git ls-remote https://github.com/paulmann/MD.Viewer.git refs/heads/main | cut -f1)
echo "pinning $SHA"
cd /tmp && rm -rf mdv-pin && mkdir mdv-pin && cd mdv-pin
git init -q && git remote add origin https://github.com/paulmann/MD.Viewer.git
git fetch -q --depth 1 origin "$SHA"
git checkout -q FETCH_HEAD
rsync -a --exclude '.git' ./ /var/www/html/docs/
echo "$SHA" > /var/www/html/docs/.pinned-sha
```

Record the SHA outside the web root too, and compare on every deploy.

### 3. Fork and repoint `RAW_BASE`

The strongest option if you want the built-in updater *and* control over the trust anchor:

```bash
git clone https://github.com/<you>/MD.Viewer.git /var/www/html/docs
cd /var/www/html/docs
sed -i "s#paulmann/MD.Viewer#<you>/MD.Viewer#" updater.php
grep -n 'RAW_BASE' updater.php
```

```php
const RAW_BASE = 'https://raw.githubusercontent.com/<you>/MD.Viewer/refs/heads/main';
```

Now you decide what `main` contains. Better still, point it at a **branch you control and merge
into deliberately**, rather than your own `main`:

```php
const RAW_BASE = 'https://raw.githubusercontent.com/<you>/MD.Viewer/refs/heads/prod';
```

> [!WARNING]
> `updater.php` is itself a tracked file. A `force` update from upstream reverts your `RAW_BASE`
> edit. Either keep the `sed` in a post-update script, or — cleaner — merge upstream into your
> fork and let the fork be the source of truth.

### Recording your own baseline

Since nothing verifies authenticity, do it yourself:

```bash
cd /var/www/html/docs
sha256sum md.php updater.php js/md/*.js css/md/*.css README.md LICENSE \
  | tee /var/backups/mdviewer/baseline.sha256
sha256sum -c /var/backups/mdviewer/baseline.sha256
```

```text
md.php: OK
updater.php: OK
js/md/md.js: OK
…
```

---

## See also

- [[Self-Updater Guide]] — the mechanics this page's versions are reported by
- [[Machine API]] — `action=status` as a remote version check
- [[Architecture]] — `extractVersion()`, `localVersion()` and `isManagedFile()`
- [[Security Hardening Guide]] — the supply-chain consequences of tracking a moving branch
- [[Installation and Deployment]] — update paths that do not involve the updater
- [[Troubleshooting]] — version-related symptoms
- [Repository commit history](https://github.com/paulmann/MD.Viewer/commits/main)
