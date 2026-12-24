# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-24T16:52:21Z (UTC)

## Market state
- TAIEX 37271 vs 60-day average 42811: **below (weak)**
- S&P 500 overnight: +0.60%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1976 of 1994 stocks usable
- Latest price bar: 2026-12-23; 7.8% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 27 | 8 | 19 | 19/100 |
| V8 | 149 | 44 | 99 | 99/100 |
| V10 | 170 | 40 | 128 | 128/100 |
| V11 | 126 | 40 | 78 | 78/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (7), simulated entry at next open
- V8: 4105 台灣東洋藥品工業股份有限公司, 7819 精誠金融科技股份有限公司
- V10: 6446 藥華藥, 6782 視陽
- V11: 2548 華固, 5203 訊連, 7819 精誠金融科技股份有限公司
- Picked by more than one strategy (not independent evidence): 7819

Full detail: paper/PAPER_REPORT.md
