# cartographers-vault-escape-room

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/qingmengyide/cartographers-vault-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/qingmengyide/cartographers-vault-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Cartographer's Vault** — a one-room escape game in a single offline HTML file. You wake in a moonlit cartographer's study; the vault door has three locks (brass key, keypad, symbol dial) and every clue is hidden in plain sight in the room itself: a star painting, a stopped clock, eight atlases, a lamp that reveals phosphorescent paint in the dark. Inventory, a five-step hint ladder, timer, WebAudio chimes, and a graded dawn ending. No libraries, no network requests, no build step — the whole scene is hand-drawn inline SVG.

## Run it

```sh
# play: open the game in any desktop browser
open game/index.html        # or: xdg-open game/index.html

# hand it in / verify the dossier (Node 22+, standard library only)
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

How to play: click around the room to investigate. Drawers hold tools, the lamp switches the lights, the bookshelf wants three atlases pulled in the order its brass plate describes, and the painting tells the dial its sequence. Keyboard works too: digits feed an open keypad, Enter submits, Esc steps back.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
