# Slow Kettle Tea

Loose tea, blended by you. Build a tin leaf by leaf, then brew it on the page and watch the cup change color.

**Live site:** https://vadym-rogynskyi.github.io/slow-kettle-tea/

![Screenshot of Slow Kettle Tea](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Blend builder with twelve ingredients that fill a glass tin
- Taste wheel that redraws as you add
- Brewing timer where color and bitterness follow time and temperature
- Names your blend
- Label you can print or save

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
