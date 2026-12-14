## CableBox 42 — Web Channel Manager

**Live Web App:** [https://simonhova.github.io/CableBox-42-Web-Channel-Manager/](https://simonhova.github.io/CableBox-42-Web-Channel-Manager/)

A lightweight, standalone web-based Channel Manager for Kodi's `script.cablebox42` addon so users can visually inspect and edit their `channels.json` lineup from a desktop or mobile browser without having to navigate Kodi's on-screen menus. Feedback, schema edge-cases, and feature requests are welcome!

### Features
* **Zero Dependencies & 100% Client-Side:** Runs completely in your browser (via the hosted GitHub Pages app or offline from `docs/index.html`)—no Python, Node.js, or external servers required. Your `channels.json` is never uploaded anywhere.
* **Clean Startup:** Starts with an empty workspace until you import your own `channels.json` file (or choose a starter config from **Presets**).
* **Visual Prime-Time Grid & Slot Editor:** View weekly time slots across Monday–Sunday and assign shows, durations, and playback order (`inorder` / `random`).
* **Full `channels.json` (v2) Support:** Edit channel numbers, callsigns, pacing/slot intervals (`Back-to-Back / No Clock`, `15 min`, `30 min`, `60 min`), dayparts, source rules (`tvgenre`, `tvshow`, `network`, `studio`, `movies`), brand blocks, excluded shows, and off-air hours while preserving all custom schema fields.
* **Built-in Diagnostics:** Flags duplicate channel numbers and overlapping time slots before you export.

### How to Use
1. **Locate your Kodi config file:** Grab `channels.json` from your Kodi userdata folder:
   * `userdata/addon_data/script.cablebox42/channels.json`
2. **Open the Web Channel Manager:**
   * **Online (Recommended):** Open [https://simonhova.github.io/CableBox-42-Web-Channel-Manager/](https://simonhova.github.io/CableBox-42-Web-Channel-Manager/) in your browser.
   * **Offline:** Download [`docs/index.html`](docs/index.html) and double-click it to open it locally.
3. **Import & Edit:** Click **Import JSON** (upload the file or paste raw JSON) to load your lineup, make your changes to channels, dayparts, or prime-time slots, and review any validation warnings.
4. **Export & Apply:** Click **Download channels.json** to save your updated file, replace `channels.json` in your `script.cablebox42` addon data folder, and restart/refresh CableBox 42 in Kodi.
