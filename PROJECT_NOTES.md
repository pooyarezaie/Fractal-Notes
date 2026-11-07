# Project Notes - Fractal Notes

## Project Summary

**Fractal Notes** is a Persian-language mathematical educational website built with Jekyll and hosted on GitHub Pages. The site presents intuitive mathematical notes with a focus on geometric and visual explanations.

## Key Technical Details

### Jekyll Configuration
- **Markdown Engine**: Kramdown with math support (`math_engine: mathjax` outputs `\(...\)` / `\[...\]`)
- **Math Rendering**: KaTeX 0.16.9, **self-hosted** under `assets/katex/` (faster than MathJax, less first-load jank; no CDN)
- **Layout**: Single default layout (`_layouts/default.html`, `<html lang="fa" dir="rtl">`)
- **Math in Markdown**: Inline `$...$`, display `$$...$$` (Kramdown converts to `\(...\)` / `\[...\]` for KaTeX)

### Styling
- **Stylesheet**: `assets/css/fractal.css` — the only one. **Not** `style.css`: the
  `github-pages` gem enables `jekyll-theme-primer` by default, and the theme's
  `assets/css/style.scss` builds to `/assets/css/style.css`. Two files, one output
  path — whichever won the race got shipped. `_config.yml` now sets an empty
  `theme:` so no theme is loaded at all.
- **Colors**: CSS custom properties in `:root`. The accent (`--accent: #4a3184`) is the
  violet of the Sierpiński logo; change that one token to re-tint the whole site.
- **Active-learning components**: `fractal.css` also styles `.pause` (guess-first
  boxes), `details.exercise` (collapsible answers), `.fig-caption`, and `.lab`
  (canvas / inline-SVG widgets). The lab logic lives in self-hosted
  `assets/js/complex-labs.js` (multiply / roots / orbit) and
  `assets/js/statistics-labs.js` (frames), selected via `data-lab`; both
  re-initialize on every page load because the prerender bakes DOM but not
  canvas pixels — the SVG lab rebuilds its own nodes (`.lab-built`) from scratch.
  Markup conventions are documented in `AGENTS.md` §6.
- **Font**: Vazirmatn (Persian font), **self-hosted** at `assets/fonts/Vazirmatn-wght.woff2` (preloaded; SW-cached)
- **Direction**: RTL (right-to-left). Never use `letter-spacing` on Persian text — the
  script joins its letters and tracking breaks the joins. Hierarchy comes from size and weight.
- **Font Size**: 17px
- **Line Height**: 1.9
- **Max Width**: 800px

### Asset caching (`sw.js`)
The service worker caches everything under `/assets/`. Fonts and KaTeX are cache-first
forever (their content never changes without the filename changing); the stylesheet is
stale-while-revalidate, and the layout requests it with a `?v={{ site.time }}` build
stamp so the first load after a deploy is already fresh. Without both, a returning
visitor keeps the stylesheet they cached on their first visit — indefinitely. Bump
`CACHE_VERSION` in `sw.js` to force every client to drop its cache.

### Content Structure
- Home page: `index.md`. A short hero, then every `series: true` group as a large card
  (kicker, summary, numbered notes, "start here" button), then the remaining groups as a
  responsive grid of topic cards. All of it is generated from `_data/site_index.yml` — the
  topic and note counts included — so adding a note to that file is the only step needed.
- Notes live as `.md` files inside topic directories: `complex-numbers/`, `induction/`, `trigonometry/`, `pigeonhole-principle/`, `linear-algebra/`, `problems/`, and `problem-solving/{symmetry,recasting,roots-of-unity}/`.
- **`_data/site_index.yml` is the single source of truth** for the note list and side menu. It is a list of **topic groups**, each with `title`, optional `path`/`series`/`summary`, and an ordered `items` list (title + path, no leading slash, no `.md`). A note must be listed there to be visible.
- **Series (mini-courses):** a group with `series: true` gets numbered notes, a landing page at `<path>/index.md`, and automatic previous/next navigation rendered by `_includes/series-nav.html`. `complex-numbers/` is the reference example. The Persian wording stays neutral — numbered **برگه‌ها**, never «دوره» or «درس»; "series"/"mini-course" is internal vocabulary only.
- `_includes/` holds five small partials: `series-nav.html` (course breadcrumb + prev/next), `note-authors.html` (resolves a page's `author`/`authors` keys against `_data/authors.yml`), `note-byline.html` (the «نوشتهٔ …» line after a note's body), `author-page.html` (body of an author page) and `fa-number.html` (integer → Persian-Indic digits).
- **Authors:** `_data/authors.yml` maps a key to `name` (Persian), optional `github` / `x` usernames, and an internal `twitter` for the card creator. `_config.yml` defaults every page's `author` to `pooyarezaie`, so only contributed notes set `author:` in front matter. Each author has a page at `authors/<key>.md` (`/authors/<key>/`) — name, links, and their notes grouped by topic, all derived from `site_index` + front matter; GitHub Pages can't run a generator plugin, so the page file itself is created by hand once. The byline is deliberately quiet — one small grey line at the end of the note linking to that page, never at the top; the content is the point, the credit follows it. The same resolved author feeds the layout's JSON-LD (`Article.author` with `url` = the author page and `sameAs` = the profiles; author pages emit a `ProfilePage`), jekyll-seo-tag's `<meta name="author">`/Twitter creator, and a per-entry `<author>` in `feed.xml`. The site footer states the reuse rule once (CC BY 4.0, name the author, link back).
- **`scripts/prerender-whitelist.json`** lists the directories that get prerendered; add a new topic directory there when you create one. Directory index pages (e.g. `complex-numbers/index.html` → `/complex-numbers/`) are picked up automatically.
- See `AGENTS.md` for the full step-by-step "add a new note" workflow and writing conventions.


### SEO
- **URLs**: `permalink: pretty` in `_config.yml`, so `complex-numbers/nth-roots.md`
  is served at `/complex-numbers/nth-roots/`. This keeps three things identical: the
  URL the templates link, the one `jekyll-seo-tag` declares canonical, and the one in
  `sitemap.xml`. Because `_data/site_index.yml` paths carry no trailing slash, every
  template appends one (`item.path | append: '/' | relative_url`) — drop that and each
  internal link becomes a redirect.
- **Legacy `.html` URLs**: notes were served at `/topic/name.html` until Aug 2026.
  GitHub Pages has no server-side 301, so every note predating that move carries
  `redirect_from: "/topic/name.html"` and `jekyll-redirect-from` emits a stub there
  with a canonical link plus a meta refresh — which Google reads as a permanent
  redirect. New notes never had a `.html` URL and need no `redirect_from`. The stubs
  are the only non-`index.html` files under a note directory, which is exactly how
  `scripts/prerender.js` tells them apart: it prerenders `index.html` only, because
  loading a stub would follow its refresh and overwrite it with a copy of the target.
- **Meta/OG tags**: `jekyll-seo-tag` (title, description, canonical, Open Graph,
  Twitter cards) + `jekyll-sitemap`. `robots.txt` points at `/sitemap.xml`.
  `site.description` in `_config.yml` is deliberately short: `jekyll-seo-tag` builds
  the home page `<title>` as `"{{ site.title }} | {{ site.description }}"`, and Google
  truncates around 60 characters. The long, keyword-rich blurb lives in `index.md`'s
  front matter, serving as the home page's meta description.
- **Unfinished notes**: set `sitemap: false` in the front matter. It keeps the note
  out of `sitemap.xml` and makes the layout emit `noindex, nofollow`, so a draft that
  is already committed can't be indexed before it is registered in `site_index.yml`.
- **Dates**: every note carries `date:` (publish) and `last_modified_at:` front
  matter. This makes `jekyll-seo-tag` emit `og:type=article` + a `BlogPosting`
  JSON-LD with real dates, and feeds the layout's own `Article` JSON-LD
  (`datePublished`/`dateModified`) and the Atom feed. Bump `last_modified_at`
  on substantial edits.
- **Structured data**: `_layouts/default.html` emits a JSON-LD `@graph` with
  `WebSite` (incl. `alternateName: "Fractal Notes"` so Google shows the right
  site name), `BreadcrumbList`, and an enriched `Article` per note.
- **Feed**: `feed.xml` is a hand-rolled Atom template (notes are Jekyll *pages*,
  not posts, so `jekyll-feed` can't see them); it lists every note registered in
  `_data/site_index.yml`, newest first, with an autodiscovery `<link>` in the layout.
- **404**: `404.html` (GitHub Pages picks it up automatically; `noindex`).
- **Excludes**: `_config.yml` `exclude:` keeps internal docs (`AGENTS.md`,
  `CLAUDE.md`, `README.md`, `PROJECT_NOTES.md`), build tooling and configs out of
  `_site` — the `github-pages` optional-front-matter plugin would otherwise
  publish every `.md` in the repo (AGENTS/CLAUDE used to end up in the sitemap).
- Local builds show `http://localhost:4000` URLs — the `github-pages` gem
  overrides `site.url` outside `JEKYLL_ENV=production`; deploys are unaffected.

### Dependencies

- **Optional video tooling**: `scripts/videos/complex_numbers/` contains a Manim
  animation of the first complex-numbers sheet. Its pinned upstream engine,
  isolated Python environment, cue timeline, and render commands are documented
  in that directory's README. It exports MP4, Persian SRT, chapters and a recording
  script into a gitignored `output/` folder. This tooling lives under the existing
  Jekyll `scripts/` exclusion and does not change the site build or deploy pipeline.
- **Ruby**: `github-pages` gem (includes Jekyll and all necessary plugins)
- **Node (for prerender)**: Playwright (Chromium), `serve-handler`; used by GitHub Actions and Docker build

## Content Themes

1. **Complex Numbers**: Geometric approach to complex numbers, emphasizing:
   - Vector representation
   - Addition as vector addition
   - Multiplication as rotation + scaling
   - The imaginary unit $i$ as 90° rotation

2. **Problem Solving - Symmetry**: Demonstrates how adding ambiguity can create symmetry to solve problems, using the "pill problem" as an example.

## Build and deploy

- **GitHub Pages**: GitHub Actions runs Jekyll build → Playwright prerender → deploy `_site`. Set Pages source to **GitHub Actions** in repo Settings.
- **Incremental prerender**: `scripts/prerender.js` caches each page's prerendered HTML in `.prerender-cache/`, keyed by a hash of the built HTML plus a fingerprint of the CSS, JS and the script itself; cached pages are restored from disk instead of re-rendered. Two details make it correct: the `?v={{ site.time }}` stamp on the stylesheet is normalised out before hashing and patched back in on restore (otherwise nothing would ever hit the cache), and CSS is part of the fingerprint because the inline `wrapTables()` compares table widths against `<main>` — a stylesheet change can move a real DOM node. A third detail keeps the step idempotent: prerendering rewrites each page in place, so a second run over the same `_site` would otherwise read its own output back as fresh build output and re-render everything — `manifest.json` in the cache records what each page's output hashed to, and those pages are recognised as already done. CI restores the cache with `actions/cache` and skips the Chromium install when nothing is pending. `make prerender-all` bypasses the cache.
- **Docker**: Multi-stage image (Jekyll → Node/Playwright prerender → Nginx). Serves the same prerendered HTML/CSS. `make docker-build` then `make docker-up`; site at http://localhost:8080.

## Development Workflow

1. Edit markdown files in root or subdirectories
2. Add images to `assets/img/`
3. Test locally with `bundle exec jekyll serve` (or `make dev`)
4. Full pipeline (with prerender): `make build-prerender` then `make serve` to test
5. Push to GitHub (auto-deploys via GitHub Pages when source is GitHub Actions)

## Accessibility checks

After `make build-prerender`, run `npm run lint` (JavaScript syntax checks) and
`npm run test:a11y` (axe WCAG 2.2 AA tags plus keyboard, focus, reflow and lab
regressions). Chromium must be installed with `npx playwright install chromium`.
Use `A11Y_REPORT=/tmp/accessibility-results.json npm run test:a11y` to save results.
The pull-request accessibility workflow builds and tests without deploying.
See `scripts/accessibility-audit.md` for scope, findings and manual-check limits;
passing automated checks does not establish WCAG conformance.
