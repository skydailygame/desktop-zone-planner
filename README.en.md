# Desktop Zone Planner

[繁體中文](README.md) | English

Divide your desktop into named zones so your folders fit exactly.
Draw the zones in your browser, pick a style, download the result as a wallpaper image, and set it as your desktop background.

Zones snap to the desktop icon grid, so folders you drag into a zone line up perfectly and never touch the border.

> Live site: (https://desktop-zone-planner.skydailygame.workers.dev/)

---

## Features

- **Zones snap to the icon grid**: zone sizes are measured in cells, and each zone shows how many folders it can hold
- **Calibration image and screenshot detection**: icon spacing differs from computer to computer. Upload a desktop screenshot and the tool works out your cell width, cell height and offsets. You can also fine-tune by hand
- **One-click screen presets**: common Windows and Mac resolutions and scale settings
- **Ready-made templates**: three columns, four grid, left sidebar, student, gamer, design work and more
- **Ten zone styles**: frosted glass, acrylic, liquid glass, clear glass, smoked glass, neon, pixel, journal, double line, solid block
- **Fine control**: fill, border, corner radius, opacity, backdrop blur, glow, plus a per-zone filter
- **Titles**: place them inside the zone (using the first row) or above the border, with 38 free, commercially usable fonts
- **Background**: a solid color, a gradient or your own image, with zoom, move and dim, plus built-in image editing (filters, brightness, contrast, flip, rotate)
- **One-click color palettes**: change the background and border colors together
- **Export and import settings**: save your setup as a file and restore it on another computer (the background image is not included)
- **Four languages**: 繁體中文, English, 日本語, 简体中文
- **Light and dark interface**
- **Download formats**: PNG (best quality) or JPG (smaller file)

## How to use

1. **Pick your screen**: choose your resolution and scale at the top left. If you are not sure, on Windows check Settings → System → Display
2. **Calibrate the grid**: use “Screenshot detection” to measure your real icon spacing so zones don’t overflow
3. **Draw zones**: drag on an empty area of the preview to draw a new zone, drag the handles on its edges to resize, and use the arrow keys to nudge it
4. **Download the wallpaper**: press “Download wallpaper” at the top right, then set it as your desktop background using the “Fill” option

### Settings that keep folders aligned

- Windows: right-click the desktop → View, choose “Medium icons”, turn off “Auto arrange icons” and turn on “Align icons to grid”
- Set the wallpaper fit to “Fill”, not “Fit” or “Center”, or the grid will not line up
- Icon label color is decided by the system (on Windows it defaults to white text with a shadow). If the background is too bright, use “Background → Dim” to keep the labels readable

## Privacy

- Everything is processed in your browser. Images are never uploaded to a server
- Settings are stored in your browser’s localStorage and disappear if you clear browser data. Use “Export settings” to keep them long term
- Some fonts are loaded from the internet (Google Fonts) the first time you use them, so you need to be online

## Deploy it yourself

This is a single-file site: just one `index.html`, with no build step and no dependencies.

**Cloudflare Pages / Workers**

1. Put `index.html` in the root of a GitHub repo
2. Connect the repo in Cloudflare and leave the build command empty
3. For a static deployment, the deploy command can be:
   ```
   npx wrangler deploy --assets=. --name desktop-zone-planner --compatibility-date=2026-12-18
   ```

**Other hosts**: GitHub Pages, Netlify, Vercel or any static host works. Just upload `index.html`. To try it locally, open `index.html` in your browser.

## Tech

- Plain HTML, CSS and JavaScript, no framework
- The preview and the exported wallpaper are both drawn on a Canvas
- Interface text lives in the `I18N` dictionary inside `index.html`. To add a language, add one more set of translations

## Known limitations

- Cell sizes for macOS are only estimates. Always verify them with the calibration image or screenshot detection
- The website cannot control icon label color
- A bright wallpaper with white icon labels can be hard to read. Use “Dim” to adjust
