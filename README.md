[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/rohmanaskng69/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/rohmanaskng69/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar

A web dashboard that ranks DefiLlama protocols with no token yet by what their launch would be worth, for make.fun's [token-radar-01](https://make.fun/bounty/token-radar-01) bounty. An AI judge compares the dashboards two at a time; the 10 highest-ranked entries share $1,325.

## What it does

It reads the sealed snapshot of every protocol DefiLlama tracks (758 protocols, fetched 2026-11-14), works out which ones still record no token and are not a wrapped or staked product of one that trades, and ranks them by an implied launch value. The board covers the whole 40-protocol watchlist plus all 186 rankable pre-token protocols below the floor — 226 rows in all — each with an implied value and a six-step farm plan. The 24 live-token protocols are set aside with their market caps shown, never mixed into the ranking.

## The model (radar-2)

```
implied = round( tvl_usd x categoryMultiple
               x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x (1 + 0.03 x min(chains - 1, 5)) )
```

The valuation multiple is not a hand-picked constant: it is read out of the snapshot itself. For each category with at least five live-token protocols it is the median of those protocols' market-cap-per-TVL-dollar, clamped to [0.05, 1.0]; every other category uses the global median (0.2138) over all live-token protocols. No protocol name is ever special-cased — the same function scores every row. The dashboard's method table shows every category's multiple and where it came from, and each protocol's detail view breaks its own number down factor by factor.

## The dashboard

A static page, no framework and no network: `dashboard/index.html`, `dashboard/app.css` and `dashboard/app.js` read `data.js`, which `main.ts` writes from the same board. It shows a top-3 spotlight, a sortable and filterable board (search, category filter, pre-token / live-token tabs), a detail view for every protocol with its model breakdown and farm plan, and the full method table.

## How to run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`. Node 22 or later. Open `out/dashboard/index.html` in a browser to use the radar.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, builds the board, writes the outputs and the dossier.
- `lib/model.ts` — the radar-2 model, the farm-plan derivation and the board gate.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit.
- `dashboard/` — the static page.
- `screenshots/` — the board, a protocol's detail view and a filtered view.
