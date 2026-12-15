# 来源与证据边界：mo-money 完整集合

案例报告：[README.md](README.md)。分级规则见 [归档规范](../../../../docs/arbitrage-archive.md)。

研究记录的取证窗口是北京时间 2026-11-20 02:17—02:23。本次归档在同一上海日历日重新打开了官方费率页、结算说明和四笔 Polygon 交易。账户统计接口没有重拉，因此不使用更晚的盈亏或成交量替换 02:00:01 的记录。采集过程中曾保存帖文、统计和浏览器文本，那些原始快照不进入本仓库。

## 帖文与媒体

| 材料 | 链接 | 本次边界 |
| --- | --- | --- |
| 原帖 | [x.com/Twiggynberries/status/2123351737004142760](https://x.com/Twiggynberries/status/2123351737004142760) | 公开读取记录给出 `created_at` = `2026-11-19T09:44:38.000Z`，即北京时间 2026-11-19 17:44:38。完整长文包含 560,370 美元、107,973 次、2,880 万美元交易量、单笔最高 2,719 美元，以及 48¢+49¢ 的例子。帖文自己写明收益数据有待完整交易记录验证。线程续页没有返回实质讨论 |
| 账户链接 | [polymarket.com/@mo-money?via=ace-cq9c](https://polymarket.com/@mo-money?via=ace-cq9c) | 这是带推荐参数的主页，不是裸链上地址。去参数主页为 [polymarket.com/@mo-money](https://polymarket.com/@mo-money) |
| 视频 | [video.twimg.com 的公开 MP4](https://video.twimg.com/amplify_video/2123351594439675904/vid/avc1/720x820/J268Zawt8PNsuEKJ.mp4) | 时长记录为 49.9 秒。复核结论见报告的媒体证据：主要是自定义面板，没有足够完整的可独立验证账本 |
| 预览图 | [pbs.twimg.com 预览图](https://pbs.twimg.com/amplify_video_thumb/2123351594439675904/img/TAs7jijU7qJOJ_DH.jpg) | 预览图含有截断地址。不能据此写成视频中绝无地址 |

## 研究记录中的官方账户字段

下列数字来自该时点的公开接口，本次归档没有重拉。

| 材料 | 链接 | 记录中的字段 |
| --- | --- | --- |
| 公开搜索 | [gamma-api public-search](https://gamma-api.polymarket.com/public-search?q=mo-money&search_profiles=true&limit_per_type=5) | 精确名称 mo-money，pseudonym Amazing-Mail，proxyWallet `0x32ed2e546b187ca15e2841edc82b22c713cf8ec3`。结果中的近似名称未采用 |
| 公开档案 | [gamma-api public-profile](https://gamma-api.polymarket.com/public-profile?address=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3) | 同一名称与 proxy。记录为 takerTier=2、Silver、weightedVolume=173702.631924。`createdAt` 记录为 `2025-08-07T17:56:13.986357Z` |
| 统计 | [data-api v2 user-stats](https://data-api.polymarket.com/v2/user-stats?user=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3) | 记录 timestamp=1795111201，即北京时间 2026-11-20 02:00:01，source_block=97603821。各盈亏与成交量字段见报告，口径不相加。deposits、withdrawals、cashflow_net 为 null |
| 活动抽样 | [data-api v2 activity](https://data-api.polymarket.com/v2/activity?user=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3&limit=20) | 最新 20 项，`has_more=true`。不是全历史 |

主页显示记录为 Total PnL 约 +601.5K、Biggest Win 2719.58、Markets Traded 114,319、Total Volume 32.6M。页面简写不自动当成美元成交额。

## 本次重新打开的链上交易

四笔都属于页面标题 [Bitcoin Up or Down - November 19, 1:15PM-1:20PM ET](https://polygonscan.com/tx/0xe0b7953e1c2c0a107d91599f1d812e62910e99ea04ebc860cb52139f93d7d496) 这一五分钟市场，conditionId 为 `0xe9672a35fc7c41bb10a001f707b076d0beb1d219a9b7d75dad881f5532f95fba`。浏览器顶部动作有时概括的是同一批次里的其他交易者。下表只采用 mo-money 自己的转账和订单事件。

| 标识 | 链接 | 本次读到的 mo-money 流量 | 不采用的页面元素 |
| --- | --- | --- | --- |
| C1 | [0x58a02190…](https://polygonscan.com/tx/0x58a0219048eba8e26446e34c705b4c30c6b26e519e656fba597d1819d2732c45) | 北京时间 2026-11-20 02:15:04。mo-money 付出 240 pUSD，收到互补结果 token 500 份。对应 OrderFilled 里 mo-money 是 maker，fee 为 0 | 顶部动作写的是另一名交易者买入 Up。外层 gas 不记成该账户自付 |
| C2 | [0xb71277a5…](https://polygonscan.com/tx/0xb71277a50268076697ef3516db8d7cc8231dccde243e738b8926044afc183ce0) | 北京时间 2026-11-20 02:15:44。mo-money 付出 5.7936 pUSD，收到同一互补 token 36.21 份 | 顶部动作写的是另一名交易者买入 45 份 Up。批次中的其他费用不记到 mo-money |
| C3 | [0x07e8d427…](https://polygonscan.com/tx/0x07e8d427a187334bbf7f9186829f7409b684cd13b8e93eacb3674d0e2e67cdf8) | 北京时间 2026-11-20 02:18:22。mo-money 收到 536.21 份 Up，付出 498.6753 pUSD，另有 2.4435 pUSD 费用。合计付出 501.1188 pUSD。mo-money 在该笔中是 taker | 外层发送者是 `0x46C47B4C9532AD62bA92Fb849A9270E8474c08A2`，交易费 0.094196561651808504 POL 记在该地址 |
| C4 | [0xe0b7953e…](https://polygonscan.com/tx/0xe0b7953e1c2c0a107d91599f1d812e62910e99ea04ebc860cb52139f93d7d496) | 北京时间 2026-11-20 02:18:46。两枚互补 token 各销毁 536.21 份，mo-money 收到 536.21 USDC.e。抵押品合约是 `0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174` | 转账旁的美元是页面现价换算。外层发送者是 `0xF8C16afDe13F60Fa86554A6e250BfF564A737F8F`，交易费 0.060417081439806919 POL 记在该地址 |

pUSD 合约记录为 `0xc011a7e12a19f7b1f670d46f03b03f3342e82dfb`。它和 USDC.e 不是同一个合约。

## 本次重新打开的规则页

| ID | 链接 | 支持 | 限制 |
| --- | --- | --- | --- |
| D1 | [价格与订单簿](https://docs.polymarket.com/concepts/prices-orderbook) | 研究记录采用的规则：中间价或末笔成交价不是可成交价；CLOB 在链下撮合、链上结算 | 单笔结算的原子性不证明两腿订单同时成功。本次归档没有重读该页全文 |
| D2 | [持仓管理](https://docs.polymarket.com/trading/positions/manage) | 完整集合可以 split、merge、redeem；CTF 与 Protocol V2 路由不同 | 具体市场的抵押品和版本要逐个看 |
| D3 | [Fees](https://docs.polymarket.com/trading/fees) | 本次读到：生效前公式 `fee = C × feeRate × p × (1 − p)`，C 为份数。Crypto 系数 0.07，Weather 0.05，Geopolitics 0。Maker 平台交易费为 0。费用四舍五入到小数点后 5 位，最小收费 0.00001。当前规则维持到 2026-11-20 23:59 UTC | 市场自身参数优先于类别表。Crypto 行的 20% 是 maker rebate 栏目，不是 Silver 的 8% taker 返佣 |
| D4 | [2026 年 11 月费改公告](https://docs.polymarket.com/programs/fee-and-rebate-changes-november-2026) | 本次读到：2026-11-20 23:59 UTC 生效，即北京时间 2026-11-21 07:59。此前旧规则继续有效。BTC 5 分钟和 15 分钟涨跌系数改为 0.05，其他 Crypto 改为 0.01，Weather 改为 0.01，Geopolitics 仍为 0。Silver 档取消；30 日 taker 加权量低于 20 万美元则 taker 返佣为 0；Gold 改为 10% | 新的加权定义去掉类别乘数。研究时点的 weightedVolume 不能直接套进新门槛 |
| D5 | [Taker Rebate Program](https://docs.polymarket.com/programs/taker-rebates) | 本次读到：当前 Silver 为 30 日加权量 20,000 美元档、返佣 8%；Gold 为 18%。返佣向后适用、按日以 pUSD 支付、最低支付额 1 pUSD，规则可改 | 档案上的当前档位不是每一笔历史成交的档位。返佣不保证到账，也不能在未查明口径时再次加进平台 PnL |
| D6 | [Resolution](https://docs.polymarket.com/concepts/resolution) | 本次读到：胜方通常每份赎回 1 美元，负方为 0。UMA 的 Unknown/50-50 情形下每份赎回 0.50 美元。涨跌市场使用 Chainlink TWAP | 不把通用规则未经核对地套到帖文未命名的旧市场 |
| D7 | [钱包活动说明](https://docs.polymarket.com/trading/wallet-activity) | 研究记录采用的字段区分：份数成交量、美元成交量、不同市场数、累计 PnL 不能再求和 | 一次 20 项读取不是全量会计 |
| D8 | [市场详情](https://docs.polymarket.com/market-data/market-details) | condition、market、token、版本和费率需要具体市场 ID | 帖文例子没有给出可复核的市场 ID |
| D9 | [公开搜索接口](https://docs.polymarket.com/api-reference/search/search-markets-events-and-profiles) | 官方搜索参数 | 只采用精确账户名 |
| D10 | [按钱包读取公开档案](https://docs.polymarket.com/api-reference/profiles/get-public-profile-by-wallet-address) | 地址与用户名可以对照 | 不能证明背后的自然人身份 |
| D11 | [活动接口迁移说明](https://docs.polymarket.com/api-reference/core/get-user-activity) | 研究记录写明 v1 已退役，实际使用的是 v2 活动地址 | 文档路径曾有 404，不把失效路径当成数据 |

## 条件算术

Q=100、价格 0.48 与 0.49、两腿都按 taker 计费，是假设例子，不是订单簿快照。公式和结果写在报告里。抽样四笔的脸面差额也只说明可见流量，不是账户总利润。

## 明确没有取得

原帖发布当时的账户快照、税务对话、107,973 的统计单位、全量成交与资金转移、每笔历史费率和 maker 比例、完整库存批次、初始或峰值资本、现金流，以及 pUSD 与 USDC.e 的兑换对账。第三方网站上的旧统计没有当作作者策略或全历史业绩。

## 补充钱包附录的来源

附录钱包 `0xfcda969d818f49fb945b889275405f929221eecc` 与 mo-money 不是同一个地址。读取日 2026-11-20，统计观察时间是北京时间 2026-11-04 08:56:15。原始响应不入库。

| 材料 | 链接 | 边界 |
| --- | --- | --- |
| 原帖 | [CasaVerilla 2123238871290769847](https://x.com/CasaVerilla/status/2123238871290769847) | 自称 BTC 15 分钟、累计超过 48,000 美元、近 30 天 16,000 美元以上。67 秒视频没有逐帧审查 |
| 主页 | [profile](https://polymarket.com/profile/0xfcda969d818f49fb945b889275405f929221eecc) | 名称 `3123123121313`。不证明与 mo-money 同一控制人 |
| 统计 | [v2 user-stats](https://data-api.polymarket.com/v2/user-stats?user=0xfcda969d818f49fb945b889275405f929221eecc) | headline 48,849.52 美元，economic_pnl 34,493.84 美元。两者不相加，也不与 mo-money 相加 |
| 活动 | [最新 100 条](https://data-api.polymarket.com/v2/activity?user=0xfcda969d818f49fb945b889275405f929221eecc&limit=100) | 抽样是 BTC 五分钟盘，不是全历史 |
| 字段说明 | [v2 OpenAPI](https://data-api.polymarket.com/v2/openapi.json) | 口径说明 |
| 费用 | [现行费用](https://docs.polymarket.com/trading/fees)、[费改公告](https://docs.polymarket.com/programs/fee-and-rebate-changes-november-2026) | 48¢+49¢ 的全成本是条件算术，不是 11 月 4 日的逐笔重算 |

## 2026-11-23 追加：@bosona 与再次打开的 @mo-money

下列材料不替换 11-20 的接口快照，也不与 mo-money 或附录钱包的盈亏相加。主页是北京时间 2026-11-23 约 16:16 之后的同一下午打开的。扫描窗口是当日 12:09:08–16:17:04。

| 材料 | 链接 | 本次边界 |
| --- | --- | --- |
| 新帖 | https://x.com/linda6248130564/status/2124738278385758624 | 北京时间 2026-11-23 13:34:15。声称前精算师 5 月辞职、6 个月盈利 50 多万美金、114235 个市场、总成交量 3130 万美金、单笔最高 2799 美金，并承认滑点和成交延迟。职业身份无法核实。不与 Ryan Noel 的跨平台体育套利叙事合并 |
| 带推荐参数的主页 | https://polymarket.com/@bosona?via=k3H86f8 | 推荐参数 `via=k3H86f8` 只记为利益冲突。同一作者其他帖另有 https://gmgn.ai/r/tx168 。不证明佣金到账 |
| 本次打开的 @bosona | https://polymarket.com/@bosona | Joined May 2026；Positions Value $400.48；Biggest Win $2,799.93；Markets Traded 116,148；Total PnL +$514.9K；Total Volume 32.4M。公开持仓快照以 BTC、ETH 等短时涨跌盘为主，可见单边。不能证明每一笔都是同时锁定的完整集合 |
| 同日再次打开的 @mo-money | https://polymarket.com/@mo-money | Joined Aug 2025；Positions Value $786.67；Biggest Win $2,719.58；Markets Traded 116,059；Total PnL +$618.4K；Total Volume 33.6M。已归档代理地址仍是 `0x32ed2e546b187ca15e2841edc82b22c713cf8ec3`。同一「Bitcoin Up or Down - November 23, 3:15AM-3:20AM ET」同时有 Down 752.1 份（约 76.1¢）和 Up 321.8 份（约 7.4¢），份数不对齐 |
| Blacklight | https://blacklight.observer/pm/bosona | 等级 C。地址 `0xc2ad03f79ca3f3c17d8c7de2612ce0c89b7d40ed` 来自该页，不是官方主页上直接读到的 0x。称 style MERGE-MM，Lifetime P&L $512k，Volume $32.5M，edge 1.58%，66% 的市场两侧都持有，当前持仓 100% 来自公开 feed 未显示的成交。不是链上逐笔复原。与官方 +$514.9K 接近但不同 |

未在本轮取得：bosona 的全历史成交、队列位置的原始数据、精算师从业记录，以及 mo-money 新持仓之外的完整库存批次。不把 76.1¢ 与 7.4¢ 相加。


## 2026-11-24 交叉：@goodfallen 被宣传为 YES+NO 套利 Bot

本段不替换 11-20 或 11-23 的接口快照，也不与 mo-money、bosona 或附录钱包的盈亏相加。详细核验在 [五分钟 BTC 来源](../polymarket-5m-btc-microstructure/sources.md) 的 2026-11-24 附录。

| 材料 | 链接 | 本次边界 |
| --- | --- | --- |
| 所谓套利 Bot 帖 | https://x.com/linda6248130564/status/2125162911966589141 | 2026-11-24 17:41:36 Asia/Shanghai。累计超 273,000 美元，近 30 天 74,000+。宣传为 YES+NO 套利 Bot |
| 同一地址的五分钟帖 | https://x.com/linda6248130564/status/2125158782393369054 | 同一账户被写成只做 BTC 5 分钟 |
| 带推荐参数的地址页 | https://polymarket.com/ja/profile/0x0ca4e9d27ff826a109ecbf74754fb66b93f277a6?via=k3H86f8 | 打开后页面展示的就是 GoodFallen。`via=k3H86f8` 只记利益冲突 |
| 官方英文页 | https://polymarket.com/@goodfallen | Joined Jul 2026；Total PnL +$280.5K；可见五分钟涨跌及同一市场双边库存。完整字段见五分钟报告，不在本目录复写成第二份总盈亏 |

不要把该地址写成 mo-money 或 bosona 的新样本。

## 2026-12-07 16 时交叉

- https://x.com/linda6248130564/status/2129848993677226422
- 专篇：../linda-polymarket-0x0dbd-updown-completeset-claim/README.md


## 2026-12-10 20 时扫描补充：@bosona 的「10–30 美分低价反转」

本段只记录本轮新帖和重新读取的官方接口，不替换上文快照，收益不与 mo-money 相加。

| 材料 | 链接 | 本次边界 |
| --- | --- | --- |
| 低价反转帖 | https://x.com/linda6248130564/status/2130963594812772662 | 2026-12-10 17:51:27 Asia/Shanghai。「专门埋伏 10–30 美分的低价合约，赌行情反转」「高价合约反而亏钱」「最大回撤只有 8400 美元」。配图：+$557,730，94,864 次盈利 vs 89,001 次亏损 = 51.6%，盈利天数 161 / 190，5 分钟 +$317.6K，15 分钟 +$109.7K |
| 钱包回复 | https://x.com/linda6248130564/status/2130963597287477681 | 展开为 https://polymarket.com/ja/@bosona?via=k3H86f8 |
| 概率论老师帖 | https://x.com/linda6248130564/status/2130976357375197649 | 2026-12-10 18:42:09 Asia/Shanghai。同一账户又写成「YES + NO 总价小于 1 美元，就双边买入」。与 17:51 的盈利来源说法冲突 |
| 地址 | `0xc2ad03f79ca3f3c17d8c7de2612ce0c89b7d40ed` | 沿用 2026-11-23 记录的 @bosona 地址 |
| 全期曲线 | https://data-api.polymarket.com/v2/user-pnl?user=0xc2ad03f79ca3f3c17d8c7de2612ce0c89b7d40ed&interval=all | 2026-12-10 20:00 点：realized_pnl 509,634；position_pnl 509,916；trade_pnl 567,198；economic_pnl 587,512；maker_rebate 63,674；fees_paid −57,282；volume 37,849,155 |
| 已平仓持仓 | https://data-api.polymarket.com/v2/positions?user=0xc2ad03f79ca3f3c17d8c7de2612ce0c89b7d40ed&limit=500&status=closed | 185,387 条，125,012 个条件，其中 60,375 个同时有两个结果。正已实现 95,512、负 89,774 |

分档复算（只持有一边的市场，按该结果均价）：0–0.1 约 −2.0 万；0.1–0.2 约 −7.7 万；0.2–0.3 约 −8.8 万；0.5 以上为正。均价低于 0.30 的腿：两边都有持仓的市场约 +123.7 万，只持有一边的市场约 −18.5 万。

三个展示腿及另一条腿：

- Bitcoin Up or Down - October 10, 11:45AM-12:00PM ET：Up 0.226，+2,428.02；Down 0.6174，−1,325.40
- Bitcoin Up or Down - August 13, 8:15PM-8:20PM ET：Down 0.2426，+2,051.05；Up 0.3993，−102.33
- Bitcoin Up or Down - September 26, 3:20AM-3:25AM ET：Up 0.1994，+2,013.51；Down 0.2307，−208.69


## 2026-12-14 16 时扫描补充：@mo-money 的「高频小单、3–30 美分」

本段只记录本轮新帖和重新读取的官方接口，不替换上文快照。

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，以 since_id 2132328087371325520（上一轮 newestId）读取主页时间线，共 305 条，5 页（99+99+96+11+0）取完，最早一条 2026-12-14 12:14，最晚一条 2026-12-14 16:15 Asia/Shanghai，没有缺口。书签 95 条，新增 6 条、不再出现 6 条。

| 材料 | 链接 | 本次边界 |
| --- | --- | --- |
| 高频小单帖 | https://x.com/linda6248130564/status/2132384427829571683 | 2026-12-14 15:57 Asia/Shanghai。「3‑30美分买入被低估的合约」「赚68.64万美金」 |
| 主页回复 | https://x.com/linda6248130564/status/2132384431071801711 | 展开为 https://polymarket.com/ja/@mo-money?via=k3H86f8 |
| 推广回复 | https://x.com/linda6248130564/status/2132384433672184194 | 注册入口、跟单机器人、交流群，带推荐参数 |
| 账户统计 | https://data-api.polymarket.com/v2/user-stats?user=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3 | trade_pnl 689,958.60；realized_market_pnl 624,769.02；economic_pnl 705,838.46 |
| 已平仓持仓 | https://data-api.polymarket.com/v2/positions?user=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3&status=closed&limit=500 | 188,187 条腿，126,446 个市场，61,741 个两边都有持仓 |
| 近期活动 | https://data-api.polymarket.com/v2/activity?user=0x32ed2e546b187ca15e2841edc82b22c713cf8ec3&limit=500 | 最近 500 条，2026-12-14 10:53 至 16:33 Asia/Shanghai |

分档复算：均价 0.03–0.30 的腿 60,819 条，合计约 +694,577 美元；两边都有持仓的市场约 +890,007；只持有一边的市场约 −195,430，盈利腿占 12.1%。


## 2026-12-15 20 时补充来源

| 来源 | 访问方式 | 时间 | 用到的内容 |
| --- | --- | --- | --- |
| [@linda6248130564 2132779819318509664](https://x.com/linda6248130564/status/2132779819318509664) | 用户已连接 X 主页时间线，只读 | 2026-12-15 18:08:28 Asia/Shanghai | 6 个代理、朴素贝叶斯、累计 32.7 万美元、一小时循环 324 次、单笔平均 10.51 美元 |
| 回复 [2132779822061633733](https://x.com/linda6248130564/status/2132779822061633733) | 同上 | 2026-12-15 18:08:29 Asia/Shanghai | 账户链接 @CrouchPredictions，带 via=k3H86f8 |
| https://data-api.polymarket.com/v2/user-stats?user=0x21f4c1a1be34a39a7bc20985df4b7e5a39fb691d | HTTP GET | 2026-12-15 约 20:20 Asia/Shanghai | trade_pnl 235,728.60；realized_market_pnl 58,103.11；maker_rebate 131,216.60；taker_rebate 73,462.31；fees_paid −177,656.19；economic_pnl 271,384.66 |
| https://data-api.polymarket.com/v2/activity?user=0x21f4c1a1be34a39a7bc20985df4b7e5a39fb691d&limit=500&type=TRADE | HTTP GET | 覆盖 2026-12-07 09:01 至 12-11 09:36 Asia/Shanghai | 500 笔全部 BUY、全部 Bitcoin；9 个市场，7 个两边都买 |
