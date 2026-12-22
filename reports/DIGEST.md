# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-22T17:14:20Z (UTC)

## Market state
- TAIEX 39521 vs 60-day average 43145: **below (weak)**
- S&P 500 overnight: -0.84%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1977 of 1994 stocks usable
- Latest price bar: 2026-12-21; 9.0% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 25 | 7 | 18 | 18/100 |
| V8 | 139 | 36 | 97 | 97/100 |
| V10 | 163 | 40 | 121 | 121/100 |
| V11 | 115 | 32 | 76 | 76/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (20), simulated entry at next open
- V6: 4961 天鈺, 6146 耕興股份有限公司
- V8: 1232 大統益, 2480 敦陽科, 3703 欣陸, 4576 大銀微系統, 6183 關貿, 3227 原相科技股份有限公司, 6752 叡揚資訊股份有限公司, 6874 倍力資訊股份有限公司, 7714 創泓科技股份有限公司
- V10: 5388 中磊, 3227 原相科技股份有限公司, 6263 普萊德科技股份有限公司, 7819 精誠金融科技股份有限公司
- V11: 2480 敦陽科, 5212 凌網科技股份有限公司, 6752 叡揚資訊股份有限公司, 6874 倍力資訊股份有限公司, 7714 創泓科技股份有限公司
- Picked by more than one strategy (not independent evidence): 2480, 3227, 6752, 6874, 7714

Full detail: paper/PAPER_REPORT.md
