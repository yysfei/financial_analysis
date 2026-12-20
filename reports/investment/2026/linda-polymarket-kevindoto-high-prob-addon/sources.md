# 来源与核验记录

- **主 X 帖**：[@linda6248130564 (2134528098360279472)](https://x.com/linda6248130564/status/2134528098360279472)，发布时间 2026-12-20 13:55（UTC+8）。
- **回复帖（含返佣参数主页链接）**：[@linda6248130564 (2134528100444893688)](https://x.com/linda6248130564/status/2134528100444893688)，发布时间 2026-12-20 13:55（UTC+8），链接含 `?via=k3H86f8`。
- **Polymarket Gamma API（2026-12-20 16:22 UTC+8 只读查询）**：
  - `https://gamma-api.polymarket.com/public-profile?address=0xcd71fd5370880f3d92bb941e628c05840fe0d127`：核实用户名 `Kevindoto`、建号时间 `2024-07-26T11:50:06Z`。
- **Polymarket Data API v2（2026-12-20 16:22 UTC+8 只读查询）**：
  - `https://data-api.polymarket.com/v2/leaderboard?user=0xcd71fd5370880f3d92bb941e628c05840fe0d127&timePeriod=ALL`：核实 `pnl = 631487.105465`（rank #335）、`volume = 18016331.354196`（rank #1,704）。
  - `https://data-api.polymarket.com/v2/value?user=0xcd71fd5370880f3d92bb941e628c05840fe0d127`：核实当前持仓市值 `$621,498.58`。
  - `https://data-api.polymarket.com/v2/positions?user=0xcd71fd5370880f3d92bb941e628c05840fe0d127&sizeThreshold=0.1&limit=50`：核实 50 个在途仓位、总成本 `$576,023.96`、显性入场费 `$533.61`，其中 31 个（62.0%）均价 `>= 0.80`。
  - `https://data-api.polymarket.com/v2/activity?user=0xcd71fd5370880f3d92bb941e628c05840fe0d127&type=TRADE&limit=50`：核实近 50 笔成交中 49 笔为买入，其中 42 笔（85.7%）价格 `>= 0.80`。
  - 注：`/v2/closed-positions` 返回 404，故原帖关于历史 124 笔消息加仓（$441,340 / 92.7% 胜率）及美伊/拜登单笔盈亏的细分统计未获独立复算。
