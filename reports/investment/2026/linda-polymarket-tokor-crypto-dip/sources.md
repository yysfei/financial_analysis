# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-11 08:20 Asia/Shanghai（newestId 2131181241890390385）。
- 本轮时间线覆盖 2026-12-11 08:16 至 12:15 Asia/Shanghai，取回 229 条，没有缺口。
- 去重：仓库 main、latest-reports 没有 Tokor 或钱包 0xa19cbababc312f9df185e49d7004c249ed1ade6b 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2131209297812242846](https://x.com/linda6248130564/status/2131209297812242846) | 用户已连接的 X 主页时间线只读接口 | 2026-12-11 10:07 Asia/Shanghai | 「交易员 Tokor」「BTC 跌到 45000，入场价仅 34 美分」「ETH 跌到 1750，入场 20 美分」「一周约 30 万，月 60 万，半年合计 177 万美金」 | 打法归因 | A（原文）/ C（打法） |
| [主页回复 2131209300123213874](https://x.com/linda6248130564/status/2131209300123213874) | 同上 | 2026-12-11 10:07 Asia/Shanghai | https://polymarket.com/ja/@tokor?via=k3H86f8 | 推荐参数只记利益冲突 | A |
| 公开页 https://polymarket.com/@tokor | curl 读取页面内嵌数据 | 2026-12-11 12 时 | name Tokor，proxyWallet 0xa19cbababc312f9df185e49d7004c249ed1ade6b，createdAt 2026-07-10 | — | A |
| Data API v2 user-stats | HTTP GET | 统计观察时间 2026-12-11 09:00 Asia/Shanghai | 市场 3,083；trade_pnl 1,683,695.88；realized_market_pnl 1,588,985.78；unrealized 53,417.58；position_pnl 1,642,403.36；fees −41,292.52；economic_pnl 1,669,697.86；biggest_win 454,858.41 | 不证明打法 | A |
| Data API v2 trades（2,129 笔） | HTTP GET，游标翻页 | 2026-12-11 12 时 | 全部为买入；买入价分档；623 个市场中 131 个两边都买过 | 下单时情绪 | A/B |
| Data API v2 positions status=CLOSED（4,176 条） | HTTP GET，游标翻页 | 同上 | 两笔举例；相反方向亏损；按均价分档盈亏 | 与 user-stats 口径不同 | A/B |
| Data API v2 positions（152 条） | HTTP GET | 同上 | 当前持仓 | — | A |

## 明确没有访问或没有采用的材料

- 帖子附带的视频和配图，未观看。
- 下单时的加密市场情绪。
- 「一周」「月」收益的时间窗口。
- 未编造收益率或回测。
