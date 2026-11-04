<div align="center">

# The Palettes (Best-Color)

### Colour palettes from real UI designs, with one-click copy

A gallery of 21 UI shots, each paired with its typeface and colour palette. Click a swatch to copy its hex code. Built with vanilla JavaScript, with dark and light themes.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![clipboard.js](https://img.shields.io/badge/clipboard.js-copy_to_clipboard-555555)](https://clipboardjs.com)
<br>
[![Live on GitHub Pages](https://img.shields.io/badge/Live_on-GitHub_Pages-222222?logo=github&logoColor=white)](https://eslamraafat1.github.io/Best-Color/)

**[Live demo](https://eslamraafat1.github.io/Best-Color/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="The Palettes on desktop, dark theme" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="The Palettes on an iPhone 13 viewport"></td>
    <td width="67%"><img src="docs/screenshots/light.jpg" alt="The Palettes in the light theme"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Light theme</sub></td>
  </tr>
</table>

---

## Overview

A small tool for web developers who need a colour palette for their next site: browse real UI designs and copy the colours they use.

**Credit:** this is a **personal practice build based on the open-source project [the_palettes](https://github.com/shyamtala003/the_palettes) by Shyam Tala** ([thepalettes.vercel.app](https://thepalettes.vercel.app/)). It keeps the original data-driven card renderer, rebranded with my own footer, social links and a link to my own gradient app. The UI shots belong to the designers credited on each card.

What I practised:

- Rendering UI from a JavaScript data array with DOM APIs and template literals.
- Theme switching with a body class and CSS.
- Integrating a third-party library (clipboard.js) and showing a toast on success.

## Features

- **Data-driven cards.** `constants/palette.schema.js` holds 21 palette objects (image, typeface, colours, designer and links). A single `addCard()` function builds every card.
- **Copy to clipboard.** Each swatch has a copy button (clipboard.js); a "Color Copied" toast confirms it.
- **Dark / light theme** toggle that also swaps the menu icons.
- **Designer credit** with Instagram or Dribbble links on every card.
- **Responsive menu** for small screens.
- **Gradient library** link to my companion project, [Color-App](https://eslamraafat1.github.io/Color-App/).

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup and styles | HTML5, CSS3 |
| Scripting | Vanilla JavaScript |
| Library | clipboard.js (bundled in `dist/`) |
| Images | WebP UI shots in `uiux_images/` |
| Hosting | GitHub Pages |

## Project structure

```text
.
├── index.html                 # layout, nav, footer
├── main.js                    # theme toggle, mobile menu, copy + toast
├── constants/
│   └── palette.schema.js      # palette data + card renderer
├── css/style.css
├── dist/                      # clipboard.js (and an unused jQuery range plugin)
├── uiux_images/               # 21 UI design shots (.webp)
├── icons/  images/            # UI icons and backgrounds
└── docs/screenshots/          # README images
```

## Getting started

No build step is needed.

```bash
git clone https://github.com/Eslamraafat1/Best-Color.git
cd Best-Color
npx serve .        # or just open index.html in a browser
```

To add a palette, append an object to `colorPalettes` in `constants/palette.schema.js` and put its image in `uiux_images/`.

## Deployment

The site is deployed on **GitHub Pages** from the `master` branch: <https://eslamraafat1.github.io/Best-Color/>

## Author

**Eslam Raafat** — Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
