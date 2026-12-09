# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-09 16:10 Asia/Shanghai（newestId 2130575797375365245）。
- 本轮时间线覆盖 2026-12-09 16:10 至 20:12 Asia/Shanghai，取回 202 条（4 页），没有缺口。
- 去重：仓库 main、latest-reports 及相关分支没有 HVAB 或钱包 0x8546a601f7c7cc3dae7141f20b0e09e42bbf35b8 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2130596312131555657](https://x.com/linda6248130564/status/2130596312131555657) | 用户已连接的 X 只读接口 | 2026-12-09 17:32:00 Asia/Shanghai | 「小众赛事套利」「半年稳赚60万美金」「80%资金重仓高概率热门」「88美分重仓20.7万，稳赚2.8万」「逆势36美分埋伏，单场爆赚14.5万」 | 宣传的打法与「定价漏洞」 | A（原文）/ C（打法描述） |
| [主页回复 2130596314459336800](https://x.com/linda6248130564/status/2130596314459336800) | 同上 | 2026-12-09 17:32:00 Asia/Shanghai | https://polymarket.com/zh/@HVAB?via=k3H86f8 | 推荐参数只记利益冲突 | A |
| gamma-api public-search（q=HVAB，events_status=closed） | HTTP GET | 2026-12-09 20 时读取 | 用户名 HVAB，proxyWallet 0x8546a601f7c7cc3dae7141f20b0e09e42bbf35b8 | — | A |
| Data API v2 user-stats <https://data-api.polymarket.com/v2/user-stats?user=0x8546a601f7c7cc3dae7141f20b0e09e42bbf35b8> | HTTP GET | 2026-12-09 20 时读取 | 加入 2026-05-28 22:24；市场 1,289；trade_pnl 608,383.78；realized_market_pnl 488,849.96；fees −119,533.82；maker_rebate 8,669.81；taker_rebate 18,707.63；reward 6.04；settled_pnl 516,233.43；biggest_win 145,089.51；volume 23,354,143.83 | 不证明打法 | A |
| Data API v2 trades（4,999 笔，无后续游标） | HTTP GET | 同上 | 2026-05-29 19:37 至 12-09 05:30；买入合计约 6,121,089 美元，卖出约 2,451,692 美元；买入价分档；加权平均买入价约 0.715；1,144 个市场中 230 个两边都买过 | 不证明下单时比分 | A/B |
| Data API v2 activity（取回 16,000 条，仍有后续游标，覆盖 2026-07-31 至 12-09） | HTTP GET | 同上 | 与 trades 按交易哈希、token、方向、数量去重合并，用于 Bogota 2 与 Sion 两场的买入、赎回金额 | 不是全量历史 | A/B |
| Data API v2 positions（37 条） | HTTP GET | 同上 | 仍列出的持仓合计约 −38,148 美元 | 不是全部历史亏损 | A |

## 明确没有访问或没有采用的材料

- 帖子附带的视频，未观看。
- 网球比赛的逐分比分与下单时间对照。
- 历史盘口深度。
- 未编造胜率、收益率或回测。
