# Self-Updater Guide

`updater.php` is a self-contained update, backup, rollback and maintenance engine. It needs
no GitHub API and no token: it performs conditional GET requests against
`raw.githubusercontent.com` and compares SHA-256 hashes. This page documents all four ways to
drive it, how backups and rollback work, and — precisely — what its integrity checks do and do
not guarantee.

## Contents

- [What the updater manages](#what-the-updater-manages)
- [How change detection works](#how-change-detection-works)
- [The integrity model — read this](#the-integrity-model--read-this)
- [Path 1 — The landing page](#path-1--the-landing-page)
- [Path 2 — The Settings panel (AJAX)](#path-2--the-settings-panel-ajax)
- [Path 3 — Direct URL modes](#path-3--direct-url-modes)
- [Path 4 — The machine API](#path-4--the-machine-api)
- [Two-phase bootstrap](#two-phase-bootstrap)
- [Force reinstall](#force-reinstall)
- [Backups](#backups)
- [Rollback](#rollback)
- [The `index.php` hard link](#the-indexphp-hard-link)
- [Operational runbook](#operational-runbook)
- [Status values reference](#status-values-reference)
- [Failure modes](#failure-modes)
- [See also](#see-also)

---

## What the updater manages

`TRACKED_FILES` is a fixed list of eleven paths, relative to the directory containing
`updater.php`:

| Path | Version | Backed up? |
|---|---|---|
| `md.php` | 2.18.0 | yes |
| `updater.php` | 3.14.0 | yes |
| `js/md/md.js` | 2.7.0 | yes |
| `js/md/settings.js` | 2.11.0 | yes |
| `js/md/tooltips.js` | 2.4.5 | yes |
| `js/md/upload.js` | 2.9.1 | yes |
| `css/md/md.css` | 2.2.2 | yes |
| `css/md/settings.css` | 2.9.0 | yes |
| `css/md/tooltips.css` | 2.4.5 | yes |
| `README.md` | 2.11.3 | **no** |
| `LICENSE` | 1.0.0 | **no** |

`README.md` and `LICENSE` are downloaded and version-tracked but **never backed up** — the
project treats them as documentation, not code.

Two invariants the updater never breaks:

- It **never deletes** a local file that is absent from the remote manifest.
- It **never silently overwrites** a file at a tracked path that does not look like an
  MD.Viewer file. Such a file is skipped and reported until `force=1` is explicitly requested.

> [!IMPORTANT]
> Your `.md` documents, `.md.ini`, `uploads.md/` and `md.backup/` are **not tracked**. The
> updater never touches them. Copies of `md.php` under other names (`guide.php`, `api.php`) are
> also untracked and must be re-copied manually after an update — see
> [[File Browser and Routing]].

### Where files are resolved

`docRoot()` returns the directory containing `updater.php` **when `md.php` is present there**;
otherwise it falls back to `$_SERVER['DOCUMENT_ROOT']`. This was the v3.10.1 fix: a
subdirectory install previously read a different `.md.ini` from the one the installer wrote,
so the Settings panel and the API key disagreed.

### The source of truth

```php
const RAW_BASE = 'https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main';
```

Note `refs/heads/main`, not `main`. Both forms work on `raw.githubusercontent.com`; the
explicit form is unambiguous. There is **no branch or tag selection** in the UI — to track
something else you must edit `RAW_BASE` in source, and that edit is itself reverted by a
`force` update unless you maintain a fork.

---

## How change detection works

```mermaid
sequenceDiagram
    participant U as updater.php
    participant S as md.backup/.state/{slug}.json
    participant G as raw.githubusercontent.com
    participant L as local file

    U->>S: loadState() → {etag, hash, updated_at}
    U->>G: GET with If-None-Match: <etag><br/>UA: MDViewer-RawUpdater/3.0
    alt 304 Not Modified
        G-->>U: empty body
        U-->>U: status = current (no download, no write)
    else 200 OK
        G-->>U: body + new ETag
        U->>L: hash_file('sha256')
        alt hash_equals(local, remote)
            U->>S: saveState(newEtag, hash)
            U-->>U: status = current (CDN returned 200 for unchanged content)
        else hashes differ
            U-->>U: status = outdated (or missing if no local file)
            Note over U: body is carried forward, no second download
            U->>L: backupTo(md.backup/{version}/)
            U->>L: tempnam → LOCK_EX write → rename → chmod 0644
            U->>S: saveState(newEtag, sha256(body))
            U-->>U: status = updated / created / force-updated
        end
    end
```

Three signals, in order of cost:

1. **ETag conditional GET** — a `304` means unchanged and costs no download at all.
2. **SHA-256 comparison** — catches the case where a CDN answers `200` for content that has
   not actually changed. Compared with `hash_equals()`, so it is timing-safe.
3. **Version string** — ` * Version: X.Y.Z` extracted from the first 1000 bytes of each file,
   purely for human-readable display.

cURL options used:

| Option | Value |
|---|---|
| `CURLOPT_RETURNTRANSFER` | `true` |
| `CURLOPT_FOLLOWLOCATION` | `true` |
| `CURLOPT_TIMEOUT` / `CURLOPT_CONNECTTIMEOUT` | 15 s |
| `CURLOPT_SSL_VERIFYPEER` | `true` |
| `CURLOPT_SSL_VERIFYHOST` | **not set** — inherits the libcurl default |
| `CURLOPT_ENCODING` | `''` (transparent gzip/deflate) |
| `CURLOPT_HTTPHEADER` | `User-Agent`, `Accept`, `Cache-Control: no-cache`, `Pragma: no-cache`, and `If-None-Match` when an ETag is stored |

State file format:

```json
{
    "etag": "W/\"8f3a2b1c9d4e5f60718293a4b5c6d7e8f90123456789abcdef0123456789abcd\"",
    "hash": "b1946ac92492d2347c6235b4d2611184a1b2c3d4e5f60718293a4b5c6d7e8f90",
    "updated_at": "2026-10-14T09:12:41+00:00"
}
```

Corrupt or unreadable state degrades to `[]` — the next check simply does a full fetch. State
files are deleted by a restore, forcing a full fetch afterwards.

> [!NOTE]
> `CURLOPT_SSL_VERIFYHOST` is not set explicitly. It therefore uses the libcurl default, which
> has been `2` (full hostname verification) since libcurl 7.10.0 in 2002 — correct on any modern
> system. Setting it explicitly costs one line and removes the dependency on a library default.
> This is a hardening suggestion, not a known defect.

---

## The integrity model — read this

> [!CAUTION]
> **SHA-256 here is a change detector, not an authenticity proof.**
>
> The updater verifies that a download **differs from** your local copy. It does **not** verify
> that the download **came from the author**. There is:
>
> - no detached signature and no pinned public key
> - no pinned commit SHA — `RAW_BASE` tracks the moving `main` branch
> - no checksum manifest published over a second channel
>
> The trust anchors are: TLS to `raw.githubusercontent.com`, the continued integrity of the
> `main` branch, and whoever holds write access to that branch. **Anyone who can push to `main`
> can push code that every `ALLOW_UPDATE = true` installation will execute as the web-server
> user.**

This is not a defect unique to MD.Viewer — it is the standard model for "curl the latest file
and replace yourself" updaters. But it must be understood before enabling the feature.

### Practical consequences

| If you… | Then… |
|---|---|
| Keep `ALLOW_UPDATE = false` (the default) | No one can trigger an update over HTTP. You update from a shell, deliberately. **Recommended.** |
| Enable `ALLOW_UPDATE = true` on an internet-reachable host | Any visitor can replace all eleven files with upstream `main`. **Not acceptable.** |
| Enable it on a host behind authentication | Only authenticated users can update. Acceptable if they are trusted with the server. |
| Fork the repo and point `RAW_BASE` at your fork | You control the trust anchor. **The strongest option if you want automatic updates.** |
| Leak `API_KEY` | The holder can call `action=install` — which does **not** require `ALLOW_UPDATE`. Treat the key as a write credential for your web root. |

### Building your own integrity baseline

Since the application does not verify authenticity, do it yourself:

```bash
cd /var/www/html/docs

# Record a baseline after a known-good update
sha256sum md.php updater.php js/md/*.js css/md/*.css README.md LICENSE \
  | tee /var/backups/mdviewer/baseline.sha256

# Later, detect any drift
sha256sum -c /var/backups/mdviewer/baseline.sha256
```

```text
md.php: OK
updater.php: OK
js/md/md.js: OK
js/md/settings.js: OK
js/md/tooltips.js: OK
js/md/upload.js: OK
css/md/md.css: OK
css/md/settings.css: OK
css/md/tooltips.css: OK
README.md: OK
LICENSE: OK
```

Compare against upstream independently, from a machine that is not the web server:

```bash
for f in md.php updater.php js/md/md.js js/md/settings.js js/md/tooltips.js \
         js/md/upload.js css/md/md.css css/md/settings.css css/md/tooltips.css \
         README.md LICENSE; do
  printf '%-26s %s\n' "$f" \
    "$(curl -fsSL "https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main/$f" | sha256sum | cut -c1-16)"
done
```

```text
md.php                     b1946ac92492d234
updater.php                7c9e66797425f2b0
…
```

And read the diff before you accept it:

```bash
curl -fsSL https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main/md.php \
  | diff -u md.php - | head -80
```

The header docblock of each file is a prose changelog; `head -120` of a downloaded `md.php`
tells you exactly what changed and why.

---

## Path 1 — The landing page

Open `updater.php` with **no parameters**:

```text
https://your-domain.com/docs/updater.php
```

Verified response: **HTTP 200**, ~6.9 KB, `X-Content-Type-Options: nosniff`. The landing page
is public — it is not gated by any flag. It shows:

- Present / missing status for every tracked file, with local version numbers.
- Each filename linked to the raw file on GitHub (opens in a new tab).
- `.md.ini` status, with a warning and edit instructions when `ALLOW_UPDATE = false`.
- Action buttons — **Check & Apply Updates**, **↺ Force Reinstall All**, **⟲ Restore Latest
  Backup** — each appearing only when its flag is enabled.

> [!NOTE]
> Because the landing page is public, it discloses your exact component versions to anyone who
> can reach it. On a public host, either block `updater.php` at the web server or accept the
> disclosure. Blocking it entirely is the cleanest option when you never use the browser modes:
> ```nginx
> location = /updater.php { deny all; return 404; }
> ```
> Note that this also disables uploads, clipboard saving and the machine API, which live in the
> same file.

---

## Path 2 — The Settings panel (AJAX)

Open the viewer, click the gear icon, and use the **Updates** and **Backup & Restore**
sections. `js/md/settings.js` calls the legacy actions on `updater.php`.

| Panel control | Action | Method | Gate |
|---|---|---|---|
| Check for updates | `check` | GET | `ALLOW_UPDATE` |
| Apply updates | `apply` | POST | `ALLOW_UPDATE` |
| ↺ Force reinstall all | `apply` with force | POST | `ALLOW_UPDATE` |
| List backup versions | `backups` | GET | `ALLOW_RESTORE` |
| Restore selected version | `restore` | POST | `ALLOW_RESTORE` |
| Local version badge | `version` | GET | none |

Sections are rendered only when their flag is on, and each action re-checks the flag
server-side (`requireAllowUpdate()`, `requireAllowRestore()`), so hiding a section is never the
only defence.

`action=backups` was explicitly guarded in v3.8.2 to close an information leak — before that it
would list your backup versions regardless of `ALLOW_RESTORE`.

Every mutating action passes through `requireSameOrigin()` (v3.11.0): a request whose `Origin`
— and for these actions also whose `Referer` — names a different host is answered **403** before
anything is read or written. Host comparison is port-insensitive.

---

## Path 3 — Direct URL modes

### `?update=true`

Requires `ALLOW_UPDATE = true`. Verified with the default configuration:

```bash
curl -s -o /dev/null -w '%{http_code}\n' 'https://your-domain.com/docs/updater.php?update=true'
```

```text
403
```

The 403 body is an HTML page whose `<title>` is `MD.Viewer Updater` and whose heading reads
**Access denied**, with the message: *Updates are disabled. Set `ALLOW_UPDATE = true` in
`.md.ini` to enable.*

When enabled:

```text
https://your-domain.com/docs/updater.php?update=true
https://your-domain.com/docs/updater.php?update=true&force=true
```

The result page shows a row per file with a status badge and a version delta such as
`2.7.0 → 2.8.2`, each filename linking to the raw file on GitHub, plus a footer with
**↺ Force reinstall all** and **← Back**.

### `?restore=`

Requires `ALLOW_RESTORE = true`. Verified default: **403**.

```text
https://your-domain.com/docs/updater.php?restore=latest
https://your-domain.com/docs/updater.php?restore=2.17.0
```

| Value | Behaviour |
|---|---|
| `latest` | Scans `md.backup/`, keeps only directories containing at least one tracked file, sorts with `version_compare()` descending, picks the highest |
| `X.Y.Z` | Must match `/^[a-zA-Z0-9.\-]+$/` or answers **400** "Invalid version"; must exist as a directory or answers **404** "Backup not found" |

If no backups exist, `?restore=latest` reports *No backup versions found in `md.backup/`. Run an
update first to create a backup.*

---

## Path 4 — The machine API

The JSON interface is documented in full in [[Machine API]]. In the updater context, its
relevance is that **`action=install` does not require `ALLOW_UPDATE`** — `API_KEY` is its own
credential. That is deliberate, so an installer can bootstrap a fresh host without first
editing a config file, but it means the key must be protected as carefully as the flag.

```bash
KEY=$(grep -o 'mdv_[0-9a-f]*' .md.ini)

curl -s -X POST "https://your-domain.com/docs/updater.php?api_key=$KEY&action=install&format=json&dry_run=1" \
  | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d["ok"], len(d["steps"]), "steps")'
```

```text
True 12 steps
```

---

## Two-phase bootstrap

`?update=true` runs in two phases, because the updater must update itself.

```mermaid
flowchart TD
    A["GET updater.php?update=true"] --> B["requireSameOrigin(json:false, strict:true)"]
    B --> C{"ALLOW_UPDATE ?"}
    C -- no --> D["403 'Access denied'"]
    C -- yes --> E{"_phase ?<br/>(default 1)"}
    E -- 1 --> F["apply() to updater.php itself<br/>backupVersion = local updater version"]
    F --> G{"result"}
    G -- error --> H["'Self-update failed' page"]
    G -- "updated / created" --> I["302 Location:<br/>{path}?update=true and _phase=2<br/>force=true carried over if it was set"]
    I --> J["The NEW updater.php<br/>handles phase 2"]
    G -- "current / blocked" --> K["fall through to phase 2<br/>updater.php reported as<br/>'current (updated in phase 1)'<br/>or 'skipped (conflict)'"]
    E -- 2 --> K
    K --> L["Loop over TRACKED_FILES<br/>backupVersion = local md.php version<br/>README.md and LICENSE: no backup"]
    L --> M["'Update complete' page<br/>per-file badges + version deltas"]
```

Why this is safe: `rename()` is atomic on the same filesystem, and PHP has already loaded the
running script into memory (and opcache) for the current request. Replacing the file on disk
therefore cannot corrupt the request in flight; the new version takes effect from the next
request — which the redirect causes.

The redirect is built with `strtok($_SERVER['REQUEST_URI'], '?')`, so it preserves the served
path (correct in a subdirectory) and drops the old query string, and `&force=true` is
propagated explicitly.

> [!NOTE]
> If phase 1 cannot replace `updater.php` — because the local file is not recognised as an
> MD.Viewer file — phase 2 reports it as `skipped (conflict)` with the reason. That is the
> pre-write guard working as intended, not a failure. Pass `force=true` if you genuinely want to
> overwrite it.

---

## Force reinstall

`&force=true` (browser modes) or `force=1` (machine API) changes three things:

| Behaviour | Normal | Forced |
|---|---|---|
| ETag / SHA-256 cache | Consulted; a `304` or matching hash skips the write | **Bypassed** — every file is re-downloaded |
| Non-MD.Viewer file at a tracked path | Skipped and reported as a conflict | **Overwritten** |
| Result badge | `updated` / `current` / `created` | `force-updated` |

Use it when:

- A partial update left files inconsistent.
- Local files were edited or corrupted.
- You want a byte-exact copy of upstream `main`.
- You intentionally patched a tracked file and now want the patch gone.

```text
https://your-domain.com/docs/updater.php?update=true&force=true
```

> [!WARNING]
> `force` discards local modifications to tracked files. If you self-hosted Tailwind or Mermaid
> by editing `md.php` or `js/md/md.js`, a force update **reverts those edits**. Keep them as a
> patch script and re-apply afterwards. See [[Installation and Deployment]].

The result page footer carries an amber **↺ Force reinstall all** button so the option is
visible after a normal update too.

---

## Backups

Before every replacement — update or force reinstall — the current local file is copied to
`md.backup/{localVersion}/{relative-path}`, preserving the directory structure:

```text
md.backup/
├── 2.17.0/
│   ├── md.php
│   ├── updater.php
│   ├── js/md/md.js
│   ├── js/md/settings.js
│   ├── js/md/tooltips.js
│   ├── js/md/upload.js
│   ├── css/md/md.css
│   ├── css/md/settings.css
│   └── css/md/tooltips.css
├── 2.18.0/
│   └── …
├── 2.18.0-pre-restore/
│   └── …
└── .state/
    └── md_php.json …
```

Rules:

- The version used for the directory name is the **local** version of `md.php` at the time of
  the update (`localVersion('md.php')`), so the directory is named after what you had, not what
  you are getting.
- Phase 1 backs up `updater.php` under its own local version.
- `README.md` and `LICENSE` are **never** backed up.
- Backups are **never deleted** by the application. Disk growth is your responsibility.
- Directory creation uses `0755`; the copy is a plain `@copy()` with error suppression, so a
  permission failure does not abort the update. Verify your backups exist after the first
  update.

> [!TIP]
> Because backups are never pruned, a host that updates often accumulates directories. Prune
> deliberately:
> ```bash
> cd /var/www/html/docs/md.backup
> ls -1d */ | grep -v pre-restore | sort -V | head -n -3
> # review, then remove
> ```
> Keep at least the current and previous version, and every `-pre-restore` directory until you
> have confirmed the restore worked.

---

## Rollback

Two entry points: `?restore=` (HTML result page) and `action=restore` (JSON for the panel).

```mermaid
flowchart TD
    A["restore requested"] --> B{"ALLOW_RESTORE ?"}
    B -- no --> C["403"]
    B -- yes --> D{"version = 'latest' ?"}
    D -- yes --> E["Scan md.backup/,<br/>keep dirs with ≥1 tracked file,<br/>version_compare desc, take first"]
    D -- no --> F{"Matches<br/>/^[a-zA-Z0-9.\-]+$/ ?"}
    F -- no --> G["400 Invalid version"]
    F -- yes --> H["Use as-is"]
    E --> I{"Backup dir exists ?"}
    H --> I
    I -- no --> J["404 Backup not found"]
    I -- yes --> K["currentVer = localVersion('md.php')"]
    K --> L["For each TRACKED_FILE:"]
    L --> M{"In the backup ?"}
    M -- no --> N["status = skipped (not in backup)"]
    M -- yes --> O["Back up the CURRENT file to<br/>{currentVer}-pre-restore/"]
    O --> P["atomicWrite(localPath, backupContent)"]
    P -- fail --> Q["status = error<br/>'Write failed — check permissions'"]
    P -- ok --> R["Delete md.backup/.state/{slug}.json<br/>so the next check does a full fetch"]
    R --> S["status = restored<br/>from → to version delta"]
    N --> T["Result page: 'Restored from vX.Y.Z'"]
    Q --> T
    S --> T
```

Key properties:

- **Rollback of a rollback is always possible.** The current state is backed up to
  `{version}-pre-restore/` before anything is overwritten. The `?restore=` path names that
  directory with the `-pre-restore` suffix; the `action=restore` JSON path backs up under
  `currentVer` — in both cases a recoverable copy is made first.
- **Files absent from the backup are skipped, not deleted.** Restoring an older backup that
  predates a newly tracked file leaves that file in place and reports
  `skipped (not in backup)`.
- **State is invalidated** per restored file, so the next update check performs a full fetch
  rather than trusting a now-stale ETag.
- **The version string is validated** before it is ever used to build a path, which is what
  makes `?restore=../../etc` impossible.

### Verify a rollback works — before you need it

```bash
# On a staging copy only
cd /var/www/html/staging
grep -m1 -oP '(?<=\* Version: )\S+' md.php          # note the current version
ls md.backup/                                        # note available backups

# Enable restore temporarily
sed -i 's/^ALLOW_RESTORE = false/ALLOW_RESTORE = true/' .md.ini
curl -s 'http://localhost:8080/updater.php?restore=latest' -o restore.html
grep -o 'Restored from v[0-9.]*' restore.html
grep -m1 -oP '(?<=\* Version: )\S+' md.php          # should now be the backup's version
sed -i 's/^ALLOW_RESTORE = true/ALLOW_RESTORE = false/' .md.ini
```

```text
2.18.0
2.17.0   2.18.0   2.18.0-pre-restore
Restored from v2.18.0
2.17.0
```

> [!TIP]
> Run this once on staging after installation. Knowing that rollback works is worth more during
> an incident than discovering how it works.

---

## The `index.php` hard link

MD.Viewer can create a hard link named `index.php` pointing at `md.php`, so the directory index
serves the viewer. Gated by `ALLOW_CREATE_INDEX_PHP_LINK` (default `true`).

| Action | Method | Behaviour |
|---|---|---|
| `index_status` | GET | Reports whether the link exists; returns `{disabled:true}` when the flag is off |
| `index_create` | POST | Creates the hard link; **409** if a *regular* `index.php` already exists (v3.1.1) |
| `index_remove` | POST | Removes the link |

```bash
stat -c '%h %i %n' index.php md.php
```

```text
2 1234567 index.php
2 1234567 md.php
```

A link count of `2` and identical inodes confirm it is a hard link, not a copy.

> [!WARNING]
> Hard links require the same filesystem and, on Windows, NTFS. They also mean `index.php` and
> `md.php` are **the same file** — editing one edits both, and an update to `md.php` updates
> `index.php` automatically. Before removing `index.php` manually, confirm it is the app's link
> and not a file you own.
>
> Because `index.php` is not in `TRACKED_FILES`, the updater never writes it directly; it exists
> only as a link to a tracked file.

---

## Operational runbook

### Recommended: update from a shell

```bash
#!/usr/bin/env bash
set -euo pipefail
DIR=/var/www/html/docs
STAMP=$(date +%Y%m%d-%H%M%S)

cd "$DIR"

# 1. Record where we are
OLD=$(grep -m1 -oP '(?<=\* Version: )\S+' md.php)
echo "current md.php: $OLD"

# 2. Back up outside the web root
BK="/var/backups/mdviewer/$OLD-$STAMP"
mkdir -p "$BK"
cp -a md.php updater.php js css README.md LICENSE "$BK/"
sha256sum md.php updater.php js/md/*.js css/md/*.css > "$BK/baseline.sha256"

# 3. Fetch to a staging directory and diff first
STAGE=$(mktemp -d)
for f in md.php updater.php js/md/md.js js/md/settings.js js/md/tooltips.js \
         js/md/upload.js css/md/md.css css/md/settings.css css/md/tooltips.css; do
  mkdir -p "$STAGE/$(dirname "$f")"
  curl -fsSL "https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main/$f" \
    -o "$STAGE/$f"
done
diff -ru --brief "$DIR" "$STAGE" || true
echo "--- review the header changelogs ---"
head -40 "$STAGE/md.php"

read -r -p "Apply? [y/N] " ans
[[ "$ans" == "y" ]] || { echo "aborted"; exit 1; }

# 4. Apply
cp -a "$STAGE"/. "$DIR"/
NEW=$(grep -m1 -oP '(?<=\* Version: )\S+' "$DIR/md.php")
echo "updated: $OLD -> $NEW"

# 5. Re-apply local patches (self-hosted assets, etc.) here

# 6. Smoke test
curl -fsS -o /dev/null -w 'viewer: %{http_code}\n' "http://127.0.0.1/md.php"
sha256sum -c "$BK/baseline.sha256" 2>/dev/null | grep -c ': FAILED' || true
```

### Rollback procedure

```bash
DIR=/var/www/html/docs
ls -1 /var/backups/mdviewer/           # or: ls -1 $DIR/md.backup/
BK=/var/backups/mdviewer/2.17.0-20261014-091200
cp -a "$BK"/md.php "$BK"/updater.php "$DIR"/
cp -a "$BK"/js "$BK"/css "$DIR"/
grep -m1 -oP '(?<=\* Version: )\S+' "$DIR/md.php"
```

Or, if you kept `ALLOW_RESTORE` enabled on a staging host,
`updater.php?restore=latest`.

### After any update

```bash
# Clear opcache if you use it and did not restart PHP-FPM
sudo systemctl reload php8.3-fpm

# Confirm the assets are the versions you expect
curl -s 'https://your-domain.com/docs/updater.php?api_key='"$KEY"'&action=status&format=json' \
  | python3 -c 'import json,sys;[print(f"{f[\"path\"]:26} {f[\"version\"]}") for f in json.load(sys.stdin)["files"]]'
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

---

## Status values reference

### Per-file statuses

| Value | Meaning |
|---|---|
| `present` | Local file exists (reported by `action=status`) |
| `missing` | No local file |
| `current` | Unchanged — 304, or a 200 whose SHA-256 matched |
| `outdated` | Content differs; caller decides whether to apply |
| `updated` | Replaced after a detected change |
| `force-updated` | Replaced under `force`, bypassing the cache |
| `created` | Did not exist locally; written for the first time |
| `skipped` | Not written — pre-write guard, or absent from the backup during a restore |
| `would_write` | Dry run: this file would have been written |
| `blocked` | `writeBlockedReason()` refused the replacement |
| `error` | Download, hash, read or write failure |
| `restored` | Written back from a backup |

### Step statuses (machine API)

`ok` · `dry-run` · `skip` · `warn` · `error`

### Conflict statuses

| Value | Meaning |
|---|---|
| `ok` | Nothing at the path; safe to write |
| `exists` | The exact tracked path already exists (`managed: true` when it is an MD.Viewer file) |
| `same_name_elsewhere` | A file with the same basename exists at a different path — reported with `existing_path` and `size_bytes` |

The conflict scan indexes every file below the target directory by lower-case basename,
skipping dot-directories, symlinks, `.git`, `md.backup`, `node_modules` and `vendor`, and is
bounded at 20 000 files.

---

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `403` on `?update=true` | `ALLOW_UPDATE = false` (the default) | Intentional. Enable only on hosts you control, then disable again |
| `403` on `?restore=latest` | `ALLOW_RESTORE = false` | Same |
| `403` with `unauthorized` from the API | Wrong or missing `API_KEY` | Read the key from `.md.ini`; prefer the `X-API-Key` header |
| `403` with `api_key_unavailable` | No `API_KEY` in `.md.ini` | Request `updater.php` once so it generates one, or add it manually |
| `403` on a legitimate same-origin request | Cross-site guard: `Origin`/`Referer` names another host | v3.11.0 behaviour. Drive it from the same origin, or from a client sending neither header |
| `405` from `action=install` | Sent as GET | `install` requires POST |
| `400` from `?restore=` | Version string outside `[a-zA-Z0-9.\-]` | Use a real version or `latest` |
| `404` from `?restore=X.Y.Z` | No such backup directory | `ls md.backup/` |
| `The cURL extension is required.` | `curl` not loaded | Install and enable `php-curl` |
| `cURL error: …` | No outbound HTTPS, DNS failure, TLS failure | Check egress to `raw.githubusercontent.com`; the timeout is 15 s |
| `Downloaded content too small — aborting` | Payload under 64 bytes — usually a proxy error page or a 404 body | Inspect what the proxy returns for the raw URL |
| `Existing <file> is not an MD.Viewer file — skipped` | Pre-write guard: the file lacks a ` * Version: X.Y.Z` marker | Expected. Use `force` only if you are certain |
| `Target path <name> is a directory — skipped` | A directory sits where a tracked file belongs | Remove or rename the directory |
| `Write failed — check permissions` | Web user cannot write the file or its directory | Fix ownership; the updater writes `0644` and creates dirs `0755` |
| Update succeeds but the page is unchanged | OPcache served the old script | Reload PHP-FPM, or enable `opcache.validate_timestamps` |
| `No backups found in md.backup/` | No update has ever run | Run one update to create the first backup |
| Restore reports many `skipped (not in backup)` | The backup predates those tracked files | Expected; the files were left in place |

---

## See also

- [[Machine API]] — the JSON interface, envelope, actions and a full worked session
- [[Configuration Reference]] — `ALLOW_UPDATE`, `ALLOW_RESTORE`, `ALLOW_CREATE_INDEX_PHP_LINK`, `API_KEY`
- [[Security Hardening Guide]] — the supply-chain analysis and why `ALLOW_UPDATE = false` is the right default
- [[Installation and Deployment]] — update paths that do not involve the updater, and asset patching
- [[Architecture]] — `RawFileUpdater`, `docRoot()` and the state files
- [[Troubleshooting]] — update and restore failures in symptom order
- [[Changelog and Versioning]] — how versions are recorded and why the header comment matters
