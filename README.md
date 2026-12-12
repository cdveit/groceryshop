# GroceryShop

A free, browser-only tool that turns Pokémon Champions screenshots and screen recordings into Pokémon Showdown team text. Everything runs on your device: nothing you scan or paste is uploaded anywhere.

**Live site:** https://cdveit.github.io/GroceryShop/ (once GitHub Pages is switched on, see below)

## What it does
- **Import Media**: reads Switch or iPhone screenshots and box screen recordings (including iPhone HEVC `.mov`, which it converts in the page) and builds Showdown text.
- **Live Box**: sprite grid of up to 1,000 Pokémon, with a team-of-six picker, search, type, ability, item, nature and move filters, base-stat range sliders, and sorting.
- **Team Builder**: edit any Pokémon with stat-point sliders, a nature menu, and move menus that only list moves the Pokémon can learn in the latest Champions regulation.
- **Export (.txt)**: copy or download the box or your team of six in Showdown format.
- **QR code** beside the Live Box heading: scan it with an iPhone camera to open the site on your phone (the link ends in `#live-box`, which scrolls straight to the Live Box). Your box is stored per browser, so use Copy box and paste it on the phone to bring it over.

## Files
- `index.html`: the whole site in one file (about 2.9 MB, sprites included).
- `.nojekyll`: tells GitHub Pages to serve the file as is.
- `Claude Project champions-showdown.html`, `V1_build.12.4`: earlier versions, kept for reference.

## Hosting on GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**. The site appears at the address above after a minute or two.

## What it loads from the internet
The page works offline once its data is cached, but it can fetch these when online:
- the OCR engine (Tesseract.js) and the video converter (ffmpeg.wasm, about 32 MB, cached after first use) from jsDelivr, with unpkg as a backup;
- newer Pokémon data from Pokémon Showdown, and Champions move lists from the Showdown repository (checked at most once a day while the page is open).

The QR code is drawn in the page with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 (MIT license, Kazuhiko Arase), so no network is needed for it.

Unofficial fan tool, not affiliated with Nintendo, The Pokémon Company, or Pokémon Showdown. Names and stats come from Pokémon Showdown data; sprites are Pokémon HOME-style artwork from the PokéAPI sprites project.
