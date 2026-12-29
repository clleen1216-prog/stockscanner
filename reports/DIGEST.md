# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-29T17:36:26Z (UTC)

## Market state
- TAIEX 37870 vs 60-day average 42482: **below (weak)**
- S&P 500 overnight: -0.40%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1980 of 1997 stocks usable
- Latest price bar: 2026-12-28; 10.3% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 27 | 7 | 20 | 20/100 |
| V8 | 156 | 39 | 111 | 111/100 |
| V10 | 172 | 39 | 131 | 131/100 |
| V11 | 129 | 34 | 87 | 87/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (9), simulated entry at next open
- V8: 2033 佳大, 2397 友通, 3596 智易, 5388 中磊, 3379 彬台科技股份有限公司, 8937 合騏工業股份有限公司
- V10: 6957 裕慶-KY
- V11: 3596 智易, 5388 中磊
- Picked by more than one strategy (not independent evidence): 3596, 5388

Full detail: paper/PAPER_REPORT.md
