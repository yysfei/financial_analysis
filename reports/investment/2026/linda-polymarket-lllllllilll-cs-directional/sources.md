# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-11 08:20 Asia/Shanghai（newestId 2131181241890390385）。
- 本轮时间线覆盖 2026-12-11 08:16 至 12:15 Asia/Shanghai，取回 229 条，没有缺口。
- 去重：仓库 main、latest-reports 没有 lllllllIlll 或钱包 0xe40ecff63ec661d218a86c048186ac83389a9770 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2131231541045117436](https://x.com/linda6248130564/status/2131231541045117436) | 用户已连接的 X 主页时间线只读接口 | 2026-12-11 11:36 Asia/Shanghai | 「lllllllIlll」「单日盈利约40万美元，一周50万美元，月度收益130万美元」「专门押注市场眼里可能性很低的结果」「幸存者偏差」 | 打法归因 | A（原文）/ C（打法） |
| [主页回复 2131231543435919483](https://x.com/linda6248130564/status/2131231543435919483) | 同上 | 2026-12-11 11:36 Asia/Shanghai | https://polymarket.com/zh/@lllllllilll?via=k3H86f8 | 推荐参数只记利益冲突 | A |
| gamma-api public-search（q=lllllllilll） | HTTP GET | 2026-12-11 12 时 | lllllllIlll → 0xe40ecff63ec661d218a86c048186ac83389a9770 | — | A |
| Data API v2 user-stats | HTTP GET | 统计观察时间 2026-12-11 12:00 Asia/Shanghai | 加入 2026-05-28 10:14；市场 889；trade_pnl 1,032,890.13；realized_market_pnl 878,396.36；fees −151,600.23；maker_rebate 53,027.46；taker_rebate 29,977.21；reward 830.60；settled_pnl 962,231.63；economic_pnl 965,125.16；biggest_win 290,784.20 | 不证明打法 | A |
| Data API v2 trades（1,407 笔） | HTTP GET，游标翻页 | 2026-12-11 12 时 | 买入 1,388 笔约 6,870,146 美元；卖出 19 笔约 156,687 美元；买入价分档 | 下单动机 | A/B |
| Data API v2 positions status=CLOSED（526 条）与默认未平仓（383 条） | HTTP GET | 同上 | 较大亏损单；两组加总口径差异 | 不直接作为账户成绩 | A/B |

## 明确没有访问或没有采用的材料

- 帖子附带的视频，未观看。
- 按日、按周的盈亏序列。
- 未编造收益率或回测。
