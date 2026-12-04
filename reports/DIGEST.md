# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-04T18:24:17Z (UTC)

## Market state
- TAIEX 42043 vs 60-day average 44817: **below (weak)**
- S&P 500 overnight: -1.49%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1974 of 1987 stocks usable
- Latest price bar: 2026-12-03; 8.5% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 18 | 2 | 16 | 16/100 |
| V8 | 107 | 18 | 85 | 85/100 |
| V10 | 123 | 16 | 107 | 107/100 |
| V11 | 92 | 20 | 65 | 65/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (0), simulated entry at next open
- None

Full detail: paper/PAPER_REPORT.md
