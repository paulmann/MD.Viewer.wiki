# Performance & Caching

MD.Viewer has **no caching layer of its own**. Every request re-reads `.md.ini`, and in viewer
mode re-parses and re-renders the whole document; in browser mode it re-walks the directory
tree. That is a deliberate consequence of having no database and no build step — and it means
performance work happens in PHP's opcode cache, your reverse proxy, and the front-end asset
chain.

## Contents

- [Where the time goes](#where-the-time-goes)
- [Server-side: OPcache](#server-side-opcache)
- [Server-side: PHP tuning](#server-side-php-tuning)
- [Reverse-proxy caching](#reverse-proxy-caching)
- [The third-party asset chain](#the-third-party-asset-chain)
- [Self-hosting the front end](#self-hosting-the-front-end)
- [Document-size effects](#document-size-effects)
- [File browser scan cost](#file-browser-scan-cost)
- [Measurement](#measurement)
- [A tuned reference configuration](#a-tuned-reference-configuration)
- [See also](#see-also)

---

## Where the time goes

```mermaid
flowchart LR
    subgraph Server["Server (per request)"]
      A["parse_ini_file<br/>.md.ini"] --> B["per-directory .md.ini chain<br/>up to 3 files"]
      B --> C["file_get_contents<br/>the document"]
      C --> D["render pipeline<br/>~14 regex passes per inline segment"]
      D --> E["glossary tokenizer<br/>over the whole HTML"]
      E --> F["template emit<br/>~45 KB of HTML"]
    end
    subgraph Browser["Reader's browser"]
      G["HTML parse"] --> H["cdn.tailwindcss.com<br/>JIT runtime"]
      H --> I["Google Fonts<br/>2 families, 7 weights"]
      I --> J["js/md/*.js<br/>4 files"]
      J --> K["Mermaid ESM<br/>only if a diagram exists"]
    end
    F --> G
```

Two facts dominate:

1. **The server cost is small and roughly constant.** `md.php` is a single 202 KB script; with
   OPcache it is compiled once. The render pipeline is regex-heavy but linear in document size.
2. **The browser cost is dominated by third-party origins.** `cdn.tailwindcss.com` is the
   *development* build of Tailwind: a JavaScript runtime that scans the DOM and generates CSS in
   the browser on every page load. That is far more expensive than any server-side rendering
   MD.Viewer does, and it is render-blocking.

> [!IMPORTANT]
> If you optimise only one thing, **self-host a compiled Tailwind stylesheet**. It removes a
> render-blocking third-party script, eliminates browser-side CSS generation, cuts first-paint
> latency substantially, works offline, and — unlike any other change here — lets you drop
> `'unsafe-inline'` from your CSP. See [below](#self-hosting-the-front-end).

---

## Server-side: OPcache

`md.php` is 4709 lines and `updater.php` is 2799. Without OPcache both are recompiled on every
request.

```ini
; /etc/php/8.3/fpm/conf.d/10-opcache.ini
opcache.enable = 1
opcache.enable_cli = 0
opcache.memory_consumption = 128
opcache.interned_strings_buffer = 16
opcache.max_accelerated_files = 10000
opcache.validate_timestamps = 1
opcache.revalidate_freq = 2
opcache.save_comments = 1
opcache.jit_buffer_size = 64M
opcache.jit = tracing
```

> [!WARNING]
> `opcache.save_comments = 1` is required. The updater extracts ` * Version: X.Y.Z` from the
> first 1000 bytes of each file, and `extractVersion()` reads the file from disk — but if you
> ever refactor to read versions through reflection, stripped comments would break it. More
> practically: **do not** set `opcache.save_comments = 0`, which some "optimisation" guides
> recommend; it invalidates a large body of PHP software.

`opcache.validate_timestamps = 1` with `revalidate_freq = 2` means an update takes effect within
two seconds. If you prefer determinism, set `validate_timestamps = 0` and reload PHP-FPM after
every deploy:

```bash
sudo systemctl reload php8.3-fpm
```

> [!NOTE]
> A common post-update symptom — "the update succeeded but the page is unchanged" — is stale
> OPcache, not a failed update. Verify with the machine API, which reads versions from disk:
> ```bash
> curl -s -H "X-API-Key: $KEY" "$BASE/updater.php?action=status&format=json" \
>   | python3 -c 'import json,sys;[print(f["path"],f["version"]) for f in json.load(sys.stdin)["files"]]'
> ```

Confirm OPcache is actually running:

```bash
php -i | grep -E 'opcache.enable|opcache.memory' 
```

```text
opcache.enable => On => On
opcache.memory_consumption => 128 => 128
```

---

## Server-side: PHP tuning

```ini
; Realism over defaults for a documentation site
memory_limit = 128M            ; the render pipeline holds the document plus its HTML
max_execution_time = 30          ; the parser's own guard assumes ~30 s
upload_max_filesize = 2M         ; matches the application's upload cap exactly
post_max_size = 3M               ; a little above, for multipart overhead
max_input_vars = 1000
expose_php = Off                 ; removes X-Powered-By
allow_url_fopen = Off            ; the updater uses cURL, not fopen wrappers
mbstring.func_overload = 0       ; must be 0 — the renderer relies on mb_* semantics
```

`mbstring.func_overload` deserves emphasis: the renderer mixes `strlen` (byte) and `mb_str*`
(character) deliberately — for example `strlen($file) > MAX_FILE_PARAM_LENGTH` is a **byte**
check by design, while `mb_strtolower` and `mb_substr` are character checks. Any overload
setting other than `0` changes those semantics and can break validation. It is deprecated and
removed in PHP 8, but legacy hosts still carry it.

Realistic resource expectations for a single document render:

| Document size | Peak memory | Notes |
|---|---|---|
| 10 KB | ~6 MB | Typical article |
| 100 KB | ~12 MB | Long reference document |
| 1 MB | ~30 MB | Near the 2 MB clipboard cap |

Measure on your own content — the regex pipeline's memory is dominated by the intermediate
strings it builds, which are several multiples of the source.

---

## Reverse-proxy caching

The application sends **no `Cache-Control` on viewer pages**. Caching is therefore entirely your
proxy's decision, and it is the single highest-leverage server-side optimisation available: a
cached document costs zero PHP.

> [!CAUTION]
> **Do not cache blindly.** Two request shapes must be excluded:
>
> - `POST /md.php` — the clipboard preview renders user-supplied content. Caching it would serve
>   one visitor's paste to another.
> - `?file=…&download=1` — already sends `Cache-Control: no-store`.
>
> Also be aware that reader preferences travel as **cookies** (`mdv_feat_*`). If you cache on the
> URL alone, the first reader's toggles are baked into the cached HTML and served to everyone.
> Either vary on the relevant cookies, or hard-lock the toggles in `.md.ini` so cookies cannot
> affect output — which is the cleaner answer for a publication.

### Nginx

```nginx
# Define in the http block
proxy_cache_path /var/cache/nginx/mdv levels=1:2 keys_zone=mdv:20m
                 max_size=500m inactive=60m use_temp_path=off;

# A cache key that ignores reader-preference cookies, because the toggles are
# hard-locked in .md.ini on this host
map $http_cookie $mdv_cookie_key {
    default "";
}

server {
    # …

    location = /md.php {
        # Never cache the clipboard preview or downloads
        if ($request_method = POST) {
            proxy_pass http://php_upstream;
            break;
        }
        if ($arg_download = "1") {
            proxy_pass http://php_upstream;
            break;
        }

        proxy_cache mdv;
        proxy_cache_key "$scheme$request_method$host$request_uri$mdv_cookie_key";
        proxy_cache_valid 200 10m;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
        proxy_cache_lock on;                 # collapse concurrent misses into one PHP call
        proxy_cache_revalidate on;
        add_header X-Cache-Status $upstream_cache_status always;

        proxy_pass http://php_upstream;
    }

    # Versioned static assets: cache hard
    location ~* \.(css|js)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
        try_files $uri =404;
    }
}
```

With `fastcgi_pass` instead of a proxy, use `fastcgi_cache` with the same key and validity
directives; the shape is identical.

> [!TIP]
> `proxy_cache_lock on` matters more than it looks. A cold cache with ten concurrent readers of
> the same document would otherwise produce ten PHP renders. With the lock, one render populates
> the entry and the rest wait.

### Varnish (VCL sketch)

```vcl
vcl 4.1;

backend mdv { .host = "127.0.0.1"; .port = "8080"; }

sub vcl_recv {
    # Never cache writes or downloads
    if (req.method == "POST")              { return (pass); }
    if (req.url ~ "[?&]download=1")        { return (pass); }
    if (req.url ~ "^/updater\.php")        { return (pass); }

    # Reader preferences are hard-locked server-side, so strip the cookies
    unset req.http.Cookie;
    return (hash);
}

sub vcl_backend_response {
    if (bereq.url ~ "\.(css|js)$") {
        set beresp.ttl = 30d;
        set beresp.http.Cache-Control = "public, immutable";
    } else {
        set beresp.ttl = 10m;
        set beresp.grace = 1h;      # serve stale while revalidating
    }
    unset beresp.http.Set-Cookie;
}
```

### Cloudflare / CDN

Cacheable: `*.css`, `*.js`, and `GET /md.php?file=…` **without** `download=1`.
Bypass: anything `POST`, any URL with `download=1`, all of `/updater.php`, `/.md.ini`,
`/md.backup/`.

```text
Cache Rule 1:  URI Path contains "/updater.php"     → Bypass cache
Cache Rule 2:  URI Query contains "download"        → Bypass cache
Cache Rule 3:  HTTP Method is POST                  → Bypass cache
Cache Rule 4:  File extension in {css,js}           → Cache, Edge TTL 30 days
```

> [!WARNING]
> If you put a CDN in front, remember the page itself references `cdn.tailwindcss.com`,
> `fonts.googleapis.com` and `cdn.jsdelivr.net`. Your CDN caches your HTML; those three still go
> straight to their own origins from the reader's browser. Self-hosting is the only way to
> collapse that.

### Invalidation

Because the app sets no cache headers, your proxy's TTL governs staleness. After editing a
document:

```bash
# Nginx: purge the entry (requires ngx_cache_purge)
curl -s -X PURGE 'https://docs.example.com/md.php?file=guide/install.md'

# Cloudflare
curl -s -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE/purge_cache" \
     -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     --data "{\"files\":[\"https://docs.example.com/md.php?file=guide/install.md\"]}"

# Varnish
varnishadm ban 'req.url ~ "^/md.php"'
```

A 10-minute TTL is usually a good trade for documentation: edits appear within minutes, and the
cache hit rate stays high. If you need immediate visibility, drop to 60 s and rely on
`proxy_cache_lock` to keep PHP load bounded.

---

## The third-party asset chain

Verified external references, and their cost:

| Asset | Loaded by | Blocking? | Cost | Notes |
|---|---|---|---|---|
| `https://cdn.tailwindcss.com` | `md.php` `<script src>` | **yes** | **High** — a JIT runtime that scans the DOM and generates CSS in the browser | The *development* build; its own authors document it as unsuitable for production |
| `https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Sora:wght@600;700;800&display=swap` | `md.php` `<link rel=stylesheet>` | yes (stylesheet) | Moderate — 7 weights across 2 families | `preconnect` to `fonts.googleapis.com` and `fonts.gstatic.com` is present, `display=swap` avoids invisible text |
| `https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs` | `js/md/md.js` dynamic `import()` | no | High **but conditional** — only when a `pre.mermaid` exists | `@11` is a floating major version; no SRI |
| `https://raw.githubusercontent.com/…` | `updater.php` cURL | n/a | Only during updates | Server-side egress |

None carries a Subresource Integrity attribute.

Two good decisions are already in place and worth preserving:

- **Mermaid is lazy.** A page with no diagram never downloads it. The check is
  `document.querySelectorAll('pre.mermaid').length === 0` → return.
- **`display=swap`** on the font link means text paints immediately in a fallback face.

The Tailwind runtime is the outlier: it is the largest single cost on the page, it is
render-blocking, and it does work at runtime that a build step would normally do once.

---

## Self-hosting the front end

This removes the Tailwind runtime, the font dependency and the Mermaid CDN — improving latency,
offline behaviour, supply-chain exposure and your CSP all at once.

### 1. Generate a compiled Tailwind stylesheet

The templates use Tailwind utility classes inline, so a one-off build produces a small static
file:

```bash
mkdir -p /tmp/twbuild && cd /tmp/twbuild
npm init -y >/dev/null
npm install --save-dev tailwindcss@3 >/dev/null

cat > tailwind.config.js <<'EOF'
module.exports = {
  darkMode: 'class',
  content: ['/var/www/html/docs/md.php',
            '/var/www/html/docs/js/md/*.js'],
  theme: { extend: {
    fontFamily: {
      sans: ['Inter', 'ui-sans-serif', 'system-ui', 'sans-serif'],
      display: ['Sora', 'Inter', 'ui-sans-serif', 'system-ui', 'sans-serif'],
    },
  } },
  plugins: [],
};
EOF

cat > input.css <<'EOF'
@tailwind base;
@tailwind components;
@tailwind utilities;
EOF

npx tailwindcss -i input.css -o tailwind.css --minify
ls -lh tailwind.css
```

```text
-rw-r--r-- 1 user user 41K Oct 16 10:02 tailwind.css
```

Read the `tailwind.config` block that `md.php` emits (it defines `darkMode: 'class'` and the
`fontFamily` extensions) and mirror it exactly, or the compiled sheet will diverge from the
runtime one.

### 2. Vendor Mermaid, pinned

```bash
cd /var/www/html/docs
mkdir -p vendor
curl -fsSL -o vendor/mermaid.esm.min.mjs \
  https://cdn.jsdelivr.net/npm/mermaid@11.4.1/dist/mermaid.esm.min.mjs
sha256sum vendor/mermaid.esm.min.mjs | tee vendor/mermaid.sha256
```

Pinning an exact version replaces the floating `@11`, and recording the hash gives you the
integrity check the CDN reference lacks.

### 3. Vendor the fonts, or drop them

```bash
cd /var/www/html/docs/vendor
mkdir -p fonts
curl -fsSL -A 'Mozilla/5.0' \
  'https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Sora:wght@600;700;800&display=swap' \
  -o fonts.css
grep -oE 'https://[^)]+\.woff2' fonts.css | sort -u | while read -r u; do
  curl -fsSL -o "fonts/$(basename "$u")" "$u"
done
sed -i 's#https://fonts.gstatic.com/[^)]*/#fonts/#g' fonts.css
```

Or simply delete the font `<link>` and let the `ui-sans-serif, system-ui` fallbacks in the
Tailwind config take over — often the best choice for an internal site.

### 4. Patch the references

```bash
cd /var/www/html/docs

# Tailwind runtime → compiled stylesheet
sed -i 's#<script src="https://cdn.tailwindcss.com"></script>#<link rel="stylesheet" href="vendor/tailwind.css">#' md.php

# Mermaid CDN → local copy
sed -i 's#https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs#vendor/mermaid.esm.min.mjs#' js/md/md.js

# Google Fonts → local sheet
sed -i 's#https://fonts.googleapis.com/css2?family=Inter[^"]*#vendor/fonts.css#' md.php

grep -c 'cdn.tailwindcss\|jsdelivr\|fonts.googleapis' md.php js/md/md.js
```

```text
md.php:0
js/md/md.js:0
```

### 5. Now you can use a strict CSP

```nginx
add_header Content-Security-Policy "default-src 'none'; script-src 'self'; style-src 'self'; font-src 'self'; img-src * data:; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
```

No `'unsafe-inline'`, no third-party script origins. Note this still does **not** neutralise the
raw-HTML passthrough in the renderer — an injected `<script>` from a Markdown document is
blocked by `script-src 'self'`, but an injected `<img onerror=…>` is blocked too, which is the
real win. See [[Security Hardening Guide]].

> [!CAUTION]
> `md.php` and `js/md/md.js` are **tracked files**. A `force` update reverts these edits. Keep
> steps 1–4 as an idempotent script and re-run it after every update, or maintain a fork and
> point `RAW_BASE` at it. Record your baseline so you notice:
> ```bash
> sha256sum md.php js/md/md.js > /var/backups/mdviewer/local-patches.sha256
> ```

---

## Document-size effects

The render cost is linear in document size but with a large constant, because
`inlineMarkdown()` runs roughly fourteen `preg_replace`/`preg_replace_callback` passes over each
inline segment, and `applyGlossaryTooltipsToHtml()` then tokenises the entire generated HTML
character by character.

| Factor | Effect |
|---|---|
| Document length | Linear, dominant term |
| Number of glossary terms | The tooltip pass builds one combined alternation regex over all terms; many terms lengthens it |
| Number of tables | Each is scanned twice — once by the glossary parser, once by the renderer |
| Number of inline code spans | Each is a placeholder plus a restore pass; universal-pattern parsing runs on each |
| Fenced code volume | Cheap — extracted once by `stripCodeBlocks()` and restored at the end |
| Images | Cheap — extracted before escaping |
| Heading count | Cheap, but drives TOC size |

Practical guidance:

- **Split very large documents.** A 1 MB Markdown file will render, but it is a poor reading
  experience and a poor use of the pipeline. The clipboard cap is 2 MB; treat 200 KB as a
  sensible per-document ceiling.
- **Watch the glossary term count.** If a document has hundreds of tables, the combined regex
  grows. `GLOSSARY_TOOLTIPS = false` removes that pass entirely.
- **`stripCodeBlocks()` runs several times** — for sources, glossary, headings and section
  removal. Long code-heavy documents pay that repeatedly. It is still cheap relative to inline
  rendering, but it is not free.

> [!NOTE]
> There is a hard failure mode to be aware of. Before v2.16.0, an inline code span containing a
> `<` not followed by `-` (shapes such as `` `--basetemp=<path>` `` or `` `<T>` ``) made
> `parseUniversalPattern()` loop without consuming input until the 30 s PHP limit, answering
> **HTTP 500 with an empty body**. That is fixed. If you see a 500 on a specific document with an
> older `md.php`, update.

---

## File browser scan cost

Browser mode walks the tree on **every request** — there is no index.

| Limit | Value | Effect |
|---|---|---|
| `MAX_SCAN_DEPTH` | 3 | Bounds traversal depth |
| `MAX_FILES_SCAN` | 10 000 | Bounds total entries examined; exceeding it stops the scan and logs |
| Skipped | dotfiles, dot-directories, non-regular files, non-`.md` extensions, symlink escapes | Reduces work and prevents leaks |

Cost drivers:

- **Total directory entries**, not just `.md` files — the iterator visits everything before
  filtering. A tree with 50 000 image files costs a full traversal even though it lists nothing.
- **Filesystem latency.** Network mounts (NFS, SMB) make this dramatically slower than local
  disk. Avoid pointing `BROWSE_DIR` at a network share.
- **`getRealPath()` per file** — one `realpath()` syscall each, for the symlink containment check.

Mitigations:

1. **Cache the browser page aggressively at the proxy.** It is the most cacheable response the
   application produces, and the least likely to need sub-minute freshness.
2. **Keep the browse root shallow and free of unrelated files.** Do not point it at a directory
   that also holds images, build output or a `node_modules`.
3. **Prefer viewer mode.** A document with a `## Contents` of internal anchors costs one file
   read; a browser page costs a full traversal.
4. **Use `BROWSE_DIR`** to point at a curated content directory rather than a mixed one.

```bash
# See what the scanner has to walk
find /var/www/markdown -type f | wc -l
find /var/www/markdown -type f -name '*.md' | wc -l
find /var/www/markdown -mindepth 4 | head
```

```text
8412
126
```

That tree lists 126 files but examines 8412 — and anything at depth 4 or beyond is invisible.

---

## Measurement

### Server-side timing

```bash
for i in 1 2 3 4 5; do
  curl -s -o /dev/null -w 'total=%{time_total}s ttfb=%{time_starttransfer}s size=%{size_download}B\n' \
    'http://localhost:8080/md.php'
done
```

```text
total=0.041s ttfb=0.039s size=47119B
total=0.012s ttfb=0.011s size=47119B
total=0.011s ttfb=0.010s size=47119B
total=0.011s ttfb=0.010s size=47119B
total=0.011s ttfb=0.010s size=47119B
```

The first request compiles; subsequent ones are OPcache hits. `time_starttransfer` is the number
that matters — it is your whole server-side cost.

### Isolating the render from the I/O

```bash
php -r '
$t = microtime(true);
require "md.php";
' 2>/dev/null || true

# Better: time the pipeline directly
php -r '
$md = file_get_contents("md.md");
$t = microtime(true);
for ($i = 0; $i < 20; $i++) { $n = strlen($md); }
printf("baseline %.2f ms\n", (microtime(true) - $t) * 1000);
'
```

For real profiling use Xdebug or Excimer against a staging copy — never on production.

### Browser-side

The DevTools **Network** panel, filtered to third-party origins, tells you immediately what the
asset chain costs:

| Look for | Meaning |
|---|---|
| `cdn.tailwindcss.com` blocking time | The JIT runtime; usually the largest single entry |
| Number of `fonts.gstatic.com` requests | One per weight actually used |
| `mermaid.esm.min.mjs` present | Your document has a diagram — and pays ~1 MB |
| `Largest Contentful Paint` | Dominated by the font and Tailwind chain |

A Lighthouse run against a stock install typically flags the Tailwind runtime and the
unminified development build first.

---

## A tuned reference configuration

The complete set of changes, in priority order:

```text
1. OPcache enabled, 128 MB, validate_timestamps=1 revalidate_freq=2      ← biggest server win
2. Compiled Tailwind stylesheet vendored, CDN runtime removed            ← biggest browser win
3. Reverse-proxy cache on GET /md.php (10 min TTL), POST and downloads bypassed
4. proxy_cache_lock on, to collapse concurrent misses
5. Fonts self-hosted or dropped; 30d immutable cache on css/js
6. Mermaid vendored and pinned to an exact version
7. Strict CSP: script-src 'self', no unsafe-inline                       ← only possible after 2/5/6
8. upload_max_filesize=2M, post_max_size=3M to match the app's own caps
9. expose_php=Off
10. Browse root kept shallow and free of unrelated files
```

Expected result on a typical article: server time under 15 ms warm, first paint no longer
waiting on a third-party JIT runtime, and full functionality with no reader internet access.

```ini
; .md.ini — hard-lock the toggles so proxy caching is safe
AUTO_NUMBERING        = true
AUTO_TOC              = true
GLOSSARY_TOOLTIPS     = true
PARAGRAPH_BREAK_STYLE = double-br
FEATURE_EMOJI         = true
```

Hard-locking means reader cookies cannot change the output, so one cached HTML serves everyone.
If you would rather let readers personalise, vary the cache on the `mdv_feat_*` cookies instead
— at a substantial hit-rate cost.

---

## See also

- [[Installation and Deployment]] — where the proxy and header configuration lives
- [[Security Hardening Guide]] — the CSP that self-hosting makes possible, and the supply-chain argument
- [[Architecture]] — the render pipeline whose cost this page describes
- [[Configuration Reference]] — hard-locking toggles so caching is safe
- [[File Browser and Routing]] — scan limits and what the browser has to walk
- [[Troubleshooting]] — slow pages, stale caches and the OPcache symptom
