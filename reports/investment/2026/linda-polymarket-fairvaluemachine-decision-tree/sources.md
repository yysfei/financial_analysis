# 来源：linda 所称 FairValueMachine 决策树量化策略

对应报告：[README.md](README.md)

## 扫描覆盖

- since_id 2132750689202024870；newestId 2132811312677917108
- 时间线 265 条，覆盖 2026-12-15 16:12 至 20:13 Asia/Shanghai

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@linda6248130564 2132765311942508787](https://x.com/linda6248130564/status/2132765311942508787) | 用户已连接 X 主页时间线，只读 | 2026-12-15 17:10:49 | 「决策树量化策略」「144 天」「192,017 美元」「日均 1,333 美元」 | A |
| 回复 [2132765317579616303](https://x.com/linda6248130564/status/2132765317579616303) | 同上 | 2026-12-15 17:10:51 | 主页链接 @fairvaluemachine，带 via=k3H86f8 | A |
| https://gamma-api.polymarket.com/public-search?q=fairvaluemachine&search_profiles=true | HTTP GET | 2026-12-15 约 20:20 | FairValueMachine → 0xd84403efd50b49a1d8a7181627e00307e6ea5908 | A |
| https://data-api.polymarket.com/v2/user-stats?user=0xd84403efd50b49a1d8a7181627e00307e6ea5908 | HTTP GET | 同上 | trades 37,037；biggest_win 1,984；trade_pnl 194,849.15；realized_market_pnl 84,183.12；fees_paid −110,724.35；taker_rebate 53,493.18；maker_rebate 9,029.63；economic_pnl 146,991.47 | A |
| https://data-api.polymarket.com/v2/value?user=0xd84403efd50b49a1d8a7181627e00307e6ea5908 | HTTP GET | 同上 | value 47.52 | A |
| https://data-api.polymarket.com/v2/activity?user=0xd84403efd50b49a1d8a7181627e00307e6ea5908&limit=500&type=TRADE | HTTP GET | 覆盖 2026-12-15 08:51 至 11:02 | 500 笔全部 BUY、全部 BTC 5 分钟盘；27 个市场中 26 个两边都买；两边均价之和低于 1 的 15 个、不低于 1 的 8 个；数量接近平衡的 3 个 | A |

## 去重

- 仓库中没有 FairValueMachine、0xd84403ef 或「决策树量化策略」的记录。

## 未访问或未采用

- 帖子附图未查看。
- 未取全历史，未逐市场结算对账。
