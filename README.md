# Emberfall Vale

A complete, original open-world game that plays offline in a desktop browser
from static files. Cross one island on foot or by wind-cart along a road that
joins seven named landmarks — Emberfall Village, Saltwind Harbour, Dawnspire
Lighthouse, Thornkeep Castle, Galeheart Windmill, the Standing Stones and
Moonwatch Observatory. Six chained quests: speak with Elder Mira, gather ember
shards, relight the lighthouse, free the windmill, raise the banner over
Thornkeep, and return for the Festival of First Light.

## Play

Open `game/index.html` in desktop Chrome. No network requests, no libraries:
one HTML file, canvas 3D with a painter's algorithm, synthesized WebAudio.

- **WASD** walk · **mouse drag** camera · **Shift** run / tailwind
- **Space** jump · **E** talk, interact, ride the wind-cart
- **M** full world map (route, landmarks, shards) · **Q** quest log
- **P** pause · **R** restart

The HUD shows the quest tracker with distance, a compass, a live minimap with
the gold route to the objective, coins, shards and pace. Ten named villagers
wander the green and can be talked to.

## Entry layout (make.fun)

- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — copied from the kit unchanged
- `game/index.html` — the whole game
- `screenshots/` — real renders (`?shot=village|lighthouse|map|cart` poses)

Run locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

MIT licensed.

## make.fun

Entry in [Make the best open world game](https://make.fun/c/best-open-world-game-20261224-0000) on [make.fun](https://make.fun).

![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/caishen2022/emberfall-vale/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/caishen2022/emberfall-vale/reward.svg)
