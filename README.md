# Emberfall Tactics — The Sunken Banner

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/mattchen1029/turn-based-tactics-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/mattchen1029/turn-based-tactics-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A complete turn-based tactics game, entered in [Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) on make.fun.

## The game

Five heroes — Knight, Archer, Mage, Cleric and Rogue — hold the west bank of the
Ember River against **three waves** of the Ashen Horde. Cross the bridges, use the
terrain, and defeat every wave to raise the Sunken Banner. The map ends: victory
when wave 3 falls, defeat when your squad does.

- **Grid tactics**: Dijkstra movement over terrain costs; blue movement tiles and
  red attack-range overlays on selection
- **Terrain**: forests +2 DEF, hills +1 ATK (and +1 archer range), rivers and ruins
  block, two bridges choke the crossing
- **Combat**: battle forecast (damage, crit %, lethal, counter), counterattacks,
  crits, mage splash damage, cleric healing, floating damage numbers, screen shake
- **Turn order**: speed-sorted initiative chips for every living unit, acted units
  checked off; full player phase then animated enemy phase
- **Danger Zone** (X key / button): hatches every tile any enemy could attack next
  phase, computed from real terrain-cost reachability
- **Enemy AI**: scores every reachable tile — hunts the weakest hero, takes kills,
  prefers defensive terrain, otherwise advances on your squad
- **Polish**: hand-drawn canvas terrain (pines, snowy hills, animated river,
  plank bridges, ruins), HP bars, battle log, WebAudio sound effects, no assets,
  no network — one self-contained `game/index.html`
- **Controls**: mouse click to select/move/attack, Tab cycles heroes, E ends turn,
  Space waits, Esc/undo cancels a move, arrow keys + Enter for keyboard play

## Run

Open `game/index.html` in a desktop browser, or serve the folder statically.
`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes the
judge dossier via `vendor/makefun-game.ts`.

MIT licensed.
