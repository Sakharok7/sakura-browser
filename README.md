# Sakura Browser

> Built as a vibe-coded hobby project with AI assistance.

Lightweight desktop browser built with **Electron**, **Vite**, and **TypeScript**, designed in a **Sakura Glassmorphism** style with minimal idle CPU/GPU load.

## Features

- **4 Built-in Themes & Wallpapers** — Sakura, Twilight, Midnight, and Aurora with adaptive panel colors matching the active website.
- **Top Bookmarks Bar** — Fixed-width tabs, favicon support, drag-and-drop reordering, automatic overflow into the sidebar (no duplicates), and protection against tab titles overwriting bookmark names.
- **Custom Sakura UI Context Menu** — Clean context menu with built-in page translation (auto-detect language).
- **Settings (`sakura://settings`)** — UI font and text size controls, custom default download folder, popup blocker, background autoplay mute, and tab sleep exclusion list.
- **Extras** — HTML bookmarks import, Media Hub, and built-in notes/scratchpad.
- **Lightweight Architecture** — Overlay sidebars without resizing/flickering `WebContentsView` and without unnecessary blur overhead.

## Download

Portable builds are available in the **[Releases](https://github.com/Sakharok7/sakura-browser/releases)** section:

1. Download `Sakura-v1.0.0-Portable.zip`.
2. Extract the archive to any folder.
3. Run the Sakura Browser executable.

No installation required. The release archive is audited for personal data and secrets.

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

## Screenshots

<p align="center">
  <img src="./screenshots/sakura-theme.png" width="48%" alt="Sakura Theme" />
  <img src="./screenshots/twilight-theme.png" width="48%" alt="Twilight Theme" />
</p>
<p align="center">
  <img src="./screenshots/midnight-theme.png" width="48%" alt="Midnight Theme" />
  <img src="./screenshots/aurora-theme.png" width="48%" alt="Aurora Theme" />
</p>

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit, x64)
- **Memory:** 4 GB RAM minimum (8 GB+ recommended)
- **Storage:** ~500 MB free space after extraction (plus space for cache and profile data)
- **Note:** Windows SmartScreen may warn on first launch because the portable binary is unsigned.
