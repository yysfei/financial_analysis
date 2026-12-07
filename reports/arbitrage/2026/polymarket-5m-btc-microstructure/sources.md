# C5 来源与复核方法

研究读取时间：2026-11-20 10:41–10:44，北京时间。帖文正文来自该时段的公开读取，原始缓存不进入本仓库。全部为公开只读页面，没有认证账户或私钥。案例报告：[README.md](README.md)。

## 官方规则/接口

- [现行 Fees](https://docs.polymarket.com/trading/fees)：Crypto k=.07，maker0，费用5位小数。
- [费改公告](https://docs.polymarket.com/programs/fee-and-rebate-changes-november-2026.md)：北京时间2026-11-21 07:59生效，BTC5m/15m k=.05。
- [现行 Taker Rebates](https://docs.polymarket.com/programs/taker-rebates.md)：Bronze/Silver/Gold/Platinum/Diamond/Obsidian返费3/8/18/32/44/50%，对应30日加权量2k/20k/200k/1m/4m/10m；旧Crypto权重2.3；一次性升级奖金不能年化。
- 新制：<200k无taker返费；Gold10%、Platinum25%、Diamond40%、Obsidian50%、Onyx60%，阈值200k/1m/4m/10m/75m，移除类别倍数和升级奖金；同交易额可能降档。maker由每日池改30日加权量档：<200k无，200k/1m/4m/10m以上为3/7/10/15%，不是给成交额返这些比例。
- [Wallet Activity](https://docs.polymarket.com/trading/wallet-activity.md)、[Public Analytics](https://docs.polymarket.com/market-data/public-analytics)、[v2 OpenAPI](https://data-api.polymarket.com/v2/openapi.json)。`trades`、`trade_count` 和 PnL 的解释以这份 OpenAPI 为准。
- [抽查的 BTC 五分钟市场](https://gamma-api.polymarket.com/markets/slug/btc-updown-5m-1795142400)；[市场指定的 Chainlink 流](https://data.chain.link/streams/btc-usd-twap-60s-streams)。本次只核对市场写出的 URL，没有订阅或测量实时流。

## 原帖（证据为缓存正文，不代表宣传已核实）

- [AKKY 2123283773923930189](https://x.com/AKKY33157665/status/2123283773923930189)
- [Kim 2123327573337764341](https://x.com/KimSun78012382/status/2123327573337764341)
- [linda 2123265104674439213](https://x.com/linda6248130564/status/2123265104674439213)
- [crbpite8 2123249539465335203](https://x.com/crbpite8/status/2123249539465335203)
- 引用背景：[2123255265977913349](https://x.com/i/status/2123255265977913349) 提到 GoodFallen，[2123310249746759891](https://x.com/i/status/2123310249746759891) 提到 0x50f7。更深的无关 meme 链没有继续追。

## 钱包及本地原始证据

| 昵称 | Profile | 完整钱包 | 统计 | 最近 100 条活动 |
| --- | --- | --- | --- | --- |
| viniangusso | [@viniangusso](https://polymarket.com/@viniangusso) | `0x03b4c58b1bb31007cb97e2c8f2216d33c805d29c` | [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0x03b4c58b1bb31007cb97e2c8f2216d33c805d29c) | [activity](https://data-api.polymarket.com/v2/activity?user=0x03b4c58b1bb31007cb97e2c8f2216d33c805d29c&limit=100) |
| gangwarharshit | [@gangwarharshit](https://polymarket.com/@gangwarharshit) | `0xaad03b403c831d0a8b484abe59ac25188b49f61d` | [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0xaad03b403c831d0a8b484abe59ac25188b49f61d) | [activity](https://data-api.polymarket.com/v2/activity?user=0xaad03b403c831d0a8b484abe59ac25188b49f61d&limit=100) |
| GoodFallen | [@goodfallen](https://polymarket.com/@goodfallen) | `0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6` | [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6) | [activity](https://data-api.polymarket.com/v2/activity?user=0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6&limit=100) |
| 0x50f7 | [@0x50f7](https://polymarket.com/@0x50f7) | `0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9` | [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9) | [activity](https://data-api.polymarket.com/v2/activity?user=0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9&limit=100) |

网页把昵称映射到 proxyWallet。统计和活动使用下面两个公开接口，读取结果不另存进本仓库：

```
GET https://data-api.polymarket.com/v2/user-stats?user=<wallet>
GET https://data-api.polymarket.com/v2/activity?user=<wallet>&limit=100
```

`economic_pnl = position_pnl + wallet_income`；`fees_paid`是退款减charges披露，**不是再扣一次**；页面headline `trade_pnl`为兼容序列，不能当经济净收益。所有统计需要保留`all_time_pnl.timestamp`，不默认本次抓取时刻。

四段演示视频的时长记录约为 38.6 秒、18.8 秒、35 秒和 56 秒。本次只看预览或没有逐帧审查，视频文件不入库。画面不能替代交易和订单日志。报告里的主要结论不依赖视频。

## 2026-11-22 补充：@irongiantXBT / 0x76eca410…

研究读取约 2026-11-22 00:13–04:40 Asia/Shanghai。钱包公开数据读取时点约 2026-11-22 04:20–04:30 Asia/Shanghai。只读公开接口和公开帖文，未连接钱包、未下单。金额、持仓分类和活动计数见 [README.md](README.md) 第 3.4 节。不要把不同口径的盈亏加总成一个「真实总收益」，也不要把排行榜 `pnl` 解释成已隔离的最近 27 天收益。

### 帖文与视频

- 原帖：https://x.com/irongiantXBT/status/2124204194177356049 （2026-11-21 18:12:00 UTC）
- 回复中的钱包链接：https://x.com/irongiantXBT/status/2124208217123434690 ，指向 https://polymarket.com/profile/0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
- 引用的长文帖：https://x.com/irongiantXBT/status/2122662343306059780 ，文章标题为 “Your Grok Bot Is Burning Money - Harness Fixes It”。正文是 Grok Bot / jev / harness 搭法，不是 5 分钟交易说明书；实体解析里该文章 URL 曾返回 404，但帖子对象里仍带有文章正文。
- 视频：主帖所附 24.04 秒视频，本轮已下载并观看。预渲染动画，界面写明 PAPER，损益保持 +$0。视频文件不入库。画面中没有钱包地址，也没有 5,340 或 12,640。

### 公开接口

- https://polymarket.com/profile/0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
- https://data-api.polymarket.com/v2/positions?user=0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
- https://data-api.polymarket.com/v2/activity?user=0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
- https://data-api.polymarket.com/v2/value?user=0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
- https://data-api.polymarket.com/v2/leaderboard?user=0x76eca4109d0dfe8649d5e3861dfccac67ae7d630&window=all
- Gamma 公共资料读取于本次扫描（`public-profile` 一类公开接口，创建时间 2026-05-30）

读取结果不另存进本仓库。活动翻页触及 40 页 / 4000 条上限，因此 TRADE 3812 不是全历史成交笔数。

## 2026-11-23 附录：late-to-tomorrow

- 主帖：https://x.com/linda6248130564/status/2124803436688679069 （2026-11-23 17:53:10 Asia/Shanghai）
- 跟帖：https://x.com/linda6248130564/status/2124803440090264024 （2026-11-23 17:53:11 Asia/Shanghai）
- 官方个人页（无推荐参数，账户身份以该页为准）：https://polymarket.com/@late-to-tomorrow
- 原帖中的推荐链接：https://polymarket.com/zh/@late-to-tomorrow?via=k3H86f8 。`via=k3H86f8` 只是推荐跟踪，不改变账户身份。
- 本轮记下的官方页字段：Joined Feb 2026；Total PnL +$199.1K；Total Volume 9.4M；Markets Traded 19,216。Positions Value 与 Biggest Win 的对应关系未核对，不写成精确当前持仓或单笔最大盈利。原帖视频未逐帧核验。


## 2026-11-24 附录：std0 / goodfallen / 截断地址页

研究读取窗口：2026-11-24 16:12–20:08 Asia/Shanghai。只读公开页面和原帖，未连接钱包、未下单。金额以各官方个人页当时可见字段为准，三个账户不相加。推荐参数 `via=k3H86f8` 只记为利益冲突，不改变账户身份。

### 帖文

- @std0 故事帖：https://x.com/linda6248130564/status/2125146269576528361 （2026-11-24 16:35:28 Asia/Shanghai）
- 钱包回复：https://x.com/linda6248130564/status/2125146271833116784 ，指向 https://polymarket.com/zh/@std0?via=k3H86f8
- @goodfallen 五分钟帖：https://x.com/linda6248130564/status/2125158782393369054 （2026-11-24 17:25:11 Asia/Shanghai），指向 https://polymarket.com/zh/@goodfallen?via=k3H86f8
- 同一地址的「YES+NO 套利 Bot」帖：https://x.com/linda6248130564/status/2125162911966589141 （2026-11-24 17:41:36 Asia/Shanghai），指向 https://polymarket.com/ja/profile/0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6?via=k3H86f8
- 第三个高频 Bot 帖：https://x.com/linda6248130564/status/2125167512971259916 （2026-11-24 17:59:53 Asia/Shanghai）

### 本轮打开的官方页（A）

- https://polymarket.com/@std0 与其中文页：Joined Mar 2026；Total PnL +$206.7K；Total Volume 37.2M；Markets Traded 87,183；Biggest Win $391.80；Positions Value $0.00。可见已结算样本几乎全是 5 分钟 Bitcoin Up or Down，且可见条目多为 −100%。
- https://polymarket.com/@goodfallen 与 https://polymarket.com/ja/profile/0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6 ：页面展示即为 GoodFallen。Joined Jul 2026；Total PnL +$280.5K；Total Volume 17.5M；Markets Traded 32,690；Biggest Win $648.02。持仓价值可见约 867.48 美元；另有一处 1,752.59 更像周期盈亏展示，字段可能错位，不写成第二份总盈亏。可见同一市场 Bitcoin Up or Down - November 24, 7:10AM-7:15AM ET 同时有 Down 709.0 份额（展示约 +50.82%）和 Up 329.4 份额（展示约 −81.15%）。
- 第三个账户的回复地址被接口截断为 `0x04283f2fef49d70d8c55ab240450d17a65bf85b`（39 个十六进制字符）。本轮打开 https://polymarket.com/@0x04283f2fef49d70d8c55ab240450d17a65bf85b ，页面显示校验地址 `0x04283f2Fef49d70D8C55ab240450D17A65bF85b`。不补造缺失字符。Joined Mar 2026；Total PnL +$323.8K；Total Volume 45.3M；Markets Traded 39,156。Positions Value / Biggest Win / Profit/Loss 在抓取里出现过错位（3,506.07 与 0.00），不写成已确认的最大单笔或当前持仓。可见已结算样本包括 5 分钟及部分 15 分钟的 XRP / Solana / Ethereum Up or Down。

`0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6` / GoodFallen 已出现在上文 2026-11-20 的钱包表中。本轮是同一地址的新宣传核验，不是新账户。

### 由宣传数字做的算术（B）与未核项

- 3,700 × 48.1 = 177,970，与宣传的 177,981 同一量级。这只核验百分比算术，不证明起始本金。
- 若采用作者数字，10.26 笔/分钟 × 60 = 615.6 笔/小时。该频率未在汇总页核对。
- 未在官方页核对：上海交大身份、起始本金、@std0 的 150 笔/小时和 52% 胜率、@goodfallen 的 7–10 月分月盈利和最大回撤 4,400、第三账户的 10.26 笔/分钟与单笔 14 美元，以及截断地址缺失的那一位字符。


## 2026-12-01 16 时扫描补充来源

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| [时间线原帖 @mash3ry](https://x.com/mash3ry/status/2127646987277439465) 及其引用的 PolyCop_BOT 说明帖 | 2026-12-01 已读全文 | 将「极端行情下买一侧地板价、凑成完整集合」的宣传和跟单机器人引入时间线 | 本轮未打开钱包公共页，不能把 53 万美元或三笔举例写成已验证成绩；跟单步骤不是本笔记的操作说明 |


## 2026-12-02 20 时扫描补充来源

- https://x.com/linda6248130564/status/2128051930589192424
- 跟帖：https://x.com/linda6248130564/status/2128051933365895264
- 再次读取：https://data-api.polymarket.com/v2/user-stats?user=0x03b4c58b1bb31007cb97e2c8f2216d33c805d29c
- 相邻但不合并：[stepahead 完整集合宣传](../mash3ry-polymarket-stepahead-complete-set/README.md)

## 2026-12-07 16 时

- GoodFallen 新宣传：https://x.com/linda6248130564/status/2129827905513599376
- 账户页：https://polymarket.com/zh/@goodfallen?via=k3H86f8
- hqb.prediction 新宣传：https://x.com/linda6248130564/status/2129812249929994444
- 钱包页：https://polymarket.com/zh-hant/profile/0x76eca4109d0dfe8649d5e3861dfccac67ae7d630?via=k3H86f8
- user-stats / value / positions / activity for 0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6 and 0x76eca4109d0dfe8649d5e3861dfccac67ae7d630
