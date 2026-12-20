# 来源与核验记录：Marketing101（0x8c901f67）

- **中文转述主帖**：[@linda6248130564 (2134602299633004758)](https://x.com/linda6248130564/status/2134602299633004758)（2026-12-20 18:50 UTC+8）
- **中文转述附钱包跟帖**：[@linda6248130564 (2134602302015308030)](https://x.com/linda6248130564/status/2134602302015308030)（给出 `https://polymarket.com/zh/@marketing101?via=k3H86f8`）
- **同文案中文矩阵对照**：
  - [@lsgyfi (2134340736199905719)](https://x.com/lsgyfi/status/2134340736199905719)（2026-12-20 01:31 UTC+8）
  - [@qnccai (2134341743105478995)](https://x.com/qnccai/status/2134341743105478995)（2026-12-20 01:35 UTC+8）
- **Polymarket Gamma API（2026-12-20 20:14 UTC+8 实测）**：
  - `https://gamma-api.polymarket.com/public-search?q=marketing101&search_profiles=true` -> 确认 `Marketing101`（化名 `Untidy-Spaghetti`，bio `932v`）对应代理钱包 `0x8c901f67b036b5eebab4e1f2f904b8676743a904`。
- **Polymarket Data API v2（2026-12-20 20:15–20:18 UTC+8 实测）**：
  - `GET /v2/leaderboard?user=0x8c901f67b036b5eebab4e1f2f904b8676743a904&timePeriod=ALL` -> `pnl: 348499.15057`, `volume: 6637114.036005`, `rank_pnl: 648`, `rank_volume: 4355`。
  - `GET /v2/leaderboard?user=...&timePeriod=MONTH` 与 `WEEK` -> 均返回 `{"data":null}`。
  - `GET /v2/value?user=...` -> `value: 0.0`。
  - `GET /v2/activity?user=...&limit=100&type=TRADE` -> 100 笔（2026-06-05 20:06 至 2026-08-22 01:54 UTC+8），`BUY = 100 ($5,415.37)`，`SELL = 0 ($0.00)`，覆盖 4 个 BTC Up/Down 市场。
  - `GET /v2/activity?user=...&limit=100&type=REFERRAL_REWARD`（完整分页 2 页）-> 共 **101 笔**，时间范围 2026-03-25 至 2026-07-07 UTC+8，合计 **$134,077.58 USDC**。
  - `GET /v2/activity?user=...&limit=100&type=MAKER_REBATE` -> 共 **73 笔**（`has_more: false`），时间范围 2026-03-25 至 2026-06-06 UTC+8，合计 **$11,959.23 USDC**。
- **未核验项说明**：Data API v2 `closed-positions` 接口返回 404，故未逐笔复算 2026 年 3–5 月间全部 $663.7 万历史成交的纯交易盈亏与最大回撤；但 `ALL` 榜总额、停摆时间、零卖出记录与 $146,036.81 平台返佣/返利均已独立核实。
