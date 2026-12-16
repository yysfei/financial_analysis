# 来源：AI 影子交易台与钱包 0xfb941d23…0ddf

对应报告：[README.md](README.md)

核查时间：2026-12-17 00 时扫描，Asia/Shanghai。只读公开资料。

## 来源

| 来源 | 访问方式 | 时间（Asia/Shanghai） | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@chenke20266 2133217722993614945](https://x.com/chenke20266/status/2133217722993614945) | 用户已连接 X 主页时间线，只读 | 2026-12-16 23:08 | 中文整理帖，文章《AI 影子交易台：用 AI 读新闻做交易》 | A |
| 文章 <https://x.com/i/article/2133206496901320704> | X 接口返回的文章正文与代码块 | 同上 | 六步算法、英伟达案例时间线、声称战绩、疑点与风险 | A |
| 原帖 [@0xAlbus 2131398974267445573](https://x.com/0xAlbus/status/2131398974267445573) | 公开搜索定位后按 ID 读取全文 | 2026-12-11 22:41 | 100 美元到 4,127.58 美元、163 笔、钱包地址、691 笔、+1,700,475、+15,916,781、三笔示例交易 | A/C |
| Hyperliquid info 接口 portfolio | POST https://api.hyperliquid.xyz/info，只读 | 2026-12-17 00:19 | allTime 盈亏 +15,871,797.43；perpAllTime +10,544,805.13；组合账户价值约 3,164,316 | A |
| Hyperliquid info 接口 userFills（aggregateByTime） | 同上 | 2026-12-17 00:19 | 返回 2,000 条，时间范围 2026-10-13 00:58 至 2026-12-16 23:31；11 月 10 日以来 xyz:NVDA 与 xyz:SOXL 平仓 691 笔、0 亏损、closedPnl +1,700,474.60；全部品种 70 笔亏损平仓 | A/B |
| Hyperliquid info 接口 clearinghouseState | 同上 | 2026-12-17 00:19 | 主永续账户价值约 89,527 美元；当前持仓为 VVV 空单 10,916.67，未实现约 −23,041 美元 | A |
| Hyperliquid info 接口 userNonFundingLedgerUpdates | 同上，起点 2026-11-10 00:00 北京时间 | 2026-12-17 00:19 | 11 月 19 日 2,500,000 USDC、11 月 25 日 9,500,000 USDC 转往系统地址 | A |
| Hyperliquid info 接口 userFunding | 同上 | 2026-12-17 00:19 | 返回 500 条，可能截断 | A/D |
| Hyperliquid info 接口 spotMeta | 同上 | 2026-12-17 00:19 | @107 为 HYPE/USDC，@142 为 UBTC/USDC | A |

## 去重

- 仓库中没有 0xAlbus、该钱包或「影子交易台」的记录。

## 未取得

- 原帖 30 秒视频内容。
- 「100 美元 9 小时到 4,127.58 美元」账户的地址或订单。
- 完整资金费记录。
- 钱包交易是否由新闻评分触发的任何证据。
