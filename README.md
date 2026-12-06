# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/jackstank60-cloud/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/jackstank60-cloud/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed snapshot of every protocol DefiLlama
tracks, finds the ones that record no token and are not a wrapped or staked
product of one that trades, ranks them by what their launch would be worth, and
shows a web dashboard with the board, a detail view for each protocol and the
steps to farm it.

## What it does

- Covers the snapshot's whole watchlist (40 protocols with at least $50M of TVL
  and no token on record) and adds the 186 strongest pre-token protocols below
  that floor, for 226 ranked rows in `board.json`.
- Ranks each protocol by an implied value computed only from the snapshot's own
  figures: `implied = round(TVL x 0.25 x growth x maturity x breadth)`, where
  growth is the seven-day TVL change clamped to -60..120%, maturity grows with
  the days the protocol has run with no token, and breadth grows with the number
  of chains it runs on. No protocol name is special-cased.
- Gives every protocol a six-step farm plan derived from its category, chains,
  TVL and age, each step with what it costs and how long it takes.
- Sets the protocols whose token already trades aside in a live view with their
  market caps, never mixed into the ranking.
- Ships a static dashboard (`dashboard/`) that renders with no network: a
  sortable, filterable board, a top-five spotlight, a detail view per protocol
  with the model's breakdown, and the full formula.

## Run it

Requires Node.js 22.18 or later, standard library only, nothing to install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` reads the snapshot, writes `board.json`, `data.js`, `dashboard/`,
`screenshots/` and `dossier.json` into the output directory. Two runs on the
same snapshot write the same bytes.

To view the dashboard, open `out/dashboard/index.html` in a browser (it reads
`out/data.js` beside it). Deep links: `#p=<slug>` opens a protocol's detail
view, `#category=<name>` filters by category, `#chain=<name>` by chain.

## Layout

- `main.ts` — the entry program: snapshot in, board + dashboard + dossier out
- `lib/model.ts` — the radar-2 model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`
- `screenshots/` — the board, a detail view and a filtered view (1440x900)

## Honesty notes

- "No token" means the snapshot records no token for the protocol, not that
  none exists.
- Implied value is this radar's own estimate from the snapshot's figures. It is
  not a price, not investment advice, and not a prediction that a token will
  launch.

## License

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
