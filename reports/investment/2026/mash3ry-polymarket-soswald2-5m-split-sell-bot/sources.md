# 来源与核验记录：Polymarket @soswald2 5 分钟 Split-and-Sell 机器人

核验时间：2026-12-23 12:15–12:25 Asia/Shanghai（UTC+8）

| 来源 | 类型 | 核验时间（UTC+8） | 关键摘录 / 数据 | 可信度 |
| --- | --- | --- | --- | --- |
| https://x.com/mash3ry/status/2135557052298867060 | X 帖子（含 `?via=wan`） | 2026-12-23 12:16 | 宣称上月盈利 $46,973（日均 $1,566，每 5 分钟 $5），7 币种开盘前等额买涨跌、开盘后卖出，单笔 $3、日 18,000 次、53% 胜率 | C/D（含返佣引流） |
| https://gamma-api.polymarket.com/public-search?q=soswald2&search_profiles=true&limit_per_type=1 | Polymarket 官方接口 | 2026-12-23 12:20 | 解析 `soswald2`（pseudonym: `Gracious-Reject`, bio: `betmoar-2226a4`）对应 `proxyWallet = 0xb0a3c4d6f10301fc393421d92a3deabc0900cc69` | A |
| https://data-api.polymarket.com/v2/user-stats?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69 | Polymarket 官方接口 | 2026-12-23 12:21 | `trades: 57674`, `trade_count: 686938`, `join_date: 1726005703` (2024-09-11), `realized_market_pnl: 38113.80`, `economic_pnl: 39571.51`, `trade_pnl: 53828.03`, `fees_paid: -15626.90`, `maker_rebate: 5.29`, `taker_rebate: 1211.16`, `volume: 4790757.43` | A |
| https://data-api.polymarket.com/v2/leaderboard?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69&time_period=month | Polymarket 官方接口 | 2026-12-23 12:21 | 近 30 天 `pnl: 24742.40`, `volume: 3866182.82`, `rank_pnl: 726` | A |
| https://data-api.polymarket.com/v2/value?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69 | Polymarket 官方接口 | 2026-12-23 12:21 | 当前在仓价值 `value: 7603.5747` | A |
| https://data-api.polymarket.com/v2/positions?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69&limit=50 | Polymarket 官方接口 | 2026-12-23 12:21 | 多币种 5 分钟盘持仓均为 `avg_price: 0.5`, `entry_fees_usdc: 0.0`, `mergeable: true`（XRP/SOL/ETH/BNB/DOGE/HYPE 单轮成本 $220–$300） | A |
| https://data-api.polymarket.com/v2/trades?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69&limit=50 | Polymarket 官方接口 | 2026-12-23 12:21 | 近 50 笔全为 `SELL`（0 BUY / 50 SELL），均单 $4.49，覆盖全部 7 币种（eth:16, hype:9, doge:7, sol:6, btc:5, bnb:5, xrp:2） | A |
| https://data-api.polymarket.com/v2/user-pnl?user=0xb0a3c4d6f10301fc393421d92a3deabc0900cc69&interval=1m | Polymarket 官方接口 | 2026-12-23 12:22 | 响应在 256 KB 处截断，已解析前 404 点：2026-11-23 13:00 (-$156) → 2026-12-10 08:00 (+$15,210) | A/B |
