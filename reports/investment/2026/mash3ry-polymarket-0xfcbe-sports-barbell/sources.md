# 来源：mash3ry 所称 0xfcbe「零败绩体育套利机器人」

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-12 08:16 Asia/Shanghai（newestId 2131543712190837060）。
- 本轮时间线按 since_id 2131543712190837060 拉取，共 219 条，4 页取完，最早一条 2026-12-12 08:18，最晚一条 12:09 Asia/Shanghai，没有缺口。
- 书签 98 条，没有新增或移除。
- 去重：仓库 latest-reports 本地分支没有 0xfcbe3a79a2d0427f33e529c37413cff422c80c7a 或这两条帖子的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131569977992106294](https://x.com/mash3ry/status/2131569977992106294) | 用户已连接的 X 主页时间线，只读 | 2026-12-12 10:01 Asia/Shanghai | 「一周」「20296 美元」「86 个市场」「胜率 100%」「2 美分」「26 美元」「1275 美元」「96 美分」「2500 美元」「基本盘」 | 成交机制、是否命中 | A（文字）/ C（打法描述） |
| [@mash3ry 2131569981905322157](https://x.com/mash3ry/status/2131569981905322157) | 同上 | 2026-12-12 10:01 Asia/Shanghai | 钱包主页链接 https://polymarket.com/zh-hant/profile/0xfcbe3a79a2d0427f33e529c37413cff422c80c7a?via=wan | — | A |
| Data API v2 user-stats | HTTP GET | 统计观察时间 2026-12-12 11:00:37 Asia/Shanghai | trades 104；trade_count 208；trade_pnl 23,452.52；realized_market_pnl 22,177.41；fees −1,264.61；economic_pnl 22,187.91；biggest_win 1,249.66 | 发帖当时的快照 | A |
| Data API v2 activity（208 条） | HTTP GET，分页取完 | 2026-12-12 12 时扫描 | 104 买 104 卖；时间 2026-12-05 05:48 至 12-12 05:00；让分盘买入价 0.02/0.06、卖出价 0.89–0.98；精确比分 NO 买入 0.95、卖出 0.99；持有间隔 | 对手方、盘口 | A/B |
| Data API v2 positions?status=closed（103 条） | HTTP GET | 同上 | 103 条盈利、0 条亏损，合计 22,170.70；让分 15 条 +18,162.03；精确比分 88 条 +4,008.68 | — | A/B |
| Data API v2 positions 默认（1 条） | HTTP GET | 同上 | 未平仓 Leganés 精确比分 NO，剩余 1,000 份，均价 0.95 | — | A |
| Gamma API markets（slug 查询） | HTTP GET | 同上 | Seahawks 盘开赛 2026-12-19 22:00 UTC、当前价 0.5/0.5；Texans 盘开赛 2026-12-13 18:00 UTC；Páfos 精确比分盘开赛 2026-12-17 20:00 UTC、NO 当前 0.76 | 成交当时的盘口 | A |

## 明确没有访问或没有采用的材料

- 帖子附带的视频和图片，未观看。
- 每笔成交的对手方地址、历史盘口深度。
- 未编造胜率以外的收益率或回测。
