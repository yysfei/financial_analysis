# 来源：linda 匿名钱包 0x5916 拆分后双边卖出

对应报告：[README.md](README.md)

核查时间：2026-12-16 12 时扫描，Asia/Shanghai。只读公开资料，不使用邀请链接，不下单，不连接钱包。

## 来源

| 来源 | 访问方式 | 时间（Asia/Shanghai） | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@linda6248130564 2133036993420669113](https://x.com/linda6248130564/status/2133036993420669113) | 用户已连接 X 主页时间线，只读 | 2026-12-16 11:10 | 466.93、−380、57,962 笔、24,505 美元 | A |
| 回复 [2133036996063076807](https://x.com/linda6248130564/status/2133036996063076807) | 同上 | 2026-12-16 11:10 | 钱包 0x5916ce250c0b3e32eed3303ffb2938cab0b42a0b | A |
| https://data-api.polymarket.com/v2/user-stats?user=0x5916…2a0b | 公开接口 | 快照约 2026-12-16 12:09 | biggest_win 466.93；realized_pnl 38,974.98；economic_pnl 50,500.59；fees −20,823.41；maker_rebate 9,639.57；taker_rebate 1,902.32；trade_count 857,279 | A |
| https://data-api.polymarket.com/v2/leaderboard?user=…&time_period=month | 公开接口 | 同上 | pnl 41,480.43 | A |
| https://data-api.polymarket.com/v2/value?user=… | 公开接口 | 同上 | 12,917.84 | A |
| https://data-api.polymarket.com/v2/user-pnl?user=…&interval=1m | 公开接口 | 同上 | 30 天已实现 +24,235，economic +26,055 | B |
| https://data-api.polymarket.com/v2/activity?user=…&limit=150（游标翻页） | 公开接口 | 同上 | 6,000 条，2026-12-16 01:20 至 12:15；SPLIT 1,079、SELL 2,763、REDEEM 2,157 | A |

## 去重

- 仓库中没有该钱包的记录。
- 机制与 sharpe-shooter、0x18c18e 的拆分后双边卖出相同，但钱包不同，分开归档并交叉链接。

## 未取得

- 12 月 4 日和 12 月 1 日两轮的逐笔复算。
- 57,962 笔的统计窗口。
