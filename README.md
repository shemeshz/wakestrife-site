# shemesh.games

The website for **SHEMESH Games** and **WakeStrife**, a competitive 2D team shooter.

Built with [Astro](https://astro.build) and TypeScript. Deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`, served at https://shemesh.games (see `public/CNAME`).

## Run it

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # type-check and build to dist/
```

## Where things are

- `src/pages/index.astro`: the page, made of the sections in `src/components/`
- `src/data/site.ts`: links (Discord, YouTube, trailer id) and contact addresses
- `src/assets/`: art, optimized to WebP at build time
- `public/`: favicon, social preview image, `CNAME`
