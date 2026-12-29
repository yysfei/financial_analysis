# 来源与核验记录

- 原帖（2026-12-29 09:22 UTC+8）：[@mash3ry (2137720959788544116)](https://x.com/mash3ry/status/2137720959788544116)
- 跟帖钱包链接（2026-12-29 09:22 UTC+8）：[@mash3ry (2137720962749694429)](https://x.com/mash3ry/status/2137720962749694429) -> `https://polymarket.com/zh-hant/@yguuuyy`（含推广参数 `?via=wan`）
- Polymarket Gamma Profile Search（2026-12-29 12:19 UTC+8 实测）：`yguuuyy` -> `0x28d190e35136a10107c76dfc3174bd594a2e0903`
- Polymarket Data API v2（2026-12-29 12:20 UTC+8 实测）：
  - `/v2/leaderboard?timePeriod=ALL&user=0x28d190e35136a10107c76dfc3174bd594a2e0903`：`pnl = -8.715828`，`volume = 9497.03434`，`rank_pnl = 1873785`。
  - `/v2/activity?user=0x28d190e35136a10107c76dfc3174bd594a2e0903&limit=200`：覆盖 2026-03-25 13:57 至 2026-05-19 23:20（UTC+8），82 笔 `TRADE` + 118 笔 `REDEEM`，绝大多数为 3 月 25 日 `Ethereum Up or Down` 5 分钟盘。
  - `/v2/positions?user=0x28d190e35136a10107c76dfc3174bd594a2e0903&limit=50`：50 条 `REDEEMABLE` 亏损仓位，`current_value = 0`，`unrealized_pnl = -149.00`。
- 关联既有报告：[polymarket-5m-btc-microstructure](../../arbitrage/2026/polymarket-5m-btc-microstructure/README.md)
