# 来源

核查日：2026-12-05 Asia/Shanghai。只读公开资料，不使用邀请链接，不下单，不连接钱包。

## 本轮打开的来源

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| [原帖 @mash3ry](https://x.com/mash3ry/status/2129124162958753886) | 已读全文 | 作者给出 3.06 万美元、42.4 万美元、73,695 笔，以及乘法定价和「低 2 美分买入」的宣传口径 | 不能把宣传数字当成官方账单 |
| 原帖中的主页链接 | 已读；链接为 https://polymarket.com/@justdance?via=wan | 指向 justdance，并带邀请参数 | 不能消除利益冲突 |
| 不含邀请参数的官方主页 https://polymarket.com/@justdance | 本轮打开；页面为前端渲染，地址改由接口确认 | 账户存在 | 不能替代接口字段 |
| [Data API v2 全期钱包榜](https://data-api.polymarket.com/v2/leaderboard?user=0xcc500cbcc8b7cf5bd21975ebbea34f21b5644c82&time_period=all) | 本轮打开，约 2026-12-05 15:59–16:00 Asia/Shanghai | `user_name` justdance，地址 `0xcc500cbcc8b7cf5bd21975ebbea34f21b5644c82`，全期 pnl 约 2,011,073.95 美元，rank_pnl 84，rank_volume 152 | 不能证实 42.4 万美元或 73,695 笔 |
| [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0xcc500cbcc8b7cf5bd21975ebbea34f21b5644c82) | 同上，`all_time_pnl.timestamp` 对应 2026-12-05 15:59:19 Asia/Shanghai | realized_pnl 约 201.11 万美元，economic_pnl 约 215.81 万美元，trade_count 408,550，realized_combo_pnl 为 0，加入时间 2024-03-22 23:21:55 Asia/Shanghai | 不能把组合策略写成已对账规则 |
| [value](https://data-api.polymarket.com/v2/value?user=0xcc500cbcc8b7cf5bd21975ebbea34f21b5644c82) | 本轮打开 | 持仓价值约 324,461.43 美元 | 不是已实现净利 |
| [user-pnl interval=1w](https://data-api.polymarket.com/v2/user-pnl?user=0xcc500cbcc8b7cf5bd21975ebbea34f21b5644c82&interval=1w) | 本轮打开，168 个点；首点 2026-11-28 17:00:00，末点 2026-12-05 16:00:00 Asia/Shanghai | 窗口内已实现约增加 50,304.98 美元，trade_count 增加 2,558 | 不能证实「本周 3.06 万美元」 |

## 未访问或未打开

- 该账户的完整逐笔成交导出和组合订单簿复算。
- 原帖所附视频的逐帧对账。
- 「马斯克都转发」所指向的原始转发。
- `user-pnl` 的 interval=all 与 interval=1m（本轮返回体超过抓取上限，改用 user-stats 全期字段和 1w 序列）。
