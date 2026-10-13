# Installation & Deployment

MD.Viewer deploys by copying files. There is no installer, no build, no migration and no
service to supervise — just PHP scripts and assets in a web-served directory. This page covers
every supported host, the permissions the application actually needs, and the hardening that
belongs in the web server rather than in `.md.ini`.

## Contents

- [What you are deploying](#what-you-are-deploying)
- [Prerequisites](#prerequisites)
- [Choose an installation method](#choose-an-installation-method)
- [Method 1 — Git clone](#method-1--git-clone)
- [Method 2 — Archive copy](#method-2--archive-copy)
- [Method 3 — One-file bootstrap](#method-3--one-file-bootstrap)
- [Apache](#apache)
- [Nginx](#nginx)
- [IIS](#iis)
- [Caddy](#caddy)
- [PHP built-in server](#php-built-in-server)
- [Permissions and writable paths](#permissions-and-writable-paths)
- [Separating code from content](#separating-code-from-content)
- [TLS, headers and dotfiles](#tls-headers-and-dotfiles)
- [Self-hosting the front-end assets](#self-hosting-the-front-end-assets)
- [Post-install verification](#post-install-verification)
- [Updating an installation](#updating-an-installation)
- [Uninstalling](#uninstalling)
- [See also](#see-also)

---

## What you are deploying

Eleven files are managed by the updater; the viewer itself needs eight of them.

```text
<install dir>/
├── md.php                  v2.18.0   ← required
├── updater.php             v3.14.0   ← optional (updates, uploads, API)
├── css/md/
│   ├── md.css              v2.2.2    ← required
│   ├── settings.css        v2.9.0    ← required
│   └── tooltips.css        v2.4.5    ← required
├── js/md/
│   ├── md.js               v2.7.0    ← required
│   ├── settings.js         v2.11.0   ← required
│   ├── tooltips.js         v2.4.5    ← required
│   └── upload.js           v2.9.1    ← required for uploads
├── README.md               v2.11.3   ← optional
├── LICENSE                 v1.0.0    ← required by the MIT attribution clause
└── .md.ini                           ← created automatically on first request
```

Directories created at runtime, as needed:

```text
uploads.md/          first upload or Save to File, when BROWSE_DIR is unset
md.backup/           first update or restore
md.backup/.state/    ETag + SHA-256 cache per tracked file
```

> [!NOTE]
> The MIT license here carries an attribution clause: the copyright notice, the permission
> notice **and the repository link** must be included in all copies or substantial portions of
> the software. Keep `LICENSE` in place when you redistribute.

---

## Prerequisites

| Requirement | Check | Notes |
|---|---|---|
| PHP 8.3+ | `php -v` | Documented, **not enforced at runtime** — there is no `version_compare()` guard in either script |
| `mbstring` | `php -m \| grep -i mbstring` | Required for rendering |
| `curl` | `php -m \| grep -i curl` | Required by the updater; `RawFileUpdater::__construct` throws `RuntimeException('The cURL extension is required.')` without it |
| Web server | — | Apache, Nginx, Caddy, IIS, or the built-in server for testing |
| Writable install dir | `test -w . && echo ok` | For `.md.ini` auto-creation and auto-append |
| Outbound HTTPS | — | Only for updates, to `raw.githubusercontent.com` |
| Reader internet access | — | For the Tailwind, Google Fonts and Mermaid CDNs, unless self-hosted |

```bash
php -v && php -m | tr '\n' ' ' | grep -o 'mbstring\|curl'
```

```text
PHP 8.3.14 (cli) (built: Oct  1 2026 08:22:31) (NTS)
mbstring
curl
```

Installing on Debian/Ubuntu:

```bash
sudo apt update
sudo apt install -y php8.3-fpm php8.3-cli php8.3-mbstring php8.3-curl
php -m | grep -E 'mbstring|curl'
```

> [!WARNING]
> The version requirement is advisory. On PHP 8.1 or 8.2 the scripts may load and then fail on
> a syntax or behaviour difference rather than telling you up front. Test on the version you
> will actually run. (The project was verified working on PHP 8.2.34 in a sandbox, but 8.3 is
> the documented target.)

---

## Choose an installation method

| Method | Best when | Needs |
|---|---|---|
| **Git clone** | You control the host and want `git pull` updates | `git`, shell access |
| **Archive copy** | No Git on the host, or an air-gapped transfer | `wget`/`curl` or SFTP |
| **One-file bootstrap** | Shared hosting with FTP only; you want the app to fetch itself | `updater.php`, `ALLOW_UPDATE` or `API_KEY`, outbound HTTPS |

---

## Method 1 — Git clone

```bash
sudo mkdir -p /var/www/html/docs
sudo chown -R "$USER":www-data /var/www/html/docs
git clone https://github.com/paulmann/MD.Viewer.git /var/www/html/docs
cd /var/www/html/docs
printf '# Hello, World\n\nThis is my documentation.\n\n## Second heading\n\nSo the TOC appears.\n\n## Third heading\n\nMore content.\n' > md.md
```

```text
Cloning into '/var/www/html/docs'...
remote: Enumerating objects: 612, done.
remote: Counting objects: 100% (612/612), done.
Receiving objects: 100% (612/612), 1.31 MiB | 8.2 MiB/s, done.
```

> [!NOTE]
> A Git clone leaves a `.git/` directory inside your web root. It contains the full history and
> is a common information-disclosure mistake. Either block `/.git/` at the web server, or
> clone elsewhere and copy the files:
> ```bash
> git clone --depth 1 https://github.com/paulmann/MD.Viewer.git /tmp/mdv
> rsync -a --exclude '.git' /tmp/mdv/ /var/www/html/docs/
> ```

---

## Method 2 — Archive copy

The repository publishes **no Git tags and no GitHub Releases**, so use the branch archive:

```bash
cd /tmp
wget -q https://github.com/paulmann/MD.Viewer/archive/refs/heads/main.tar.gz
tar -xzf main.tar.gz
sudo mkdir -p /var/www/html/docs
sudo cp -r MD.Viewer-main/{md.php,updater.php,README.md,LICENSE,js,css} /var/www/html/docs/
sudo chown -R www-data:www-data /var/www/html/docs
```

Verify the file set:

```bash
cd /var/www/html/docs && find . -type f | sort
```

```text
./LICENSE
./README.md
./css/md/md.css
./css/md/settings.css
./css/md/tooltips.css
./js/md/md.js
./js/md/settings.js
./js/md/tooltips.js
./js/md/upload.js
./md.php
./updater.php
```

Do not copy `tools/` into a web-served directory — it is a PowerShell engineering harness with
no runtime role.

---

## Method 3 — One-file bootstrap

Upload **only** `updater.php`, then let it fetch everything else. This is the intended path on
shared hosting.

```bash
cd /public_html/docs
wget -q https://raw.githubusercontent.com/paulmann/MD.Viewer/main/updater.php
```

Request it once so it creates `.md.ini` (and, uniquely, `API_KEY`):

```bash
curl -s -o /dev/null -w '%{http_code}\n' 'https://your-domain.com/docs/updater.php'
```

```text
200
```

```bash
grep -E '^(ALLOW_UPDATE|API_KEY)' .md.ini
```

```text
ALLOW_UPDATE = false
API_KEY = mdv_9f2c1ab47de05c6f8a13b9d24e7f0c58a1b6d3e4927cf058
```

Now pick one of two paths.

### Browser path

Set `ALLOW_UPDATE = true` in `.md.ini`, then open:

```text
https://your-domain.com/docs/updater.php?update=true
```

### Machine-API path (no `ALLOW_UPDATE` needed)

The API key is its own credential:

```bash
KEY=mdv_9f2c1ab47de05c6f8a13b9d24e7f0c58a1b6d3e4927cf058

# 1. See what is missing — no network I/O, no writes
curl -s "https://your-domain.com/docs/updater.php?api_key=$KEY&action=status&format=json" \
  | python3 -m json.tool | head -20

# 2. Dry-run the conflict report — never writes
curl -s "https://your-domain.com/docs/updater.php?api_key=$KEY&action=conflicts&format=json&dry_run=1" \
  | python3 -m json.tool | head -20

# 3. Install for real
curl -s -X POST "https://your-domain.com/docs/updater.php?api_key=$KEY&action=install&format=json" \
  | python3 -m json.tool | head -30
```

What the bootstrap does:

1. Creates `.md.ini` with safe defaults if absent.
2. Downloads all eleven tracked files from GitHub.
3. Creates missing `js/md/` and `css/md/` with `0755` permissions.
4. Writes files `0644` atomically (`tempnam` → `LOCK_EX` write → `rename`).
5. Includes itself in the final list and reports per-file status.

> [!CAUTION]
> Set `ALLOW_UPDATE = false` again as soon as the bootstrap completes. Leaving it `true` on a
> public host lets any visitor replace all eleven files in your web root with the current
> contents of upstream `main`. See [[Security Hardening Guide]].

Full details in [[Machine API]] and [[Self-Updater Guide]].

---

## Apache

### With `mod_php` or PHP-FPM

```apache
<VirtualHost *:443>
    ServerName docs.example.com
    DocumentRoot /var/www/html/docs
    DirectoryIndex md.php index.php

    <Directory /var/www/html/docs>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # PHP-FPM
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php/php8.3-fpm.sock|fcgi://localhost"
    </FilesMatch>

    ErrorLog  ${APACHE_LOG_DIR}/docs-error.log
    CustomLog ${APACHE_LOG_DIR}/docs-access.log combined
</VirtualHost>
```

### Recommended `.htaccess`

> [!IMPORTANT]
> The repository ships **no `.htaccess`**. Everything below is a recommended addition, not a
> project-supplied file.

```apache
# /var/www/html/docs/.htaccess

# Never serve dotfiles — this protects .md.ini (which holds API_KEY)
<FilesMatch "^\.">
    Require all denied
</FilesMatch>

# Never serve backups, updater state or the engineering harness
RedirectMatch 404 ^/.*md\.backup/.*$
RedirectMatch 404 ^/.*\.state/.*$
RedirectMatch 404 ^/.*\.git/.*$
RedirectMatch 404 ^/tools/.*$

# Remove the updater from the attack surface if you do not use it
# <Files "updater.php">
#     Require all denied
# </Files>

Options -Indexes

# Security headers (requires mod_headers)
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "DENY"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
Header always set Content-Security-Policy "default-src 'none'; script-src 'self' 'unsafe-inline' https://cdn.tailwindcss.com https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.tailwindcss.com; font-src 'self' https://fonts.gstatic.com; img-src * data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'"

# Match the application's own 2 MB clipboard/upload cap
LimitRequestBody 2097152
```

> [!WARNING]
> That CSP includes `'unsafe-inline'` for scripts, which is **required by
> `cdn.tailwindcss.com`** and therefore does **not** block an injected inline `<script>` or an
> `onerror=` handler. It still delivers `frame-ancestors 'none'`, `connect-src 'self'` and
> `default-src 'none'`. For a strict `script-src 'self'` you must self-host the assets — see
> [below](#self-hosting-the-front-end-assets).

Enable the modules:

```bash
sudo a2enmod headers rewrite proxy_fcgi
sudo systemctl reload apache2
```

---

## Nginx

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name docs.example.com;

    root  /var/www/html/docs;
    index md.php index.php;

    ssl_certificate     /etc/letsencrypt/live/docs.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/docs.example.com/privkey.pem;

    client_max_body_size 2m;      # matches the app's own 2 MB cap

    # Deny dotfiles (.md.ini, .state), backups and the harness
    location ~ /\.            { deny all; return 404; }
    location ^~ /md.backup/   { deny all; return 404; }
    location ^~ /tools/       { deny all; return 404; }

    # Uncomment to remove the updater entirely
    # location = /updater.php { deny all; return 404; }

    # Rate-limit the anonymous clipboard render endpoint
    limit_req_zone $binary_remote_addr zone=mdvpost:10m rate=5r/m;

    location = /md.php {
        limit_req zone=mdvpost burst=10 nodelay;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    # Long-lived caching for the versioned assets
    location ~* \.(css|js)$ {
        expires 7d;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Content-Security-Policy "default-src 'none'; script-src 'self' 'unsafe-inline' https://cdn.tailwindcss.com https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://cdn.tailwindcss.com; font-src 'self' https://fonts.gstatic.com; img-src * data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
}

server {
    listen 80;
    server_name docs.example.com;
    return 301 https://$host$request_uri;
}
```

> [!NOTE]
> The upstream README's Nginx sample omits the dotfile denial and the security headers. Use the
> version above. `limit_req_zone` must be declared in the `http` block if it is not already;
> placing it inside `server` works on modern Nginx but moving it up is cleaner.

`nginx -t && systemctl reload nginx`

---

## IIS

1. Install PHP 8.3 via the Web Platform Installer or manually, and register it as a FastCGI
   handler.
2. Enable the `mbstring` and `curl` extensions in `php.ini`.
3. Create the site with its physical path at the install directory, and set the default
   document to `md.php`.
4. Add request filtering and headers:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <defaultDocument>
      <files>
        <clear />
        <add value="md.php" />
      </files>
    </defaultDocument>

    <security>
      <requestFiltering>
        <hiddenSegments>
          <add segment="md.backup" />
          <add segment=".state" />
          <add segment="tools" />
          <add segment=".git" />
        </hiddenSegments>
        <fileExtensions>
          <add fileExtension=".ini" allowed="false" />
          <add fileExtension=".bak" allowed="false" />
          <add fileExtension=".json" allowed="false" />
        </fileExtensions>
        <requestLimits maxAllowedContentLength="2097152" />
      </requestFiltering>
    </security>

    <httpProtocol>
      <customHeaders>
        <add name="X-Content-Type-Options" value="nosniff" />
        <add name="X-Frame-Options" value="DENY" />
        <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
        <add name="Strict-Transport-Security" value="max-age=63072000; includeSubDomains" />
      </customHeaders>
    </httpProtocol>

    <staticContent>
      <clientCache cacheControlMode="UseMaxAge" cacheControlMaxAge="7.00:00:00" />
    </staticContent>
  </system.webServer>
</configuration>
```

> [!WARNING]
> Denying `.ini` at the request-filter level is essential on IIS: without it, `.md.ini` —
> including your `API_KEY` — may be downloadable. Verify with
> `curl -sI https://host/.md.ini`; it must return `404` or `403`.

> [!NOTE]
> The `index.php` hard-link feature uses PHP's `link()`, which on Windows requires **NTFS** and
> the **same volume**. On FAT or a cross-volume layout, leave
> `ALLOW_CREATE_INDEX_PHP_LINK = false`.

PHP settings for IIS (`php.ini`):

```ini
extension=mbstring
extension=curl
expose_php = Off
display_errors = Off
log_errors = On
error_log = C:\inetpub\logs\php-mdviewer-error.log
upload_max_filesize = 2M
post_max_size = 3M
max_execution_time = 30
```

---

## Caddy

Caddy is the shortest correct configuration, because automatic HTTPS is the default:

```caddyfile
docs.example.com {
    root * /var/www/html/docs
    encode zstd gzip

    @dotfiles path /\.md\.ini /\.state/* /md.backup/* /tools/* /.git/*
    respond @dotfiles 404

    php_fastcgi unix//run/php/php8.3-fpm.sock {
        index md.php
    }
    file_server

    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        Strict-Transport-Security "max-age=63072000; includeSubDomains"
        Content-Security-Policy "default-src 'none'; script-src 'self' 'unsafe-inline' https://cdn.tailwindcss.com https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src * data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'"
        -Server
    }

    request_body {
        max_size 2MB
    }
}
```

`caddy validate --config Caddyfile && caddy reload`

---

## PHP built-in server

For testing only:

```bash
cd /var/www/html/docs
php -S localhost:8080
```

```text
[Thu Oct 16 09:12:04 2026] PHP 8.3.14 Development Server (http://localhost:8080) started
```

Open `http://localhost:8080/md.php`. Requests are logged to the terminal:

```text
[Thu Oct 16 09:12:41 2026] 127.0.0.1:52344 [200]: GET /md.php
```

> [!WARNING]
> The built-in server is single-threaded, has no access control, serves every file in the
> directory (including `.md.ini`) and is documented by the PHP project as unsuitable for
> production. Never expose it.

---

## Permissions and writable paths

| Path | Owner | Mode | Write needed? | Why |
|---|---|---|---|---|
| `md.php`, `updater.php` | deploy user | `0644` | only during an update | Executed, not written |
| `js/md/`, `css/md/` | deploy user | `0755` / `0644` | only during an update | Static assets |
| `.md.ini` | web user | **`0640`** | **yes** | Auto-created and auto-appended on every load |
| Browse root | author/CI user | `0755` | only if uploads are enabled | Documents |
| `uploads.md/` | web user | `0755` | yes, if uploads enabled | Upload and Save-to-File destination |
| `md.backup/` | web user | `0755` | yes, if updates enabled | Versioned backups |
| `md.backup/.state/` | web user | `0755` | yes, if updates enabled | ETag + SHA-256 cache |

```bash
cd /var/www/html/docs

# Code is read-only for the web user
sudo chown -R root:www-data .
sudo find . -type d -exec chmod 0755 {} \;
sudo find . -type f -exec chmod 0644 {} \;

# .md.ini must be writable by the app but not world-readable
sudo chown www-data:www-data .md.ini
sudo chmod 0640 .md.ini

# Only if you use the updater
sudo mkdir -p md.backup/.state
sudo chown -R www-data:www-data md.backup
sudo chmod 0750 md.backup

# Only if you enable uploads
sudo mkdir -p uploads.md
sudo chown www-data:www-data uploads.md
sudo chmod 0755 uploads.md
```

> [!TIP]
> The updater writes files `0644` and creates directories `0755`. If your deploy user is not
> the web user, an update will fail on permissions. Either run updates as the web user, or
> give both users a shared group with `0770` on `md.backup/`.

> [!IMPORTANT]
> If `.md.ini` cannot be written, the application still runs — every key falls back to its
> compiled default. The visible symptom is that the file never appears. That is a permissions
> problem, not a code problem.

---

## Separating code from content

The recommended production layout keeps documents out of the application directory:

```bash
sudo mkdir -p /var/www/html/docs          # application
sudo mkdir -p /var/www/markdown           # content
sudo chown -R root:www-data /var/www/html/docs
sudo chown -R ci-user:www-data /var/www/markdown
sudo chmod -R 0755 /var/www/html/docs
sudo chmod -R 0755 /var/www/markdown
```

```ini
; /var/www/html/docs/.md.ini
BROWSE_DIR = /var/www/markdown
```

Benefits:

- An update replaces application files and never touches content.
- A content deployment never touches code.
- The web user needs no write access to the document tree, so even an enabled upload feature
  cannot persist anything.
- The two can be backed up on different schedules.

`BROWSE_DIR` accepts an absolute path, a `DOCUMENT_ROOT`-relative path or an `md.php`-relative
path; the first that resolves to an existing readable directory wins. See
[[Configuration Reference]].

---

## TLS, headers and dotfiles

MD.Viewer sends only two security headers itself: `X-Content-Type-Options: nosniff` on the
raw-download and updater-landing responses, and `Cache-Control: no-store` on downloads.
Verified **absent** from every response: `Content-Security-Policy`, `X-Frame-Options`,
`Strict-Transport-Security`, `Referrer-Policy`, `Permissions-Policy`.

Add them at the edge. The minimum viable set:

| Header | Value | Protects against |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | MIME sniffing of downloads |
| `X-Frame-Options` or CSP `frame-ancestors` | `DENY` / `'none'` | Clickjacking |
| `Content-Security-Policy` | see samples above | Limits what an injected payload can do |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` | Downgrade attacks |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Leaking `?file=` paths to third parties |

> [!CAUTION]
> **Block dotfiles.** `.md.ini` sits in your web root and, once `updater.php` has run, contains
> your `API_KEY` — a write credential for the whole installation. Every sample configuration on
> this page includes the denial; verify it after deploying:
> ```bash
> curl -sI https://docs.example.com/.md.ini | head -1
> ```
> ```text
> HTTP/2 404
> ```

Also deny `/md.backup/` (every previous version of the source) and `/.state/` (ETag cache).

---

## Self-hosting the front-end assets

By default the **reader's browser** loads three third-party origins:

| Asset | Loaded by | Notes |
|---|---|---|
| `https://cdn.tailwindcss.com` | `md.php` `<script src>` | The **development** build of Tailwind; its own authors document it as unsuitable for production |
| `https://fonts.googleapis.com/css2?family=Inter…&family=Sora…` | `md.php` `<link rel=stylesheet>` | Plus preconnects to `fonts.gstatic.com` |
| `https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs` | `js/md/md.js` dynamic `import()` | Loaded **only** when a `pre.mermaid` exists; `@11` is a floating major version |

None carries a Subresource Integrity attribute.

Self-hosting is the only way to get a strict CSP, and it also removes a latency and
availability dependency:

```bash
cd /var/www/html/docs
mkdir -p vendor

# Mermaid, pinned to an exact version
wget -q -O vendor/mermaid.esm.min.mjs \
  https://cdn.jsdelivr.net/npm/mermaid@11.4.1/dist/mermaid.esm.min.mjs

# Fonts: download the woff2 files and build a local @font-face sheet,
# or accept the system font stack by removing the <link>.
```

Then patch the two references:

```bash
# md.php — replace the Tailwind CDN script with a compiled stylesheet
sed -i 's#<script src="https://cdn.tailwindcss.com"></script>#<link rel="stylesheet" href="vendor/tailwind.css">#' md.php

# js/md/md.js — point the dynamic import at the local copy
sed -i "s#https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs#/vendor/mermaid.esm.min.mjs#" js/md/md.js
```

> [!WARNING]
> `md.php` and `js/md/md.js` are **tracked files**. A `force` update will revert these edits.
> Keep the patch as a script and re-apply it after every update, or maintain a fork and point
> `RAW_BASE` at it. Note that replacing the Tailwind runtime with a compiled stylesheet
> requires generating that stylesheet from the classes the templates actually use — a
> one-off `npx tailwindcss` build against `md.php`, `js/*.js` and `css/md/*.css` as input.

Once the CDNs are gone you can drop `'unsafe-inline'`:

```nginx
add_header Content-Security-Policy "default-src 'none'; script-src 'self'; style-src 'self'; font-src 'self'; img-src * data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
```

See [[Performance and Caching]] for the latency argument, which is often enough on its own.

---

## Post-install verification

Run these eight checks. Each exercises a different subsystem.

```bash
BASE=https://docs.example.com

echo "1. viewer responds"
curl -s -o /dev/null -w '   %{http_code}\n' "$BASE/md.php"

echo "2. .md.ini is NOT servable"
curl -s -o /dev/null -w '   %{http_code}\n' "$BASE/.md.ini"

echo "3. backups are NOT servable"
curl -s -o /dev/null -w '   %{http_code}\n' "$BASE/md.backup/"

echo "4. traversal is refused"
curl -s "$BASE/md.php?file=../../../etc/passwd" | grep -c 'Access denied or file not found'

echo "5. download works and is opaque"
curl -sI "$BASE/md.php?file=md.md&download=1" | grep -iE 'content-type|x-content|content-disposition'

echo "6. updater is locked"
curl -s -o /dev/null -w '   %{http_code}\n' "$BASE/updater.php?update=true"

echo "7. headers are present"
curl -sI "$BASE/md.php" | grep -icE 'x-content-type-options|content-security-policy'

echo "8. assets load"
for a in css/md/md.css css/md/settings.css css/md/tooltips.css js/md/md.js js/md/settings.js js/md/tooltips.js js/md/upload.js; do
  printf '   %-28s %s\n' "$a" "$(curl -s -o /dev/null -w '%{http_code}' "$BASE/$a")"
done
```

Expected:

```text
1. viewer responds
   200
2. .md.ini is NOT servable
   404
3. backups are NOT servable
   404
4. traversal is refused
1
5. download works and is opaque
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="md.md"; filename*=UTF-8''md.md
6. updater is locked
   403
7. headers are present
2
8. assets load
   css/md/md.css              200
   css/md/settings.css        200
   css/md/tooltips.css        200
   js/md/md.js                200
   js/md/settings.js          200
   js/md/tooltips.js          200
   js/md/upload.js            200
```

Check 4 returns **HTTP 200** with the denial banner inside the file browser page — that is
correct behaviour, not a failure. See [[File Browser and Routing]].

---

## Updating an installation

Three supported paths, in order of preference for production:

### 1. Git (recommended)

```bash
cd /var/www/html/docs
git fetch --quiet origin
git diff --stat HEAD origin/main
git merge --ff-only origin/main
```

Review the diff **before** merging. `md.php` and `updater.php` each carry a prose changelog in
their header docblock; read it.

### 2. Shell download with a manual backup

```bash
cd /var/www/html/docs
V=$(grep -m1 -oP '(?<=\* Version: )\S+' md.php)
mkdir -p "/var/backups/mdviewer/$V"
cp -a md.php updater.php js css "/var/backups/mdviewer/$V/"

for f in md.php updater.php js/md/md.js js/md/settings.js js/md/tooltips.js \
         js/md/upload.js css/md/md.css css/md/settings.css css/md/tooltips.css \
         README.md LICENSE; do
  curl -fsSL "https://raw.githubusercontent.com/paulmann/MD.Viewer/refs/heads/main/$f" -o "$f" \
    && echo "ok   $f" || echo "FAIL $f"
done
sha256sum md.php updater.php js/md/*.js css/md/*.css | tee /var/backups/mdviewer/current.sha256
```

### 3. The built-in updater

Enable it temporarily, update, then disable it again:

```bash
sed -i 's/^ALLOW_UPDATE = false/ALLOW_UPDATE = true/' .md.ini
curl -s 'https://docs.example.com/updater.php?update=true' -o update.html
sed -i 's/^ALLOW_UPDATE = true/ALLOW_UPDATE = false/' .md.ini
```

> [!CAUTION]
> Do not leave `ALLOW_UPDATE = true` on an internet-reachable host. The window between enabling
> and disabling is a window in which any visitor can write to your web root.

Rollback is available either way — see [[Self-Updater Guide]].

---

## Uninstalling

```bash
cd /var/www/html/docs
ls -a
```

Remove the application and everything it generated:

```bash
rm -f  md.php updater.php README.md LICENSE
rm -rf js css md.backup uploads.md
rm -f  .md.ini index.php          # index.php only if it is the app's hard link
```

> [!WARNING]
> Before removing `index.php`, confirm it is the hard link MD.Viewer created and not a file you
> own. Check whether it is a link to `md.php`:
> ```bash
> stat -c '%h %n' index.php md.php
> ```
> A link count of `2` on both means they are the same inode.

Your `.md` documents are **not** touched by any of this — they were never tracked files. If you
used `BROWSE_DIR`, they live outside the install directory entirely.

---

## See also

- [[Getting Started]] — the five-minute version of this page
- [[Configuration Reference]] — `.md.ini` in full, including `BROWSE_DIR` resolution
- [[Security Hardening Guide]] — the reasoning behind every header and denial above
- [[Self-Updater Guide]] — updates, backups, rollback and the integrity model
- [[Machine API]] — driving the one-file bootstrap from a script or control panel
- [[Performance and Caching]] — asset self-hosting, OPcache and proxy caching
- [[Troubleshooting]] — installation failures and their fixes
