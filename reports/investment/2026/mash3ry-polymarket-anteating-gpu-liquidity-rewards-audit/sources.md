# 来源与核验记录：Polymarket AntEating GPU 租金市场做市奖励审计

- 原帖（2026-12-29 15:29 UTC+8）：[@mash3ry (2137813249068597404)](https://x.com/mash3ry/status/2137813249068597404)
- 帖内短链解析（2026-12-29 16:15 UTC+8）：`https://t.co/h2yzQBJMua` -> `https://polymarket.com/zh-hant/@anteating?via=wan`（含推广参数 `?via=wan`）
- Polymarket Gamma Profile Search（2026-12-29 16:15 UTC+8 实测）：`https://gamma-api.polymarket.com/public-search?q=anteating&search_profiles=true` -> `AntEating` / `0x88d9152ebea621540ac6ea9a90e118d7c6f935c7`
- Polymarket Data API v2（2026-12-29 16:15–16:16 UTC+8 实测）：
  - `/v2/leaderboard?timePeriod=ALL&user=0x88d9152ebea621540ac6ea9a90e118d7c6f935c7`：`pnl = +$31,186.96`，`volume = $10,705,827.43`，`rank_pnl = #6052`；`WEEK`：`pnl = +$14,770.21`，`volume = $1,090,107.12`。
  - `/v2/user-pnl?user=0x88d9152ebea621540ac6ea9a90e118d7c6f935c7`（最新点 `source_block 99877151`）：`reward_income = $113,506.23`，`wallet_income = $115,614.78`，`realized_market_pnl = $31,186.96`，`unrealized_pnl = $22,299.86`，`trade_pnl = $61,748.90`，`fees_paid = -$8,262.08`，`economic_pnl = $169,101.60`，`trade_count = 9,295`。
  - `/v2/value?user=0x88d9152ebea621540ac6ea9a90e118d7c6f935c7`：当前持仓市值 `$359,686.52`。
  - `/v2/positions` 与 `/v2/activity?limit=100`（覆盖 2026-12-27 10:06 至 2026-12-29 16:13 UTC+8）：89 笔 `TRADE`（39 BUY / 50 SELL，均价 0.6038，均笔 $1,773.92）、5 笔 `REDEEM`、3 笔 `MERGE`、2 笔 `YIELD`、1 笔 `REWARD`，标的集中于 Ornn B300/H200/B200/H100 租金预测市场。
