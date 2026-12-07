# BORROWED HOURS — everything you touch ages one year

[![make.fun](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/banggipalok-coder/borrowed-hours/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/banggipalok-coder/borrowed-hours/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)


**Entry title:** BORROWED HOURS — everything you touch ages one year: ripen, melt,
sprout and rust your way through 3 painted scenes, 14 hotspots, 7 ageing items
and 40 touches before dawn.

## The law

Sari keeps a night-market stall, and she has a gift: **everything she touches
ages exactly one year.** Ice melts. Bananas ripen. Seeds sprout. Iron rusts
through. Tonight her grandmother lost her wedding ring down an alley drain,
the gate is locked, the pump is frozen, and a rain-tree seed has waited years
to sprout. Dawn arrives in 40 touches.

Every puzzle is the same law with a different consequence: feed the cat a
banana your touch ripened (or wake her a year older), rust the gate lock off
its hinges, thaw the pump with a year of seasons, rust the drain grate open,
sprout and grow the rain tree, polish the ring with a year of wear.

## How to play

- Click glowing, labelled hotspots in three scenes: the night-market stall,
  the laundry alley, and Grandmother's rooftop garden.
- Click an inventory item to select it, click a hotspot to use it, and click
  the item again to **age it one year**.
- Keyboard: `1`/`2`/`3` jump between unlocked scenes, `H` hint, `R` restart,
  `?` rules. Rules and objective are always visible in game.
- Score, years borrowed, touches left, and an S–D grade at dawn. Two endings.

## Structure

- `game/index.html` — the whole game, one static file, fully offline:
  canvas scene painter (no image assets), hotspot engine, ageing inventory,
  dialogue, objective tracker, hint ladder, WebAudio chimes.
- `main.ts` — entry program (Node 22+, standard library only): copies
  `game/` and `screenshots/` to the output directory and writes
  `dossier.json` via the vendored make.fun library.
- `vendor/makefun-game.ts` — vendored from the official competition kit,
  unchanged.
- `screenshots/` — four real captures; the first is the cover (densest frame:
  painted stall, character, eight labelled hotspots, dialogue, inventory).

## Run locally

Open `game/index.html` in desktop Chrome, or build the dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see `LICENSE` (SPDX-License-Identifier: MIT).
