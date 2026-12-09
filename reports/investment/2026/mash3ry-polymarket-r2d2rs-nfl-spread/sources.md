# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-09 12:09 Asia/Shanghai。
- 本轮时间线覆盖 2026-12-09 12:10 至 16:10 Asia/Shanghai，取回 234 条，没有缺口。
- 去重：仓库没有 r2d2rs 或钱包 `0x5152b2e40e8e98d8b6fad95157b37b8acacb200d` 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2130559259608051921](https://x.com/mash3ry/status/2130559259608051921) | 用户已连接的 X 只读接口 | 2026-12-09 15:04:46 Asia/Shanghai | 「不到一个月，25 笔下注」「近 40 万美元」「专买已经领先的队伍」「17 笔」「68%」「平均买入价全在 60 美分以上」 | 宣传的打法 | A（原文）/ C（打法描述） |
| [主页回复 2130559264574042573](https://x.com/mash3ry/status/2130559264574042573) | 同上 | 2026-12-09 15:04:47 Asia/Shanghai | https://polymarket.com/zh/@r2d2rs?via=wan | 推荐参数只记利益冲突 | A |
| Data API v2 user-stats <https://data-api.polymarket.com/v2/user-stats?user=0x5152b2e40e8e98d8b6fad95157b37b8acacb200d> | HTTP GET | 2026-12-09 16 时读取 | 市场数 25、成交 38、realized_market_pnl 397,312.13、trade_pnl 418,153.78、fees −20,841.65、taker_rebate 2,319.35、biggest_win 132,478.69、加入 2026-10-28 | 不证明打法 | A |
| Data API v2 positions（status=closed / open） | HTTP GET | 同上 | 17 个结算为 1 的持仓合计 +697,967.96；8 个当前价 0 的持仓合计 −300,655.83 | 同上 | A/B |
| Data API v2 activity | HTTP GET | 同上 | 69 条活动，38 笔 TRADE 全部 BUY；按金额加权平均买入价约 0.5375；约 10.9% 买入金额价格 ≥ 0.60；价格范围 0.16–0.70 | 不证明下单时比赛比分 | A/B |

## 明确没有访问或没有采用的材料

- NFL 各场比赛的逐节比分与下单时间对照。
- 帖子附带的两段视频，未观看。
- 未编造胜率、收益率或回测。
