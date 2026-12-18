# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-18T16:01:59Z (UTC)

## Market state
- TAIEX 38437 vs 60-day average 43282: **below (weak)**
- S&P 500 overnight: +1.05%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1975 of 1990 stocks usable
- Latest price bar: 2026-12-17; 9.5% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 5 | 18 | 18/100 |
| V8 | 127 | 27 | 95 | 95/100 |
| V10 | 150 | 31 | 118 | 118/100 |
| V11 | 107 | 25 | 75 | 75/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (17), simulated entry at next open
- V8: 3029 零壹, 5203 訊連, 6416 瑞祺電通, 3293 鈊象電子股份有限公司, 5212 凌網科技股份有限公司, 6697 東捷資訊服務股份有限公司, 8272 全景軟體股份有限公司
- V10: 3715 定穎投控, 5521 工信, 3691 碩禾電子材料股份有限公司, 4533 協易機械工業股份有限公司, 8234 新漢股份有限公司, 8272 全景軟體股份有限公司
- V11: 3029 零壹, 4571 鈞興-KY, 6183 關貿, 6221 晉泰科技股份有限公司
- Picked by more than one strategy (not independent evidence): 3029, 8272

Full detail: paper/PAPER_REPORT.md
