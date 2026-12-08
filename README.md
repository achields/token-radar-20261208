# token-radar-20261208

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/achields/token-radar-20261208/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/achields/token-radar-20261208/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar — a launch radar for pre-token protocols, built for make.fun's "Build the best token launch radar" bounty. It reads a sealed DefiLlama snapshot (758 protocols, 2026-11-14), ranks every protocol that records no token and is not a wrapped, staked or bridged product — 198 rows, the 40-protocol watchlist plus 158 early rows below (and above) its floor — by an implied value computed from TVL, seven-day growth, age with no token, and chain breadth. Each row carries a six-step farm plan with costs and times. The dashboard is a static, offline page: a sortable, filterable board, a top-5 spotlight, a per-protocol detail view with the model's own inputs, and a live-token view set aside at market value.

Implied value is the radar's own model (`radar-2`), not a price and not a prediction that a token will launch: `implied = round(tvl × 0.3 × growth × maturity × breadth)`. No protocol name is special-cased; the page recomputes every row from the same figures so the dashboard and `board.json` always agree.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/input/snapshot.json
```

Then open `out/dashboard/index.html` in a browser (it needs `out/data.js` beside it). `main.ts` is Node 22, standard library only; it writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

## Layout

- `main.ts` — entry point: reads the snapshot, writes the board, data and dossier.
- `lib/model.ts` — the radar-2 model, the farm plans and the snapshot parser.
- `vendor/makefun-board.ts` — the kit's dossier library, byte for byte as shipped.
- `dashboard/` — the offline page (`index.html`, `app.css`, `app.js`).
- `screenshots/` — the board, a protocol detail view and a filtered view.

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
