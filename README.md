# STAKO — Browser Edition

**Play the game:** https://samiullahshar83-cmd.github.io/STAKO/

STAKO is a browser-playable block-stacking arcade game inspired by the supplied Java Swing project. It recreates the colourful 3D-style blocks, sunset city backdrop, alternating moving platforms, precision drops, perfect-drop bonuses, falling pieces, pause/restart controls, game-over screen, and high-score table.

## Play

- **SPACE / click / tap:** Drop the moving block.
- **P:** Pause or resume.
- **R:** Restart the current run.
- **ESC:** Return to the main menu.

Enter a player name and select **PLAY**. Scores are saved in the browser using `localStorage`, so the scoreboard is local to the browser/device and is not shared between visitors.

## Run locally

No build tools, Java runtime, server, or API key are needed. Open `index.html` in a modern browser, or serve this folder with any static web server.

## Deployment

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml` that publishes the root folder to GitHub Pages whenever code is pushed to `main`.

If GitHub Pages has not been enabled for this repository yet, open **Settings → Pages → Build and deployment**, select **GitHub Actions** as the source, save, and rerun the workflow under the **Actions** tab.

## Project files

- `index.html` — game layout and menus.
- `style.css` — responsive styling.
- `game.js` — Canvas rendering, game physics, controls, and local scoreboard.

## Note about the original Java edition

The supplied original is a Java Swing desktop application backed by SQLite. Browsers and GitHub Pages cannot execute Swing applications directly. This repository hosts a browser-native recreation; its scoreboard uses local browser storage instead of the original SQLite database.