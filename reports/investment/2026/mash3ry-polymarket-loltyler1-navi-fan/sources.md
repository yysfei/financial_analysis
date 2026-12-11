# 来源：loltyler1 与 NAVI 宣传

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，时间线按 since_id 2131241313840587164（上一轮 newestId）拉取，共 240 条，最早一条 2026-12-11 12:19:16 Asia/Shanghai，最晚一条 16:14:53 Asia/Shanghai，4 页取完，没有缺口。书签 98 条，新增 1 条（2131242387355963611，同时也在本轮时间线内），移除 1 条。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131287535569510796](https://x.com/mash3ry/status/2131287535569510796) | 用户已连接的 X 主页时间线，只读 | 2026-12-11 15:18:40 Asia/Shanghai | 10.1 万、3.1 万、36 美分、62.5 美分 7.5 万、只押 NAVI | 账户真实盈亏 | A |
| 回复 [2131287538811928756](https://x.com/mash3ry/status/2131287538811928756) | 同上 | 2026-12-11 15:18:41 Asia/Shanghai | 钱包主页 https://polymarket.com/zh-hant/@loltyler1?via=wan | — | A |
| gamma-api public-search q=loltyler1 | HTTP GET | 2026-12-11 16 时扫描 | proxyWallet 0x4402dc2e878849a51048636eab59750e9e2dc797 | — | A |
| Data API v2 user-stats | HTTP GET | 统计时间 2026-12-11 16:00:21 Asia/Shanghai | join 2026-11-14 06:46；trade_pnl 38289.23；realized 19249.08；economic_pnl 25295.50；fees -20037.35；trade_count 3609 | 策略标签 | A |
| Data API v2 positions 与 status=CLOSED | HTTP GET | 2026-12-11 16 时扫描 | 开放 6 条、已平仓 348 条；NAVI outcome 腿合计 | 下单时比分 | A/B |
| Data API v2 leaderboard | HTTP GET | 同上 | ALL pnl 19249.08，与 realized 一致 | — | A |

## 明确没有访问或没有采用的材料

- 旧版 Data API v1 返回 410，已改用 v2。
- 比赛进程与下单时点对照。
- 未编造收益率。
