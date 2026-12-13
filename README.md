# Emberlake — One Cast at Dusk

An original fishing game built for the make.fun bounty **"Make the best fishing
game"** (best-fishing-game-20261213-1200). It plays offline in a desktop
browser from static files — no network requests, no libraries, all art drawn
in code on a 1280×720 canvas, sound synthesized with WebAudio.

## How to play

Open `game/index.html` in Chrome, or serve it: `node serve.ts` then
http://localhost:8080

- **Hold mouse / SPACE** to charge your cast, release to throw. Farther water
  holds rarer fish.
- Watch the bobber. When **"!"** pops, click / SPACE fast to hook.
- **Reel-in minigame:** hold to reel, ease off to drop tension. Keep the
  needle out of the red — too much tension snaps the line, too much slack
  shakes the hook free. Fill the progress bar to land the fish.
- 8 species from Bluegill to the Legendary **Ember Leviathan**, each with
  rarity, weight and coin value. Every catch is counted in the HUD and
  written into the **Catch Log** (press **L**) showing what the day was worth.
- Press **S** for the lakeside **shop**: sell your basket, upgrade your rod
  (faster, calmer reeling) and bait (rarer fish, quicker bites).
- Each day lasts 3 minutes until dusk; the day-end summary tallies catches,
  coins and basket value, then the next day begins with your upgrades kept.

## Layout

- `game/index.html` — the whole game, one self-contained file
- `main.ts` — hand-in program: copies `game/` + `screenshots/` to the output
  dir and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the official kit library, copied unchanged
- `screenshots/` — 4 real renders (cast, reel, catch + log, shop), staged via
  `?shot=cast|bite|catch|shop&seed=7` (see `shots.json`)
- `serve.ts` — tiny local static server from the kit

## Hand in

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`. All art, sound and names are original.
