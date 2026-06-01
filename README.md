# Leonardo Gama: Portfolio Site

Single-file portfolio (`index.html`). Dark theme, teal accent, scroll-reveal, animated stats, project filter. Built to match the Harshni Desai layout with your content.

## Status: ready to publish

- Resume button links to `LeonardoGama_Resume_Master.pdf` (in this folder).
- All 8 project cards link to their real repos.

Keep all 3 files together (`index.html`, the resume PDF, `README.md`) so the download button works once published.

## Publish to GitHub Pages (free, lives at leomgama.github.io)

A GitHub "user site" must use a repo named exactly `Leomgama.github.io`.

1. On GitHub, create a new empty repo named `Leomgama.github.io` (public, no README).
2. In a terminal, from this folder:

```bash
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/Leomgama/Leomgama.github.io.git
git push -u origin main
```

3. Wait about 1 minute. Your site is live at **https://leomgama.github.io**.

No build step, no settings to change. A user-site repo serves `index.html` automatically. To update later: edit, then `git add . && git commit -m "update" && git push`.

## Local preview

Open `index.html` in any browser, or from this folder run `python -m http.server` and visit `http://localhost:8000`.
