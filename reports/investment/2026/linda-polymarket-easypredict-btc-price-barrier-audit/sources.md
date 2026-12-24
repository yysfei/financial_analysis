# 来源与核验记录

- 原帖（`@linda6248130564`，2026-12-24 13:35 UTC+8）：`https://x.com/linda6248130564/status/2135972504154120571`
- 钱包跟帖（含返佣参数 `?via=k3H86f8`）：`https://x.com/linda6248130564/status/2135972506360283493` -> `https://polymarket.com/zh-hant/@easypredict?via=k3H86f8`
- Polymarket Gamma Public Search API（2026-12-24 16:20 UTC+8 实测）：`https://gamma-api.polymarket.com/public-search?q=easypredict&search_profiles=true` -> `proxyWallet: 0x388537259dc9e693c1c9b96fdf07a63f6b7aca77`
- Polymarket Data API v2（2026-12-24 16:20 UTC+8 实测）：
  - `ALL`：`https://data-api.polymarket.com/v2/leaderboard?user=0x388537259dc9e693c1c9b96fdf07a63f6b7aca77&timePeriod=ALL`（`pnl: 479730.953976`, `volume: 38945125.048784204`, `rank_pnl: 474`, `rank_volume: 742`）
  - `MONTH`：`pnl: 5937.376254`, `volume: 450959.464251`, `rank_pnl: 2141`
  - `value`：`12937.1433`
  - `positions (limit=20)`：实测检出 20 笔持仓，含 XRP > $0.90（Dec 24/25/26）`No` 及 BTC > $50,000（Dec 27/28）`Yes`
