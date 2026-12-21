# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-21T19:28:09Z (UTC)

## Market state
- TAIEX 38437 vs 60-day average 43282: **below (weak)**
- S&P 500 overnight: +0.49%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1977 of 1994 stocks usable
- Latest price bar: 2026-12-18; 8.8% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 5 | 18 | 18/100 |
| V8 | 130 | 28 | 96 | 96/100 |
| V10 | 159 | 37 | 120 | 120/100 |
| V11 | 110 | 27 | 76 | 76/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (15), simulated entry at next open
- V8: 4155 訊映, 3147 大綜電腦系統股份有限公司, 6241 鑫永洋科技股份有限公司
- V10: 2207 和泰車, 2504 國產, 2849 安泰銀, 4155 訊映, 4571 鈞興-KY, 4576 大銀微系統, 3491 昇達科技股份有限公司, 4561 健椿工業股份有限公司, 6609 台灣瀧澤科技股份有限公司
- V11: 4576 大銀微系統, 6241 鑫永洋科技股份有限公司, 6938 藍新資訊股份有限公司
- Picked by more than one strategy (not independent evidence): 4155, 4576, 6241

Full detail: paper/PAPER_REPORT.md
