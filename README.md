# jackhric.github.io

The root of `jackhric.github.io`: an index of my open source projects that have a site. My portfolio is at
[jackhric.com](https://jackhric.com).

Built with Astro and Tailwind, styled after the portfolio. Deployed by [.github/workflows/pages.yml](.github/workflows/pages.yml)
on every push to `main` (Settings > Pages > Source must be **GitHub Actions**).

```sh
pnpm install
pnpm dev     # http://localhost:4321
pnpm check && pnpm build
```

## Adding a project

Add an entry to [src/data/projects.ts](src/data/projects.ts) and drop a single-colour SVG silhouette in `public/logos/`
(it is used as a mask, so only its shape matters). Leave `site` out until the project's site is live. Add the
project's sitemap to [public/sitemap.xml](public/sitemap.xml).
