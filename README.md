# Fractal Notes

**Fractal Notes**  is a mathematical educational website that presents short, intuitive, and sometimes deep notes about mathematics. Just as a fractal emerges from repeating simple patterns at different scales, these notes are small windows into deeper mathematical structures.

## Overview

This project is a Jekyll-based static website hosted on GitHub Pages. The site is written in Persian and features right-to-left (RTL) layout. It aims to collect ideas, definitions, exercises, and inspiring proofs in a simple and accessible format.

The notes are not meant to replace textbooks. They are **sheets for seeing**
(«برگه‌هایی برای دیدن»): one idea per sheet, made as visual and intuitive as it can be.

## Website

🌐 **Live Site**: [fractalnotes.com](https://fractalnotes.com)

## Setup and Development

### Prerequisites

- **Ruby** (with Bundler) — required for Jekyll
- **Node.js** (with npm) — required for the prerender step (local pipeline and Docker build)
- **Git**
- **Docker** (optional) — for building and running the prerendered site in a container

### Installation

1. Clone the repository:
```bash
git clone https://github.com/pooyarezaie/Fractal-Notes.git
cd Fractal-Notes
```

2. Install dependencies:
```bash
make install        # Ruby gems only
make install-deps   # Ruby + Node (needed for prerender)
```

3. Build and serve locally:
```bash
make dev            # Jekyll with livereload at http://localhost:4000
# Or: bundle exec jekyll serve
```

## Build and deploy (GitHub Pages)

The repo uses **GitHub Actions** to build and deploy:

1. **Jekyll** builds the site into `_site`.
2. A **prerender** step runs a headless browser (Playwright) on each page so KaTeX and inline JS (tables, nav, lightbox) are already applied in the HTML—no first-load delay. It is incremental: only pages the commit actually changed are re-rendered (see below).
3. The resulting `_site` is deployed to GitHub Pages.

**Required:** In the repo **Settings → Pages**, set **Source** to **GitHub Actions**.

### Switching between prerendered and default mode

| Mode | Settings → Pages → Source | What you get |
|------|---------------------------|--------------|
| **Prerendered** | **GitHub Actions** | Build runs Jekyll + prerender; deployed HTML already has KaTeX and JS applied. No first-load delay. |
| **Default (Jekyll only)** | **Deploy from a branch** → choose branch (e.g. `main`) and folder (e.g. `/ (root)`) | GitHub builds the site with Jekyll only (no prerender). KaTeX runs in the browser after load; you may see a short delay. |

To switch: go to the repo **Settings → Pages**, then change **Source** to either **GitHub Actions** (prerendered) or **Deploy from a branch** (default). After saving, the next deploy will use the chosen mode.

To check if the live site is prerendered, run:

```bash
make check-prerender
# Or with a custom URL: make check-prerender SITE_URL=https://username.github.io/Fractal-Notes
```

To run the full pipeline locally (build + prerender):

```bash
make build-prerender
# Or step by step: make build && make prerender (after make install-node)
# _site now contains prerendered HTML
```

Only pages under the **directories** listed in **`scripts/prerender-whitelist.json`** are prerendered. Use `""` for the site root (homepage only) and directory paths like `"complex-numbers"` or `"problem-solving/symmetry"` to include every HTML page under that path. New markdown files under a whitelisted directory are prerendered automatically; add a new directory to the list to include a new section.

### Incremental prerender

The prerender is **incremental**: each page's result is cached in `.prerender-cache/` (gitignored) under a hash of everything that can change it — the page's built HTML, the stylesheet, the site's JS, and the prerender script itself. A page whose hash is already cached is restored from disk instead of being driven through the browser, so editing one note re-renders one page (~2s instead of ~45s for the whole site). Editing `_layouts/`, `_data/site_index.yml`, or `assets/css/fractal.css` correctly invalidates every page it affects.

```bash
make prerender      # incremental (default)
make prerender-all  # ignore the cache and re-render every page
```

CI keeps the same cache between runs via `actions/cache`, and skips the Playwright Chromium download altogether when no page needs re-rendering.

## Docker (Prerendered + Nginx)

The Docker image builds the same **prerendered** site as GitHub Actions (Jekyll → Playwright prerender), then serves it with **Nginx** as static HTML/CSS only—no first-load delay for math or JS.

**Build and run:**

```bash
make docker-build    # Build the image
make docker-up       # Run at http://localhost:8080 (detached)
```

Or with Compose directly:

```bash
docker compose up --build -d
```

**Other commands:** `make docker-down` (stop), `make docker-logs` (tail logs).

The site will be available at **http://localhost:8080**.

For all available commands (build, prerender, Docker, etc.), run **`make help`**.

## Project docs

The optional first-sheet complex-numbers animation lives in
[`scripts/videos/complex_numbers/`](scripts/videos/complex_numbers/README.md).
It uses 3Blue1Brown's original Manim engine in a separate Python environment;
its guide covers preview/final rendering, Persian captions, and recording
narration. Video tooling and outputs are excluded from the published site.

- **[AGENTS.md](AGENTS.md)** — guide for AI assistants: repository map, the
  step-by-step workflow for adding a note, and the writing/style conventions.
  It's also the quickest orientation for a new human contributor.
- **[CLAUDE.md](CLAUDE.md)** — Claude Code-specific reminders (points to AGENTS.md).
- **[PROJECT_NOTES.md](PROJECT_NOTES.md)** — technical cheat-sheet (Jekyll, KaTeX, build).

## Contributing

This is a personal educational project. Contributions, suggestions, and improvements are welcome!

New note in a nutshell: create `<topic>/<name>.md` with `title` + `description`
front matter, write it in the house style, then register it under the right
topic group in `_data/site_index.yml` (and add the directory to
`scripts/prerender-whitelist.json` if it's a new topic). Full checklist in
[AGENTS.md](AGENTS.md).

Notes are organised into **topic groups**, and a group can be marked
`series: true` — an ordered mini-course whose notes are numbered and get
automatic previous/next navigation plus a landing page (the Persian UI keeps this
neutral: numbered برگه‌ها, never «دوره»/«درس»; see
[`/complex-numbers/`](https://fractalnotes.com/complex-numbers/)). See
[AGENTS.md](AGENTS.md) §5.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

You are free to:
- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material for any purpose, even commercially

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.

See the [LICENSE](LICENSE) file for the full license text.

Each note is credited to its author: a byline after the body linking to the
author's page (`/authors/<key>/`, listing everything they wrote), and the same
name in the page's structured data and the feed. Contributors get an entry in
`_data/authors.yml` plus a page `authors/<key>.md`, and set `author: <key>` in
their note's front matter; notes without the key belong to the site owner. See
[AGENTS.md](AGENTS.md) §4.

## Accessibility checks

After `make build-prerender`, run `npm run lint` (JavaScript syntax checks) and
`npm run test:a11y` (axe WCAG 2.2 AA tags plus keyboard, focus, reflow and lab
regressions). Chromium must be installed with `npx playwright install chromium`.
Use `A11Y_REPORT=/tmp/accessibility-results.json npm run test:a11y` to save results.
The pull-request accessibility workflow builds and tests without deploying.
See `scripts/accessibility-audit.md` for scope, findings and manual-check limits;
passing automated checks does not establish WCAG conformance.
