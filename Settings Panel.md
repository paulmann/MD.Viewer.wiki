# Settings Panel

The Settings panel is the reader's control surface. It is opened from the gear icon in the
header, rendered from markup inside `md.php` and driven by `js/md/settings.js`, and it stores
everything in the browser. **It never writes to the server's configuration** — the only
server-affecting actions it offers are the updater's, and those are gated by `.md.ini`.

## Contents

- [Opening the panel](#opening-the-panel)
- [Panel sections](#panel-sections)
- [Reader preferences](#reader-preferences)
- [Feature toggles](#feature-toggles)
- [How settings persist](#how-settings-persist)
- [How hard locks win](#how-hard-locks-win)
- [The conditional maintenance sections](#the-conditional-maintenance-sections)
- [Tooltip inaccuracies to be aware of](#tooltip-inaccuracies-to-be-aware-of)
- [Resetting everything](#resetting-everything)
- [See also](#see-also)

---

## Opening the panel

The gear button in the header toolbar:

```html
<button type="button" id="settings-btn"
        aria-label="Open settings" aria-expanded="false"
        aria-controls="settings-panel" aria-haspopup="dialog" title="Settings">…</button>
```

The panel itself is `#settings-panel`, labelled by `#settings-panel-title`, and closes via
`#settings-close`. It is built as a dialog: `aria-haspopup`, `aria-expanded` and
`aria-controls` are all wired, and it has a dedicated stylesheet (`css/md/settings.css`).

---

## Panel sections

In the order they appear:

| Section | Heading id | Contents | Always visible? |
|---|---|---|---|
| **Font Size** | `settings-font-size-title` | `−` / `+` / `Reset` (`sp-fs-decrease`, `sp-fs-increase`, `sp-fs-reset`, `sp-fs-label`) | yes |
| **Line Spacing** | `settings-line-spacing-title` | `−` / `+` / `Reset` (`sp-lh-*`) | yes |
| **Page Width** | `settings-page-width-title` | Narrow · Medium · Wide (`data-sp-width="reading\|article\|wide"`) | yes |
| **Header Toolbar** | `settings-toolbar-title` | Four independent switches, desktop and mobile | yes |
| **File Browser Sort** | `settings-sort-title` | Default field + default direction | yes |
| **Features** *(reload to apply)* | `settings-features-title` | 17 toggles with hover tooltips (`sp-features`) | yes |
| **Paragraph Break** | `settings-paragraph-break-title` | Double BR · Single Space · Margin (`data-sp-para`) | yes |
| **Storage** | `settings-storage-title` | **Allow Cookies** (`sp-cookie-accept`) | yes |
| **Index File** | `settings-index-title` | Create / Remove `index.php` link, Apply and Reload | only when `ALLOW_CREATE_INDEX_PHP_LINK = true` |
| **Updates** | `settings-updates-title` | Check · Apply · Reinstall · Reload | only when `ALLOW_UPDATE = true` |
| **Backup & Restore** | `settings-backup-title` | Version selector · Restore · Reload | only when `ALLOW_RESTORE = true` |

Sections are rendered conditionally from the server-side flags, and `MDV_CONFIG` carries
`allowUpdate`, `allowRestore` and `allowCreateIndexPhpLink` so the client does not attempt
calls that would be refused.

---

## Reader preferences

These are purely presentational and never touch the server.

### Font size and line spacing

Stepped controls with a live label and a **Reset** button each. They scale the document body
without altering the source.

### Page width

| Choice | `data-sp-width` | Use |
|---|---|---|
| Narrow | `reading` | Long-form prose; the shortest measure |
| Medium | `article` | The default balance |
| Wide | `wide` | Documents dominated by tables and code |

The same three choices appear in the header toolbar as `data-toolbar="width"` switches, with
`aria-pressed` reflecting the current one.

### Header toolbar visibility

Four independent switches, with desktop and mobile controlled separately:

| Switch | Default |
|---|---|
| Show width switcher | on |
| Show width switcher on mobile | **off** — hidden on phones by default |
| Show font and line controls | on |
| Show font and line controls on mobile | **on** — shown on phones by default |

The asymmetry is deliberate: the width switcher is redundant on a narrow screen, while font
controls are more useful there. The toolbar controls carry `data-toolbar="width"` and
`data-toolbar="font"` so each group can be hidden independently.

### File browser sort

| Control | Options |
|---|---|
| Default field | File · Dir · Created · Modified · Size |
| Default direction | Ascending · Descending |

The panel notes: *"Applied when the file list loads. Clicking a column header still sorts by
hand for the current page."*

> [!IMPORTANT]
> This setting is stored **in the browser only** and never reaches the server. The v2.17.0
> change note is explicit: a reader's sort order is a browser preference, so it is not an
> `.md.ini` key and cannot be a per-directory one. The *shipped* default is authored once in
> `md.php` as `SORT_DEFAULT_KEY = 'modified'` and `SORT_DEFAULT_DIR = 'desc'`, and rendered onto
> the table as `data-sort-default` / `data-sort-dir-default` — so the table carries the value it
> is ordered by rather than a second copy of it.
>
> Changing the shipped default for all readers means editing those two constants in source, and
> re-applying the patch after every update because `md.php` is a tracked file.

### Paragraph break

| Choice | `data-sp-para` | Effect |
|---|---|---|
| Double BR | `double-br` | The default; a visible gap element between blocks |
| Single Space | `single-space` | Tighter |
| Margin | `margin` | Separation by CSS margin rather than an inserted element |

This one is a real feature toggle (`PARAGRAPH_BREAK_STYLE`), so unlike the others it *can* be
hard-locked in `.md.ini`.

### Storage — Allow Cookies

> *"When enabled, settings persist between visits. Otherwise, they remain available only for the
> current browser session."*

`sp-cookie-accept` is the master switch for persistence. Server-side, `COOKIE_ACCEPT` is
`define`d to `false` unconditionally and is **not** a `feat()` toggle — it is managed only
through JavaScript and the cookie. When it is off, preferences live for the session; when on,
they survive across visits.

---

## Feature toggles

The **Features** section is marked *"reload to apply"*: these are PHP-side rendering switches,
so a change takes effect on the next page load, not instantly. Seventeen are surfaced.

| Label | Key | Default | What it does |
|---|---|---|---|
| Auto Numbering | `AUTO_NUMBERING` | on | Hierarchical number prefixes on headings, in the body and the TOC |
| Auto TOC | `AUTO_TOC` | on | The "Table of content" panel; suppressed below two headings |
| Footnote Links | `AUTO_FOOTNOTES_LINKS` | on | The generated **Sources List** section |
| Double Line Breaks | `DOUBLE_LINE_BREAKS` | on | `paragraph-gap` spacers between blocks |
| Cypher Patterns | `CYPHER_PATTERNS` | on | Universal-pattern parsing for inline code |
| Universal Patterns | `UNIVERSAL_PATTERNS` | on | Universal-pattern rendering |
| Images | `FEATURE_IMAGES` | on | `![alt](url)` → lazy `<img>` with a fallback caption |
| Ref Links | `FEATURE_REF_LINKS` | on | `[text][key]` resolution |
| Task Lists | `FEATURE_TASK_LISTS` | on | `- [ ]` / `- [x]` checkboxes |
| Footnotes | `FEATURE_FOOTNOTES` | on | `[^id]` references and the footnote section |
| Sub / Sup | `FEATURE_SUBSUP` | on | `~x~` and `^x^` |
| Emoji | `FEATURE_EMOJI` | on | The 16 supported shortcodes |
| Split Title | `SPLIT_TITLE_BY_COLON` | on | Colon-split of the first H1 into title + subtitle |
| Glossary Tooltips | `GLOSSARY_TOOLTIPS` | on | Hover definitions from glossary tables |
| File List: Show Download Icon | `FEATURE_DOWNLOAD_ICON` | on | Per-row download control in the browser |
| File: Show Download Button | `FEATURE_DOWNLOAD_BUTTON` | on | Download control in the document toolbar |
| File: Show Copy Button | `FEATURE_COPY_BUTTON` | on | Copy control in the document toolbar |

`PARAGRAPH_BREAK_STYLE` is the eighteenth toggle, presented separately as a three-way choice
rather than a switch.

Every toggle carries a hover tooltip explaining what it does and how it affects rendering.
Those tooltips use the **same `.g-tooltip` bubble and positioning engine** as the glossary
tooltips — same visual style, same dark-mode support, same touch and keyboard behaviour — so no
additional CSS is required. See [[Authoring Guide]] for the glossary engine.

> [!IMPORTANT]
> The three download/copy toggles are **interface gates, not access control** — this is the
> project's own wording, and the panel's tooltip for `FEATURE_DOWNLOAD_ICON` says so directly:
> *"Interface only — the file is readable by anyone the viewer already allows to read it."*
> Turning them off hides the controls; `?file=…&download=1` still answers for any path the
> validator allows.

---

## How settings persist

```mermaid
flowchart LR
    P["Settings panel"] -->|"writes"| C["Cookies<br/>mdv_feat_NAME"]
    P -->|"writes"| L["localStorage<br/>theme · width · font · line height ·<br/>toolbar visibility · sort · cookie consent"]
    C -->|"sent on next request"| S["md.php"]
    S -->|"feat() reads cookie<br/>unless .md.ini overrides"| R["Rendered page"]
    S -->|"emits"| M["window.MDV_CONFIG"]
    M --> J["Client JS<br/>(hides controls, gates handlers)"]
    L --> J
```

| Category | Storage | Survives reload | Survives new visit |
|---|---|---|---|
| Feature toggles | cookie `mdv_feat_<NAME>` | yes | yes, if cookies allowed |
| Theme, width, font size, line height | browser storage | yes | yes, if cookies allowed |
| Toolbar visibility | browser storage | yes | yes, if cookies allowed |
| File browser sort | browser storage | yes | yes, if cookies allowed |
| Clipboard source text | `sessionStorage` | yes | **no** — tab session only |

The cookie name is exactly `mdv_feat_` followed by the toggle name, which is why
`feat()` can look up any toggle generically:

```php
$key = 'mdv_feat_' . $name;
if (!isset($_COOKIE[$key])) return $default;
$val = $_COOKIE[$key];
if (is_bool($default)) return $val === '1';
return $val !== '' ? $val : $default;
```

Boolean toggles read the literal strings `'1'` and `'0'`. The string toggle
(`PARAGRAPH_BREAK_STYLE`) reads the raw value, so any non-empty string is accepted — the
renderer only special-cases the three known values.

> [!NOTE]
> Because the toggles travel as cookies, they are per-browser and per-reader. Two people
> reading the same document can see different numbering, different widths and different emoji
> behaviour. Nothing about a reader's choices reaches the server's configuration or its logs
> beyond the cookie header itself.

> [!TIP]
> You can set a toggle by hand to test it without the panel:
> ```bash
> curl -s -H 'Cookie: mdv_feat_AUTO_NUMBERING=0' http://localhost:8080/md.php \
>   | grep -c 'heading-number'
> ```
> ```text
> 0
> ```

---

## How hard locks win

Adding a toggle name to `.md.ini` removes it from reader control entirely.

```mermaid
flowchart TD
    A["feat(NAME, default)"] --> B{"NAME in<br/>_MDV_INI_OVERRIDE ?"}
    B -- yes --> C["return the .md.ini value<br/>cookie ignored"]
    B -- no --> D{"cookie mdv_feat_NAME ?"}
    D -- yes --> E["return the cookie value"]
    D -- no --> F["return the compiled default"]
```

PHP cannot redefine a constant, so `.md.ini` values for the feature keys are staged in
`$GLOBALS['_MDV_INI_OVERRIDE']` at load time and `feat()` consults that map first.

> [!WARNING]
> A hard-locked toggle is **still displayed in the panel**. The reader can move the switch and
> the cookie is written — but the server ignores it on the next request. There is no visual
> indication that a toggle is locked. If you hard-lock features, tell your readers, or they will
> report the panel as broken.

```ini
; .md.ini — readers cannot change these
AUTO_NUMBERING = false
AUTO_TOC       = true
FEATURE_EMOJI  = false
```

Full key list in [[Configuration Reference]].

---

## The conditional maintenance sections

### Index File

Visible when `ALLOW_CREATE_INDEX_PHP_LINK = true` (the default).

| Control | id | Action |
|---|---|---|
| ⬡ Create index.php link | `sp-index-create` | `index_create` |
| ✕ Remove index.php link | `sp-index-remove` | `index_remove` |
| ↺ Apply and Reload | `sp-apply-reload` | reload after a change |
| *(status line)* | `sp-index-status` | `index_status` |

Creates or removes a **hard link** named `index.php` pointing at `md.php`, so the directory
index serves the viewer. `index_create` answers **409** if a *regular* `index.php` already
exists — it will not clobber a file you own. When the flag is off, `index_status` returns
`{disabled:true}` rather than refusing, so the panel can render an accurate disabled state.

> [!NOTE]
> Hard links require the same filesystem and, on Windows, NTFS. A hard link means `index.php`
> and `md.php` are the same inode: an update to one updates both. Confirm before deleting
> manually:
> ```bash
> stat -c '%h %i %n' index.php md.php
> ```
> A link count of `2` with identical inodes means it is the app's link.

### Updates

Visible when `ALLOW_UPDATE = true`.

| Control | id | Action | Method |
|---|---|---|---|
| ↻ Check for Updates | `sp-check-updates` | `check` | GET |
| ↓ Apply Updates | `sp-apply-updates` | `apply` | POST |
| ↺ Reinstall Files | `sp-reinstall-btn` | `apply` with force | POST |
| ↺ Reload Page | `sp-reload-after-update` | — | — |

Check reports per-file local and remote versions. Apply backs up then replaces. Reinstall
bypasses the ETag/SHA cache and permits overwriting non-MD.Viewer files. All three are
server-side gated by `requireAllowUpdate()` regardless of what the panel shows, and all
mutating ones pass the same-origin guard.

### Backup & Restore

Visible when `ALLOW_RESTORE = true`.

| Control | id | Action |
|---|---|---|
| Backup version selector | `sp-backup-select` | populated from `backups` |
| *(metadata line)* | `sp-backup-meta` | date and file count per version |
| ↩ Restore | — | `restore` (POST) |
| ↺ Reload Page | `sp-reload-after-restore` | — |

The selector lists versions found in `md.backup/` with their dates and file counts. Restoring
first backs up the current files, then writes the selected version back and invalidates the
ETag state so the next check does a full fetch.

Full mechanics, including rollback-of-a-rollback, in [[Self-Updater Guide]].

> [!CAUTION]
> These two sections are the panel's only route to changing files on the server. They are
> hidden by default because `ALLOW_UPDATE` and `ALLOW_RESTORE` both default to `false`, and each
> action re-checks its flag server-side. Never enable them on an internet-reachable host.

---

## Tooltip inaccuracies to be aware of

The panel's tooltips are helpful but a few overstate what the code does. Verified corrections:

| Toggle | Tooltip says | Actually |
|---|---|---|
| **Emoji** | *"Supports all common GitHub-flavored emoji shortcodes"* | Exactly **16** shortcodes exist in `emojiMap()`: `smile laughing joy heart thumbsup thumbsdown warning error check x star fire bulb rocket link info`. Everything else stays literal |
| **Auto Numbering** | *"Applied client-side — no change to the source .md file"* | Numbering is applied **server-side** in `assignHeadingNumbers()` and baked into the HTML. The source file is indeed unchanged, but the rendering is not client-side |
| **Cypher Patterns** | *"custom styled badges, highlighted spans, colored text blocks"* | Governs `parseUniversalPattern()` for node/relationship expressions inside inline code — `(A)-[rel]->(B)` → a `.pattern-chain`. No badges or coloured text blocks |
| **Universal Patterns** | *"smart quotes, em-dashes, arrows (-->, <==>), typographic replacements"* | Renders the same pattern chains. There is no smart-quote or typographic-replacement pass anywhere in the renderer |
| **Auto TOC** | *"inserts it before the first heading"* | The TOC is placed between the hero block and the article, and only when at least two headings were collected after the H1 was stripped |

> [!TIP]
> Trust [[Markdown Extensions Matrix]] over the tooltips. The matrix was produced by feeding
> input to a running viewer and reading the HTML that came back.

---

## Resetting everything

The panel has per-control resets for font size and line spacing. To clear all reader state:

```text
Browser DevTools → Application → Storage → Clear site data
```

or from the console on the viewer's origin:

```js
document.cookie.split(';').forEach(c => {
  const name = c.split('=')[0].trim();
  if (name.startsWith('mdv_')) {
    document.cookie = `${name}=; Max-Age=0; path=/`;
  }
});
localStorage.clear();
sessionStorage.clear();
location.reload();
```

Server-side configuration is untouched by any of this — `.md.ini` is never written by the
panel.

To reset the **server** configuration instead:

```bash
cd /var/www/html/docs
rm .md.ini                       # it is recreated with safe defaults on the next request
curl -s -o /dev/null http://localhost:8080/md.php
cat .md.ini
```

Deleting `.md.ini` also discards `API_KEY`, so the machine API stops working until
`updater.php` is requested again and generates a new one. Note that any hard locks you had set
are lost with it.

---

## See also

- [[Configuration Reference]] — the server-side counterpart: every `.md.ini` key and toggle
- [[Authoring Guide]] — what each feature toggle changes in your document
- [[Markdown Extensions Matrix]] — the authoritative input → output behaviour
- [[Self-Updater Guide]] — the Updates and Backup & Restore sections in full
- [[File Upload and Clipboard]] — the browser controls that live outside the panel
- [[Architecture]] — `feat()`, `_MDV_INI_OVERRIDE` and `window.MDV_CONFIG`
- [[Troubleshooting]] — "the panel switch does nothing"
