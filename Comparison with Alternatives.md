# Comparison with Alternatives

Where MD.Viewer sits relative to the documentation tools people usually consider instead, and how
to choose. This comparison is deliberately unsentimental: MD.Viewer wins on a small number of
specific axes and loses on several others, and knowing which is which matters more than advocacy.

## Contents

- [The three architectures](#the-three-architectures)
- [Head-to-head](#head-to-head)
- [Where MD.Viewer wins](#where-mdviewer-wins)
- [Where MD.Viewer loses](#where-mdviewer-loses)
- [Choose by constraint](#choose-by-constraint)
- [Decision tree](#decision-tree)
- [Migration notes](#migration-notes)
- [Hybrid patterns](#hybrid-patterns)
- [Sources](#sources)
- [See also](#see-also)

---

## The three architectures

Documentation tooling falls into three shapes, and MD.Viewer occupies the third.

```mermaid
flowchart TB
    subgraph Build["1. Build-time (MkDocs, Docusaurus, Hugo, Sphinx)"]
        direction LR
        A1["Markdown<br/>source"] --> A2["Build<br/>toolchain"] --> A3["Static HTML<br/>artefacts"] --> A4["Web server<br/>serves files"]
    end
    subgraph Client["2. Client-time (docsify, GitBook-style SPAs)"]
        direction LR
        B1["Markdown<br/>source"] --> B2["Web server<br/>serves raw .md"] --> B3["Browser JS<br/>fetches + renders"]
    end
    subgraph Server["3. Request-time (MD.Viewer)"]
        direction LR
        C1["Markdown<br/>source"] --> C2["PHP renders<br/>per request"] --> C3["Complete HTML<br/>to the browser"]
    end
```

| | Build-time | Client-time | **Request-time** |
|---|---|---|---|
| When HTML is produced | At deploy | In the reader's browser | On the server, per request |
| Toolchain needed | Python / Node / Go | None on the server | None |
| Server runtime | Any static host | Any static host | **PHP 8.3+** |
| Per-request server cost | ~zero | ~zero | A parse and a render |
| Works without JavaScript | yes | **no** | yes |
| Content freshness | Stale until rebuild | Immediate | Immediate |
| SEO | Excellent | Poor — an empty shell without JS | Good — HTML arrives complete |
| Versioning | First-class | Plugin-dependent | None |

The request-time shape is unusual. It is what PHP applications did before static-site generators
became fashionable, and it has one property the other two lack: **your documents are live the
instant you save them, with no build and no client-side runtime.**

---

## Head-to-head

| | **MD.Viewer** | **docsify** | **MkDocs** (+ Material) | **Docusaurus** |
|---|---|---|---|---|
| Architecture | Server-side render per request | Client-side render, no build | Build-time static site | Build-time static site (React) |
| Language / runtime | PHP 8.3+ | Static host + browser JS | Python | Node.js |
| Build step | **none** | **none** | `mkdocs build` | `npm run build` |
| Database | none | none | none | none |
| Dependencies | **none** (no Composer, no npm) | CDN script tag | Python packages | npm tree |
| Deploy artefact | Copy 11 files | Copy `index.html` + `.md` | `site/` directory | `build/` directory |
| HTML arrives complete | **yes** | no | yes | yes |
| Works without JS | **yes** (minus Mermaid) | **no** | yes | partially (hydration) |
| Search | Client-side filter over a file table | Plugin, client-side index | Built-in / lunr | Algolia or local plugin |
| Full-text search | **no** | yes | yes | yes |
| Navigation model | Recursive file browser + auto TOC | `_sidebar.md` you author | `nav:` in `mkdocs.yml` | `sidebars.js` |
| Auto TOC per page | **yes**, with hierarchical numbering | plugin | yes | yes |
| Heading numbering | **yes**, automatic and manual-aware | no | plugin/CSS | no |
| Mermaid | yes, lazy-loaded with auto-repair | plugin | plugin | plugin |
| Syntax highlighting | **no** | yes (Prism) | yes (Pygments) | yes (Prism) |
| Versioned docs | **no** | no | mike plugin | **yes**, first-class |
| i18n | **no** | plugin | plugin | **yes**, first-class |
| Themes | one, with dark mode | themes available | many; Material is the standard | swizzleable React |
| Extensibility | edit the PHP | JS plugins | Python plugins | React components |
| Markdown conformance | partial, own renderer | marked / markdown-it | Python-Markdown | MDX |
| Raw HTML in source | **passed through unescaped** | escaped / sanitised by default | escaped by default | MDX — HTML is JSX, explicit |
| Self-update from GitHub | **built in** | no | no | no |
| Versioned backups + rollback | **built in** | no | no | no |
| Machine JSON API for installers | **built in** | no | no | no |
| Per-directory config overrides | **built in** | no | one YAML | sidebars JS |
| File upload from the browser | **built in** | no | no | no |
| Authentication | **none** | none | none | none |
| Caching layer | **none** | browser/CDN | build artefacts are cacheable | build artefacts are cacheable |
| Typical hosting | Any LAMP host, shared hosting | Any static host, GitHub Pages | Any static host | Any static host |
| Best fit | Trusted internal docs on an existing PHP host | Quick client-side docs site | Versioned public docs | Large product docs with a React team |

---

## Where MD.Viewer wins

### 1. Zero toolchain, zero dependencies

There is no `composer.json`, no `package.json`, no `requirements.txt`. Two PHP files and seven
assets. On a shared host where you have FTP and nothing else, that is decisive — and the
**one-file bootstrap** goes further: upload only `updater.php`, request it once, and it fetches
everything else, creating `js/md/` and `css/md/` with `0755` as needed.

No other tool in this comparison can install itself from a single uploaded file.

### 2. Self-update with backups and rollback

`updater.php` performs ETag-conditional GETs against `raw.githubusercontent.com`, verifies with
SHA-256, writes atomically (`tempnam` → `LOCK_EX` → `rename` → `chmod 0644`), and copies the
previous version into `md.backup/{version}/` first. `?restore=latest` rolls back, and creates a
`{version}-pre-restore/` backup while doing so — a rollback of a rollback is always possible.

MkDocs and Docusaurus have no equivalent because they have no runtime. docsify has no equivalent
because it has no server. **This is MD.Viewer's most distinctive feature.**

### 3. A machine JSON API

`status` (no network I/O), `conflicts` (never writes) and `install` (POST, with `dry_run` and
`force`), behind an `API_KEY`, returning a strictly-JSON envelope with a timed `steps[]` array
designed to be rendered as progress. A hosting control panel can install and update MD.Viewer for
a customer and show the result live.

Nothing else in this category exposes an installer API.

### 4. Immediate content freshness

Save the `.md`, reload the page. There is no build to run, no cache to invalidate, no CI pipeline
to wait for, and no client-side fetch to fail. For a team wiki or an ops runbook that changes
several times a day, that is worth a great deal.

### 5. Server-rendered and readable without JavaScript

Unlike docsify, the HTML arrives complete. Screen readers, `curl`, `wget --mirror`, archive.org,
read-later services and search engine crawlers all see the real content. Unlike a build-time site,
it is current the moment you save it.

### 6. Naming-convention routing

Copy `md.php` to `guide.php`, create `guide.md`, and you have a second independent viewer with its
own landing document — sharing assets, configuration and browse root, with no router and no
configuration change. No other tool offers multiple independent instances from a file copy.

### 7. Per-directory configuration

A subdirectory can carry its own `.md.ini` overriding the three `DISABLE_*` flags, with a deeper
file winning. That makes a **contribution inbox** possible: one folder where visitors may drop
documents while the rest of the tree stays locked. MkDocs and Docusaurus have one global
configuration each.

### 8. Pre-write safety in the updater

`writeBlockedReason()` refuses to replace a file at a tracked path unless its first 1000 bytes
carry a ` * Version: X.Y.Z` marker, and the updater **never deletes** local files absent from the
remote manifest. Foreign files are skipped and reported until `force=1`. Combined with
`dry_run=1` and the `conflicts` report — including `same_name_elsewhere` detection for legacy
layouts — the install path is unusually careful.

---

## Where MD.Viewer loses

### 1. No HTML sanitisation — the decisive gap

MD.Viewer passes raw HTML through **unescaped**, does not filter the URL scheme of reference-style
links, and sends no `Content-Security-Policy`. `<script>alert(1)</script>` in a document executes.

| Tool | Raw HTML handling |
|---|---|
| **MD.Viewer** | Passed through verbatim |
| docsify | `marked` with HTML disabled by default |
| MkDocs | Python-Markdown escapes raw HTML unless `md_in_html`/`raw_html` extensions are enabled |
| Docusaurus | MDX — HTML *is* JSX; a bare `<script>` is a compile error, not a runtime one |

Every alternative treats untrusted Markdown as a threat. MD.Viewer treats it as trusted input.
**If anyone outside your team can influence content, choose something else** — or read
[[Security Hardening Guide]] and build a sanitising proxy.

### 2. No syntax highlighting

No highlighter is loaded anywhere. Code renders as monochrome monospace on a dark slab. docsify
ships Prism, MkDocs ships Pygments, Docusaurus ships Prism. The upstream README's mention of
"syntax highlighting" among CDN requirements is inaccurate.

### 3. No full-text search

The file browser's search is a client-side filter over filename and directory. MkDocs and
Docusaurus index content; docsify has search plugins.

### 4. Incomplete Markdown support

Verified divergences from CommonMark: nested lists render as literal text; indented code blocks
become paragraphs; tilde fences are not handled by the body renderer; autolink literals and
`<https://…>` are not linkified; HTML entities are escaped rather than decoded; backslash escapes
are not honoured; setext headings emit their text twice. MkDocs, Docusaurus and docsify are all
substantially more conformant. → [[Markdown Extensions Matrix]]

### 5. No versioning, no i18n

Docusaurus treats both as first-class. MkDocs has `mike` for versions and plugins for i18n.
MD.Viewer has neither; versioning means separate directories with separate copied instances.

### 6. No caching layer

Every request re-reads `.md.ini` and re-renders. Build-time tools serve static files that a CDN
caches perfectly; MD.Viewer needs you to configure OPcache and a reverse proxy yourself, and to
reason about reader-preference cookies when you do. → [[Performance and Caching]]

### 7. A third-party asset chain in the critical path

`cdn.tailwindcss.com` is the **development** build of Tailwind — a render-blocking JIT runtime
that generates CSS in the browser on every load, and which its own authors document as unsuitable
for production. No asset carries Subresource Integrity. Mermaid uses a floating `@11`. All of it
is self-hostable, but not out of the box.

### 8. No authentication

None, and never has been. The same is true of the alternatives, but a build-time site can publish
truly static output behind any auth layer, whereas MD.Viewer is a live PHP endpoint whose entire
browse root is readable by anyone who can reach it.

### 9. One theme

A single visual design with dark mode and reading controls. MkDocs Material alone offers more
customisation than MD.Viewer's entire CSS layer. Extending MD.Viewer means editing PHP.

### 10. A moving update target

`RAW_BASE` points at `refs/heads/main`. There is no tag, no release, no pinning UI and no signature.
"You are one `git push` away from someone else's code" is a fair description of an
`ALLOW_UPDATE = true` host. → [[Self-Updater Guide]]

---

## Choose by constraint

| Your constraint | Choose | Why |
|---|---|---|
| Shared PHP hosting, FTP only, no shell | **MD.Viewer** | The one-file bootstrap exists precisely for this |
| An existing LAMP host you must not add services to | **MD.Viewer** | No build, no daemon, no database |
| Documents must be live the instant they are saved | **MD.Viewer** | No build step, no client-side fetch |
| You need an installer a control panel can drive | **MD.Viewer** | The machine JSON API is unique here |
| You need one-command rollback on a host you cannot SSH into | **MD.Viewer** | `?restore=latest` plus versioned backups |
| Content comes from people you do not trust | **MkDocs / Docusaurus / docsify** | MD.Viewer does not sanitise |
| You need syntax highlighting | anything but MD.Viewer | It has none |
| You need full-text search | MkDocs / Docusaurus | MD.Viewer filters filenames only |
| You need versioned documentation | Docusaurus (or MkDocs + mike) | MD.Viewer has no version concept |
| You need i18n | Docusaurus | MD.Viewer has none, and hard-codes `<html lang="ru">` |
| You publish to GitHub Pages with no server | docsify / MkDocs / Docusaurus | MD.Viewer needs PHP |
| You want the best-looking result for the least effort | MkDocs + Material | MD.Viewer's single theme is good, not configurable |
| You have a React team and a large product | Docusaurus | Component-level extensibility |
| You want the smallest possible attack surface | MkDocs / Docusaurus (static output) | Static files behind a CDN; no runtime endpoint |
| You are documenting an internal PHP application on the same host | **MD.Viewer** | Zero new infrastructure, same runtime |

---

## Decision tree

```mermaid
flowchart TD
    A["Who can write the Markdown?"] -->|"Only me / my team,<br/>trusted with the server"| B["Do you have PHP hosting<br/>you must reuse?"]
    A -->|"Anyone else —<br/>users, contributors, third parties"| X["Use MkDocs, Docusaurus<br/>or docsify.<br/>MD.Viewer does not sanitise."]

    B -->|no| C["Do you want a build step?"]
    B -->|yes| D["Do you need any of:<br/>syntax highlighting · full-text search ·<br/>versioning · i18n · nested lists?"]

    C -->|"no — I want zero toolchain"| E["docsify<br/>(client-side, static host)"]
    C -->|"yes, that's fine"| F["MkDocs + Material<br/>or Docusaurus"]

    D -->|yes| F
    D -->|no| G["Do you value self-update,<br/>rollback, or an installer API?"]

    G -->|yes| H["MD.Viewer<br/>Apply the hardening guide"]
    G -->|no| I["MD.Viewer or docsify —<br/>pick by hosting"]

    H --> J["Isolated origin · locked flags ·<br/>edge headers · dotfiles blocked"]
```

---

## Migration notes

### From MkDocs or Docusaurus to MD.Viewer

Your Markdown is mostly portable. Fix these before you move:

| Construct | Action |
|---|---|
| Nested lists | Flatten, or convert to headings/tables — nesting does not render |
| `~~~` fences | Convert to backticks |
| Indented code blocks | Convert to fenced blocks |
| HTML entities (`&amp;`, `&copy;`) | Replace with literal characters |
| Backslash escapes (`\*`) | Wrap in code spans |
| Bare URLs | Convert to `[label](url)` |
| Setext headings | Convert to ATX (`##`) |
| YAML front matter | Delete it; use a `# Title: subtitle` H1 and a first paragraph instead |
| `mkdocs.yml` `nav:` | Delete — navigation is the recursive file browser |
| Version directories | Give each its own copied instance (`v1.php` / `v1.md`) |
| Admonitions (`!!! note`) | Not supported — use blockquotes or tables |
| Math (`$…$`) | Not supported |
| Code with highlighting expectations | Accept monochrome, or add your own highlighter |
| Raw HTML you relied on being sanitised | **Audit it.** It will now execute |

```bash
# Audit a tree for constructs MD.Viewer renders differently
cd /path/to/docs
echo "nested lists:";   grep -rn '^\s\{2,\}[-*+] ' --include='*.md' . | wc -l
echo "tilde fences:";    grep -rn '^~~~' --include='*.md' . | wc -l
echo "entities:";        grep -rnE '&(amp|lt|gt|quot|#?[0-9a-zA-Z]+);' --include='*.md' . | wc -l
echo "front matter:";    grep -rlZ '^---$' --include='*.md' . | xargs -0 head -1 2>/dev/null | grep -c '^---' 
echo "bare URLs:";       grep -rnE '(^|[^(\["'"'"'])https?://[^ )]+' --include='*.md' . | wc -l
echo "raw HTML tags:";   grep -rnE '<[a-zA-Z][^>]*>' --include='*.md' . | wc -l
```

> [!CAUTION]
> The last count is the one that matters. Every raw HTML tag in your corpus will be emitted
> verbatim. Review them before publishing.

### From MD.Viewer to a static generator

Easier, because MD.Viewer adds conventions rather than requiring them:

| MD.Viewer feature | Replacement |
|---|---|
| `## Sources` + `[[1,2]]` | Footnotes, or a references plugin |
| Glossary tables → tooltips | An abbreviation/tooltip plugin, or keep the tables as tables |
| Universal patterns | Mermaid, or plain text |
| Heading auto-numbering | CSS counters, or a numbering plugin |
| The 16 emoji shortcodes | A full emoji plugin |
| `SPLIT_TITLE_BY_COLON` | Front-matter `title` and `description` |
| File browser | Generated `nav` / sidebar |
| Self-updater | Your CI pipeline |

Your `.md` files themselves need almost no change — remove the sources convention and the
universal patterns, and you are close.

### From docsify to MD.Viewer

The closest migration. Both are build-free and read raw `.md` from disk. Differences that matter:
MD.Viewer renders server-side (better SEO, works without JS), needs PHP instead of a static host,
does not sanitise raw HTML the way `marked` does by default, and has no full-text search — but
gains the updater, backups, the machine API, uploads and per-directory configuration.

---

## Hybrid patterns

The tools are not mutually exclusive. Three combinations that work well:

### Public site + internal live docs

Docusaurus or MkDocs for the public, versioned, searchable site; MD.Viewer on the internal host
for runbooks and notes that must be live the instant they change and must not go through a
pipeline.

### MD.Viewer behind a sanitising proxy

Keep MD.Viewer's zero-build workflow and its updater, and put an HTML-sanitising reverse proxy in
front so untrusted content becomes tolerable. This is the only way to make MD.Viewer viable for
contributions from outside your team. See [[Security Hardening Guide]].

### MD.Viewer as a staging preview

Authors write in a Git repository; a CI job syncs to an MD.Viewer instance on a preview origin for
instant review; the merge to `main` triggers the real static build. MD.Viewer's immediate
freshness makes it a good review surface, and its lack of sanitisation does not matter because
the audience is the team.

```yaml
# .github/workflows/preview.yml
name: preview
on: [pull_request]
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Sync to the preview host
        run: |
          rsync -az --delete --exclude '.git' docs/ \
            "deploy@preview.example.net:/var/www/markdown/pr-$PR_NUMBER/"
        env:
          PR_NUMBER: ${{ github.event.pull_request.number }}
```

---

## Sources

Comparative claims about the alternatives are drawn from their own documentation and from
published comparisons; claims about MD.Viewer are drawn from its source and from tests run against
it.

| Source | Used for |
|---|---|
| [MD.Viewer repository](https://github.com/paulmann/MD.Viewer) | Every MD.Viewer claim on this page |
| [GitHub Flavored Markdown Spec 0.29-gfm](https://github.github.com/gfm/) | The GFM extension set, and that GitHub sanitises after conversion |
| [docsify](https://docsify.js.org/) | Client-side rendering, no build, plugin ecosystem |
| [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) | Python build, `nav:`, search, theming |
| [Docusaurus](https://docusaurus.io/) | React build, versioning, i18n, MDX |
| [remark-gfm](https://github.com/remarkjs/remark-gfm) | Corroboration of the five GFM extensions |
| [9 Best MkDocs Alternatives and Competitors (2026)](https://herothemes.com/blog/mkdocs-alternatives/) | "Unlike every other generator here Docsify does not build static HTML at all" |
| [Best Docusaurus Alternatives in 2026](https://docsio.co/blog/docusaurus-alternative) | "MkDocs uses Python and plain Markdown, making it the simplest static documentation generator in this list" |
| [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | The sanitisation gap |

> [!NOTE]
> Alternative tools evolve quickly. Verify a specific capability against the tool's current
> documentation before making it the deciding factor — the MD.Viewer side of this table is
> version-pinned to `md.php` 2.18.0 and `updater.php` 3.14.0, and the alternatives are not.

---

## See also

- [[Home]] — what MD.Viewer is, in two paragraphs
- [[Features and Live Demo]] — the verified capability inventory, including what is absent
- [[Markdown Extensions Matrix]] — the exact rendering divergences that drive migration work
- [[Security Hardening Guide]] — the sanitisation gap, quantified, with mitigations
- [[Performance and Caching]] — the caching and asset-chain differences in operational detail
- [[Self-Updater Guide]] — the feature no alternative has
- [[Machine API]] — the other feature no alternative has
