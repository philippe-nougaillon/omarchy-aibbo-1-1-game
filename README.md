# <img src="icon.svg" alt="Aïbbo 1-1 icon" width="36" align="absmiddle"> Aïbbo 1-1

Run, jump, and stomp through **World 1-1** as **Aïbbo** to reach the fortress flagpole.

Built as a single self-contained HTML5 Canvas file for [Omarchy](https://omarchy.org) **Game Vibes** — zero external dependencies, synthesized Web Audio sound effects, and automatic dark/light desktop theme adaptation.

**[Play Aïbbo 1-1 online →](https://philippe-nougaillon.github.io/omarchy-aibbo-1-1-game/)**

![Aïbbo 1-1 Title Screen](screenshots/title.png)

## Screenshots

### Opening Blocks & Enemies
Bonk `?` blocks for coins and power-ups, stomp patrolling enemies, and chain combos across the opening stretch.

![Opening blocks and coin pop](screenshots/gameplay-blocks.png)

### Pipes & Coin Arcs
Sprint and leap across the iconic green pipes while grabbing guiding coin arcs mid-air.

![Leaping over green pipes and collecting coins](screenshots/gameplay-pipes.png)

### Adaptive Light & Dark Themes
Every color in the sky, terrain, blocks, and Aïbbo's shell derives from the active Omarchy theme palette (shown here in **Catppuccin Latte**).

![Aïbbo 1-1 in Catppuccin Latte light theme](screenshots/light-theme.png)

## Features

- **Classic World 1-1 Layout** — Opening `?` blocks and brick rows, four iconic pipes, hidden bonus block, multi-coin brick, skyway bricks, twin stair pyramids, three pits, the grand 8-step staircase, flagpole slide, and fortress fireworks.
- **Responsive Platformer Feel** — Variable-height jumps, sprint momentum, coyote time, jump buffering, block corner nudging, squash-and-stretch animation, and subtle camera look-ahead.
- **Power-Ups & Secrets** — Collect **Super** power-ups to grow taller, smash bricks, crouch, and take an extra hit, or find the hidden **Star Power** for temporary invincibility.
- **Enemies & Combos** — Stomp Goombas and Koopas, kick Koopa shells to clear rows of enemies, and chain stomp combos (`100` → `200` → `400` → `800` → `1000`).
- **Synthesized Audio & High Scores** — Procedural Web Audio sound effects and fanfares, plus automatic local best-score tracking.
- **Smartphone & Touch Ready** — Automatic multi-touch on-screen controls (`◀` `▶`, `RUN`, `JUMP`, `▼`, pause, and mute) with thumb-slide support and responsive portrait/landscape framing.
- **Installable PWA & Offline Play** — Includes a web app manifest, maskable/iOS app icons, and service worker caching so you can install it to your home screen or desktop and play offline.
- **Bilingual (English & French)** — Automatically matches your browser/system language (`en` / `fr`), with an in-game `EN | FR` switch on the title and pause screens.
- **Zero Dependencies** — Pure HTML5 Canvas and synthesized Web Audio with no external libraries or CDNs.

## Controls

| Key | Action |
| --- | --- |
| `←` `→` or `A` `D` | Run left / right |
| `Space` / `↑` / `W` / `Z` | Jump (hold for a higher jump) |
| `Shift` / `X` | Sprint |
| `↓` / `S` | Crouch (when Super Aïbbo) |
| `Esc` / `P` | Pause / resume (or leave from title/end screens) |
| `Q` | Return to Game Vibes (while paused) |
| `M` | Toggle sound on / off |
| `?` | Show controls overlay |

On touchscreens (smartphones & tablets), multi-touch on-screen buttons (`◀` `▶`, `RUN`, `JUMP`, crouch when Super, plus top-bar mute and pause) appear automatically.

## Installing & Playing

### Play in the Browser or Install as a PWA
Play directly on GitHub Pages: **[philippe-nougaillon.github.io/omarchy-aibbo-1-1-game](https://philippe-nougaillon.github.io/omarchy-aibbo-1-1-game/)**

To install **Aïbbo 1-1** as an offline-capable app:
- **Android / Desktop (Chrome, Edge, Brave)** — Tap **Install App** on the title screen or use the browser's install button.
- **iOS / iPadOS (Safari)** — Tap **Share → Add to Home Screen**.

Or open [`index.html`](index.html) locally in any modern web browser.

Optional URL hash parameters:
- `#lang=fr` or `#lang=en` — Force French or English UI.
- `#seed=1` — Deterministic random seed for reproducible runs.
- `#palette={...}` — JSON color palette override (`mode`, `background`, `foreground`, `accent`, etc.).

### Install on Omarchy
Install from the Omarchy menu (**Install → Gaming → Game Vibes**) or via the CLI:

```bash
omarchy games vibes install https://github.com/philippe-nougaillon/omarchy-aibbo-1-1-game
```

Then launch **Game Vibes** from the app launcher (`Super + Space`) and select **Aïbbo 1-1**, or run:

```bash
omarchy-games-vibes-launch aibbo-1-1
```

## Files

- [`index.html`](index.html) — Complete game (canvas renderer, physics, level data, Web Audio, UI)
- [`manifest.webmanifest`](manifest.webmanifest) — PWA web app manifest
- [`sw.js`](sw.js) — Service worker for offline caching
- [`icon.svg`](icon.svg) — 256×256 Game Vibes launcher icon
- [`icons/`](icons/) — PNG, maskable, and Apple touch icons for PWA installation
- [`screenshots/`](screenshots/) — Game screenshots used in this README & PWA install prompt
