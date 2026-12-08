# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, no lint, no tests. The README and UI strings are in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`) and visit `http://localhost:8000`. Verification is manual in the browser.

## Architecture

Three files: `index.html` (DOM + two canvases), `style.css`, and `game.js` (all logic, loaded as a classic script, `'use strict'`, global state).

- `game.js` looks up DOM elements by ID at load time (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`). Renaming an ID in `index.html` requires updating `game.js`.
- Board is a `ROWS × COLS` matrix of `0` or a piece-type index 1–7. That same index selects the shape in `PIECES` and the color in `COLORS`, so both arrays must stay aligned (index 0 is `null`).
- Game state lives in module-level `let` variables (`board`, `current`, `next`, `score`, ...), reset by `init()`, which the restart button also calls.
- Piece lifecycle: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` calls `endGame()` if the new piece collides immediately.
- The `requestAnimationFrame` `loop` accumulates time into `dropAccum` and drops one row when it reaches `dropInterval` (recomputed in `clearLines`). Pause and game over cancel the frame via `animId`; `togglePause` restarts the loop and resets `lastTime`.
- Input is a single `keydown` handler at the bottom of `game.js`; it calls `updateHUD()` after every key.
- Rotation (`tryRotate`) is `rotateCW` plus horizontal wall kicks `[0, -1, 1, -2, 2]` only (no vertical or SRS kicks).

## Gotchas

- Changing `COLS`, `ROWS`, or `BLOCK` requires updating the `width`/`height` attributes of `<canvas id="board">` in `index.html` (`COLS*BLOCK` × `ROWS*BLOCK`). The next-piece canvas is a fixed 120×120 (4×4 cells of 30px) with its own `NB` size in `drawNext`.
