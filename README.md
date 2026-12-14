# BAITCHAIN — every fish you catch becomes live bait: chain catches to climb the food chain from minnow to leviathan · 144 species · 8 waters · 36 lures · 24 upgrades

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/595cc/fishing-game-01/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/595cc/fishing-game-01/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

**The hook:** most fishing games end at the catch. In BAITCHAIN the catch is
the bait. Sell a fish for coins and your chain resets — or clip it on alive
and a bigger predator comes for it, worth double, triple, up to ×9. Every
link in the chain is a gamble: snap the line or miss the bite and the whole
chain is gone. Climb from a 60-gram minnow to an 80-kilo leviathan before
the sun sets.

An entry for the make.fun bounty
[Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200).

## Play

Open `game/index.html` in a desktop browser. It plays offline from its own
files: no network requests, no libraries, one self-contained page.

- **Hold click / Space** to charge the cast, release to throw. Watch the
  bobber — when the **!** pops, click to hook.
- **Hold** to reel, **release** to ease off. Keep the tension needle in the
  green; red snaps the line and kills your chain.
- After each catch: **SELL** for coins (chain resets) or **USE AS BAIT**
  (chain ×+1, next fish is a higher tier and worth more).
- **Shop** between casts: 36 lures and 24 rod/reel/line/boat upgrades.
- Each day is 3 minutes to sunset across 8 waters — Sunlit Shallows, Coral
  Gardens, Mangrove Mouth, Kelp Cathedral, Amber Lagoon, Violet Deep,
  Glacier Run, Ember Caldera — with a day log of everything you caught and
  what the day was worth.

## Content

- **144 species** (8 waters × 18 tiers, minnow → leviathan), each with its
  own name, weight, value, fight strength, palette and pattern — all drawn
  procedurally on canvas, no image assets.
- **36 lures** (9 kinds × 4 colors) trading bite rate against tier bonus.
- **24 upgrades** (rod, reel, line, boat × 6 levels each).
- Chain multiplier to ×9, day log + day total, records (biggest catch,
  longest chain, richest day), seeded runs (`?seed=`), synth sound effects.

## Layout

- `game/index.html` — the whole game (canvas + DOM panel, classic script,
  opens from `file://`).
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to the
  output dir and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — four real renders: live-bait cast, tension fight,
  legendary catch decision, tackle shop.
