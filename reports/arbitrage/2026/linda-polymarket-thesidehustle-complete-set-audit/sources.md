# 来源：Polymarket 双向成对挂单套利钱包 `@thesidehustle` 一手审计

对应报告：[README.md](README.md)

## 来源清单

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2136364961039253556](https://x.com/linda6248130564/status/2136364961039253556) 及跟帖 [2136364963833004464](https://x.com/linda6248130564/status/2136364963833004464) | X 主页时间线只读 API | 2026-12-25 15:34 Asia/Shanghai | 宣称盈利、96.5c/98% 挂单说法、钱包地址与返佣链接 | 实际总盈利与配对成本 | A（原文）/ C（叙述） |
| [Polymarket Data API v2 Leaderboard (ALL & MONTH)](https://data-api.polymarket.com/v2/leaderboard?user=0x80eff2fa787245085025ac061febd6d5f578e019&timePeriod=ALL) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | `ALL` PnL `$65,362.76` / Vol `$16.03M`；`MONTH` PnL `$26,543.13` / Vol `$7.07M`；用户名 `thesidehustle` | 链下 Maker 返佣是否已计入排行榜 | A |
| [Polymarket Data API v2 Trades (limit=50)](https://data-api.polymarket.com/v2/trades?user=0x80eff2fa787245085025ac061febd6d5f578e019&limit=50) | 公开只读 HTTP API | 2026-12-25 16:15 Asia/Shanghai | 最近 50 笔 100% BUY 的 Solana 5m Up/Down 微单成交明细（中位 8.9 股） | 全历史 98% Maker 比例精确核验 | A |
