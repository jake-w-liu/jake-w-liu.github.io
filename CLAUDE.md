# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Academic personal website for Jake W. Liu, built on the **al-folio** Jekyll theme. Hosted on GitHub Pages at `https://jake-w-liu.github.io`.

## Common Commands

```bash
# Install dependencies
bundle install

# Local development server (port 8080)
bundle exec jekyll serve

# Production build
JEKYLL_ENV=production bundle exec jekyll build

# Format code (Prettier with Liquid plugin)
npx prettier . --check
npx prettier . --write

# Purge unused CSS (run after build)
purgecss -c purgecss.config.js
```

## Architecture

- **Jekyll 4.x** static site generator with Liquid templates and SCSS
- **Ruby 3.3.5** runtime; dependencies in `Gemfile`
- **Node.js** used only for Prettier formatting (see `package.json`)
- **Python 3** used only for the helper scripts in `bin/` (for example `find_pubs.py`)

### Key Directories

- `_config.yml` — Master site configuration (theme, plugins, CDN libraries with SRI hashes, Jekyll Scholar settings)
- `_bibliography/` — BibTeX files (`papers.bib`) processed by Jekyll Scholar for publications page
- `_pages/` — Static pages (about, publications, courses, cv, lab, repositories)
- `_courses/` — Course and talk pages (the only collection)
- `_layouts/` — Page templates (Liquid); `default.liquid` is the base layout
- `_includes/` — Reusable template components
- `_sass/` — SCSS stylesheets
- `_plugins/` — Custom Jekyll plugins
- `_data/` — YAML data files for site metadata
- `assets/` — Static assets (CSS, JS, images, PDFs, fonts)

### Key Integrations

- **Jekyll Scholar** — Parses BibTeX in `_bibliography/` for publication listings (Altmetric/Dimensions badges are off in `_config.yml`)
- **ImageMagick** — Auto-generates responsive WebP images at 480/800/1400px widths
- **MathJax** — LaTeX math rendering, off by default (`enable_math` in `_config.yml`)
- **jQuery** — The only script loaded from a CDN; its version is written directly in the url in `_config.yml`
- **Dark mode** — Full theme switching support

## CI/CD

GitHub Actions workflows in `.github/workflows/`:
- `deploy.yml` — Main deployment on every push to `main`: builds with Jekyll, purges CSS, deploys with GitHub Pages Actions
- `prettier.yml` — Checks formatting on pushes and PRs
- `broken-links-site.yml` — Lychee link checker, runs after each deployment
- `axe.yml` — Accessibility testing (manual trigger)

## Code Style

- Prettier with `@shopify/prettier-plugin-liquid` for Liquid template formatting
- Print width: 150 characters, trailing commas: ES5 (see `.prettierrc`)
- Pre-commit hooks configured (`.pre-commit-config.yaml`): trailing whitespace, end-of-file fix, YAML validation

export PATH="/opt/homebrew/opt/ruby/bin:/opt/homebrew/lib/ruby/gems/4.0.0/bin:$PATH" && bundle install
bundle exec jekyll serve  
http://127.0.0.1:4000

python3 bin/find_pubs.py
python3 bin/find_pubs.py --add