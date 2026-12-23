# 来源与核验记录

- **扫描时间**：2026-12-23 20:16–20:25 UTC+8
- **原帖**：
  - [@mash3ry 2135653344974635026](https://x.com/mash3ry/status/2135653344974635026)（2026-12-23 16:26 UTC+8）— 宣称某 Polymarket 交易员在 ITF 网球（含 M15 安塔利亚站）通过 3,631 笔交易累计盈利 `$105,250`。
  - [@mash3ry 自回复 2135653357331337582](https://x.com/mash3ry/status/2135653357331337582)（2026-12-23 16:26 UTC+8）— 给出钱包链接 `https://polymarket.com/zh-hant/profile/0x484e5213d4b75147fd92a0df0e8c7bbcc2ce8e9c?via=wan`（含 `?via=wan` 返佣）。
  - 原帖引用帖 [2135546300137652529](https://x.com/mash3ry/status/2135546300137652529) 为 @mash3ry 自身无关推广帖（OFT/Anubis 创世白名单）。
- **Polymarket 官方 Data API v2 一手核验**（2026-12-23 20:20 UTC+8）：
  - `GET https://data-api.polymarket.com/v2/user-stats?user=0x484e5213d4b75147fd92a0df0e8c7bbcc2ce8e9c`：`trades=33630`，`trade_count=653987`，`realized_market_pnl=37400.60`，`maker_rebate=10567.77`，`fees_paid=-32.21`，`economic_pnl=47786.91`，`volume=5614585.74`，`volume_usdc=2705959.04`，`biggest_win=1118.17`。
  - `GET https://data-api.polymarket.com/v2/leaderboard?user=0x484e5213d4b75147fd92a0df0e8c7bbcc2ce8e9c&timePeriod=ALL`：`pnl=37336.35`，`rank_pnl=5109`，`rank_volume=5023`。
  - `GET https://data-api.polymarket.com/v2/positions?user=0x484e5213d4b75147fd92a0df0e8c7bbcc2ce8e9c&limit=50`：4 笔当前持仓全部为 `Bitcoin Up or Down - December 23, 7:15AM-7:20AM ET` 与 `7:20AM-7:25AM ET`。
  - `GET https://data-api.polymarket.com/v2/activity?user=0x484e5213d4b75147fd92a0df0e8c7bbcc2ce8e9c&limit=100`：最近 100 笔成交（总额 `$30,938.14`）100% 为 BTC 5 分钟涨跌盘，0 笔 ITF 网球交易。
- **X 全库溯源**：检索 `("3,631" OR "105,250" OR "105250" OR "M15 Antalya")` 未找到对应英文原帖或真实 ITF 网球钱包地址。
