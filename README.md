## Web Channel Manager *(Work in Progress)*

> **Note for `@SeadogMcGrog` & contributors:** I'm actively building out a lightweight, standalone web-based Channel Manager (`channel-manager.html`) so users can visually inspect and edit their `channels.json` lineup from a desktop or mobile browser without having to navigate Kodi's on-screen menus. Feedback, schema edge-cases, and feature requests are welcome!

## Now [live](https://simonhova.github.io/CableBox-42-Web-Channel-Manager/)!

### Features
* **Zero Dependencies & 100% Local:** Runs completely offline in any modern web browser from a single `.html` file—no Python, Node.js, or external servers required.
* **Visual Prime-Time Grid & Slot Editor:** View weekly time slots across Monday–Sunday and assign shows, durations, and playback order (`inorder` / `random`).
* **Full `channels.json` (v2) Support:** Edit channel numbers, callsigns, pacing/slot intervals (`Back-to-Back / No Clock`, `15 min`, `30 min`, `60 min`), dayparts, source rules (`tvgenre`, `tvshow`, `network`, `studio`, `movies`), brand blocks, excluded shows, and off-air hours while preserving all custom schema fields.
* **Built-in Diagnostics:** Flags duplicate channel numbers and overlapping time slots before you export.

### How to Use
1. **Locate your Kodi config file:** Grab `channels.json` from your Kodi userdata folder:
   * `userdata/addon_data/script.cablebox42/channels.json`
2. **Open the manager:** Download `channel-manager.html` and double-click it to open it in your browser (or open the hosted GitHub Pages link, if enabled).
3. **Import & Edit:** Click **Import JSON** (or paste your JSON) to load your lineup, make your changes to channels, dayparts, or prime-time slots, and review any validation warnings.
4. **Export & Apply:** Click **Export JSON** to download your updated `channels.json`, replace the file in your `script.cablebox42` addon data folder, and restart/refresh CableBox 42 in Kodi.
