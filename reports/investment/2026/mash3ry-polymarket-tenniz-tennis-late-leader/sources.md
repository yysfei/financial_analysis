# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-11 08:20 Asia/Shanghai（newestId 2131181241890390385）。
- 本轮时间线覆盖 2026-12-11 08:16 至 12:15 Asia/Shanghai，取回 229 条，最早一条 08:17:10，没有缺口。
- 去重：仓库 main、latest-reports 没有 tenniz 或钱包 0xeae1e3f0da9c9adcdd69c021cd0385d9a6b4a67b 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131202042706428088](https://x.com/mash3ry/status/2131202042706428088) | 用户已连接的 X 主页时间线只读接口 | 2026-12-11 09:38 Asia/Shanghai | 「100 分钟左右」「85 到 99 美分」「62 个盘口 61 个盈利」「99 美分 25.7 万美元赚 2600」「127 个盘口」「83.5%」；钱包链接 https://polymarket.com/zh-hant/@tenniz?via=wan | 下单时比分 | A（原文）/ C（打法） |
| [@linda6248130564 2131203804184142312](https://x.com/linda6248130564/status/2131203804184142312) | 同上 | 2026-12-11 09:45 Asia/Shanghai | 「@tenniz，8 月至今净利润 32.3 万美元」「85–99 美分」「62 笔 61 笔盈利」「胜率 83.5%」「暂无亏损月份」 | 同上 | A / C |
| gamma-api public-search（q=tenniz） | HTTP GET | 2026-12-11 12 时 | tenniz → 0xeae1e3f0da9c9adcdd69c021cd0385d9a6b4a67b | — | A |
| Data API v2 user-stats | HTTP GET | 统计观察时间 2026-12-10 02:59 Asia/Shanghai | 加入 2026-08-06 03:12；市场 127；成交计数 1,841；trade_pnl 323,628.82；realized_market_pnl 304,395.93；fees −19,232.90；maker_rebate 853.71；taker_rebate 1,386.35；settled_pnl 306,635.98；biggest_win 48,880.41 | 不证明打法 | A |
| Data API v2 trades（350 笔，无后续游标） | HTTP GET | 2026-12-11 12 时 | 买入 181、卖出 169；买入约 2,075,597 美元、卖出约 632,579 美元；买入价分档；加权均价约 0.784 | 不证明下单时比分 | A/B |
| Data API v2 positions status=CLOSED（124 条） | HTTP GET | 同上 | 合计 +308,098；均价 ≥0.85 的 64 条中 63 条盈利；均价 <0.85 的 60 条合计约 +162,339；按结束月份分组 | 逐日净值 | A/B |
| Data API v2 positions（默认，6 条） | HTTP GET | 同上 | 仍列出的少量已结算持仓 | — | A |

## 明确没有访问或没有采用的材料

- 两条帖子附带的视频，未观看。
- 网球比赛逐分比分与下单时间对照。
- 历史盘口深度。
- 未编造胜率、收益率或回测。
