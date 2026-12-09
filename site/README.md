# johnrequejo.com source

Astro + Tailwind source for the site. GitHub Pages serves the **repository root** (branch `master`), so the
compiled output has to be copied there:

```bash
cd site
npm ci
npm run dev                 # local development
npm run build               # writes site/dist
rsync -a dist/ ../          # publish: copy the build to the repo root
```

Content (EN/ES) lives in `src/data/content.ts`; styles in `src/styles/global.css`.
`../.nojekyll` must stay so GitHub Pages serves the `_astro/` assets folder.
