# GroceryShop

A free, browser-only tool that turns Pokémon Champions screenshots and screen recordings into Pokémon Showdown team text. Everything runs on your device: nothing you scan or paste is uploaded anywhere.

**Live site:** https://cdveit.github.io/GroceryShop/ 

## What it does
- **Import Media**: reads Switch or iPhone screenshots and box screen recordings (including iPhone HEVC `.mov`, which it converts in the page) and builds Showdown text.
- **Live Box**: sprite grid of up to 1,000 Pokémon, with a team-of-six picker, search, type, ability, item, nature and move filters, base-stat range sliders, and one-click sorting by **Dex #**, **A–Z** or any stat (press a button again to reverse it).
- **Type colours everywhere**: the type filter chips in the Live Box are solid type-coloured pills, the same look as the Team Builder, and List view shows each Pokémon's type pills beside its name.
- **Team Builder**: edit any Pokémon with stat-point sliders, a nature menu, and move menus that only list moves the Pokémon can learn in the latest Champions regulation.
- **Export (.txt)**: copy or download the box or your team of six in Showdown format.
- **QR code** in the top-right corner of the page: scan it with an iPhone camera to open the site on your phone (the link ends in `#live-box`, which scrolls straight to the Live Box). Click it for a larger code.
- **Move a box between devices** (click the QR code, then **Send my box…** or **Receive a box here**; on a phone use the **Send box** and **Receive box** buttons beside Live Box):
  - **Moving codes**: a looping series of large QR codes, about 26 Pokémon each (184 Pokémon is 7 codes, 1,000 is about 34). The other device reads them with its camera. **Bigger squares** makes each code easier to read (about 14 per code), and **Full screen** makes them as large as the screen allows.
  - **As a link**: the whole box is packed inside a link (about 3,300 characters for 184 Pokémon). Share it to yourself with the phone's share sheet, open it on the other device, and it offers to add the box. Nothing is uploaded: the box is in the link itself.
  - **Straight to a PC with no camera**: on the PC choose **Receive a box here → From my phone**, scan the code it shows with the iPhone Camera app (or press **Scan my PC's code** inside the site), then tap **Send now**.
  - **Paste or open a file** on the receiving side takes a transfer link or a team in Showdown format, or a saved `.txt` file.
  - Each transfer can add to the other box or replace it, can carry your team of six, and brings the team name and replica code along.

### Notes on moving a box
- The camera only works on the `https://` site (GitHub Pages), not from a local file.
- Both devices must be running the same version of the page. If they are not, the receiving device says so instead of importing wrong data.
- The live send passes scrambled data through the free [ntfy.sh](https://ntfy.sh) relay. It is encrypted on the phone with a one-time key that only travels inside the QR code, so the relay sees nothing readable. If ntfy.sh is blocked on your network, use the link, the moving codes, or the Paste tab instead. The relay address can be changed by setting `champ-relay` in the browser's local storage (for a self-hosted ntfy).
- The moving codes and the link never leave your two devices.

## Files
- `index.html`: the whole site in one file (about 3 MB, sprites and both QR libraries included).
- `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `site.webmanifest`: the GroceryShop icon (a phone with a Poké Ball) for browser tabs, bookmarks, the iPhone and iPad home screen and Android. `icon-source.png` is the original artwork they were made from.
- `.nojekyll`: tells GitHub Pages to serve the file as is.
- `Claude Project champions-showdown.html`, `V1_build.12.4`: earlier versions, kept for reference.

## Hosting on GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**. The site appears at the address above after a minute or two.

## What it loads from the internet
The page works offline once its data is cached, but it can fetch these when online:
- the OCR engine (Tesseract.js) and the video converter (ffmpeg.wasm, about 32 MB, cached after first use) from jsDelivr, with unpkg as a backup;
- newer Pokémon data from Pokémon Showdown, and Champions move lists from the Showdown repository (checked at most once a day while the page is open).
- ntfy.sh, only while you use **Receive a box → From my phone** or send to a PC (see above).

The QR codes are drawn and read inside the page, so no network is needed for them:
- drawing: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 2.0.4 (MIT license, Kazuhiko Arase);
- reading with the camera: [jsQR](https://github.com/cozmo/jsQR) 1.4.0 (Apache-2.0 license, Cosmo Wolfe).

Unofficial fan tool, not affiliated with Nintendo, The Pokémon Company, or Pokémon Showdown. Names and stats come from Pokémon Showdown data; sprites are Pokémon HOME-style artwork from the PokéAPI sprites project.
