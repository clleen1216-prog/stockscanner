# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-17T16:05:40Z (UTC)

## Market state
- TAIEX 38267 vs 60-day average 43427: **below (weak)**
- S&P 500 overnight: +2.25%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1973 of 1986 stocks usable
- Latest price bar: 2026-12-16; 7.1% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 5 | 18 | 18/100 |
| V8 | 120 | 22 | 94 | 94/100 |
| V10 | 144 | 26 | 117 | 117/100 |
| V11 | 103 | 21 | 75 | 75/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (2), simulated entry at next open
- V8: 2849 安泰銀
- V10: 6752 叡揚資訊股份有限公司

Full detail: paper/PAPER_REPORT.md
