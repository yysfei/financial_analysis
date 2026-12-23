# 来源与核验记录：@chenxiemin Bitget BTCUSDT 做市 Markout 与库存复盘

核验时间：2026-12-23 12:15–12:25 Asia/Shanghai（UTC+8）

| 来源 | 类型 | 核验时间（UTC+8） | 关键摘录 / 数据 | 可信度 |
| --- | --- | --- | --- | --- |
| https://x.com/chenxiemin/status/2135565596335247413 | X 原帖（无返佣） | 2026-12-23 12:18 | 单笔 10u、最大仓位 2000u、日换手 50 倍跑量策略；昨日盈利来自多头库存遇行情；0ms +0.37bp → 100ms -0.57bp；强调风控上限比收益更重要 | B（一线实操自述） |
| https://pbs.twimg.com/media/HaMMwpFakAIN_x0.jpg | 原帖附带 Grafana 监控图 1 | 2026-12-23 12:20 | 实测读取：`BTCUSDT bitget`，2026-12-11 至 12-23；Equity Last $2.18K / Mean $2.01K / Max $2.18K；Position Last -0.0147 / Mean -0.00295 / Max 0.0434 BTC；Unrealized PnL 策略与 Bitget 对齐（~$0.55） | B（实时监控截图，非审计对账单） |
| https://pbs.twimg.com/media/HaMNhtAacAA6ZSd.jpg | 原帖附带 Grafana 监控图 2 | 2026-12-23 12:20 | 实测读取 Fill Markout (bps)：Buy 0ms +0.37 / 100ms -0.57 / 1s -0.57 / 5s -0.57 / 30s -0.45 / 60s -0.44 / 180s -0.27 / 300s -0.02 / 600s +0.41；Sell 0ms +0.36 / 100ms -0.55 / 1s -0.55 / 5s -0.54 / 30s -0.50 / 60s -0.52 / 180s -0.62 / 300s -0.83 / 600s -1.10 | B |
