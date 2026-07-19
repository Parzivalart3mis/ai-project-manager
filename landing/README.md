# Landing page

Static marketing/portfolio page for the AI Project Engineer Agent. No build step — a single
self-contained `index.html` plus images in `assets/`.

## Local preview

```bash
cd landing
python3 -m http.server 4000
# open http://localhost:4000
```

## Deploying to Vercel

The Vercel project must be scoped to **this directory**, not the repo root. At the repo root Vercel
auto-detects `frontend/` and `backend/` and offers a multi-service deploy (Vite + FastAPI), which is
not what we want — the app needs a long-running backend and an OpenAI key, and only this static page
is meant to be hosted.

Importing at [vercel.com/new](https://vercel.com/new):

- **Application Preset** — `Other` (not `Services`)
- **Root Directory** — `landing`
- **Environment Variables** — none

`vercel.json` in this directory then pins no framework, no build and no install step, so the folder
is served as-is.

From the CLI, deploy from inside this directory:

```bash
npm i -g vercel
cd landing
vercel          # preview deployment
vercel --prod   # production
```

## Editing content

Everything lives in `index.html`: copy, styles (`<style>` in the head) and the two small scripts at
the bottom (sticky-nav border, scroll reveal). Images in `assets/` are copies of the originals in
`frontend/src/public/` — if you update a screenshot there, copy it across:

```bash
cp frontend/src/public/{flow.png,logo.jpeg,op1.png,op2.png,op3.png} landing/assets/
```
