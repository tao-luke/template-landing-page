# luketao.ca

Minimal zero-build static landing page for [luketao.ca](https://www.luketao.ca/), deployed on Netlify from `site/`.

## Structure
- `site/index.html` — Copy and links (marked with `<!-- EDIT: ... -->`)
- `site/style.css` — Styling and automatic light/dark palette (`prefers-color-scheme`)
- `site/assets/` — Optimized portrait (`avatar.webp`, `avatar.jpg`)
- `site/uploads/Luke.pdf` — Hosted resume PDF (`/uploads/Luke.pdf`, `noindex, noarchive`)
- `netlify.toml` — Zero-build Netlify config, security headers, and `410` redirects for retired Hugo/Wowchemy paths

## Common Tasks
- **Preview locally:** `python3 -m http.server 8000 --directory site` (or double-click `site/index.html`)
- **Update copy:** Edit `site/index.html` and push to `master`
- **Swap resume:** Replace `site/uploads/Luke.pdf` and push (note: this repo is public on GitHub)
- **Netlify UI check (first deploy after Hugo migration):** Confirm Site Configuration -> Build & Deploy has no UI-overridden `hugo` build command and remove `netlify-plugin-hugo-cache-resources` if installed in the UI
