# Site Maintenance Routines

Quick reference checklists to keep every page in sync whenever new content is added to **hambam.top**.

---

## 1. Sync Matrix (What to Update Where)

| When you add… | Automatic | Update manually |
|---|---|---|
| **New article / essay** | Homepage **Recent News** (`index.md` pulls `site.posts`) | `_posts/YYYY-MM-DD-slug.md`, `_pages/writing.md`, `llms.txt` |
| **New paper / preprint** | Homepage **Recent News** (once added to `_data/news.yml`) | `_pages/research.md`, `_pages/cv.md`, `_data/news.yml`, `llms.txt`, `assets/cv/Hamza_Ba-mohammed_CV.pdf` |
| **New talk / workshop / poster** | Homepage **Recent News** (if added to `_data/news.yml`) | `_pages/resources.md`, `_pages/cv.md`, `_data/news.yml` (if notable) |
| **New handbook / problem set** | — | `_pages/resources.md` |
| **New project / open-source PR** | Homepage **Recent News** (if added to `_data/news.yml`) | `_pages/cv.md`, `_pages/research.md` (if research-related), `_data/news.yml` (if notable) |
| **New award / role / experience** | — | `_pages/cv.md`, `_data/news.yml` (if notable), `assets/cv/Hamza_Ba-mohammed_CV.pdf` |
| **Updated PDF CV** | Download button on `/cv/` | Replace `assets/cv/Hamza_Ba-mohammed_CV.pdf`, sync `_pages/cv.md` |
| **Bio / affiliation / supervisor change** | — | `index.md`, `_pages/about.md`, `_pages/cv.md`, `_config.yml`, `_pages/contact.md` |

---

## 2. Step-by-Step Routines

### A. Add a New Article / Essay
1. Create `_posts/YYYY-MM-DD-short-slug.md`:
   ```markdown
   ---
   title: "Your Article Title"
   layout: single
   category: human
   author_profile: true
   classes: wide
   ---

   Body text here...
   ```
   * With `category: human`, Jekyll publishes it at `/human/short-slug/`.
   * If originally posted on LinkedIn, unwrap any `https://www.linkedin.com/safety/go/?url=...` redirects to clean direct URLs and add `*Originally published on LinkedIn on Month DD, YYYY.*` at the bottom.
2. Add a card entry under **Essays & Perspectives** (or **Guides**) in [`_pages/writing.md`](_pages/writing.md).
3. *(Automatic)* Homepage **Recent News** updates itself from `site.posts` (shows the 6 newest items total across posts and `_data/news.yml`).

### B. Add a New Publication or Preprint
1. Add the entry to [`_pages/research.md`](_pages/research.md) under the right track:
   * **Doctoral Research (PhD Track) → Doctoral Publications**
   * **Prior Research Work**
2. Add the citation to **Publications & Research Outputs** in [`_pages/cv.md`](_pages/cv.md).
3. Add a one-line announcement to [`_data/news.yml`](_data/news.yml):
   ```yaml
   - date: YYYY-MM-DD
     text: 'Summary with optional <a href="https://..." target="_blank">link</a>.'
   ```
4. Update and re-export `assets/cv/Hamza_Ba-mohammed_CV.pdf` when ready.

### C. Add a New Talk, Workshop, or Poster
1. Add a row to **Lecture Slides & Presentations** (and/or **Recorded Lectures & Talks**) in [`_pages/resources.md`](_pages/resources.md).
   * Verify the Google Drive link is unique and does not duplicate another row.
2. Add the entry to **Invited Talks, Courses & Workshops** in [`_pages/cv.md`](_pages/cv.md) with slides/poster/photo proof links.
3. If it's a major milestone, add an entry to [`_data/news.yml`](_data/news.yml).

### D. Add a New Handbook or Competitive Programming Problem
1. Add a row to **Handbooks & Reference Manuals** or **Competitive Programming Problem Sets** in [`_pages/resources.md`](_pages/resources.md).
2. Double-check that the Google Drive URL is unique (not copied from an adjacent row).

### E. Add a New Project or Open-Source Contribution
1. Add the entry to **Selected Projects** or **Open-Source Contributions** in [`_pages/cv.md`](_pages/cv.md) with the GitHub/PR link.
2. If it is a research tool or codebase, also link it inside the relevant entry in [`_pages/research.md`](_pages/research.md).
3. If it's a notable release, add an entry to [`_data/news.yml`](_data/news.yml).

### F. Update Your PDF CV
1. Replace `assets/cv/Hamza_Ba-mohammed_CV.pdf` (keeping the exact filename so the download link on `/cv/` never breaks).
2. Sync any changed dates, titles, bullets, projects, skills, awards, or PR links in [`_pages/cv.md`](_pages/cv.md).

### G. Update Bio, Affiliation, Supervisors, or Links
Update all matching occurrences across:
* [`index.md`](index.md) (keep supervisors inline, not as a heavy bulleted list)
* [`_pages/about.md`](_pages/about.md)
* [`_pages/cv.md`](_pages/cv.md)
* [`_pages/contact.md`](_pages/contact.md)
* [`_config.yml`](_config.yml)

---

## 3. Pre-Push Checklist

* [ ] All external URLs (Google Drive, Scholar, DOIs, GitHub PRs) are unique and direct (no LinkedIn redirect wrappers).
* [ ] No `||` or `~~ITEM~~` inside `_data/news.yml` entries or `_posts/` titles (those are delimiters in `index.md`).
* [ ] Keep a blank line between Markdown headings (like `### Recent News`) and HTML blocks (`<ul>`), and avoid `{%- -%}` trimming directly against headings.
* [ ] If editing `assets/css/main.scss`, check both **light** and **dark** modes (especially sidebar icons and buttons) and hard-refresh (`Ctrl + Shift + R`) after GitHub Pages finishes rebuilding.
* [ ] Run `git status && git diff` before committing and pushing to `origin/main`.
