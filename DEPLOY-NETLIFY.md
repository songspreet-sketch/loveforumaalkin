# Deploying to Netlify

This project is set up to deploy as a **pure static SPA** on Netlify — no
server runtime needed.

## Option 1 — Connect this repo to Netlify (recommended)

1. Push the project to GitHub.
2. In Netlify: **Add new site → Import an existing project → GitHub** and pick this repo.
3. Netlify auto-detects `netlify.toml` and uses:
   - **Build command:** `npm run build && node scripts/build-netlify-shell.mjs`
   - **Publish directory:** `dist/client`
4. Click **Deploy**. Done — the site goes live on a `*.netlify.app` URL.

## Option 2 — Drag-and-drop deploy

1. Run locally:
   ```bash
   npm install
   npm run build
   node scripts/build-netlify-shell.mjs
   ```
2. Drag the `dist/client/` folder into Netlify's **Sites → Deploy manually** drop zone.

## How it works

TanStack Start normally builds for an edge worker. The post-build script
(`scripts/build-netlify-shell.mjs`) writes a tiny `index.html` shell into
`dist/client/` that boots the client bundle. The `_redirects` file makes deep
links (e.g. `/gallery`, `/story`) work on refresh.
