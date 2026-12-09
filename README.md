# Token Radar

[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/Janetide/token-radar-1209/rank.svg)](https://make.fun/c/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/Janetide/token-radar-1209/reward.svg)](https://make.fun/c/token-radar-01)

A token launch radar: a web dashboard that ranks pre-token protocols by what a
launch would be worth, and shows how to farm each one. Built for the
[best token launch radar](https://make.fun/c/token-radar-01) bounty on make.fun.

## What it does

`main.ts` reads the sealed DefiLlama snapshot (`/input/snapshot.json`), scores
every pre-token protocol with the radar-2 model, writes the ranked board to
`/output/board.json`, writes the dashboard's data to `/output/data.js`, copies
`dashboard/` and `screenshots/` to `/output`, and writes `/output/dossier.json`.

- **178 rows**: all 40 watchlist protocols (TVL ≥ $50M, no token on record) plus
  every other rankable pre-token protocol below the floor — the whole early
  field, not a sample.
- **Model (radar-2)**: implied value = TVL × peer multiple × growth × maturity ×
  breadth. The peer multiple is the median market-cap-to-TVL ratio of the
  live-token protocols in the same category — used only when the category has
  at least 3 live peers, otherwise the global median; shrunk toward the global
  median and clamped to ×0.05–×2.00 — computed from the snapshot itself, so the
  board re-prices on any snapshot. Growth is the 7-day TVL change clamped to
  −60%/+120%; maturity rewards protocols that have run longer with no token;
  breadth adds 2% per extra chain (max +10%).
- **Dashboard**: sortable, filterable board (search, category, chain, watchlist /
  early scope, pre-token / live-token tabs), a detail view for each protocol
  with the model's full breakdown, its live comparables and a 7-step farm plan
  with cost and time per step. Live-token protocols are set aside with their
  market caps shown — the market's own values, never a model's.
- **Offline**: the page loads nothing from the network; all data is in `data.js`.

## The model, in one paragraph

A token is worth what the market pays for similar tokens, so each protocol is
priced off its own category: the median mcap/TVL of the live-token protocols
in that category, used only when the category has at least 3 live peers (thinner
categories fall back to the global median), shrunk toward the global median and
clamped so a thin category cannot produce an absurd multiple, times the
protocol's TVL, adjusted up for fast 7-day growth and for having run a long
time with no token, and a small premium for being on more chains. No
protocol name is special-cased, and wrapped, staked and bridged products of
tokens that already trade are left out of the ranking. Implied value is this
entry's own claim, never make.fun's.

## Run it

```sh
mkdir -p out && node main.ts --input /path/to/snapshot.json --output out
```

Node 22 or later, standard library only. Runs are byte-identical: no clock, no
random, no unsorted iteration.
