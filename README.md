# NWC 2027 team cards

The Netball World Cup 2027 team cards from [nwc2027.com](https://nwc2027.com/), extracted into a standalone page, with a fix for how the accent graphics render in Safari.

Live: https://studiomass.github.io/nwc-team-cards/

## Contents

- `index.html`: all 16 team cards, using the same markup and Tailwind classes as the site
- `accents/`: team accent SVGs, Safari-fixed and run through svgo
- `flags/`: team flag PNGs from the site

Styles load from the live site's stylesheets.

## Safari accent fix

Every `*-accent.svg` on the site fades out to the left using an SVG `<mask>` with a gradient. When the SVG is loaded through an `<img>`, Safari renders that mask incorrectly (banding, and shapes showing through).

To fix it:

1. Use the SVGs in `accents/`. They already have the fade mask and opacity removed.
2. Add the `accent-fade` class and the team's opacity to the accent `<img>`. The CSS and each team's opacity value are in `index.html`.

## Fonts

The NWC27 fonts aren't in this repo because they're licensed. The live page falls back to system fonts. To preview with the real fonts locally, put the `.woff2` files and a `fonts.css` with the `@font-face` rules in `fonts/`. That folder is gitignored.

## Local preview

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765/.
