# jc.riv-website: Artist Portfolio

Static multi-page website for an artist. Raw HTML + CSS, no frameworks, no build step. Deployed on GitHub Pages (custom domain in `CNAME`).

This file gives Claude Code the same guidance as `AGENTS.md`. If the two disagree, `AGENTS.md` wins and this file should be updated.

## Project Structure

```
├── index.html                # Landing page: bio, CV timeline, navigation hub
├── styles.css                # Global CSS: custom properties, reset, nav, footer
├── series/                   # One page per art series (e.g. dreams.html, pre-columbian.html)
├── courses/index.html        # Painting courses page (card layout)
├── templates/series-template.html  # Base for new series pages
├── assets/images/<series>/   # Images grouped by series
├── .githooks/pre-commit      # Broken internal link checker
├── .opencode/skills/         # opencode skill (website-vibecoding)
└── Taskfile.yml              # Tasks: serve, check-links, deploy, new-series, status
```

## Commands

- Preview: `task serve` (http://localhost:8000), or open `index.html` directly
- Check internal links: `task check-links`
- New series: `task new-series -- <name>` (copies the template to `series/series-<name>.html`)
- Status: `task status`
- Deploy: `task deploy -- "message"` commits everything and pushes. Only run it when the user asks to publish.
- Enable the pre-commit link check once per clone: `git config core.hooksPath .githooks`

## Conventions

- **New series:** copy `templates/series-template.html` to `series/series-<name>.html`, replace the 3 `<!-- CHANGE: -->` spots (`<title>`, hero `<h1>`, gallery `<img>` tags), then add a nav link in `index.html`.
- **New course:** copy an existing `<div class="course-card">` block in `courses/index.html` and edit the title, description, date and link.
- Semantic HTML5 (`<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`).
- Colors and spacing come from custom properties in `:root` in `styles.css`. Don't hard-code new colors in pages.
- Mobile-first: base styles for small screens, desktop overrides inside `@media (min-width: 768px)`.
- Images: `max-width: 100%; height: auto;`. Keep each image under 500 KB.
- Images go in `assets/images/<series>/`. Don't put original high-res source files in the repo.
- Keep `deprecated/` image folders out of the site. They are git-ignored.

## Working Rules

- Edit the files directly. The user previews in the browser and decides what to publish.
- Don't add frameworks, build tools, or JavaScript libraries without asking.
- Don't change the artist's bio, CV, or series text beyond what the user asked for.
- Before finishing a change, run `task check-links` and fix any missing links or anchors.
- Commit and push only when the user asks.

## Tech Stack

- HTML5, CSS3 (Flexbox, Grid, custom properties)
- Google Fonts: Inter and Merriweather
- Git + GitHub Pages
