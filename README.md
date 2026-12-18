# 🌙 Midnight Kitchen — Recipe Duel

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/kiko719/card-game-kiko-20261218/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/kiko719/card-game-kiko-20261218/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A complete, original card game built for the make.fun
[“Make the best card game” bounty](https://make.fun/bounty/best-card-game-20261218-0000).
Bruno the Night Owl wants your head-chef hat — out-cook him before dawn.

![The duel table](screenshots/1-table.png)

## How to play

- You and Bruno each have **24 appetite** (life), a hand of recipe cards, a
  counter for plated dishes, shields, and **Heat** 🔥 to spend each round
  (Heat grows from 3 to 8 as rounds pass; you draw 2 cards a round).
- Cards carry a flavour tag told apart by colour **and** shape —
  ▲ SPICE (red), ● SWEET (amber), ◆ SOUR (green), ■ UMAMI (purple) —
  a Heat cost (orange circle) and a power value (⚔ dish / 🛡 shield).
- **Dish** cards plate onto your counter (max 4) and serve their total ⚔
  into Bruno at the end of your turn. **Shield** cards soak up his serving.
  **Trick** cards draw more cards. Some dishes also heal or draw.
- **Combos:** repeat a flavour in one turn for **+2 serve**; play three
  different flavours for a **tasting menu** (heal 2, draw 1).
- Bruno's hand is **face up** — read his plan, shield the big dish he is
  saving for, and hold your Truffle Finale until his shields are down.
  His AI shields against loaded counters, chains flavours, and plates his
  biggest affordable dish.
- First chef to reduce the other's appetite to zero wins; score ⭐ grows
  with every point of damage served.

**Controls:** click a card, or press `1`–`7`; `←`/`→` + `Enter` selects and
plays; `E` (or Space) serves & ends the turn; `R` restarts.

## Run it

The game is static files with no build step and no network requests:

```sh
cd game && python3 -m http.server 8080   # then open http://localhost:8080
# or simply open game/index.html in a desktop browser
```

Deterministic screenshot states: `game/index.html?screen=title|table|win|loss`.

Hand-in program (Node 22+): `MAKEFUN_OUTPUT_DIR=out node main.ts` copies
`game/` and `screenshots/` to `out/` and writes `out/dossier.json` via
`vendor/makefun-game.ts`.

## Layout

- `game/index.html` — the whole game (inline CSS/JS, no external refs)
- `screenshots/` — real browser renders: table (cover), title, win, loss
- `main.ts` — hand-in program; `vendor/makefun-game.ts` — kit library, unchanged
- `LICENSE` — MIT
