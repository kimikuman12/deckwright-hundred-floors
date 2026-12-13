# deckwright-hundred-floors

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/kimikuman12/deckwright-hundred-floors/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/kimikuman12/deckwright-hundred-floors/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**DECKWRIGHT: THE HUNDRED FLOORS — your deck is dealt as the dungeon.**
Every card you play is laid face-up as the next room: its suit becomes the
room type (Blades=battle, Cups=rest, Coins=shop, Wands=event, Crowns=elite,
Keys=treasure). Your hand literally builds the map you must survive, so
drafting is mapmaking and every play is a route decision.

## Content

- 7 modes: Campaign of 100 Floors, Endless Descent, Daily Deal, Boss Rush,
  Draft Arena, Ascension Ladder (20 ascensions), Puzzle Duels (36 duels)
- 100 floors across 10 named acts, boss every 10th floor
- 252 cards in 6 suits x 42, each with an upgraded form = 504 card forms,
  5 rarities, attack/skill/power, poison/block/draw/strength/exhaust
- 96 relics, 128 foes, 20 named bosses, 72 events, 12 heroes
- Rewards, shops, rests, treasure, elites, meta unlocks, localStorage save

## How to play

Open `game/index.html` in a desktop browser, or `node serve.ts` then
http://localhost:8080. Click a mode, enter rooms on the dealt map, click
cards (or keys 1-9) to play them, End Turn (Space) to take the enemy intent.
C opens the collection. Screenshot screens:
`game/index.html?screen=combat|map|modes|boss|collection`.

## Run the entrypoint

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
