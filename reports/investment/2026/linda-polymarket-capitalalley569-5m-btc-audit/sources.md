# 来源与核验记录：Polymarket capitalalley569 BTC 5 分钟策略审计

- 原帖（2026-12-29 14:59 UTC+8）：[@linda6248130564 (2137805778660811120)](https://x.com/linda6248130564/status/2137805778660811120)
- 跟帖钱包与推广链接（2026-12-29 14:59 UTC+8）：[2137805781437481263](https://x.com/linda6248130564/status/2137805781437481263)（`polymarket.com/zh/@capitalalley569?via=k3H86f8`）、[2137805783752679781](https://x.com/linda6248130564/status/2137805783752679781)（含 `KreoPolyBot?start=ref-tx1688`）
- Polymarket Gamma Profile Search（2026-12-29 16:15 UTC+8 实测）：`capitalalley569` -> `0xac73d16c424724405f483f406d9075a4cbbc7f25`
- Polymarket Data API v2（2026-12-29 16:15–16:16 UTC+8 实测）：
  - `/v2/leaderboard?timePeriod=ALL`：`pnl = +$76,115.10`，`volume = $1,798,444.03`；`WEEK`：`pnl = +$38,877.66`，`volume = $386,516.06`。
  - `/v2/user-pnl`（`source_block 99877151`）：`trade_pnl = +$104,026.72`，`fees_paid = -$27,911.62`，`realized_market_pnl = +$76,115.10`，`taker_rebate = +$1,640.18`，`maker_rebate = +$1.81`，`reward_income = $0`，`economic_pnl = +$77,757.09`，`volume_usdc = $891,881.83`，`trade_count = 3,691`。
  - `/v2/value`：当前开放仓位市值 `$0.00`。
  - `/v2/positions?limit=50`：50 条历史未赎回归零亏损单，总成本 `$100,665.30`，含单笔 `-$6,309.2`（Nov 19, avg 0.8631）、`-$3,814.6`（Nov 19, avg 0.4209）。
  - `/v2/activity?limit=100`（覆盖 2026-12-29 08:55 至 12:40 UTC+8）：97 笔 `TRADE`（全为 BUY，均价 `$0.4457`，仅 1 笔在 `0.60–0.80` 区间，均笔 `$58.96`）+ 3 笔 `REDEEM`。
