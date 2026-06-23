# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file browser game that fuses a 3×3×3 Rubik's Cube with Tic Tac Toe, rendered in
3D with Three.js. The entire game — markup, CSS, and an inline ES module — lives in
[index.html](index.html). There is no build step, no package manager, and no dependencies
to install; Three.js is loaded from a CDN via an import map (`https://unpkg.com/three@0.160.0`).

## Running it

- The simplest way to run: open `index.html` directly in a browser (`file://`). Three.js is
  fetched over HTTPS, so the import map resolves even from a local file.
- This machine has **no Python or Node**. For a real HTTP origin (needed by some tooling /
  the Chrome extension, which cannot access `file://`), use the bundled static server:
  `powershell -ExecutionPolicy Bypass -File .claude/serve.ps1` → serves the folder at
  `http://localhost:3939/`. (Port 3939 is used because 8123 and 50000–50059 are OS-excluded
  on this host.)
- `.claude/launch.json` wires the same server into the preview tooling (`preview_start` with
  name `rubik-ttt`). Note the preview tool wants to *own* the port, so don't run `serve.ps1`
  manually and `preview_start` simultaneously on the same port.

There are no tests, linters, or other commands.

## Game rules (the logic that the code enforces)

A turn has two mandatory steps: the active player **places** a mark on any empty sticker,
then **must make exactly one 90° layer turn**. Players alternate (X then O). A win is 3 of
one player's marks in a row/column/diagonal on a single face, and is **only evaluated after
the turn animation settles** — never right after placing. The mandatory move may legally
break up a line the player just formed; this is intentional per the rules.

## Architecture (inside index.html)

The script is one ES module. Key concepts that span multiple functions:

- **Cube model.** 27 `cubie` meshes (black `BoxGeometry`) live in `cubeGroup`. Each outward
  face carries a **sticker** mesh parented to its cubie, with its own `CanvasTexture` so a
  mark can be painted on it (`drawSticker`). The 54 sticker objects
  (`{ mesh, cubie, localNormal, mark, canvas, ctx, tex }`) are the source of truth for marks.
  Because stickers are children of cubies, a layer turn automatically carries marks along.

- **State machine.** `phase ∈ {PLACE, MOVE, ANIMATING, OVER}` + `currentPlayer`. Flow:
  PLACE (click empty sticker → `placeMark`) → MOVE (drag a layer) → ANIMATING (tween) →
  `finishMove` runs `checkWin`, then either OVER or swap player back to PLACE.

- **Pointer handling.** One set of pointer listeners distinguishes intents: pointerdown
  raycasts for a sticker; a drag starting on a sticker during MOVE becomes a layer turn
  (`startLayerTurn`), a drag on empty space (or on a sticker during PLACE) orbits the whole
  `cubeGroup` for inspection, and a click without drag on a sticker during PLACE places a mark.

- **Layer turns.** `startLayerTurn` maps the screen-space drag direction onto the cube's
  world axes to pick the rotation axis, slice, and direction. `animateLayer` reparents the 9
  cubies of the slice under a temporary `pivot`, tweens 90°, then **bakes** them back into
  `cubeGroup` and calls `snapCubies` to round positions/quaternions to the grid — this snap
  is essential to prevent floating-point drift accumulating across many turns.

- **Win detection.** `checkWin` groups stickers by their **world normal** into the 6 current
  faces (orientation-independent, so inspect-rotation doesn't matter), sorts each into a 3×3
  grid via cube-local coordinates (`sortIntoGrid`), and tests the 8 lines (`lines`).
