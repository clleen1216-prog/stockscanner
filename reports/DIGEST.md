# Daily digest

Paper trading only. No real money. Research, not investment advice.

Last run finished: 2026-12-02T07:18:19Z (UTC)

## Market state
- TAIEX 41252 vs 60-day average 44881: **below (weak)**
- S&P 500 overnight: +0.81%
- Macro position multiplier: x1.0 (only ever shrinks size)

## Pipeline health
- Price data: 1975 of 1988 stocks usable
- Latest price bar: 2026-12-02; 6.7% of stocks closed exactly at their open
- Fed liquidity feed: **NOT WORKING** (FredError: WALCL failed after 4 tries (csv ConnectionError: HTTPSConnectionPool(host='fred.stlouisfed.org', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL (Caused by ReadTimeoutError("HTTPSConnec))

## Paper strategies
A strategy needs 100 closed trades before any verdict. The decision rules are in PLAN.md; the monthly check writes paper/STATUS.md.

| Strategy | Signals | Open | Closed | Progress |
|---|---|---|---|---|
| V6 | 18 | 2 | 16 | 16/100 |
| V8 | 103 | 14 | 85 | 85/100 |
| V10 | 118 | 11 | 107 | 107/100 |
| V11 | 84 | 12 | 65 | 65/100 |

## Gate
- State: **COLLECTING** as of 2026-12-01 (gate G1 not open yet)
- Capped sleeve: 29 closed trades, 12 signal dates

## New signals today (8), simulated entry at next open
- V6: 2908 特力
- V8: 5457 宣德科技股份有限公司, 6870 騰雲科技服務股份有限公司, 8415 大成國際鋼鐵股份有限公司
- V11: 1477 聚陽, 6140 訊達電腦股份有限公司, 6870 騰雲科技服務股份有限公司, 8415 大成國際鋼鐵股份有限公司
- Picked by more than one strategy (not independent evidence): 6870, 8415

Full detail: paper/PAPER_REPORT.md
