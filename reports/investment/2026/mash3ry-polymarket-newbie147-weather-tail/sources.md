# 来源

核查日：2026-12-10 Asia/Shanghai（16 时扫描）。只读公开资料，不连接钱包，不下单。

## 原帖

- [@mash3ry](https://x.com/mash3ry/status/2130906873205551608)，2026-12-10T06:06:03Z（2026-12-10 14:06:03 Asia/Shanghai）
- 正文要点：「博主 imnotmiller_eth 晒出的账户实盘，累计赚了 19182 美元」「70-99 美分的“稳妥票”累计亏了 2.8 万美元，反倒是几分钱的低价冷门票赚了 3.1 万」「10 美元押几乎不可能出现的极端气温，最后兑了 9449 美元」「10 美元砸在墨西哥城的极端低温选项上，入场价才 0.3 美分，最终拿回 3571 美元」「14500 多个市场，245 天里有 139 天实现单日盈利，曾创下 187 笔连续命中的战绩，上个月单月还赚了 6100 美元」
- 账户链接：https://polymarket.com/@newbie147?via=wan （带推荐参数）
- 随帖 Polydata 截图：PnL $19,182.26，Dec 9, 2026
- 主页视频封面：newbie147，Joined Feb 2026，Positions Value $7,689.81，Biggest Win $9,439.68，Markets Traded 14,583，Total PnL +$19.3K，Total Volume 2.4M。视频未逐帧观看

## 核验材料

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| Polymarket gamma 公开搜索（newbie147，含资料） | 本轮打开 | 账户存在，proxy wallet `0x73534402899084573c0f0ddc003674eba01cb6c5` | 博主身份 |
| Polymarket Data API v2 榜单（全期） | 本轮打开 | pnl 28,132.27，volume 2,474,714 | 19,182 是唯一口径 |
| Polymarket Data API v2 每日盈亏（全期，日频） | 本轮打开，297 点 | 12-09 08:00 trade_pnl 19,186；12-10 15:00 trade_pnl 17,860、position_pnl 13,192、economic_pnl 13,766、realized_pnl 28,139；11 月 trade_pnl +6,514 | 「187 笔连续命中」 |
| Polymarket Data API v2 活动（cursor 翻页取完） | 72,674 条，2026-02-18 至 12-10 | 两笔展示命中的买卖和兑付；245 个有活动的北京日 | 分档 −2.8 万 / +3.1 万 |
| Polymarket Data API v2 持仓（cursor 翻页取完） | 13,721 条，气温 13,495 条 | 以气温档为主 | 账户盈亏合计（total_pnl 合计为负，受拆分和转换影响） |

## 复算

- 勒克瑙 2026-09-06 31°C Yes：收回 7,949.90 + 1,500.10 = 9,450.00；成本 10.50；净约 +9,439.50。
- 墨西哥城 2026-06-24 21°C Yes：收回 3,570.74 + 1.30 = 3,572.04；成本 10.50；净约 +3,561.54。均价 10.50 / 3,579.2 ≈ 0.29¢。
- 每日 position_pnl 相邻点上升 136 / 296；最长连续上升 9 天。

## 未打开

- 博主 imnotmiller_eth 的原始晒单帖
- 各城市气温档的结算站点与规则
- 视频逐帧内容

## 交叉链接

- [comtruise 低于 1¢ 尾部彩票](../linda-polymarket-comtruise-tail-lottery/README.md)
- [OnlyLuckNoBrain 天气盘](../linda-polymarket-onlylucknobrain-weather/README.md)
