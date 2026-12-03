# Thummanapally Shivani – Portfolio

Plain HTML, CSS and JavaScript. No build step, no framework.

```
portfolio/
├── index.html
├── style.css
├── script.js
└── assets/
    ├── favicon.svg
    └── Thummanapally_Shivani_Resume.pdf
```

## Preview locally
Double-click `index.html`, or run `npx serve .` in this folder.

## Deploy to Vercel (GitHub method, recommended)
1. Create a new public repo on GitHub, e.g. `portfolio`.
2. Upload the contents of this folder (index.html must be at the repo root), or:
   ```
   git init
   git add .
   git commit -m "Portfolio"
   git branch -M main
   git remote add origin https://github.com/Shivani-46/portfolio.git
   git push -u origin main
   ```
3. Go to https://vercel.com and sign up with GitHub.
4. Click **Add New → Project**, pick the `portfolio` repo, click **Import**.
5. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.
6. Your site goes live at `https://portfolio-xxxx.vercel.app`.
7. To get a clean URL: Project → **Settings → Domains** → edit the `.vercel.app` name, e.g. `shivani.vercel.app` (if free).

Every `git push` to `main` redeploys automatically.

## Deploy with the Vercel CLI (alternative)
```
npm i -g vercel
cd portfolio
vercel          # first deploy (answer the prompts)
vercel --prod   # production deploy
```

## Updating
- New resume: replace `assets/Thummanapally_Shivani_Resume.pdf` (keep the same name).
- New project: copy one `<article class="project">` block in `index.html` and edit it.
