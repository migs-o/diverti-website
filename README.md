# DIVERTI marketing website

An independent Astro static site for DIVERTI, a free iPhone and iPad app.

## Local development

```sh
npm install
npm run dev
```

Astro prints the local preview URL (usually http://localhost:4321). To create and
preview a production build, run `npm run build` and `npm run preview`.

## Structure

- `src/pages/index.astro` — homepage
- `src/layouts/BaseLayout.astro` — document shell and shared styles
- `public/` — static assets

The site is configured for static output and the `diverti.app` production URL.
Production is hosted on GitHub Pages with the custom domain `diverti.app`. See
[the website release checklist](docs/website-release.md) for the manual deploy,
verification, and rollback procedure.
