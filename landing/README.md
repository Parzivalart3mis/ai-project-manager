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

The root [`vercel.json`](../vercel.json) points Vercel at this directory, so deploying the repo
root works with no dashboard configuration:

```bash
npm i -g vercel
vercel          # preview deployment
vercel --prod   # production
```

Or import the GitHub repo at [vercel.com/new](https://vercel.com/new) — leave **Framework Preset**
as *Other* and **Root Directory** as the repo root; `vercel.json` handles the rest.

## Editing content

Everything lives in `index.html`: copy, styles (`<style>` in the head) and the two small scripts at
the bottom (sticky-nav border, scroll reveal). Images in `assets/` are copies of the originals in
`frontend/src/public/` — if you update a screenshot there, copy it across:

```bash
cp frontend/src/public/{flow.png,logo.jpeg,op1.png,op2.png,op3.png} landing/assets/
```
