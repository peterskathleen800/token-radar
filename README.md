# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/peterskathleen800/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/peterskathleen800/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks 198 pre-token DeFi protocols by peer-implied circulating market cap: each protocol's TVL times the market multiple of live tokens in its category (the category median where at least 3 live peers exist, otherwise the global median), adjusted for 7-day momentum and time running with no token on record. The board covers all 40 watchlist protocols and adds 158 early ones picked by score, not size. Every row carries a worked valuation and a 6-step farm plan with costs and times. The dashboard is a static, offline page: sortable and filterable board, live-token comparators, peer-multiple table, and a detail view per protocol.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to>/snapshot.json
```

Node 22 or later, standard library only. The program reads the sealed snapshot, writes `board.json`, `data.js`, `dashboard/` and `screenshots/` to the output directory, and writes `dossier.json` with the vendored make.fun library. Screenshots are taken with a headless browser at 1440x900: the board, a protocol detail view (`#p=<slug>`), and a filtered view (`#category=<name>`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
