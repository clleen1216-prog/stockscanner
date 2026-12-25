# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-25T16:54:17Z (UTC)

## Market state
- TAIEX 38040 vs 60-day average 42645: **below (weak)**
- S&P 500 overnight: +0.71%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1977 of 1994 stocks usable
- Latest price bar: 2026-12-24; 11.3% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 27 | 8 | 19 | 19/100 |
| V8 | 150 | 40 | 104 | 104/100 |
| V10 | 171 | 40 | 129 | 129/100 |
| V11 | 127 | 38 | 81 | 81/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (3), simulated entry at next open
- V8: 4744 皇將科技股份有限公司
- V10: 5522 遠雄
- V11: 8234 新漢股份有限公司

Full detail: paper/PAPER_REPORT.md
