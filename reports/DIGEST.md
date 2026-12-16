# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-16T04:36:59Z (UTC)

## Market state
- TAIEX 36679 vs 60-day average 43720: **below (weak)**
- S&P 500 overnight: -1.30%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1973 of 1986 stocks usable
- Latest price bar: 2026-12-16; 10.3% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 23 | 5 | 18 | 18/100 |
| V8 | 119 | 21 | 94 | 94/100 |
| V10 | 143 | 25 | 117 | 117/100 |
| V11 | 103 | 21 | 75 | 75/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (9), simulated entry at next open
- V8: 2471 資通, 3661 世芯-KY
- V10: 3147 大綜電腦系統股份有限公司, 6241 鑫永洋科技股份有限公司, 6418 詠昇電子股份有限公司, 7717 英屬開曼群島商萊德光電(股)公司
- V11: 2471 資通, 3661 世芯-KY, 6416 瑞祺電通
- Picked by more than one strategy (not independent evidence): 2471, 3661

Full detail: paper/PAPER_REPORT.md
