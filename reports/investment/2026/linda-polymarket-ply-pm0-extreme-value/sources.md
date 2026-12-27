# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-13 16:18 Asia/Shanghai（newestId 2132027374405628204）。
- 本轮时间线按 since_id 2132027374405628204 拉取，共 237 条，最早一条 2026-12-13 16:18，最晚一条 2026-12-13 20:10 Asia/Shanghai。
- 书签 95 条，没有新增，移除 1 条（2126881837616390392，此前已分析的 haoge6699 投研工具书签）。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [linda 2132035482523714007](https://x.com/linda6248130564/status/2132035482523714007) | 用户已连接的 X 主页时间线只读接口 | 2026-12-13 16:50 Asia/Shanghai | 「Quant Extreme」「极值理论」「60天狂揽75722U」「250U 做到 6509U｜1743U 做到 4393U」、跟单链接 | 模型与收益口径 | C |
| [账户回复 2132035484918657381](https://x.com/linda6248130564/status/2132035484918657381) | 同上 | 同上 | 账户链接 polymarket.com/zh/@ply-pm0 | — | A |
| Polymarket gamma public-search「ply-pm0」 | 公开接口 | 2026-12-13 20 时扫描 | proxyWallet 0x764fd57b0b885cbeada5a119cdf0a113ee4ec347 | — | A |
| data-api v2 user-pnl、leaderboard | 公开接口 | 最新点 2026-12-13 20:00 Asia/Shanghai | 各盈亏口径、费用、返佣、成交笔数 | 策略逻辑 | A |
| data-api v2 positions（CLOSED 35,176 条；默认可赎回/未平仓 6,840 条） | 公开接口，本地保存 ply_closed.json、ply_redeemable.json | 同上 | 市场两边持仓、单腿盈亏、首次建仓时间、系列分布 | 合并现金流的完整归属 | A |
| data-api v2 activity（最近 80,000 条） | 公开接口，本地保存 ply_activity.json | 2026-11-25 18:40 至 12-13 20:10 | 买入/卖出、合并、赎回次数与价格分布 | 全部历史 | A |

## 明确没有访问或没有采用的材料

- 未观看附带视频。
- 旧版 data-api v1、lb-api 和 user-pnl-api 已停用（返回 410），改用 v2。
- 未核对 Polymarket 返佣规则原文。
- 未编造收益率、回测或实盘成绩。

## 2026-12-27 12 时扫描补充

- 时间线 since_id 2136978808779817291，共 168 条，2026-12-27 08:17 至 12:13 Asia/Shanghai。书签 98 条，没有新增。
- 新帖 [2137015872812368278](https://x.com/linda6248130564/status/2137015872812368278)，2026-12-27 10:41 Asia/Shanghai。账户回复 [2137015875979108696](https://x.com/linda6248130564/status/2137015875979108696) 指向 ply-pm0。
- 2026-12-27 12 时前后重查 gamma public-search 与 data-api v2 user-pnl（interval=all，fidelity=1d）及 leaderboard（timePeriod=all）。未重拉 positions 与 activity，未观看视频。
- 「78 轮 / 13 轮锁利」未复核。
