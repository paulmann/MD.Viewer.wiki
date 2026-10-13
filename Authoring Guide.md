# Authoring Guide

How to write Markdown that MD.Viewer renders the way you intend. This is a practical guide to
the renderer's own conventions — titles, tables of contents, heading numbering, sources and
citations, glossary tooltips, universal patterns — plus the habits that avoid its known
divergences. For the exhaustive syntax reference see [[Markdown Extensions Matrix]].

## Contents

- [Anatomy of a rendered page](#anatomy-of-a-rendered-page)
- [Titles and the hero block](#titles-and-the-hero-block)
- [Getting a table of contents](#getting-a-table-of-contents)
- [Heading numbering](#heading-numbering)
- [Sources and citations](#sources-and-citations)
- [Footnotes](#footnotes)
- [Glossary tooltips](#glossary-tooltips)
- [Universal patterns](#universal-patterns)
- [Code blocks and Mermaid](#code-blocks-and-mermaid)
- [Tables](#tables)
- [Images and badges](#images-and-badges)
- [Habits that avoid the known divergences](#habits-that-avoid-the-known-divergences)
- [A complete worked document](#a-complete-worked-document)
- [Previewing while you write](#previewing-while-you-write)
- [See also](#see-also)

---

## Anatomy of a rendered page

```mermaid
flowchart TD
    A["Header toolbar<br/>home · copy · download · width · font · theme · settings"] --> B["Hero block<br/>h1 title + description paragraph"]
    B --> C["Table of content<br/>(nav.toc — only when ≥2 headings)"]
    C --> D["Article body<br/>(article.markdown-body)"]
    D --> E["Footnotes section<br/>(when the document has footnotes)"]
    E --> F["Sources List<br/>(generated from a ## Sources section)"]
    F --> G["Footer<br/>author · repository link"]
```

Everything from the hero down is derived from your Markdown. The header toolbar and footer
come from the template.

---

## Titles and the hero block

The page title, the hero `<h1>` and the meta description all come from your **first H1**.

### With `SPLIT_TITLE_BY_COLON` on (the default)

```markdown
# Installation Guide: Apache, Nginx and IIS

Deploying MD.Viewer on the three common PHP hosts.
```

| Output | Value |
|---|---|
| `<title>` | `Installation Guide` |
| Hero `<h1>` | `Installation Guide` |
| Hero paragraph | `Apache, Nginx and IIS` |
| `<meta name="description">` | `Apache, Nginx and IIS` |
| Body | The H1 line is removed, so it does not appear a second time |

The split happens at the **first** colon. Use it deliberately:

```markdown
# MD.Viewer: Configuration Reference     → title "MD.Viewer", description "Configuration Reference"
# Release 2.18.0: a dash is not a hyphen  → title "Release 2.18.0", description "a dash is not a hyphen"
```

### Without a colon

```markdown
# Installation Guide

This first paragraph becomes the description.
```

The title is `Installation Guide` and the description is taken from the first paragraph
(cleaned of markup by `cleanMetaText()`).

### Turning the split off

```ini
; .md.ini
SPLIT_TITLE_BY_COLON = false
```

Titles containing a colon that is not a separator — `# FAQ: common questions`, or a time like
`# 10:30 standup` — are the usual reason to disable it.

> [!IMPORTANT]
> The first H1 is **stripped from the body in viewer mode only**. In clipboard preview mode it
> is retained. If you are comparing a preview against the published page, that is why the
> preview has one more heading.

---

## Getting a table of contents

`AUTO_TOC` is on by default, but the TOC has a threshold that surprises almost everyone:

> [!IMPORTANT]
> `renderTOC()` returns an empty string when fewer than **two** headings were collected — and
> collection happens **after** the first H1 is stripped. A document needs at least two
> headings *in addition to* its H1.

| Document | Headings collected | TOC? |
|---|---|---|
| `# Title` only | 0 | no |
| `# Title` + `## One` | 1 | **no** |
| `# Title` + `## One` + `## Two` | 2 | **yes** |
| `# Title` + `## One` + `### Sub` | 2 | yes |

The TOC renders as a bordered panel titled "Table of content", placed between the hero block
and the article:

```html
<nav class="toc my-8 rounded-2xl border … bg-slate-50/80 p-6 …" aria-label="Table of content">
  <p class="… uppercase …">Table of content</p>
  <ul class="space-y-2 text-sm leading-7">
    <li class="ml-0"><a href="#one" class="font-semibold …">1. One</a></li>
    <li class="ml-4"><a href="#sub" class="…">1.1. Sub</a></li>
  </ul>
</nav>
```

Indentation per level: `ml-0`, `ml-0`, `ml-4`, `ml-8`, `ml-12`, `ml-16` for levels 1–6.
Levels 1–2 are emphasised; deeper levels are muted. Entries link to heading slugs.

### Slugs and duplicates

Slugs come from `slugify()`: tags stripped, lower-cased, non-alphanumerics collapsed to
hyphens. Duplicates get a numeric suffix:

```markdown
## Notes      → #notes
## Notes      → #notes-2
## Notes      → #notes-3
```

Link to them explicitly with `[earlier notes](#notes-2)`.

---

## Heading numbering

`AUTO_NUMBERING` prefixes every heading with a hierarchical number in a muted monospace span,
in both the body and the TOC:

```html
<h2 id="configuration"><span class="heading-number …">2.</span>Configuration</h2>
<h3 id="keys"><span class="heading-number …">2.1.</span>Keys</h3>
```

### It steps aside for manual numbering

`hasManualNumbering()` detects a number you already wrote and suppresses the automatic prefix
for that heading, so you never see `1. 1. Introduction`.

Recognised manual forms:

| Form | Example |
|---|---|
| `N. Title` | `1. Introduction` |
| `N) Title` | `2) Background` |
| `N: Title` | `3: Method` |
| `N Title` | `4 Results` |
| `N.N Subsection` | `1.1 Scope` |
| `N.N.N Deep` | `10.2.3 Details` |
| `N.N.N. Deep` | `10.2.3. Details` |
| Roman with separator | `I. Intro`, `XIV. Chapter`, `II Section` |

Explicitly **not** treated as manual numbering, so these get an automatic prefix:

| Input | Why not |
|---|---|
| `2024 year` | number token out of heading range |
| `101 Title` | same |
| `3D`, `5G`, `4K` | no whitespace after the number token |
| `№1 Title`, `Chapter 1` | number is not a leading standalone token |
| `M Title`, `I Title` | a single ambiguous Roman letter with no separator |
| `Civic duty`, `Mix tape` | ordinary words made of Roman letters |

### Turning it off

```ini
AUTO_NUMBERING = false
```

Do this when you number chapters by hand, when the document is short, or when the numbers
clutter a marketing-style page.

---

## Sources and citations

MD.Viewer has a first-class reference system. Write a numbered list under a recognised
heading, then cite it inline.

### The source list

```markdown
## Sources

1. **CommonMark Spec**
   - URL: https://spec.commonmark.org/
2. **GFM Spec**
   - URL: https://github.github.com/gfm/
3. **OWASP XSS Cheat Sheet**
   - URL: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
```

The exact entry pattern is:

```
<number>. **<title>**
   - URL: <https://…>
```

The title must be `**bold**`, the URL line must start with `- URL:` and the URL must be
`http://` or `https://`. Indentation of the URL line is whitespace-tolerant.

### Citing

```markdown
Markdown is formally specified[[1]], and GitHub's dialect adds five extensions[[2,3]].
```

```html
<sup class="source-group">[<a href="https://spec.commonmark.org/" target="_blank"
  rel="noopener noreferrer" title="CommonMark Spec" class="source-ref">1</a>]</sup>
```

Multiple ids in one bracket render as a comma-separated group. An id with no matching entry
renders as `<span class="source-ref source-ref-missing">`, so a typo is visible rather than
silent.

### What the renderer does with the section

`removeSourcesSection()` deletes the original section from the body, and
`renderSourcesList()` re-emits it as a styled list at the end of the article — gated by
`AUTO_FOOTNOTES_LINKS`. The generated markup gives each entry `id="source-N"`, so
`[jump to source 2](#source-2)` works.

Recognised headings, matched case-insensitively, at H1 or H2, with an optional manual-number
prefix:

| Heading |
|---|
| `Sources List` |
| `Sources` |
| `Источники` |
| `Список источников` |

> [!NOTE]
> The stripper protects fenced code blocks first, so a ```` ```markdown ```` example that
> contains `## Sources` is **not** stripped. You can document this feature safely.

> [!TIP]
> If your sources section renders as a plain list *and* a styled list, the heading did not
> match — check the spelling and the heading level. Only H1 and H2 are recognised; `###
> Sources` is not.

---

## Footnotes

```markdown
The validator has fourteen layers[^layers].

[^layers]: Length, NUL, control characters, decode-and-recheck, absolute paths,
           traversal, character whitelist, depth, extension, base realpath, target
           realpath, containment, is_file, and a post-symlink extension recheck.
```

```html
<p>The validator has fourteen layers<a href="#fn-fn-layers" id="fnref-fn-layers"
   class="footnote-ref" aria-label="Footnote layers" title="Length, NUL, control…">
   <sup class="…">[layers]</sup></a>.</p>
```

and at the end of the article:

```html
<section class="mt-16 pt-8 border-t …" aria-label="Footnotes">
  <h3 class="…">Footnotes</h3>
  <ol class="space-y-3 …">
    <li id="fn-layers" class="flex gap-2">
      <a href="#fnref-layers" class="footnote-backlink …" aria-label="Back to content">↩</a>
      <span>Length, NUL, control characters, …</span></li>
  </ol>
</section>
```

- Identifiers may be words or numbers; `[^1]` and `[^layers]` both work.
- The reference carries a `title` with the first **100 characters** of the note, tags
  stripped — so keep the opening of a footnote self-explanatory.
- Definitions are removed from the body by `removeFootnoteDefinitions()` and may sit anywhere
  in the document; convention is at the bottom.
- Governed by `FEATURE_FOOTNOTES`.

> [!NOTE]
> Footnotes and sources are separate systems. Footnotes are `[^id]` with definitions you
> write; sources are `[[n]]` resolved against a `## Sources` list. A document can use both.

---

## Glossary tooltips

Any table with **at least two columns** and a **non-empty first-column header** becomes a
glossary. Its first-column values become terms, and occurrences elsewhere in the document get
hover tooltips.

```markdown
| Term | Definition |
|------|------------|
| Browse root | The directory the viewer lists and reads. |
| Tracked file | One of the eleven paths the updater manages. |

Every tracked file lives under the browse root or beside it.
```

```html
<p>Every <span class="glossary-term" data-gterm="tbl-1:0:2">tracked file</span> lives under
the <span class="glossary-term" data-gterm="tbl-1:1:2">browse root</span> or beside it.</p>
```

`js/md/tooltips.js` resolves `data-gterm="tbl-{table}:{row}:{cols}"` to the definition cell
`id="gd-tbl-{table}-{row}-{col}"` and shows its content in a `.g-tooltip` bubble — with touch
support, a two-second grace period so moving between terms does not flicker, and
viewport-aware positioning.

### Aliases

Write a term as `Base term (ALIAS)` to register both spellings against one definition:

```markdown
| Term | Definition |
|------|------------|
| Neurofeedback (NF) | A closed-loop training method. |
| Content Security Policy (CSP) | A response header restricting resource loading. |

NF sessions and a strict CSP both reduce risk.
```

`Neurofeedback`, `NF`, `Content Security Policy` and `CSP` all produce tooltips pointing at
the same cells. Terms are sorted longest-first before matching, so `NF` cannot steal
`Neurofeedback (NF)`.

### Matching rules

- Word-boundary-safe using Unicode lookarounds: `(?<!\p{L})(?<!\p{N})(term)(?!\p{L})(?!\p{N})`,
  case-insensitive.
- Suppressed inside `a`, `code`, `pre`, `script`, `style`, `th` and first-column cells
  (`data-gc="1"`), so terms in links, code and their own definitions are not re-linked.
- Governed by `GLOSSARY_TOOLTIPS`.

> [!WARNING]
> The heuristic is **structural, not semantic**. A data table counts as a glossary:
>
> ```markdown
> | A | B |
> |---|---|
> | 1 | 2 |
> ```
>
> registers `1` as a term, and every standalone `1` elsewhere in the document — including
> cells of other tables — becomes a tooltip pointing at that `A`/`B` table. Verified in
> testing.
>
> **Avoid it** by: giving data tables an empty first-column header (`|  | B |`), keeping
> first-column values distinctive and multi-character, putting the glossary in its own
> document, or setting `GLOSSARY_TOOLTIPS = false` for documents with many data tables.

---

## Universal patterns

An inline code span containing brackets, braces or arrows is rendered as a small visual
diagram instead of as code. It is a lightweight alternative to Mermaid for one-line
relationships.

```markdown
`(User)-[authenticates]->(Server)`
```

renders as three inline elements: a node `User`, a labelled right-pointing relationship
`authenticates`, and a node `Server`.

| Syntax | Meaning |
|---|---|
| `(Label)` | node |
| `(id:Label)` | node; the part after the colon is displayed |
| `{Label}` | curly-brace node |
| `[Label]` | bracket node — or a relationship when the span also contains an arrow |
| `-->` | relationship pointing right |
| `<--` | relationship pointing left |
| `<-->` | bidirectional relationship |
| `--` | undirected relationship |
| `-[label]->` | labelled relationship |

Examples:

```markdown
`A-->B`
`(Node)<-->(Other)`
`(Client)-[HTTPS]->(Proxy)-[gRPC]->(Service)`
```

Governed by `UNIVERSAL_PATTERNS` and `CYPHER_PATTERNS` — both must be on. Set either to
`false` and the span renders as ordinary inline code, which is what you want if your
documentation contains literal expressions like `(a)-->(b)`.

> [!NOTE]
> The parser only engages when the span contains one of `()`, `[]`, `{}`, `->`, `<-` or `--`.
> A span with a stray `<` that is not part of an arrow — `` `--basetemp=<path>` ``, `` `<T>` ``
> — falls back to a plain code element. Older versions hung on this and answered HTTP 500;
> v2.16.0 fixed it.

---

## Code blocks and Mermaid

### Always use backtick fences

````markdown
```bash
git clone https://github.com/paulmann/MD.Viewer.git /var/www/html/docs
```
````

> [!CAUTION]
> **Tilde fences (`~~~`) do not render as code blocks**, and **four-space indented code
> blocks do not either**. Both appear as literal paragraph text. Always use backticks.

The info string becomes a visible uppercase language label and a `language-<info>` class:

```html
<span class="… uppercase …">BASH</span>
<pre class="text-sm leading-6"><code class="language-bash …">git clone …</code></pre>
```

> [!NOTE]
> **No syntax highlighting is applied.** No highlighter is loaded anywhere in the project;
> code is monospace on a dark slab, styled by `md.css`. If you need highlighting, add a
> highlighter yourself and self-host it — see [[Performance and Caching]].

Length-aware nesting works: a four-backtick fence correctly wraps a three-backtick fence, so
you can document Markdown inside Markdown.

Every code block gets a copy button. Blockquotes get one too.

### Mermaid

````markdown
```mermaid
flowchart LR
    A[Request] --> B{File resolves?}
    B -- yes --> C[Viewer mode]
    B -- no  --> D[Browser mode]
```
````

Info strings `mermaid` and `mmd` are both recognised. PHP emits the **source** in
`<pre class="mermaid">`; `js/md/md.js` then dynamically imports Mermaid 11 from jsDelivr —
**only if at least one such element exists**, so pages without diagrams never pay for it.

Client-side behaviour:

- An **auto-repair** pass fixes common authoring mistakes before parsing: PlantUML-style class
  notes, literal `\n`, unclosed `<br>`, PlantUML `return`, unquoted parentheses.
- The fix count is recorded in `data-mermaid-fixes` and the repair version in
  `data-mermaid-repair-version`.
- Diagnostics go to the console in **English only**, by design.
- On failure the element gets `mermaid-error` and `data-mermaid-error="true"`.
- The original source is preserved in `data-mermaid-source`, and the copy button returns that
  source, not the rendered SVG.
- The theme follows the page: `dark` when `data-theme="dark"`, otherwise `default`.

> [!WARNING]
> Mermaid is initialised with `securityLevel: 'loose'` and `htmlLabels: true`, which permits
> HTML in labels and enables click callbacks. Do not paste diagram source from untrusted
> places. See [[Security Hardening Guide]].

---

## Tables

```markdown
| Key | Default | Effect |
|:----|:-------:|-------:|
| `ALLOW_UPDATE` | `false` | Enables the update system |
```

- `:---` left, `:---:` centre, `---:` right — applied to both header and body cells.
- The alignment separator row is optional; a two-line table still renders.
- Leading and trailing pipes are optional in the source.
- Output is a rounded, bordered card with a sticky-styled dark header row and hover states.
- Cells wrap in `overflow-x-auto`, so wide tables scroll horizontally rather than break the
  layout.

> [!IMPORTANT]
> Remember the glossary heuristic: **the first column's header must be non-empty for the
> table to become a glossary**, and if it is, every first-column value becomes a tooltip term.
> Use an empty first header for pure data tables when you do not want that.

---

## Images and badges

```markdown
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Architecture](diagrams/arch.png "System overview")
```

```html
<img src="…" alt="License: MIT" loading="lazy" decoding="async"
     class="inline-block align-middle max-w-full" onerror="…" />
<span class="hidden …">Image: License: MIT</span>
```

- All images are lazy-loaded and decoded asynchronously.
- A failed load hides the image and reveals a fallback caption built from the alt text — so
  **always write meaningful alt text**; it is the degraded-mode content.
- Images are `inline-block`, so a row of badges flows on one line without `<br>` between
  them. This is why `[![badge](img)](url)` works: images are extracted before links are
  processed, so the link handler cannot double-wrap them.
- Optional titles render as a `title` attribute.

> [!TIP]
> Badge rows are the one place where images should stay inline. For a diagram, use Mermaid
> instead of a PNG: it inherits dark mode, scales, and remains searchable as text.

---

## Habits that avoid the known divergences

MD.Viewer is not a CommonMark implementation. These habits keep documents portable and
correct here.

| Instead of | Write | Because |
|---|---|---|
| Nested bullets | Flat bullets, or headings/tables | Indented children render as literal paragraph text |
| `~~~` fences | ```` ``` ```` fences | Tildes are not handled by the body renderer |
| 4-space indented code | Fenced code | Indented blocks render as paragraphs |
| `&amp;`, `&copy;`, `&#169;` | `&`, `©` literally | Entities are escaped, not decoded — you would see the text `&amp;` |
| `\*literal\*` | `` `*literal*` `` | Backslash escapes are not honoured; a code span is |
| Bare `https://example.com` | `[example](https://example.com)` | Bare URLs are not autolinked |
| `<https://example.com>` | `[example](https://example.com)` | Angle-bracket autolinks are not supported |
| Setext `Title` + `---` | `## Title` | Setext text is emitted twice — as a paragraph and as a heading |
| Trailing two spaces for a line break | An explicit blank line, or accept `<br><br>` | The default paragraph style doubles the break |
| YAML front matter | A `# Title` and a first paragraph | Front matter is not parsed; it renders as body text |
| `$x^2$` math | `x^2^` | No math support; `^…^` gives `<sup>` |
| Raw HTML for layout | Markdown constructs | Raw HTML is unsanitised — a security liability, not a feature |

> [!CAUTION]
> **Do not write raw HTML expecting it to be sanitised.** `<script>`, `<img onerror=…>`,
> `<svg onload=…>` and `<iframe src="javascript:…">` all pass through to the page verbatim,
> and a `javascript:` URL in a reference-link definition becomes a live `href`. This is fine
> for documents you control and unacceptable for documents anyone else can write. See
> [[Security Hardening Guide]].

---

## A complete worked document

````markdown
# Deployment Guide: Apache, Nginx and IIS

How to put MD.Viewer behind a real web server.

## Prerequisites

You need PHP **8.3 or newer** with `mbstring` and `curl`, and write access to a
web-served directory. See the requirements[[1]].

## Apache

Place the files in the document root and add an `.htaccess` that blocks dotfiles.

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
```

### Verification

Request `.md.ini` directly; it must answer `403`.

## Nginx

Use a `location ~ \.php$` block with `fastcgi_pass`.

### Verification

```bash
curl -sI https://docs.example.com/.md.ini | head -1
```

## IIS

Enable FastCGI and add hidden segments for `md.backup` and `.state`.

## Glossary

| Term | Definition |
|------|------------|
| Browse root | The directory the viewer lists and reads. |
| Tracked file | One of the eleven paths the updater manages. |

## Checklist

- [ ] Dotfiles blocked
- [ ] `ALLOW_UPDATE = false`
- [ ] Headers present
- [x] Documents in place

## Sources

1. **MD.Viewer README**
   - URL: https://github.com/paulmann/MD.Viewer

[^iis]: IIS requires NTFS for the `index.php` hard-link feature.
````

That document produces: a hero title "Deployment Guide" with the description "Apache, Nginx
and IIS"; a TOC with numbered entries; two code blocks with language labels and copy buttons;
a checklist with one completed item; a glossary that makes "Browse root" and "Tracked file"
hoverable wherever they appear; a footnote with a hover preview and a backlink; and a
generated Sources List linked from the `[[1]]` citation.

---

## Previewing while you write

The fastest loop is the clipboard preview — no file writes, instant render through the real
pipeline.

**In the browser:** open the file browser, click **Preview Clipboard**, paste, and press
Preview. If `DISABLE_SAVE_CLIPBOARD_TO_FILE = false` you also get a **Save to File** bar with
a filename field.

**From the command line:**

```bash
curl -s -X POST 'http://localhost:8080/md.php' \
     --data-urlencode 'md_preview=1' \
     --data-urlencode "content=$(cat draft.md)" \
     -o preview.html
```

Then open `preview.html`, or extract just the article:

```bash
python3 - <<'PY'
import re, pathlib
h = pathlib.Path('preview.html').read_text(encoding='utf-8')
m = re.search(r'<article class="markdown-body">(.*?)</article>', h, re.S)
print(re.sub(r'\s+', ' ', m.group(1))[:2000] if m else 'no article')
PY
```

> [!NOTE]
> Two differences between preview and the published page: the first H1 is **not** stripped in
> preview mode (so the preview collects one extra heading and may show a TOC the published
> page will not), and the preview has no file behind it, so it gets neither the copy nor the
> download control.

> [!WARNING]
> The clipboard endpoint is disabled by `DISABLE_CLIPBOARD`, and on a public host it should
> stay disabled — it lets an anonymous visitor render arbitrary text in your origin. Use it on
> localhost or behind authentication. See [[Security Hardening Guide]].

---

## See also

- [[Markdown Extensions Matrix]] — the exhaustive input → output reference, including everything that does *not* work
- [[Settings Panel]] — how a reader changes numbering, TOC, width and theme
- [[Configuration Reference]] — hard-locking any toggle in `.md.ini`
- [[File Browser and Routing]] — how a document is found and served
- [[Security Hardening Guide]] — why raw HTML in documents is a deployment decision
- [[Troubleshooting]] — "no TOC", "list looks wrong", "tooltips on the wrong words"
- [[Glossary]] — the canonical names for the terms used here
