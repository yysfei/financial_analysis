# 来源与核验记录

- **本次扫描帖**：[@mash3ry (2134098761513374139)](https://x.com/mash3ry/status/2134098761513374139)，发布时间 2026-12-19 09:29（UTC+8），含推广链接 `https://polymarket.com/zh-hant/@hightemptation?via=wan`。
- **较早源头拆解**：
  - [@HappyNappyCakes (2129103474071646681)](https://x.com/HappyNappyCakes/status/2129103474071646681)（2026-12-05 14:39 UTC+8）
  - [@HuitiemeSix (2129116164370399429)](https://x.com/HuitiemeSix/status/2129116164370399429)（2026-12-05 15:30 UTC+8）
- **Polymarket 官方主页实测**：[polymarket.com/@hightemptation](https://polymarket.com/@hightemptation)（代理钱包 `0x6011655c4afb76f36dd1b08a137a1ba73466b31e`），2026-12-19 12:15 UTC+8 实测：Joined Mar 2026、PnL `+$108.3K`、Volume `$2.8M`、Markets Traded `5,232`、Biggest Win `$1,324.17`、Positions Value `$0.00`。
- **Polymarket 官方 Data API v2 实测**（2026-12-19 12:17 UTC+8）：
  - `GET https://data-api.polymarket.com/v2/value?user=0x6011655c4afb76f36dd1b08a137a1ba73466b31e` → `value: 0.0`
  - `GET https://data-api.polymarket.com/v2/positions?user=0x6011655c4afb76f36dd1b08a137a1ba73466b31e&limit=50` → `[]`
  - `GET https://data-api.polymarket.com/v2/trades?user=0x6011655c4afb76f36dd1b08a137a1ba73466b31e&limit=100` → 100 笔交易（2026-12-09 07:58 至 2026-12-19 08:28 UTC+8），54 买（100% No，中位价 $0.9617，24.1% <$0.90）/ 46 卖（100% $0.99–$0.999），45 组配对市场持仓 3–9 秒（中位数 6 秒），配对毛利约 `+$513.14`。
  - 注：`/v2/closed-positions` 返回 404，历史全量 5,232 市场胜负比未在本次 API 中全量拉取。
