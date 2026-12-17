# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Tetris in vanilla JavaScript with HTML5 Canvas. No dependencies, `package.json`, bundler, linter or test suite. Keep it that way unless asked otherwise.

## Commands

```powershell
start index.html               # open the game directly
python -m http.server 8000     # or serve it at http://localhost:8000 (also: npx serve .)
node --check game.js           # syntax check (requires Node)
```

There are no automated tests; verify changes by playing in a browser.

## Architecture

All logic lives in `game.js`, a classic script (not a module) that grabs DOM elements by id from `index.html` and calls `init()` on load.

- **State** is a set of module-level globals (`board`, `current`, `next`, `score`, `level`, `dropInterval`, `animId`, ...), all reset by `init()`, which also serves as the restart handler.
- **One integer encodes piece type, color and cell contents**: `PIECES[i]`, `COLORS[i]` and the values stored in `board` share the index 1–7 (0 = empty). Adding a piece means extending both arrays and the `7` in `randomPiece()`.
- **`collide(shape, x, y)` is the single validity check** for movement, rotation wall kicks, gravity, the ghost piece and game-over detection.
- **Locking pipeline**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()` → `endGame()` if the new piece already collides. It is reached from both the `requestAnimationFrame` loop (gravity) and the keydown handler (soft/hard drop), so changes to it must behave correctly in both call paths.
- **HUD updates are not automatic**: `updateHUD()` is called explicitly after score changes; `hardDrop()` relies on the call at the end of the keydown handler.
- **The overlay** (`#overlay`) is shared by pause and game over.

## Coupled values

- `COLS`, `ROWS`, `BLOCK` must match the `#board` canvas `width`/`height` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`).
- `drawNext()` hardcodes a 30px cell on a 4×4 grid, matching the 120×120 `#next-canvas`.
- Controls are listed in the keydown handler, the `index.html` side panel and `README.md`; scoring and speed formulas are also described in `README.md`. Update them together.

## Language

`README.md` and in-game messages (`PAUSA`, `Puntuación`, `Reiniciar`) are in Spanish; HUD labels (`SCORE`, `LINES`, `LEVEL`, `NEXT`) are in English.
