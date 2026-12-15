# 来源：mash3ry 所称 BTC 短盘双边卖出机器人

对应报告：[README.md](README.md)

## 扫描覆盖

- 账号：@FeiShen370926 / id 1798405458191060992
- since_id 2132750689202024870；newestId 2132811312677917108
- 时间线 265 条，4 页（99+98+68+0），覆盖 2026-12-15 16:12 至 20:13 Asia/Shanghai
- 书签 96 条，新增 1、移除 1；新增书签为 AI 短片，不是金融方法

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@mash3ry 2132753768332853504](https://x.com/mash3ry/status/2132753768332853504) | 用户已连接 X 主页时间线，只读 | 2026-12-15 16:24:57 | 「81,437 美元」「25,401 个市场」「2,230 万美元」「724.92 美元」、两边各买 50 美分后同步清仓的说法 | A |
| 回复 [2132753771709280459](https://x.com/mash3ry/status/2132753771709280459) | 同上 | 2026-12-15 16:24:58 | 主页链接 https://polymarket.com/zh-hant/@0x18c18e0c8c3154360b4f730ec8b9d8013ceb2183-1766020654989?via=wan | A |
| https://data-api.polymarket.com/v2/user-stats?user=0x18c18e0c8c3154360b4f730ec8b9d8013ceb2183 | HTTP GET | 2026-12-15 约 20:20 | trades 25,666；biggest_win 724.923498；realized_market_pnl 84,305.92；maker_rebate 45,340.76；fees −2,232.20；economic_pnl 130,207.92；volume 22,936,977.19 | A |
| https://data-api.polymarket.com/v2/value?user=0x18c18e0c8c3154360b4f730ec8b9d8013ceb2183 | HTTP GET | 同上 | value 10,323.85 | A |
| https://data-api.polymarket.com/v2/activity?user=0x18c18e0c8c3154360b4f730ec8b9d8013ceb2183&limit=500 | HTTP GET | 覆盖 2026-12-15 19:53 至 20:15 | TRADE 491、SPLIT 4、REDEEM 5；9 个市场中 8 个两边都有成交；示例市场的拆分、卖出与赎回数量 | A |

## 去重

- 仓库中没有钱包 0x18c18e0c8c3154360b4f730ec8b9d8013ceb2183 或「81,437」的记录。
- 同类机制见 sharpe-shooter 报告，钱包不同。

## 未访问或未采用

- 帖子附图未查看。
- 未取全历史成交，未逐市场对账。
- 未编造收益率。
