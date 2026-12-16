# 来源：mash3ry technician2 串关对手盘

对应报告：[README.md](README.md)

核查时间：2026-12-16 12 时扫描，Asia/Shanghai。只读公开资料，不使用邀请链接，不下单，不连接钱包。

## 来源

| 来源 | 访问方式 | 时间（Asia/Shanghai） | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@mash3ry 2133030039344275835](https://x.com/mash3ry/status/2133030039344275835) | 用户已连接 X 主页时间线，只读 | 2026-12-16 10:42 | 每月 62,000 美元、80/82 美分、每天约 300 次、搭建步骤 | A |
| 回复 [2133030042037096548](https://x.com/mash3ry/status/2133030042037096548) | 同上 | 2026-12-16 10:42 | 主页链接 https://polymarket.com/zh-hant/@technician2?via=wan | A |
| https://gamma-api.polymarket.com/public-search?q=technician2 | 公开接口 | 2026-12-16 12 时 | proxyWallet 0x26cf4a41eb49f0c560d32a2d2e4f45715e47c612 | A |
| https://data-api.polymarket.com/v2/user-stats?user=0x26cf4a41eb49f0c560d32a2d2e4f45715e47c612 | 公开接口 | 快照约 2026-12-16 12:09 | realized_combo_pnl 483,657.36；realized_market_pnl 29,062.55；realized_pnl 512,719.91；economic_pnl 508,447.73；trade_count 117,662；fees −11,549.20 | A |
| https://data-api.polymarket.com/v2/leaderboard?user=…&time_period=month | 公开接口 | 同上 | pnl 122,258.45 | A |
| https://data-api.polymarket.com/v2/value?user=… | 公开接口 | 同上 | 51,857.39 | A |
| https://data-api.polymarket.com/v2/user-pnl?user=…&interval=all | 公开接口 | 同上 | 2026-11-01 04:00 约 753,316 → 2026-11-17 09:00 约 138,939；12-16 12:00 511,360 | A/B |
| https://data-api.polymarket.com/v2/user-pnl?user=…&interval=1m | 公开接口 | 同上 | 30 天已实现增加约 329,316；7 天约 11,348 | B |
| https://data-api.polymarket.com/v2/activity?user=…&limit=150（游标翻页） | 公开接口 | 同上 | 12,000 条，2026-12-06 18:59 至 12-16 12:12；BUY No combo 7,361，REDEEM No combo 4,639 | A |

## 去重

- 仓库中没有 technician2 或该钱包的记录。
- [justdance 组合合约](../mash3ry-polymarket-justdance-combo/README.md) 讨论买入组合，本条是组合对手方，分开归档。

## 未取得

- 串关报价请求流和订单簿，无法核对「80 美分对 82 美分」。
- 账户实际本金和每日成交次数。
- polymarket-client 包与 API 文档。
