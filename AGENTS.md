# AGENTS.md

Instructions for AI coding agents working in this Jekyll academic website repository (**hambam.top**).

## Commands (Run from repo root)
- Build site: `bundle exec jekyll build`
- Local preview: `bundle exec jekyll serve`
- Check changes before committing: `git status && git diff`

## Architecture & Layout
- `index.md` — Homepage. **Recent News** is auto-built from `site.posts` + `_data/news.yml` (newest 6 items).
- `_pages/` — Standalone pages (`about.md`, `research.md`, `cv.md`, `writing.md`, `resources.md`, `contact.md`).
- `_posts/` — Essays and guides named `YYYY-MM-DD-slug.md` (`category: human` → `/human/slug/`).
- `_data/news.yml` — Non-post milestones (papers, posters, software releases, talks) merged into homepage **Recent News**.
- `assets/css/main.scss` — Custom styles, Minimal Mistakes Air skin, typography scale, and dark mode overrides.
- `assets/cv/Hamza_Ba-mohammed_CV.pdf` — Downloadable PDF linked from `/cv/`. Keep this exact filename.
- `MAINTENANCE.md` — Sync matrix and step-by-step checklists for every content update.
- `llms.txt` — Machine-readable site directory following the `llmstxt.org` v2.1 specification.

## Core Rules & Constraints
- **GitHub Pages Safe Mode:** Use pure Liquid only. Do not add custom Ruby plugins.
- **Recent News Liquid block (`index.md`):** Uses `||` and `~~ITEM~~` delimiters to sort `site.posts` + `_data/news.yml`. Never use those tokens in post titles or `_data/news.yml` entries. Never put Liquid whitespace-trimming tags (`{%- -%}`) directly against Markdown headings or `<ul>` blocks (it breaks Kramdown parsing).
- **Content Integrity:** Never fabricate citations, DOIs, PR URLs, Google Drive links, or benchmark results. Always unwrap LinkedIn safety redirect URLs (`linkedin.com/safety/go/?url=...`) into direct target URLs. Verify resource links in `_pages/resources.md` are unique per row.
- **Supervisors & Bio:** Use verified Scholar profiles (`E-YKy3AAAAAJ` for Prof. Mustapha Hedabou, `0P3u800AAAAJ` for Prof. Jamal Bentahar) and keep supervisors inline on `index.md` and `_pages/about.md` rather than as a bulleted list.
- **CSS & Dark Mode:** Preserve the locked root typography scale in `assets/css/main.scss` (`14px` mobile / `14.5px` tablet / `15px` desktop) so Minimal Mistakes does not re-inflate desktop text to `20.625px`. Check both light and dark modes (including `.author__urls` sidebar icons) after any stylesheet edit.
- **Sync Discipline:** Whenever adding or updating content, check `MAINTENANCE.md` and update every linked file (including `llms.txt` when key pages, publications, or posts change).

## Boundaries (Do Not Edit Directly)
- `_site/` — Generated build output.
- `.jekyll-cache/` — Jekyll build cache.
- `Gemfile.lock` — Do not modify unless explicitly updating Ruby dependencies.
