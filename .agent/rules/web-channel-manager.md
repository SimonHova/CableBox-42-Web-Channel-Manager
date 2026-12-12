---
trigger: always_on
---

# CableBox 42 Web Channel Manager — Workspace Rules

## 1. Architecture & Scope (STRICT)
- **Zero Python / Zero Backend:** Even though this repository contains a Python-based Kodi addon (`script.cablebox42`), **do NOT write, modify, or scaffold any Python scripts, local HTTP servers, Flask/FastAPI apps, Node.js build steps, or npm packages** for the Web Channel Manager.
- **Single-File Portable App:** The entire Web Channel Manager lives in a single self-contained HTML file (`channel-manager.html` or `docs/index.html`) using vanilla HTML, CSS, and ES6+ JavaScript.
- **100% Client-Side & GitHub Pages Ready:** It must run offline by double-clicking the `.html` file locally AND deploy cleanly as a static page on GitHub Pages. All file I/O must use browser `FileReader` / `<input type="file">`, clipboard paste, and `Blob` download (`channels.json`).

## 2. Target Data Schema (`channels.json` v2)
- The web app reads and writes Kodi's `channels.json` (version `2`) file—**never XML**.
- Top-level structure: `{ "version": 2, "channels": [ ... ] }`.
- **Lossless Round-Trip Requirement:** Never strip unknown or unedited properties on channels, dayparts, or slots when importing and exporting JSON. Preserve fields such as `home_guard`, `broadcast`, `part`, `station_extra`, `kit`, `auto`, `offair_style`, `generic_name`, and `station`.
- **Channel Properties (`channels[]`):**
  - `id` (8-char hex string), `number` (int), `name` (string), `callsign` (string), `type` (`"network" | "movies" | "guide" | "weather"`).
  - Pacing & Interval:
    - `lineup`: `"strip" | "shuffle"`
    - `slot`: `0` (**Back-to-Back / No Clock**), `15` (every 15 min), `30` (every 30 min), or `60` (every 60 min).
    - `commercials`, `midroll`, `bumps` (booleans).
  - Rules & Filters:
    - `sources`: array of rule objects (`{"type": "tvgenre", "value": "..."}`, `{"type": "tvshow", "value": [...], "orphans"?: bool}`, `{"type": "network", "value": [...], "station_extra"?: bool}`, `{"type": "studio", "value": "..." | [...], "what"?: "both"}`, `{"type": "movies", "genre"?: "...", "years"?: [start, end]}`).
    - `own`: network affiliation ownership rules (same structure as `sources`).
    - `exclude`: array of show title strings hidden from the channel.
    - `not_genres`: array of excluded genre strings.
    - `dayparts`: array of time-window blocks (`label`, `start` `"HH:MM"`, `end` `"HH:MM"`, `days` `"all" | "weekdays" | [0..6]`, `sources`, `fallback`, `not_genres`, `own`, `prime`, `part`).
    - `slots`: array of scheduled program slots (`id`, `label`, `start` `"HH:MM"`, `minutes` int, `days` `"all" | [0..6]`, `order` `"inorder" | "random"`, `sources`, `auto` bool).
    - `offair`: array of off-air windows (`start`, `end`, `days`).
    - `brand_blocks`: array of sub-branding blocks (`name`, `call`, `start`, `end`, `logo`, `kit`?).
- **Day Index Convention:** `0 = Monday`, `1 = Tuesday`, `2 = Wednesday`, `3 = Thursday`, `4 = Friday`, `5 = Saturday`, `6 = Sunday` (or `"all"` / `"weekdays"`).

## 3. UI & Code Conventions
- Keep all CSS inside a single `<style>` tag and all JavaScript inside a single `<script>` tag in `channel-manager.html`.
- Do not introduce external JS frameworks (no React, Vue, Tailwind CLI, or CDN scripts required to function).
- Before making edits, read the existing `channel-manager.html` in full and modify it directly rather than creating parallel prototype files.

## 4. Reference Sample Data (`userdata/` — READ-ONLY)
- The `userdata/` directory (specifically `userdata/profiles/`) holds the user's private, live Kodi `script.cablebox42` addon data as sample data to learn from:
  - `userdata/profiles/daddy/` — user's profile
  - `userdata/profiles/mommy/` — wife's profile
  - `userdata/profiles/kids/` — kids' profile
- All `script.cablebox42` addon data files live there (e.g., `channels.json`, `settings.xml`, `schedules/`, `series.json`, `assign.json`, etc.). Search across those files when needed to look up settings, field formats, or behavior for requested features.
- **Strictly Read-Only:** Treat everything under `userdata/` as strictly read-only. Never edit, write, or delete files in `userdata/`; the user applies changes manually through the web interface (`channels.json` export).
