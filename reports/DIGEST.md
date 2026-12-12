# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-12T02:53:09Z (UTC)

## Market state
- TAIEX 36814 vs 60-day average 44015: **below (weak)**
- S&P 500 overnight: +0.28%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1972 of 1985 stocks usable
- Latest price bar: 2026-12-11; 6.2% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 6 | 17 | 17/100 |
| V8 | 114 | 19 | 91 | 91/100 |
| V10 | 137 | 22 | 114 | 114/100 |
| V11 | 98 | 19 | 72 | 72/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (2), simulated entry at next open
- V6: 4155 訊映
- V10: 3564 其陽科技股份有限公司

Full detail: paper/PAPER_REPORT.md
