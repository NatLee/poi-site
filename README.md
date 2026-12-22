# poi-site

[![CI](https://github.com/NatLee/poi-site/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/poi-site/actions/workflows/ci.yml)
[![Deploy](https://github.com/NatLee/poi-site/actions/workflows/deploy.yml/badge.svg)](https://github.com/NatLee/poi-site/actions/workflows/deploy.yml)
![React 19](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-2dd4bf)](LICENSE)

A one-page landing site template built with React, TypeScript and Tailwind CSS. Everything a visitor
sees (name, tagline, links, sections, images, colours, even the button sound) lives in **one file**,
[`src/site.config.ts`](src/site.config.ts). Edit it, push, and GitHub Pages publishes your site.
The demo content is a landing page for [poi](https://github.com/poooi/poi), a KanColle browser.

**Live demo:** <https://natlee.github.io/poi-site/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/desktop-dark.jpg">
  <img src="docs/images/desktop-light.jpg" alt="The demo site on a desktop screen: a dark banner with the poi logo, tagline and three buttons, and the app screenshot rising out of it">
</picture>

<p>
  <img src="docs/images/mobile-light.jpg" width="250" alt="The demo site on a phone in light mode">
  <img src="docs/images/mobile-dark.jpg" width="250" alt="The demo site on a phone in dark mode">
  <img src="docs/images/mobile-menu.jpg" width="250" alt="The phone menu slid in from the right">
</p>

## What you get

- **One config file.** Typed and commented, so your editor autocompletes it and the build stops on typos.
- **Building blocks you can reorder:** a dark hero with a glow, a framed screenshot that rises out of it,
  clickable cards, a feature list with coloured icon tiles, a call-to-action panel, and a footer.
- **Light, dark and system colour modes**, remembered per visitor, with no white flash on load.
- **Works on phones:** a menu that slides in from the right and closes on Escape, a tap outside, a link
  or a swipe to the right.
- **Small touches:** a pinned header that frosts over once you scroll past the hero, an optional button
  sound, an optional "Fork me on GitHub" ribbon, and readable text and links whatever primary colour you pick.
- **Accessible:** skip link, keyboard-friendly menu, alt text, focus rings, and an automated
  [axe](https://github.com/dequelabs/axe-core) check in the test suite.
- **Deploys itself:** pushing to the repository's default branch builds and publishes to GitHub Pages.

## Quick start

You need [Node.js](https://nodejs.org) 22.13 or newer. Click **Use this template** on GitHub, or clone it:

```bash
git clone https://github.com/NatLee/poi-site.git my-site
cd my-site
npm ci
npm run dev
```

Open the address it prints, then start replacing the poi content in `src/site.config.ts` with yours. The
[customising guide](docs/customize.md) has a checklist of everything that has to go.

## Documentation

| Page | What's in it |
|---|---|
| [Make it yours](docs/customize.md) | Every setting, swapping out the demo content |
| [Commands and deployment](docs/development.md) | npm scripts, GitHub Pages, project layout |
| [History](docs/history.md) | The 2016 page this started as, before and after |

## Credits & licenses

- **Code** (everything outside `public/` and `docs/images/`, plus `public/images/texture.svg`):
  [MIT](LICENSE). Use it for anything, keep the copyright notice.
- **poi content**: the poi name, logo, screenshots and sound (`public/images/banner.png`, `header.png`,
  `pic01.png`, `poi.png`, `public/POI.mp3`, and the screenshots in `docs/images/`) belong to the
  [poooi](https://github.com/poooi) team and are used here with their permission. They are **not** covered
  by the MIT license. If you reuse the template, replace them with your own
  (see [Swap out the demo content](docs/customize.md#swap-out-the-demo-content)).
- Icons: [Lucide](https://lucide.dev) (ISC). GitHub mark from [Simple Icons](https://simpleicons.org) (CC0).
- Font: [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) (SIL Open Font License), via Fontsource.
