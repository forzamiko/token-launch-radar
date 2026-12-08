# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/forzamiko/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/forzamiko/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks pre-token DeFi protocols by implied value — what a token
would be worth if it traded like the tokens already trading in its own
category — and gives each protocol a concrete farm plan with costs and times.

The model (radar-2) reads one sealed DefiLlama snapshot (14 Nov 2026, 758
protocols) and scores 178 rows: the 40-protocol watchlist (at least $50M TVL,
no token on record) plus 138 pre-token protocols below that floor, found
early. Each category gets its own peer multiple from its live-token
protocols, shrunk toward the global median when it has few peers and clamped
to 0.05–0.65, then adjusted for seven-day growth, age with no token, and how
many chains the protocol runs on. No protocol name is special-cased.

The dashboard is a static page with no network: a sortable, filterable board
(search, category, chain, watchlist/early scope), a live-token view set apart
from the ranking, a per-protocol detail panel that recomputes the model and
shows the farm plan, and a peer-multiple table for every category.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22 or later, standard library only. `main.ts` reads the snapshot,
writes `board.json`, `data.js`, `dashboard/` and `screenshots/` into the
output directory, and writes `dossier.json` with the vendored make.fun
library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
