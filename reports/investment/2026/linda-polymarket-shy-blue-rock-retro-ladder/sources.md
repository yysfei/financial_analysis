# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-13 12:14 Asia/Shanghai（newestId 2131966018624835646）。
- 本轮时间线按 since_id 2131966018624835646 拉取，3 页有数据、第 4 页为空，共 245 条，最早一条 2026-12-13 12:15，最晚一条 2026-12-13 16:18 Asia/Shanghai，与上一轮相接，没有缺口。
- 书签 96 条，与上一轮名单相同，没有新增或移除。
- 去重：仓库 latest-reports 没有 shy-blue-rock 或钱包 0xba016b05c84c9f073e5c9059d247d37cea4b8535 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2132003107739427195](https://x.com/linda6248130564/status/2132003107739427195) | 用户已连接的 X 主页时间线只读接口 | 2026-12-13 14:42 Asia/Shanghai | 「复古风 Polymarket 机器人赚到超 10 万美金」「ladder.exe --btc-updown-5m --bids 1-99」「两边配齐，成本低于 1 美元，稳赚差价」「仓位一旦失衡……方向赌局」 | 机器人代码、挂单方式 | A（原文）/C（策略解释） |
| 回复 [2132003111195869635](https://x.com/linda6248130564/status/2132003111195869635) | 同上 | 2026-12-13 14:42 Asia/Shanghai | 主页链接 https://polymarket.com/zh/@shy-blue-rock?via=k3H86f8 | — | A |
| gamma-api public-search（q=shy-blue-rock） | HTTP GET | 2026-12-13 16 时扫描 | shy-blue-rock → 0xba016b05c84c9f073e5c9059d247d37cea4b8535 | — | A |
| Data API v2 user-stats | HTTP GET | 2026-12-13 16 时扫描 | 加入时间、realized_market_pnl 86,670.70、economic_pnl 120,891.26、trade_pnl 106,216.30、maker_rebate 32,576.38、fees、fees_paid、fees_refunded、成交笔数与成交量 | 打法 | A |
| Data API v2 positions 默认列表（2,775 条，取完） | HTTP GET，游标分页 | 同上 | 2,774 条 REDEEMABLE、1 条 OPEN，合计约 −47,318 | — | A/B |
| Data API v2 positions status=CLOSED 升序（134,492 条，取完） | HTTP GET，游标分页 | 同上 | 与默认列表合并为 137,128 个持仓、82,215 个市场；两边/单边市场盈亏；按月与按品种归集；单市场分布 | 逐日净值 | A/B |
| Data API v2 activity（最近 40,000 条） | HTTP GET，游标分页，达到本轮设定的 400 页上限 | 覆盖 2026-11-14 14:38 至 12-13 16:23 Asia/Shanghai | 买入、卖出、赎回笔数；品种占比；抽样市场的成交顺序；窗口现金流 | 更早的成交；maker/taker 身份；挂单簿 | A/B |

## 明确没有访问或没有采用的材料

- 主帖若有附图或视频，未识别。
- 历史盘口深度、挂单簿与撤单记录。
- status=CLOSED 默认降序的前 40,000 条只含盈利持仓，未用于汇总；汇总使用升序取完的结果。
- 未编造收益率、回测或实盘成绩。

## 2026-12-16 12 时扫描补充来源

| 来源 | 时间（Asia/Shanghai） | 用到的内容 | 等级 |
| --- | --- | --- | --- |
| [@linda6248130564 2133048811564200009](https://x.com/linda6248130564/status/2133048811564200009) | 2026-12-16 11:57 | 外卖骑手、配送热力图、一个月一万多美元 | A |
| 回复 [2133048813833371961](https://x.com/linda6248130564/status/2133048813833371961) | 2026-12-16 11:57 | 主页 @shy-blue-rock | A |
| Data API v2 activity、user-pnl 1m、leaderboard month、user-stats，钱包 0xba016b05c84c9f073e5c9059d247d37cea4b8535 | 2026-12-16 12 时 | 近期成交几乎全是 BTC 涨跌盘；30 天已实现约 +180；month 约 402 | A/B |
