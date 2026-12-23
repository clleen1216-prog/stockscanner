# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-23T16:56:10Z (UTC)

## Market state
- TAIEX 39521 vs 60-day average 43145: **below (weak)**
- S&P 500 overnight: -0.26%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1977 of 1995 stocks usable
- Latest price bar: 2026-12-22; 11.1% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 27 | 9 | 18 | 18/100 |
| V8 | 147 | 43 | 98 | 98/100 |
| V10 | 168 | 43 | 123 | 123/100 |
| V11 | 123 | 38 | 77 | 77/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (23), simulated entry at next open
- V6: 1712 興農, 6446 藥華藥
- V8: 2548 華固, 3704 合勤控, 6579 研揚, 4561 健椿工業股份有限公司, 5490 同亨科技股份有限公司, 6263 普萊德科技股份有限公司, 6423 億而得微電子股份有限公司, 6938 藍新資訊股份有限公司
- V10: 2033 佳大, 3704 合勤控, 6183 關貿, 6526 達發, 5212 凌網科技股份有限公司
- V11: 3051 力特, 3704 合勤控, 3529 力旺電子股份有限公司, 4561 健椿工業股份有限公司, 5212 凌網科技股份有限公司, 5490 同亨科技股份有限公司, 6263 普萊德科技股份有限公司, 6423 億而得微電子股份有限公司
- Picked by more than one strategy (not independent evidence): 3704, 4561, 5212, 5490, 6263, 6423

Full detail: paper/PAPER_REPORT.md
