[Back to the README](../README.md)

# Commands and deployment

## Quick start

You need [Node.js](https://nodejs.org) 22.13 or newer (24 LTS recommended).

1. Get a copy: click **Use this template** on GitHub, or clone it:

   ```bash
   git clone https://github.com/NatLee/poi-site.git my-site
   cd my-site
   ```

2. Install and start the dev server:

   ```bash
   npm ci
   npm run dev
   ```

   Open the address it prints (<http://localhost:5173/poi-site/>). The page reloads as you save.

3. Open `src/site.config.ts` and start replacing the poi content with yours. The checklist under
   [Swap out the demo content](customize.md#swap-out-the-demo-content) lists everything that has to go.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Dev server with live reload |
| `npm test` | Tests: config checks, page behaviour, accessibility |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript, no output files |
| `npm run build` | Type-check, then build the site into `dist/` |
| `npm run preview` | Serve `dist/` locally to try the production build |
| `npm run check` | Lint, type-check, test and build in one go |

## Deploy to GitHub Pages

1. Push your copy to GitHub.
2. In the repository, open **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to the repository's default branch. The [deploy workflow](../.github/workflows/deploy.yml) lints,
   tests, builds and publishes. The site appears at `https://<you>.github.io/<repo>/`.

The workflow reads the right base path from GitHub, so a copy named `my-site` is served from `/my-site/`
and a `<you>.github.io` repository or a custom domain from `/`, without editing anything.

Locally (`npm run dev`, `npm run build`), the base path is the path of `meta.url` in the config:
`https://you.github.io/my-site/` builds for `/my-site/`, and no `meta.url` builds for `/`.
To build for another place, set `BASE_PATH`:

```bash
BASE_PATH=/ npm run build        # site at the root of a domain
BASE_PATH=/docs/ npm run build   # site under /docs/
```

In Git Bash on Windows, put `MSYS_NO_PATHCONV=1` in front, or Git Bash rewrites `/` into a Windows path.

## Project layout

```text
.
├── public/               # Images and sounds used by the config, copied as-is
├── src/
│   ├── site.config.ts    # ← all the content: edit this
│   ├── types.ts          # What each config field means
│   ├── sections/         # Hero, Showcase, CardGrid, FeatureGrid, CallToAction, Footer
│   ├── components/       # Header, MobileMenu, buttons, links, colour-mode switch, …
│   ├── hooks/            # Colour mode, sound, "scrolled past the hero"
│   └── lib/              # Small helpers (paths, colours, <head> tags, brand icons)
├── docs/images/          # Screenshots for this README
├── index.html            # Page shell; <head> is filled in from the config at build time
├── LICENSE               # MIT, for the code (not the poi images and sound)
└── .github/workflows/    # CI for pull requests, deploy to Pages
```
