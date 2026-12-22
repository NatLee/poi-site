[Back to the README](../README.md)

# Make it yours

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/full-page-dark.jpg">
  <img src="images/full-page.jpg" width="640" alt="The full demo page: hero, framed screenshot with keyword pills, two cards, a feature list, a call-to-action panel and the footer">
</picture>

Put your images, icons and sounds in `public/`, then point the config at them with paths like
`images/banner.png`. The base path for GitHub Pages is added for you.

Change the name, tagline and buttons:

```ts
hero: {
  title: 'Acme Rocket',
  tagline: 'Gets you to orbit before lunch.',
  actions: [
    { label: 'Download', href: 'https://github.com/acme/rocket/releases', variant: 'solid' },
    { label: 'Docs', href: '#features' },
  ],
  background: { image: 'images/launch.jpg', pattern: 'images/texture.svg', color: '#1e1b4b', dim: 0.7 },
},
```

Add a section: drop another entry into `sections`. Icons come from [Lucide](https://lucide.dev/icons);
import the ones you use at the top of the config.

```ts
import { Rocket } from 'lucide-react';

sections: [
  // …
  {
    type: 'features',
    id: 'why',
    title: 'Why Acme',
    items: [
      { title: 'Fast', text: 'Very.', icon: Rocket, action: { label: 'Benchmarks', href: 'https://example.com' } },
    ],
  },
  { type: 'cta', id: 'start', title: 'Ready?', actions: [{ label: 'Get started', href: '#top', variant: 'solid' }] },
],
```

Section types: `showcase`, `cards`, `features` and `cta`. Each `id` becomes an anchor, so `#why` links
scroll to it. To add a new type, add it to the `Section` union in [`src/types.ts`](../src/types.ts), write a
component in `src/sections/`, and add a `case` in [`SectionView.tsx`](../src/sections/SectionView.tsx).

Other things you can change in the config:

| Setting | What it does |
|---|---|
| `meta` | Tab title, description, favicon, language, link-preview image, and the public `url` (its path is where the build expects to be served) |
| `theme.primary` | Main colour: solid buttons, links, highlights, focus rings, the glow. Button text picks black or white for contrast, and links get a darker shade on white when needed |
| `theme.accents` | Feature icon tile colours, used in turn |
| `hero.background` | Photo, texture tile, dark base colour (also used by the call-to-action panel), how much to darken the photo, and whether it stays still while scrolling |
| `theme.defaultMode`, `theme.toggle` | First-visit colour mode (`system`, `light`, `dark`) and whether to show the switch |
| `nav` | Header links |
| `sound` | The header sound button. Delete it to hide the button |
| `forkRibbon` | The corner ribbon. Delete it to hide the ribbon |
| `footer` | Icon links, copyright, small print (`note`) and a credit link |
| `labels` | Words for the page's own controls (skip link, menu buttons, colour-mode names, screen-reader text). English unless you set them, e.g. for a `zh-Hant` site |

Every field is described in [`src/types.ts`](../src/types.ts); hover over a field in your editor to see it.
`npm test` also checks the config: it fails when a file is missing from `public/`, an `#anchor` has no
section, or a colour is not a hex value.

The typeface is Plus Jakarta Sans. To change it, swap the `@fontsource-variable/…` import and the
`--font-sans` line in [`src/index.css`](../src/index.css).

## Swap out the demo content

The poi name, logo, screenshots and sound are only here as a demo (see [Credits & licenses](../README.md#credits--licenses)).
Before you publish your own site, replace or delete:

- [ ] `public/images/banner.png`: hero background photo
- [ ] `public/images/header.png`: hero logo (or remove `hero.logo` to show `hero.title` as text)
- [ ] `public/images/pic01.png`: the big screenshot
- [ ] `public/images/poi.png`: favicon, header logo and card images
- [ ] `public/POI.mp3`: the header sound (or remove `sound`)
- [ ] every text and link in `src/site.config.ts`, including `meta.url`, `forkRibbon` and `footer.note`
- [ ] the screenshots in `docs/images/` and this README

`public/images/texture.svg` (the dot texture) is part of the template, so you can keep it.
`npm test` tells you if the config still points at a file you deleted.
