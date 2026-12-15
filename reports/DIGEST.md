# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-15T07:05:18Z (UTC)

## Market state
- TAIEX 36102 vs 60-day average 43711: **below (weak)**
- S&P 500 overnight: -1.15%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1973 of 1986 stocks usable
- Latest price bar: 2026-12-15; 10.0% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 5 | 18 | 18/100 |
| V8 | 117 | 20 | 93 | 93/100 |
| V10 | 139 | 21 | 117 | 117/100 |
| V11 | 100 | 19 | 74 | 74/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (7), simulated entry at next open
- V8: 6221 晉泰科技股份有限公司, 7717 英屬開曼群島商萊德光電(股)公司, 7767 仁大資訊股份有限公司
- V10: 6416 瑞祺電通, 6697 東捷資訊服務股份有限公司
- V11: 4198 欣大健康投資控股股份有限公司, 7767 仁大資訊股份有限公司
- Picked by more than one strategy (not independent evidence): 7767

Full detail: paper/PAPER_REPORT.md
