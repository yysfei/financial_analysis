# 来源与核验记录

- 原帖（`@linda6248130564`，2026-12-24 14:40 UTC+8）：`https://x.com/linda6248130564/status/2135988988444123467`
- 钱包跟帖（含返佣参数 `?via=k3H86f8`）：`https://x.com/linda6248130564/status/2135988991321391494` -> `https://polymarket.com/zh/@x-moneyforwhiskas?via=k3H86f8`
- Polymarket Gamma Public Search API（2026-12-24 16:20 UTC+8 实测）：`https://gamma-api.polymarket.com/public-search?q=MoneyForWhiskas&search_profiles=true` -> `proxyWallet: 0x3048d65321be3497164cdfc2996f94f98a2e7537`
- Polymarket Data API v2（2026-12-24 16:20 UTC+8 实测）：
  - `ALL`：`https://data-api.polymarket.com/v2/leaderboard?user=0x3048d65321be3497164cdfc2996f94f98a2e7537&timePeriod=ALL`（`pnl: 183040.431524`, `volume: 47057394.26664906`, `rank_pnl: 1230`, `rank_volume: 586`）
  - `MONTH`：`pnl: 13341.043016`, `volume: 2089750.613449`
  - `value`：`394.0243`
  - `activity (limit=30)`：实测检出 `MAKER_REBATE (9.0445)`、`TAKER_REBATE (65.8638)` 与多笔 $5.5–$16.5 的 BTC 5m Up/Down 成交
- 第三方钱包审计（Blacklight）：`https://blacklight.observer/pm/x-moneyforwhiskas`（`Style: FLAT`, `Verdict: Caution`, `Realizability Score: 0/100 (Not realizable)`）
