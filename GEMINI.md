# Project Rules: Personal GitHub Pages Hub (`connectenzo.nl`)

## Site & Hosting Overview
- **GitHub username:** `willemvanderpl`
- **Hub repository:** `willemvanderpl/willemvanderpl.github.io` (GitHub Pages deployed from `main` / `/ (root)`)
- **Custom domain:** `connectenzo.nl` (DNS managed at **Strato**: `A` -> `185.199.108.153`, `AAAA` -> `2606:50c0:8000::153`, `www` `CNAME` -> `willemvanderpl.github.io.`)
- **Important:** Always keep the `CNAME` file in the repo root containing `connectenzo.nl` (no protocol, no trailing slash).

## Tech Stack & Style
- Plain HTML5 and CSS3 only (no frameworks, no build tools).
- Keep the homepage clean, responsive (CSS Grid `auto-fill` + `minmax`), and light/dark mode aware (`prefers-color-scheme`).
- Every project link opens in a new tab (`target="_blank" rel="noopener noreferrer"`).

## How to Add a New Web App
1. Publish the new app's own repository to GitHub Pages (e.g., `willemvanderpl/<repo-name>`), which automatically becomes available at `https://connectenzo.nl/<repo-name>/`.
2. In `index.html`, copy the commented `<article class="card">` template inside `.project-grid` and update:
   - `.tag` (short category)
   - `.card-title` (app name)
   - `.card-description` (1–2 sentences)
   - `href="/<repo-name>/"` (always use a root-relative path so it works on both `connectenzo.nl` and `willemvanderpl.github.io`)
3. Commit and push to `main`.

## Current Apps
- **Route-Weather Planner** — `/reis_weer_app/` (driving route + 7-day weather planner)
