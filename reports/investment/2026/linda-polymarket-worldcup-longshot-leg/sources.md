# 来源

核查日：2026-12-10 Asia/Shanghai（20 时扫描）。只读公开资料，不连接钱包，不下单。

## 原帖

- [@linda6248130564](https://x.com/linda6248130564/status/2130958307905146944)，2026-12-10T09:30:26Z（2026-12-10 17:30:26 Asia/Shanghai）
- 正文要点：「该钱包2025年10月入场，累计完成16790笔交易，总利润1300万美元」「世界杯市场当时给法国夺冠仅1.7%的概率，交易者投入5万美元押注，最后斩获134万美金收益」「这笔交易回报率高达2637%」「但这属于少数人的高光样本，高回报背后伴随极高失败概率」「小概率爆赚不可复制」
- 钱包回复：[2130958310350401869](https://x.com/linda6248130564/status/2130958310350401869)，展开为 https://polymarket.com/@0x2c335066fe58fe9237c3d3dc7b275c2a034a0563-1759935795465?via=k3H86f8 （带推荐参数）
- 邀请回复：[2130958376750469589](https://x.com/linda6248130564/status/2130958376750469589)，Polymarket 官网、永续和 Kreo 跟单机器人推荐链接
- 配图一：账户页截图，Joined Oct 2025，Positions Value $7.7M，Biggest Win $1.9M，Markets Traded 16,790，Total PnL +$13.1M，Total Volume 1.6B，Profit/Loss $13,081,082.04
- 配图二：一人在车内手持成捆现金。与账户无关，不能作为成绩证据

## 核验材料

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| [gamma public-profile](https://gamma-api.polymarket.com/public-profile?address=0x2c335066fe58fe9237c3d3dc7b275c2a034a0563) | 本轮打开 | createdAt 2025-10-08T15:03:15Z，pseudonym Substantial-Service | 交易者身份 |
| [v2 user-stats](https://data-api.polymarket.com/v2/user-stats?user=0x2c335066fe58fe9237c3d3dc7b275c2a034a0563) | 本轮打开 | trades 16,841；biggest_win 1,927,053；realized_pnl 9,391,766；position_pnl 9,556,121；trade_pnl 13,196,746；economic_pnl 12,638,427；volume 1,586,173,336 | 「1300 万」是唯一口径 |
| [v2 user-pnl 全期](https://data-api.polymarket.com/v2/user-pnl?user=0x2c335066fe58fe9237c3d3dc7b275c2a034a0563&interval=all) | 本轮打开，10,262 个小时点 | 月度变化；trade_pnl 最大回撤约 4,319,834（2026-09-28 至 2026-10-22） | 平滑上涨 |
| [v2 已平仓持仓](https://data-api.polymarket.com/v2/positions?user=0x2c335066fe58fe9237c3d3dc7b275c2a034a0563&limit=500&status=closed) | cursor 翻页取完，19,655 条 | 法国夺冠市场 Yes 腿 +1,340,063、No 腿 −1,258,490 | 逐条加总约 2,841 万作为账户成绩 |
| [gamma 事件 world-cup-winner](https://gamma-api.polymarket.com/events?slug=world-cup-winner) | 本轮打开 | 「Will France win the 2026 FIFA World Cup?」closed，outcomePrices ["0", "1"]，umaResolutionStatus resolved，endDate 2026-07-20 | Yes 腿利润来自持有到结算 |

## 复算

- Yes 腿估算成本：0.0166 × 3,060,914 ≈ 50,811 美元。
- 回报率：1,340,063 / 50,811 ≈ 26.37，即约 2637%。
- 两腿合计：1,340,063 − 1,258,490 = 81,573 美元。
- Yes 腿首次进入 2026-06-17 05:42，最后事件 2026-07-21 02:23；No 腿首次进入 2026-07-15 00:27，最后事件 2026-07-15 08:07（北京时间）。

## 未打开

- 法国夺冠市场的逐笔成交，因此不能还原 Yes 腿是在什么价格卖出的
- 视频（本帖配图为图片）

## 交叉链接

- [newbie147 天气盘尾部彩票](../mash3ry-polymarket-newbie147-weather-tail/README.md)
- [comtruise 低于 1¢ 尾部彩票](../linda-polymarket-comtruise-tail-lottery/README.md)
