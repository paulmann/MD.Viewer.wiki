# Getting Started

This page takes you from an empty directory to a working MD.Viewer installation, explains
the one naming rule that drives all routing, and shows how to verify that each part of the
system is behaving. It assumes you can run commands on a machine with PHP installed and
that you will finish by reading [[Installation and Deployment]] for a real web server.

## Contents

- [Before you start](#before-you-start)
- [Step 1 — Obtain the files](#step-1--obtain-the-files)
- [Step 2 — Understand the naming rule](#step-2--understand-the-naming-rule)
- [Step 3 — Create your first document](#step-3--create-your-first-document)
- [Step 4 — Run it](#step-4--run-it)
- [Step 5 — Verify the installation](#step-5--verify-the-installation)
- [Step 6 — Read `.md.ini`](#step-6--read-mdini)
- [Step 7 — Add the updater](#step-7--add-the-updater)
- [A production-shaped first install](#a-production-shaped-first-install)
- [Common first-run problems](#common-first-run-problems)
- [See also](#see-also)

---

## Before you start

| Check | Command | Expected |
|---|---|---|
| PHP version | `php -v` | 8.3 or newer |
| `mbstring` loaded | `php -m \| grep -i mbstring` | `mbstring` |
| `curl` loaded | `php -m \| grep -i curl` | `curl` |
| Writable target | `test -w /var/www/html/docs && echo ok` | `ok` |

```bash
php -v
```

```text
PHP 8.3.14 (cli) (built: Oct  1 2026 08:22:31) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.3.14, Copyright (c) Zend Technologies
```

> [!NOTE]
> The `8.3+` requirement is **documented, not enforced**. Neither `md.php` nor
> `updater.php` calls `version_compare()` against `PHP_VERSION`, so an older runtime will
> load the scripts and fail later on syntax or behaviour differences rather than telling
> you up front. Check the version yourself. `curl` *is* enforced: `RawFileUpdater`'s
> constructor throws `RuntimeException('The cURL extension is required.')` when the
> extension is missing.

---

## Step 1 — Obtain the files

### Option A — Git clone

```bash
git clone https://github.com/paulmann/MD.Viewer.git /var/www/html/docs
```

### Option B — Release archive

The repository publishes no Git tags and no GitHub Releases, so download the branch
archive instead:

```bash
cd /tmp
wget https://github.com/paulmann/MD.Viewer/archive/refs/heads/main.tar.gz
tar -xzf main.tar.gz
mkdir -p /var/www/html/docs
cp -r MD.Viewer-main/{md.php,updater.php,README.md,LICENSE,js,css} /var/www/html/docs/
```

### Option C — One-file bootstrap

Copy **only** `updater.php` to the target directory and let it fetch the rest. This is the
fastest path on a shared host where you have FTP and nothing else.

```bash
cd /var/www/html/docs
wget https://raw.githubusercontent.com/paulmann/MD.Viewer/main/updater.php
```

Then either open `updater.php?update=true` in a browser after setting `ALLOW_UPDATE = true`
in the `.md.ini` it creates, or drive it over the machine API — see step 7 and
[[Machine API]].

The minimum file set for the viewer alone is:

```text
md.php
css/md/md.css
css/md/settings.css
css/md/tooltips.css
js/md/md.js
js/md/settings.js
js/md/tooltips.js
js/md/upload.js
```

`updater.php` is optional but required for updates, uploads, clipboard saving and the
`index.php` link management.

---

## Step 2 — Understand the naming rule

> [!IMPORTANT]
> **`md.php` renders `md.md`.** The default document name is derived from the script's own
> filename: `pathinfo(__FILE__, PATHINFO_FILENAME) . '.md'`.

This single rule replaces a router:

| Script you deploy | Document it renders by default |
|---|---|
| `md.php` | `md.md` |
| `docs.php` | `docs.md` |
| `guide.php` | `guide.md` |
| `api.php` | `api.md` |

Copy the script under a new name and you have another independent viewer instance in the
same directory tree, with its own default document, sharing the same assets and the same
`.md.ini`. Any document can also be opened explicitly with `?file=relative/path.md`
regardless of naming.

If the matching document does **not** exist, the same URL switches to the recursive file
browser instead of returning an error. That fallback is a feature, not a failure mode —
see [[File Browser and Routing]].

---

## Step 3 — Create your first document

```bash
cd /var/www/html/docs
cat > md.md <<'EOF'
# Welcome: MD.Viewer is running

This first paragraph becomes the page description.

## What you are looking at

Everything on this page was produced server-side by `md.php`.

## What to read next

- [Installation and Deployment](?file=README.md)
- A footnote reference[^1]

[^1]: Footnotes render as a linked superscript with a hover preview.
EOF
```

Two details in that sample are worth knowing immediately:

- `# Welcome: MD.Viewer is running` — with `SPLIT_TITLE_BY_COLON` on (the default), the
  text before the colon becomes the hero title and `<title>`, and the text after it becomes
  the hero paragraph. See [[Authoring Guide]].
- The document has **two headings besides the H1**. The table of contents is only rendered
  when at least two headings are collected *after* the first H1 is stripped from the body,
  so a document with a single H1 and one H2 shows no TOC. See [[Authoring Guide]].

---

## Step 4 — Run it

### PHP built-in server (testing only)

```bash
cd /var/www/html/docs
php -S localhost:8080
```

```text
[Thu Oct 16 09:12:04 2026] PHP 8.3.14 Development Server (http://localhost:8080) started
```

Open `http://localhost:8080/md.php`.

> [!WARNING]
> The built-in server is single-threaded, has no access controls and is documented by the
> PHP project as unsuitable for production. Use it to verify an install, never to publish
> one.

### Existing Apache / Nginx / IIS host

Point the server's document root or a virtual host at the directory and open
`https://your-domain.com/docs/md.php`. Configuration samples for all three servers, plus
Caddy, are in [[Installation and Deployment]].

---

## Step 5 — Verify the installation

Work through these five checks. Each one exercises a different subsystem.

### 1. Viewer mode

```bash
curl -s -o /dev/null -w '%{http_code}\n' 'http://localhost:8080/md.php'
```

```text
200
```

The response should contain a hero `<h1>` and `<title>Welcome</title>`.

### 2. `.md.ini` was created

```bash
ls -la /var/www/html/docs/.md.ini && head -8 /var/www/html/docs/.md.ini
```

```text
-rw-r--r-- 1 www-data www-data 1284 Oct 16 09:12 /var/www/html/docs/.md.ini
; MD.Viewer server-side configuration
; Edit this file to hard-override settings.
; Changes here cannot be undone from the Settings panel.
```

If the file is missing, the web-server user cannot write to the directory. See
[[Troubleshooting]].

### 3. File browser mode

```bash
mv md.md md.md.off
curl -s 'http://localhost:8080/md.php' | grep -o 'Markdown Files Browser'
mv md.md.off md.md
```

```text
Markdown Files Browser
```

### 4. Path validation is active

```bash
curl -s 'http://localhost:8080/md.php?file=../../../etc/passwd' | grep -o 'Access denied or file not found[^<]*'
```

```text
Access denied or file not found. Path validation failed.
```

> [!NOTE]
> A refused path returns **HTTP 200** carrying the file browser page with that banner — not
> a 4xx. This is deliberate: the viewer never confirms or denies the existence of a path
> outside the browse root.

### 5. Raw download works

```bash
curl -sD - -o /dev/null 'http://localhost:8080/md.php?file=md.md&download=1' | grep -iE '^(HTTP|content-type|x-content|content-disposition)'
```

```text
HTTP/1.1 200 OK
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="md.md"; filename*=UTF-8''md.md
```

An invalid path on the same endpoint returns `404` with the plain-text body
`File not found.`

---

## Step 6 — Read `.md.ini`

The generated file contains six keys plus a commented-out seventh. All defaults are the
safe ones.

```ini
; MD.Viewer server-side configuration

DISABLE_UPLOAD    = true     ; hide and refuse the "Upload .md" button
DISABLE_CLIPBOARD = false    ; allow the Clipboard Preview button
DISABLE_SAVE_CLIPBOARD_TO_FILE = true   ; refuse "Save to File"
ALLOW_UPDATE = false         ; refuse ?update=true and the panel's update controls
ALLOW_RESTORE = false        ; refuse ?restore= and the panel's backup list
ALLOW_CREATE_INDEX_PHP_LINK = true      ; allow index.php hard-link management
; BROWSE_DIR = /share/       ; optional: publish documents from another directory
```

Two things to understand now:

- **Keys are appended automatically.** On every load, `md.php` checks for the keys it knows
  and appends any that are missing, with their defaults. An upgrade never requires you to
  edit this file.
- **`API_KEY` is not here yet.** The viewer does not create it. It is generated by
  `updater.php` on its first request, in the form `mdv_` followed by 48 hexadecimal
  characters from `random_bytes(24)`.

> [!CAUTION]
> `.md.ini` is read server-side only and is never sent to a browser, but it is a dotfile in
> your web root. If your server is configured to serve dotfiles, it becomes downloadable
> and leaks your `API_KEY`. Block dotfiles at the web server — a ready-made rule is in
> [[Installation and Deployment]].

Full key-by-key documentation, including per-directory overrides, is in
[[Configuration Reference]].

---

## Step 7 — Add the updater

### Enable the browser mode

```bash
sed -i 's/^ALLOW_UPDATE = false/ALLOW_UPDATE = true/' /var/www/html/docs/.md.ini
grep ALLOW_UPDATE /var/www/html/docs/.md.ini
```

```text
ALLOW_UPDATE = true
```

Then open `https://your-domain.com/docs/updater.php`. Without parameters it shows an
information page listing every tracked file with its local version and a present/missing
badge. Action buttons appear only for the flags you have enabled.

```text
https://your-domain.com/docs/updater.php?update=true
https://your-domain.com/docs/updater.php?update=true&force=true
```

With the defaults, both of those answer **403**.

### Or use the machine API

The API needs no `ALLOW_UPDATE`; its credential is `API_KEY`.

```bash
cd /var/www/html/docs
php -r 'echo "hit updater once\n";'   # or simply request the page in a browser
grep -o 'mdv_[0-9a-f]*' .md.ini
```

```text
mdv_9f2c1ab47de05c6f8a13b9d24e7f0c58a1b6d3e4927cf058
```

```bash
KEY=mdv_9f2c1ab47de05c6f8a13b9d24e7f0c58a1b6d3e4927cf058
curl -s "http://localhost:8080/updater.php?api_key=$KEY&action=status&format=json" | head -c 400
```

```json
{"ok":true,"action":"status","version":"2.18.0","steps":[{"step":"status","status":"ok","ms":0,"detail":"All tracked files present"}],"files":[{"path":"md.php","status":"present","version":"2.18.0"}, ...
```

> [!WARNING]
> Treat `API_KEY` as a **write credential for your web root**. Anyone holding it can call
> `action=install` and replace all eleven tracked files with whatever
> `raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main` currently serves. Keep
> `ALLOW_UPDATE = false` on production hosts, keep the key out of shell history and
> version control, and read [[Security Hardening Guide]].

Full updater documentation, including backups, rollback and the integrity model, is in
[[Self-Updater Guide]] and [[Machine API]].

---

## A production-shaped first install

A minimal but defensible starting configuration:

```bash
sudo mkdir -p /var/www/html/docs
sudo chown -R www-data:www-data /var/www/html/docs
cd /var/www/html/docs

# 1. Code
sudo -u www-data git clone https://github.com/paulmann/MD.Viewer.git .

# 2. Documents in a separate directory the viewer publishes
sudo mkdir -p /var/www/markdown
sudo chown -R www-data:www-data /var/www/markdown

# 3. Runtime directories the app writes to
sudo -u www-data mkdir -p md.backup/.state
sudo -u www-data chmod 0755 md.backup md.backup/.state

# 4. Generate .md.ini, then harden it
sudo -u www-data php -S 127.0.0.1:8999 >/dev/null 2>&1 &
sleep 2 && curl -s -o /dev/null http://127.0.0.1:8999/md.php
kill %1

# 5. Lock the flags you do not need
sudo -u www-data tee -a .md.ini >/dev/null <<'EOF'

BROWSE_DIR = /var/www/markdown
EOF
sudo chmod 0640 .md.ini
sudo chown www-data:www-data .md.ini
```

Leave `ALLOW_UPDATE = false` and `ALLOW_RESTORE = false`. Update deliberately, from a
shell, with a backup — not from a browser tab.

---

## Common first-run problems

| Symptom | Cause | Fix |
|---|---|---|
| Blank page, HTTP 500 | Missing `mbstring` | `apt install php8.3-mbstring` (or your distribution's equivalent), then restart PHP-FPM |
| `.md.ini` never appears | Web-server user cannot write to the directory | `chown www-data:www-data` the install directory |
| Page renders with no styling | `css/md/` and `js/md/` not copied, or assets 404 | Copy both directories; check the browser's network tab |
| Page renders unstyled and the console shows a Tailwind error | No internet access from the reader's browser | Self-host a compiled Tailwind CSS build — see [[Performance and Caching]] |
| "Access denied or file not found" for a file you can see listed | The name contains a character outside the whitelist | See the whitelist in [[File Browser and Routing]]; v2.16.0 and v2.18.0 widened it to Unicode letters, marks and dashes |
| Document opens but no table of contents | Fewer than two headings after the H1 | Add headings, or check `AUTO_TOC` |
| `updater.php` says the cURL extension is required | `curl` not loaded | Install and enable `php-curl` |
| `?update=true` returns 403 | `ALLOW_UPDATE = false` (the default) | Intentional. Set it to `true` only on hosts you control |

More, with diagnostics, in [[Troubleshooting]].

---

## See also

- [[Installation and Deployment]] — Apache, Nginx, IIS, Caddy, permissions and dotfile blocking
- [[Configuration Reference]] — every `.md.ini` key and feature toggle
- [[File Browser and Routing]] — the four request modes in detail
- [[Security Hardening Guide]] — required reading before a public deployment
- [[Troubleshooting]] — symptom-driven fixes
