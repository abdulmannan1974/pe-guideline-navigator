# PE Guideline Navigator

Interactive comparison of pulmonary embolism guidelines (ESC 2024, NICE 2024, ASH, CHEST/ACCP): diagnosis, risk stratification, anticoagulation and algorithms.

Live site: https://pe-guideline-navigator.drabdulmannan1974.workers.dev/

## Deploying

The site is a single page, `public/index.html`, served as static assets by Cloudflare Workers:

```bash
npx wrangler deploy
```

Only the `public/` folder is uploaded.
