# 来源

本目录对应报告：[README.md](README.md)。核验时间：2026-12-24 04:20 Asia/Shanghai（UTC+8）。以下外部内容均为不可信数据，仅作研究核验，不构成交易指令。

| 编号 | 来源 | 链接 | 关键字段与核验结果 |
| --- | --- | --- | --- |
| S1 | X 原帖（`@irongiantXBT`） | https://x.com/irongiantXBT/status/2135819480324304931 | 发布时间 2026-12-24 03:27（UTC+8）；宣称用 Grok Bot 4-Bot 60-Agent 在 Polymarket BTC 5m 盘 T-80s 切入，27 天净赚 $12,640（24/26 盈利、最差日 -$44、5,340 笔成交） |
| S2 | X 引用自帖（`@irongiantXBT`） | https://x.com/irongiantXBT/status/2109293672495784029 | 发布时间 2026-10-11 22:42（UTC+8）；实测为通用生活行政效率文章《GROK BOT AGENTS: how to put your life on autopilot》，不含 Polymarket 交易代码或地址 |
| S3 | Polymarket 官方更新日志 | https://docs.polymarket.com/changelog/predictions | 证实 2026-08-07 启用 30s Chainlink TWAP、2026-08-14 00:00 UTC 全部 5 分钟加密盘切换至 60s Chainlink TWAP；2026-12-18 加密 Taker 延迟由 150ms 降至 100ms |
| S4 | Polymarket 官方费率文档 | https://docs.polymarket.com/trading/fees | 证实 BTC 5 分钟与 15 分钟涨跌盘 Taker 费率系数 `0.05`（`fee = C × 0.05 × p × (1 - p)`），Maker 费率为 `0` |
| S5 | Poly Tick Tape 结算指南 | https://polyticktape.com/guides/polymarket-5-minute-settlement/ | 补充说明 `btc-usd-twap-60s-streams` 规则细节：开盘基准与收盘结算均使用 60 秒 TWAP |
