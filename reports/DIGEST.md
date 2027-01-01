# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2027-01-01T17:46:50Z (UTC)

## Market state
- TAIEX 38835 vs 60-day average 42014: **below (weak)**
- S&P 500 overnight: -0.90%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1980 of 1997 stocks usable
- Latest price bar: 2026-12-31; 9.8% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 34 | 13 | 21 | 21/100 |
| V8 | 168 | 45 | 117 | 117/100 |
| V10 | 184 | 49 | 133 | 133/100 |
| V11 | 143 | 43 | 92 | 92/100 |

## Gate
- State: **COLLECTING** as of 2027-01-01 (gate G1 not open yet)
- Capped sleeve: 33 closed trades, 16 signal dates

## New signals today (20), simulated entry at next open
- V6: 1216 統一, 2610 華航, 6112 邁達特
- V8: 2379 瑞昱, 2603 長榮, 3022 威強電, 4540 全球傳動, 6938 藍新資訊股份有限公司, 7714 創泓科技股份有限公司
- V10: 3022 威強電, 3533 嘉澤, 4540 全球傳動, 6922 宸曜科技股份有限公司, 8069 元太科技工業股份有限公司
- V11: 2379 瑞昱, 3022 威強電, 6902 GOGOLOOK, 7714 創泓科技股份有限公司, 7819 精誠金融科技股份有限公司, 8937 合騏工業股份有限公司
- Picked by more than one strategy (not independent evidence): 2379, 3022, 4540, 7714

Full detail: paper/PAPER_REPORT.md
