# efudes console

> A self-hosted sysadmin console and personal start page. Single HTML file, no backend, no build step, no tracking. Open it, or host it anywhere static.

![Single file](https://img.shields.io/badge/single--file-HTML-orange)
![No backend](https://img.shields.io/badge/backend-none-black)
![PWA](https://img.shields.io/badge/PWA-installable-4285F4)
![License](https://img.shields.io/badge/license-MIT-green)

A dark, keyboard-friendly dashboard built as a daily driver for sysadmin work — links, commands, notes, and todos organized into workspaces, plus a few experiments (a 3D constellation view, AI widget tiles). Everything lives in one `index.html`; all state is stored locally in your browser.

## Features

- **Tile grid** — link tiles, command/snippet tiles, note tiles, and "open-all" tiles, arranged in a draggable grid.
- **Workspaces** — group tiles into separate boards and switch between them.
- **Chains & scripts** — chain tiles that open or run a sequence of actions; script tiles for reusable snippets.
- **Smart search / AI bar** — a unified bar that routes a query to a search engine or straight to an AI provider (Claude, ChatGPT, Gemini, Kimi, Z.ai, Langdock).
- **AI widget tiles** — describe a tile in plain language and have it generated via the OpenRouter API (bring your own key).
- **Notes & todos** — built-in note-taking and a todo list, persisted locally.
- **Clock faces** — minimal dot-matrix / LCD-style clock widgets.
- **3D constellation view** — an experimental force-directed sphere layout of your tiles rendered on a canvas, with rotation inertia.
- **Custom backgrounds** — set a wallpaper with adjustable blur and dim.
- **Backup / restore** — export all data to JSON, or sync to a private GitHub Gist.
- **PWA** — installable as a standalone app (manifest included).

## Privacy & storage

There is no server. All data is kept in your browser via `localStorage` and `IndexedDB`:

- `sysadmin_*` keys hold workspaces, tiles, todos, notes, and settings.
- IndexedDB holds binary blobs (e.g. background images).

API keys you enter (OpenRouter, GitHub Gist token) are stored locally and sent only to those services directly from your browser.

## Usage

Just open `index.html` in a browser — no install, no build.

To host it (so you can install it as a PWA and reach it anywhere), serve the folder as a static site. For example with Cloudflare Pages, GitHub Pages, Netlify, or any static host: point it at this repo, no build command needed.

Local preview:

```bash
# any static server works
python -m http.server 8000
# then open http://localhost:8000
```

## Tech

Vanilla HTML/CSS/JS in a single file. No framework, no bundler. Canvas 2D for the constellation view. Optional integrations: OpenRouter (AI tiles) and the GitHub Gist API (sync).

## License

MIT — see [LICENSE](LICENSE).
