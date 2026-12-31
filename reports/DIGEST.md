# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-31T17:34:01Z (UTC)

## Market state
- TAIEX 39076 vs 60-day average 42175: **below (weak)**
- S&P 500 overnight: -1.25%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1980 of 1997 stocks usable
- Latest price bar: 2026-12-30; 12.2% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 31 | 10 | 21 | 21/100 |
| V8 | 162 | 40 | 116 | 116/100 |
| V10 | 179 | 44 | 133 | 133/100 |
| V11 | 137 | 37 | 92 | 92/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (16), simulated entry at next open
- V6: 2027 大成鋼, 2603 長榮
- V8: 6214 精誠, 3691 碩禾電子材料股份有限公司, 6811 宏碁資訊服務股份有限公司, 8099 大同世界科技股份有限公司
- V10: 2412 中華電, 2480 敦陽科, 3691 碩禾電子材料股份有限公司, 4953 緯致科技股份有限公司
- V11: 2453 凌群, 2466 冠西電, 5258 虹堡, 6214 精誠, 6811 宏碁資訊服務股份有限公司, 8099 大同世界科技股份有限公司
- Picked by more than one strategy (not independent evidence): 3691, 6214, 6811, 8099

Full detail: paper/PAPER_REPORT.md
