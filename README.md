# lantern-cartographer

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/yux068146-jpg/lantern-cartographer/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/yux068146-jpg/lantern-cartographer/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

Lantern Cartographer is a timed maze game about mapping what your light can prove. Explore three generated depths by lantern glow, ink every witnessed corridor onto a living minimap, collect three sun-shards to unseal each gate, and escape before the oil runs dry or the wardens snuff it out.

## How to play

- Move with WASD, the arrow keys, or by clicking a neighbouring tile.
- Your lantern reveals nearby corridors; the minimap permanently records explored space and your chalk trail.
- Collect all three amber sun-shards in a depth to open the green gate.
- Red wardens patrol and drift toward you when close. Contact costs oil and score.
- Oil drains with time and movement. Shards restore some oil.
- Escape all three depths for the final score. Time, steps, oil and shards all affect scoring.
- Press P to pause and R to restart the current depth.

## What makes it worth playing

The maze is not merely hidden: it is unmapped until witnessed. The player builds the map while racing the lantern, so memory, route planning and risk all share one visible ledger. Loops in the generated maze create chase escapes, while the minimap turns backtracking into a deliberate cartographic decision.

## How to reproduce the screenshots

Serve the game locally, then open these deterministic scenes in desktop Chrome:

- `http://localhost:8080/?seed=42` — title and rules over the first maze.
- `http://localhost:8080/?seed=42&shot=play` — a run in progress with explored map, trail, timer, steps and shards.
- `http://localhost:8080/?seed=42&shot=win` — the completed third-depth map and final score.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in desktop Chrome. No build step and no network requests: the complete game is `game/index.html`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
