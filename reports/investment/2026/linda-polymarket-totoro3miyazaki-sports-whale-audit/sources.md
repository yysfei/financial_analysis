# 来源：Polymarket 顶尖交易者 `@totoro3miyazaki` 一手链上/API 审计

对应报告：[README.md](README.md)

## 来源清单

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2136346622913376676](https://x.com/linda6248130564/status/2136346622913376676) 及跟帖 [2136346625601908787](https://x.com/linda6248130564/status/2136346625601908787) | X 主页时间线只读 API | 2026-12-25 14:21 Asia/Shanghai | 宣称盈利口径、账号名 `totoro3miyazaki` 与返佣链接 | 历史总盈亏与真实策略 | A（原文）/ C（叙述） |
| [Polymarket Gamma Public Search](https://gamma-api.polymarket.com/public-search?q=totoro3miyazaki&search_profiles=true) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | 解析 proxyWallet `0x0f6f76ced62a911bccef92f50faaff143854d977` | 现实身份 | A |
| [Polymarket Data API v2 Leaderboard (ALL & MONTH)](https://data-api.polymarket.com/v2/leaderboard?user=0x0f6f76ced62a911bccef92f50faaff143854d977&timePeriod=ALL) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | `ALL` PnL `$1,234,783.52` / Vol `$45.98M`；`MONTH` PnL `$2,012,164.72` / Vol `$11.48M` | 外部博彩平台对冲损益 | A |
| [Polymarket Data API v2 Trades (limit=50)](https://data-api.polymarket.com/v2/trades?user=0x0f6f76ced62a911bccef92f50faaff143854d977&limit=50) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | 最近 50 笔 NBA/NHL 体育单边成交明细（47 BUY / 3 SELL，中位 41,147 股） | 全部历史交易分布 | A |
