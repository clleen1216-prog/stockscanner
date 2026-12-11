# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-11T02:57:19Z (UTC)

## Market state
- TAIEX 36763 vs 60-day average 44014: **below (weak)**
- S&P 500 overnight: -2.91%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1972 of 1985 stocks usable
- Latest price bar: 2026-12-11; 9.4% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 22 | 5 | 17 | 17/100 |
| V8 | 114 | 20 | 90 | 90/100 |
| V10 | 134 | 19 | 114 | 114/100 |
| V11 | 97 | 19 | 71 | 71/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (7), simulated entry at next open
- V6: 1210 大成, 6743 安普新
- V8: 6150 撼訊科技股份有限公司
- V10: 7799 禾榮科, 4105 台灣東洋藥品工業股份有限公司, 6150 撼訊科技股份有限公司
- V11: 6150 撼訊科技股份有限公司
- Picked by more than one strategy (not independent evidence): 6150

Full detail: paper/PAPER_REPORT.md
