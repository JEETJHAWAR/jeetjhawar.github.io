# Jeet Jhawar — Portfolio

Netflix-inspired personal portfolio with a touch of space.

**Live site:** deployed via GitHub Pages.

## Structure

- `index.html` — the main page (single file: markup, styles, scripts; work and education pop-ups live in `MODALS`)
- `content.json` — hero boxes, achievements, courses and certificates (also editable at `/admin.html`)
- `readability/` — Readable, a standalone readability checker (`ENGINE.md` documents the scoring; `node readability/engine.test.js` runs its tests)
- `images/` — `film/` project screenshots, `real/` own photos, `certificates/` masked scans, `share-card.jpg` link preview
- `assets/` — resume (`.docx` + PDF) and the combined certificates PDF
- `404.html`, `robots.txt`, `sitemap.xml` — served by GitHub Pages

## Editing

No build step: edit and push to `main`. When `readability/` files change, bump the `?v=` in its `index.html`.

## Local preview

```bash
python -m http.server 8741
```

Then open http://localhost:8741.
