# saffron-runway

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/0xsolsepatu/saffron-runway/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/0xsolsepatu/saffron-runway/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Saffron Runway is a dawn delivery flight over a seeded archipelago: thread
eight lantern-lit harbour rings in a little post plane, mind the crosswind,
then put her down on the lighthouse runway before the island runs out. It
plays offline in a desktop browser from static files — chase view over
recognisable islands, a volcano and sailing boats, with altitude, speed,
heading, throttle and attitude instruments lit on the HUD, plus a chart
minimap of the whole route.

## Screenshots

![Saffron Runway title screen](screenshots/title.png)

![Saffron Runway gameplay](screenshots/gameplay.png)

Controls: arrow keys or WASD to bank, climb and sink; Shift/Ctrl for
throttle; the mouse steers gently; P pauses, R restarts, Enter takes off.
Ring score rewards flying through the heart of each hoop, and a gentle
touchdown with the post still aboard earns the delivery bonus.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or hand the entry in exactly as the grader receives it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
