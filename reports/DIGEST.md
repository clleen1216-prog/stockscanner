# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-11-30T22:59:36Z (UTC)

## Market state
- TAIEX 39308 vs 60-day average 45136: **below (weak)**
- S&P 500 overnight: +0.65%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1974 of 1987 stocks usable
- Latest price bar: 2026-11-30; 8.3% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 17 | 1 | 16 | 16/100 |
| V8 | 100 | 13 | 83 | 83/100 |
| V10 | 118 | 11 | 107 | 107/100 |
| V11 | 80 | 9 | 64 | 64/100 |

## Gate
- State: **COLLECTING** as of 2026-11-01 (gate G1 not open yet)
- Capped sleeve: 2 closed trades, 1 signal dates

## New signals today (5), simulated entry at next open
- V8: 2207 和泰車, 3293 鈊象電子股份有限公司, 3609 三一東林科技股份有限公司
- V10: 2603 長榮, 3701 大眾控

Full detail: paper/PAPER_REPORT.md
