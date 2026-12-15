# Grimoire Twins — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/akosimamora/grimoire-twins/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/akosimamora/grimoire-twins/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
![offline](https://img.shields.io/badge/offline-single%20file-2ec4b6)
![no dependencies](https://img.shields.io/badge/dependencies-none-2ec4b6)

Two near-identical pictures of original anime magic knights and their
floating grimoires. One picture is lying. Click every difference — in
either picture — before the sand runs out.

## How to play

- **Click / tap** a difference in either picture. Gold rings mark found
  differences on **both** pictures, and the big counter up top always
  shows how many are left.
- **5 scenes**: Castle Dawn, Grimoire Library, Sky Garden, Sky Ship,
  and the Throne of Night — 6–7 differences each (recolours, vanishings,
  resizes and moves, all driven by one difference list per scene).
- **3 hearts**: a wrong click costs a heart and 5 seconds.
- **H** for a hint: rings one unfound difference, costs 10 seconds.
- **Streaks** pay extra, clearing a scene pays a time bonus, and every
  heart you keep at the end is worth 200.
- Keyboard works too: **Enter** starts/advances, **arrows + Space**
  move a crosshair and click, **M** mutes, **R** restarts.

## Run it

Open `game/index.html` in any desktop browser. That is the whole game:
one self-contained file, procedural canvas art, synthesized sound,
zero network requests, zero dependencies.

For the make.fun kit entry point:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored make.fun library.

## Testing hook

`window.__game` exposes `state`, `found`, `remaining`, `score`,
`hearts`, `level`, `diffXY(i)` (canvas coordinates of difference *i*
in the left picture), `click(x, y)`, `hint()`, and `setLevel(n)`
(1-based scene number, 1–5) for headless playthroughs and screenshots.

## Layout

- `game/index.html` — the entire game
- `main.ts`, `vendor/makefun-game.ts` — make.fun kit starter, unchanged
- `screenshots/` — battle, title, hint and victory shots
- `LICENSE` — kit license
