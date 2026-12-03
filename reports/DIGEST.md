# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-03T12:03:29Z (UTC)

## Market state
- TAIEX 42043 vs 60-day average 44817: **below (weak)**
- S&P 500 overnight: -0.04%
- Macro position multiplier: x0.75 (only ever shrinks size)

## Pipeline health
- Price data: 1975 of 1988 stocks usable
- Latest price bar: 2026-12-03; 8.5% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 18 | 2 | 16 | 16/100 |
| V8 | 107 | 18 | 85 | 85/100 |
| V10 | 123 | 16 | 107 | 107/100 |
| V11 | 92 | 20 | 65 | 65/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (17), simulated entry at next open
- V8: 2453 凌群, 3715 定穎投控, 4533 協易機械工業股份有限公司, 6925 意藍資訊股份有限公司
- V10: 2453 凌群, 3715 定穎投控, 5876 上海商銀, 3491 昇達科技股份有限公司, 6751 智聯服務股份有限公司
- V11: 2453 凌群, 2471 資通, 2480 敦陽科, 3715 定穎投控, 4533 協易機械工業股份有限公司, 6925 意藍資訊股份有限公司, 7717 英屬開曼群島商萊德光電(股)公司, 7767 仁大資訊股份有限公司
- Picked by more than one strategy (not independent evidence): 2453, 3715, 4533, 6925

Full detail: paper/PAPER_REPORT.md
