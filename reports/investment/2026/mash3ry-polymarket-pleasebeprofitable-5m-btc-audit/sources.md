# 来源：Polymarket BTC 5 分钟盘账户 `@pleasebeprofitable` 一手审计

对应报告：[README.md](README.md)

## 来源清单

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2136347069199814714](https://x.com/mash3ry/status/2136347069199814714) 及跟帖 [2136347072345559363](https://x.com/mash3ry/status/2136347072345559363) | X 主页时间线只读 API | 2026-12-25 14:23 Asia/Shanghai | 宣称 30 天收益、进场/持仓时长、账户名 `pleasebeprofitable` 与返佣链接 | 历史总盈亏与长期正期望 | A（原文）/ C（叙述） |
| [Polymarket Gamma Public Search](https://gamma-api.polymarket.com/public-search?q=pleasebeprofitable&search_profiles=true) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | 解析 proxyWallet `0xf669ef1bdc2fb38202b236389df9f51f373c169d` | 现实身份 | A |
| [Polymarket Data API v2 Leaderboard (ALL & MONTH)](https://data-api.polymarket.com/v2/leaderboard?user=0xf669ef1bdc2fb38202b236389df9f51f373c169d&timePeriod=ALL) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | `MONTH` PnL `$11,139.97` / Vol `$993,582`；`ALL` PnL `$2,495.62` / Vol `$1,020,812` | 未实现仓位之外的链下损益 | A |
| [Polymarket Data API v2 Trades (limit=50)](https://data-api.polymarket.com/v2/trades?user=0xf669ef1bdc2fb38202b236389df9f51f373c169d&limit=50) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | 最近 50 笔 BTC 5m Up/Down 成交（38 BUY / 12 SELL，中位 1,045.6 股） | 全历史精确入场秒数 | A |
