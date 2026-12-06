# Token Radar

A dashboard that finds protocols with no token on record, ranks them by an
implied launch value, and shows a concrete farm plan for each one. Built for
the make.fun bounty "Build the best token launch radar".

## Data

The snapshot is a sealed copy of DefiLlama's public protocol index, fetched
2026-11-14: 758 protocols at or above $5M of TVL, of which 40 make the
house watchlist (at least $50M of TVL, no token recorded, not a wrapped,
staked or bridged product of a token that already trades). The board ranks
every protocol that could plausibly launch a token of its own — the 40
watchlist protocols plus every other eligible pre-token protocol below the
floor — and sets the live-token protocols aside with their market caps.

"Records no token" is what the snapshot says, never proof a token does not
exist.

## The model (radar-2)

```
implied = round( tvl_usd ^ 0.55 x 5000 x growth x maturity x category x chains )
growth   = 1 + clamp(change_7d, -50, +100) / 100 x 0.40
maturity = 0.70 + min(age_days, 1095) / 1095 x 0.30   (unknown age: 540 days)
category = 1.00 to 1.15 by the protocol's own category
chains   = 1 + min(chains - 1, 5) x 0.02
```

TVL enters through a power law so one giant protocol cannot swallow the
board. Growth is clamped because one week can print absurd numbers. Age is
time with no token: the longer a protocol has run without one, the closer its
launch is treated as overdue. Excluded on purpose: centralised exchanges,
versioned pools, bridges, and wrapped or staked products of tokens that
already trade. One limit is honest to state: the snapshot carries no
parent-protocol field, so a protocol the house left out because it belongs to
another protocol may still appear on the board; watchlist rows are marked in
the detail view so a reader can tell the floor from the early radar. No
protocol name is special-cased; one function scores every row, and the
dashboard shows each row's multipliers.

A 0–100 score is derived from the log of implied value: 80+ Top signal,
60–79 Strong, 40–59 Watch, under 40 Early.

## Farm plans

Each row carries seven steps derived from the protocol's own record
(category, chains, TVL, age): a fresh wallet, the main position, a second
different interaction, a weekly cadence, a hold period, a points check, and
an exit plan. Every step states what it costs and how long it takes. Nothing
here is financial advice, and no token or airdrop is promised.

## Run it

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

That writes `board.json`, `data.js`, `dashboard/` and `screenshots/` into
`out/` plus `dossier.json`. Serve the output directory with any static
server and open `dashboard/index.html`; the page renders with no network.

The dashboard reads `window.RADAR` from `data.js`. Filters: search,
category, chain, score band, watchlist-only, and a pre-token / live-token
switch. Click any row for its detail view: model breakdown and farm plan.
State is kept in the URL hash, so `#p=<slug>` opens a protocol and
`#category=<name>` filters the board.

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/yuntu010/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/yuntu010/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
