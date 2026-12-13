# Emberlake — One Cast at Dusk

A complete fishing game for the make.fun best-fishing-game bounty. Single self-contained
`game/index.html`, offline, keyboard + mouse.

Hold mouse/SPACE to charge a cast (farther = rarer fish), click the instant the bobber
dives, then work the reel: hold to gain line, ease off before tension hits the red,
never let it go slack. 8 species from Bluegill Sunfish to the Legendary Ember Leviathan,
each with rarity, weight and coin value. Catch log [L], lakeside shop [S] to sell the
basket and upgrade rod/bait, 3-minute days ending in a dusk summary; gear carries over.

Serve locally: `node serve.ts` then open http://localhost:8080
Hand in: `MAKEFUN_OUTPUT_DIR=out node main.ts` writes `out/dossier.json`.
