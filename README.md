# best-turn-based-tactics-game

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/namikaze-dev/best-turn-based-tactics-game/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/namikaze-dev/best-turn-based-tactics-game/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Ember Banner — Hold the Ford.** A complete turn-based tactics battle in one static page: four banners — Ser Brann the knight, Lyra the archer (range 3), Old Fenwick the mage, and Sister Maud the healing cleric — against five Ashen Horde enemies across a river-ford grid.

- Blue move tiles computed with terrain costs (forest and hill cost 2, river and rock are impassable), red attack / green heal ranges, and a visible turn order with HP bars.
- Forest grants +2 defence, hills +1 defence and +1 range for ranged units, flanking adds +2 damage, crits and half-strength counterattacks keep every exchange tense.
- Enemy AI advances over the grid, prefers defensive terrain, and focus-fires your weakest unit; the battle log narrates every hit.
- Mouse and keyboard (arrows + Enter, Tab next unit, E end turn, W wait, R restart), win/lose screens with battle statistics. No network requests, no external assets.

## Run it

```sh
node main.ts
# then open game/index.html in a desktop browser
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1deaf4he&utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
