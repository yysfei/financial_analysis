# 来源与核验记录：Polymarket @crevanor 多体育高频吃单策略

核验时间：2026-12-23 16:10–16:16 Asia/Shanghai（UTC+8）。只读公开接口与原帖。

| 来源 | 类型 | 核验时间（UTC+8） | 关键数据 / 摘录 | 可信度 |
| --- | --- | --- | --- | --- |
| https://x.com/mash3ry/status/2135616680927678964 | X 原帖（含 `?via=wan` 返佣与引流引用） | 2026-12-23 16:10 | 宣称 `@crevanor` 4 月至今月月盈利、4 万+市场、累计净赚 215 万美元、胜率 68.8%、单笔最高 6.47 万 | C/D（含返佣引流） |
| https://gamma-api.polymarket.com/public-search?q=crevanor&search_profiles=true | Polymarket 官方接口 | 2026-12-23 16:14 | 解析 `Crevanor`（`Dependable-Waterfront`）对应 `proxyWallet = 0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705` | A |
| https://data-api.polymarket.com/v2/user-stats?user=0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705 | Polymarket 官方接口 | 2026-12-23 16:14 | `join_date=1777041205` (2026-04-24), `trades=40358`, `trade_count=170583`, `biggest_win=63607.57`, `trade_pnl=2184030.69`, `fees_paid=-513385.21`, `realized_market_pnl=1671604.73`, `taker_rebate=203540.54`, `maker_rebate=2493.39`, `economic_pnl=1876848.31`, `volume_usdc=33444572.34` | A |
| https://data-api.polymarket.com/v2/leaderboard?user=0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705&time_period=all | Polymarket 官方接口 | 2026-12-23 16:14 | 全期 `pnl=1670644.79`, `volume=67083598.54`, `rank_pnl=106`, `rank_volume=366` | A |
| https://data-api.polymarket.com/v2/leaderboard?user=0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705&time_period=month | Polymarket 官方接口 | 2026-12-23 16:14 | 近 30 天 `pnl=189015.82`, `volume=7709634.97`, `rank_pnl=141`, `rank_volume=155` | A |
| https://data-api.polymarket.com/v2/activity?user=0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705&limit=200 | Polymarket 官方接口 | 2026-12-23 16:15 | 最近 200 条记录（2026-12-23 12:02–15:16 UTC+8）：`128 BUY / 0 SELL / 72 REDEEM`，覆盖 `nba (107), cfb (71), nhl (22)`，买入均价 `0.564`、中位数 `0.569`，合计买入 `$22,316` | A |

## 未取得数据
- 全期逐月 PnL 时间序列与 40,358 个市场的逐笔胜率明细（`v2/closed-positions` 返回 404，无法独立复算原帖所称 68.8% 胜率及「零亏损月」）。


## 2026-12-27 16 时扫描补充

- 新帖 [linda 2137059605696143407](https://x.com/linda6248130564/status/2137059605696143407)，2026-12-27 13:34 Asia/Shanghai。跟帖 [2137059608313430195](https://x.com/linda6248130564/status/2137059608313430195) 给出 polymarket.com/zh-hant/@crevanortx168。回复 [2137059610473406929](https://x.com/linda6248130564/status/2137059610473406929) 含 `via=k3H86f8` 邀请链接。
- 链接页面 HTML 未嵌入钱包。按既有钱包 0xbca08c1bc204a34f2fddbe47b438b9bd42ac9705 重查 user-stats、user-pnl、leaderboard、closed positions 和最近 200 条 activity。
- 前 25 笔已平仓盈利中 21 笔平均成本低于 0.50。Cabo Verde 让分仓平均成本 0.3177，已实现盈利 63,607.57 美元。
- 最近 200 条活动：110 BUY / 90 REDEEM / 0 SELL；110 笔买入中 55 笔价格低于 0.50。
- 未观看视频。未逐场复算「一场 9 个市场」。
