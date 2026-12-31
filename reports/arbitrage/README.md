# 套利研究索引

这里归档人工撰写的历史套利研究。目录规则在 [docs/arbitrage-archive.md](../../docs/arbitrage-archive.md)，新报告从 [templates/arbitrage-report.md](../../templates/arbitrage-report.md) 复制。

没有程序读取链上数据，也没有程序向本目录自动添加文件。表中每一行都对应一次人工归档。

## 最新报告（按时间倒序）

这一节按写入或最近一次实质更新的 Asia/Shanghai 日期排列。下面的分类表仍按案例发生时间排列，两套顺序不要混用。

| 更新日期 | 一句话结论 | 报告 |
| --- | --- | --- |
| 2027-01-01 | 一手审计 Polymarket Data API v2 核验 @linie_oo / @linda6248130564 宣传的板球“双向套利”账户 @midwicket72（0xa4b7…6008）：12-31 Adelaide Strikers vs Melbourne Stars 单场确以 $123,220.09 成本赎回 $218,975.50（净赚 +$95,755.41），但时间戳暴露其为先单边重仓冷门、间隔 25 分 37 秒反转后再买对家锁利的滚球分腿交易（非静态无风险套利）；且全周期实时净利实为 +$143,170.12（非宣称 +$233K）、总成交 $38.61M（净利率仅 0.371%），单场即占总净利 66.9%，带 Polymarket/KreoPolyBot 返佣，严禁盲目跟单 | [Polymarket 板球“双向套利”账户 @midwicket72 一手链上 API 审计（@linie_oo / @linda6248130564）](2027/linie-linda-midwicket72-polymarket-cricket-two-sided-arb/README.md) |
| 2027-01-01 | **更新（公开 GitHub 证据仓 100 笔强平 CSV 独立核验）**：@chenxiemin 发布「二问 Gate」并开源 `chenxavir/gate-ace-rollback` API v4 明细，实测汇总 39 笔强平单/100 笔成交显示账面结算亏损 -67,785.38 USDT，而按实际成交价重算仅亏 -50,549.86 USDT，差额 -17,235.52 USDT（占总亏 25.4%）源于标记价（0.0674）触发、破产价（0.0778）结算且成交盈余划入保险基金；结合 Gate 2026-11-23 单边回滚现货公告，警示套利者绝不可依赖 CEX 强平引擎兜底 | [Gate.io ACE 跨链桥事故中的现货单边回滚与永续合约指数强平案例（$67,939 USDT 亏损核验）](2026/chenxiemin-gate-ace-spot-rollback-perp-liquidation-audit/README.md) |
| 2026-12-31 | Polymarket Data API v2 实测审计 @mash3ry（全附 `?via=wan` 返佣）推介的 6 个「月赚 60 万美元涨跌总价 <$1 套利」账号：历史累计净利 +$246.4 万（成交 $4.51 亿，净利率 0.547%）属实，但「月赚 60 万」彻底失真——截至 2026-12-31 有 5/6 账号已停跑（近 30 天 PnL 为零），唯一活跃的 `Sharky6999` 近 30 天仅赚 +$4,723.40（不足宣称 0.8%，且主做 95.4¢ 临期尾险盘而非双边 <$1 套利） | [Polymarket 6 账号「月赚 60 万美元涨跌总价 <$1 套利」链上核验审计（@mash3ry）](2026/mash3ry-polymarket-6-wallets-pair-cost-audit/README.md) |
| 2026-12-26 | **更新**（《风控篇（二）》）：@chenxiemin 补充独立风控取数、593 个交易对分散、流动性分档限额和 6 类电话告警；仍未给出阈值，且自述未躲开 Gate 回滚 | [CEX 加密套利选所风控框架（含风控实战更新）](2026/chenxiemin-cex-arb-venue-selection/README.md) |
| 2026-12-26 | @mash3ry 转述 / @xmayeth（spreadmap.io 创始人，强利益冲突）Sportsbook × Polymarket 跨平台体育套利核验：Polymarket 体育 5% Taker 费率与 $k_{\min}$ 公式成立，但「日赚 $400」资金周转门槛高，且离岸加密博彩平台限额/冻资与跨平台结算规则错配风险突出 | [Sportsbook × Polymarket 跨平台体育套利核验](2026/xmayeth-mash3ry-polymarket-sportsbook-arb-spreadmap/README.md) |
| 2026-12-26 | **更新**（系列续篇《风控篇》）：@chenxiemin 补充单所归零可承受上限、止损防掀桌与肥尾反重仓三条套利风控红线 | [CEX 加密套利选所风控框架与六大子系统评估（含风控篇更新）](2026/chenxiemin-cex-arb-venue-selection/README.md) |
| 2026-12-25 | @linda6248130564 推介 Polymarket 双向成对挂单套利钱包 `@thesidehustle`（`0x80eff2fa…`）：实测 ALL PnL +$65,363 比宣称 $92,564 低 29.4%，$16.03M 成交下净边际仅 0.41%，严禁使用跟单 Bot | [@thesidehustle 双向挂单套利审计](2026/linda-polymarket-thesidehustle-complete-set-audit/README.md) |
| 2026-12-21 | 更新（系列续篇《策略篇》）：@chenxiemin 补充 CEX 套利与做市利润本质——资金费率套利等同“卖保险”（平时收保费、极端行情赔尾部），做市仅靠速度或库存风险盈利，扣费后属负和博弈；核验其推荐的 1Token《Crypto Funds 101：资金费率套利》与 Hummingbot 公开资料属实，进一步印证“策略代码可抄、风控边界不可抄” | [CEX 加密套利选所风控框架与六大子系统评估（含策略篇更新）](2026/chenxiemin-cex-arb-venue-selection/README.md) |
| 2026-12-21 | 新书签：@Pengran1217「格鲁吉亚 Bank of Georgia + 哈萨克斯坦 + Wise 跨境 USDT 套利」核验：OECD 2025 评审证实格鲁吉亚 CRS 框架已落地（非“还差 3–5 年”）、NBK 2026-12 USD/KZT 约 464–470（470 KZT 仅 ~0.6% 毛利），且路径涉及“隔离黑米”、发展人头、无限开 Wise 与对俄渠道，属严重反洗钱与制裁刑事红线，明确负面、禁止执行 | [Pengran1217 格鲁吉亚/哈萨克斯坦/Wise 跨境 USDT 套利高危合规核验](2026/pengran1217-georgia-kazakhstan-wise-usdt-otc/README.md) |
| 2026-12-20 | chenxiemin 分享 CEX 套利两年选所风控框架与六大子系统（行情→交易→策略→风控→对账→报警）：强调信誉赔付、插针/回滚/爆仓规则执行、深度价差、费率借币与 API 稳定性五项硬指标，并分享退出 Gate 套利的一线经验（未附事故工单）；具高实战风控价值，生产级系统宜确定性自动化但须人工把关选所与极端熔断 | [CEX 加密套利选所风控框架与六大子系统评估](2026/chenxiemin-cex-arb-venue-selection/README.md) |
| 2026-12-19 | mash3ry / xmayeth 宣称 Polymarket ATP 挑战赛网球退赛套利「日均 $2,300、4 个月 38 笔 100% 胜率」：独赢盘赛中退赛判晋级方胜出属实，但未披露钱包地址且 38 笔×$5,800 与日均 $2,300 存在显著口径矛盾，3 秒窗口依赖违规 Courtsiding 或机构级 B2B 源，普通人/常规 Bot 不可执行 | [Polymarket ATP 挑战赛网球退赛延迟套利核验](2026/mash3ry-polymarket-atp-challenger-tennis-retirement/README.md) |
| 2026-12-16 | 更新：mash3ry 把 stepahead 改写成「AI 把下单延迟压到 2 毫秒」的速度套利；近 14 个日变化在 −485 到 +1,872 美元之间、4 天为负，近 7 天约 2,143 美元；近期约一半市场只买一边，结论不变 | [stepahead 速度套利说法（更新）](2026/mash3ry-polymarket-stepahead-complete-set/README.md) |
| 2026-12-15 | mash3ry「不用猜涨跌也能赚钱」BTC 短盘机器人 81,437 美元：钱包 0x18c18e 市场盈亏约 84,306 可对；近期先拆分再双边卖出，卖出数量不等、剩余持有到结算，另有约 4.53 万挂单返佣；不是锁定套利 | [mash3ry 拆分后双边卖出](2026/mash3ry-polymarket-0x18c18e-split-sell-both-sides/README.md) |
| 2026-12-15 | 更新：linda 把 @crouchpredictions 写成 6 个代理 AI 量化、累计 32.7 万美元；市场盈亏约 5.81 万、返佣约 20.47 万，规则未公开，结论不变 | [完整集合价差研究（更新）](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-12-15 | linda 所称 arbd 无人值守套利机器人「超 25 万美金」：账户经济盈亏约 32.96 万美元，其中约 9.1 万是返佣等；最近样本 426 个市场仅 166 个两边都买，两边市场合计约 −241 美元；不是已验证锁定套利 | [arbd 双边价差机器人](2026/linda-polymarket-arbd-updown-completeset/README.md) |
| 2026-12-14 | 更新：linda 把 @mo-money 写成「高频小单、3–30 美分买被低估合约、赚 68.64 万美金」：trade_pnl 689,958.60 美元量级接近；均价 3–30 美分的腿合计约 +69.5 万，但只持有一边的 3–30 美分市场合计约 −19.5 万，低价腿盈利集中在两边都有持仓的市场；近期样本买入金额仅约 11.4% 低于 0.30 | [Polymarket 完整集合：mo-money 收益故事](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-12-13 | linda 称 Polymarket「高频套利机器人」拆分 5000U 后分批卖出、30 天赚 48,500 美元：钱包 sharpe-shooter 的拆分、卖出、赎回流程可对，7,859 个 BTC 5 分钟盘合计 52,117 美元；但 3,258 个市场亏损，单轮最差约 −752，剩余库存承担结算方向，是库存做市式交易，不是锁定套利 | [sharpe-shooter 的拆分后卖出](2026/linda-polymarket-sharpe-shooter-split-sell/README.md) |
| 2026-12-11 | linda 把「Grok Bot 第一笔一万美元、23 天 10,774 美元」的旧口径挂到 PredictionsPerps 钱包 0xb55f…：该钱包 realized_market_pnl 约 −4.34 万美元，经济盈亏约 57.0 万主要来自返佣；最近成交是多币种短周期涨跌盘，2,416/3,669 个市场两边都买过。既有结论不变 | [「38MB 挂机套利机器人」沿用完整集合逻辑](2026/linda-polymarket-38mb-complete-set-bot/README.md) |
| 2026-12-10 | linda 17:51 把 @bosona 改写成「专门埋伏 10–30 美分低价合约、赌行情反转、高价合约反而亏钱」：三个展示的低价盈利腿所在市场都有另一条腿；只持有一边的市场里均价低于 0.30 的合计约 −18.5 万美元。18:42 又重复 YES+NO 小于 1 的旧叙事。既有结论不变 | [Polymarket 完整集合：mo-money 收益故事](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-12-07 | linda 把新钱包 0x0dbd 写成「YES+NO < $1」月入 76,804 美元；官方字段对不上这组成绩，可见持仓几乎全是短周期涨跌，不是已验证锁定套利，不能自动下单或连接钱包 | [linda 把新钱包 0x0dbd 写成「YES+NO < $1」月入 76,804 美元；可见持仓几乎全是短周期涨跌，官方字段对不上这组成绩](2026/linda-polymarket-0x0dbd-updown-completeset-claim/README.md) |
| 2026-12-07 | GoodFallen 被改写成 HMM 系统，trade_pnl 约 30.37 万美元接近宣传的 30.29 万，但费用约 19.82 万，可见持仓仍是短周期涨跌；hqb.prediction 已实现约 60.8 万美元可对「超过 600K」，当前持仓是月度阶梯。既有结论不变，不能自动下单或连接钱包 | [Polymarket 比特币五分钟涨跌的微观结构与钱包宣传](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-12-07 | linda 用新地址 0x0dbd 再次宣传完整集合月入 76,804 美元，详细核对见专篇；不与 mo-money / bosona / goodfallen 合并收益。既有「价差不是净利充分条件」的结论不变，不能自动下单或连接钱包 | [Polymarket 完整集合：mo-money 收益故事](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-12-07 | 同一 stepahead 钱包被写成「AI 生成的 polyarb-rs 0.3.0」，「14 万多美元」与既有页眉量级相同；作者自述当天 7 次单边成交，不是已验证无风险套利，不能自动下单或连接钱包 | [stepahead 的公开页支持约 14 万美元量级盈利，但不能证明收益全部来自「涨跌两边买齐、价差锁定」](2026/mash3ry-polymarket-stepahead-complete-set/README.md) |
| 2026-12-04 | linda 再次用 UP+DOWN 小于 1 的完整集合规则宣传机器人，并把 @mo-money、@crouchpredictions 当作样本。crouchpredictions 页眉约 +24.57 万美元接近 trade_pnl，费用后 position_pnl 约 7.07 万美元，且有大额返佣，不能把页眉写成锁定套利净利。既有结论不变，不能自动下单或连接钱包 | [Polymarket 完整集合：mo-money 收益故事](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-12-02 | stepahead 官方页总盈亏约 +14.09 万美元、约 3.13 万个市场，与宣传的 13.74 万美元量级接近，但 economic_pnl 约 12.82 万、realized_market_pnl 仅约 4.76 万，可见同一 15 分钟盘两边数量并不相等。不能写成已锁定的完整集合套利 | [stepahead 的公开页支持约 14 万美元量级盈利，但不能证明收益全部来自「涨跌两边买齐、价差锁定」](2026/mash3ry-polymarket-stepahead-complete-set/README.md) |
| 2026-12-02 | linda 再次宣传 viniangusso「23 天赚 10,774 美元、6,692 笔」。当前接口是约 57 天、6,175 个市场、26,515 笔、trade_pnl 约 3.03 万美元，与这组旧口径对不上。既有结论不变 | [Polymarket 比特币五分钟涨跌的微观结构与钱包宣传](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-12-01 | mash3ry 宣传的「53 万美元完整集合」钱包本轮未核到公共页，三笔举例未对账，并同时推广带邀请的 PolyCop_BOT 跟单。机制不新，成绩未验证，不能自动下单或连接钱包 | [Polymarket 比特币五分钟涨跌的微观结构与钱包宣传](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-12-01 | 新宣传帖给出 PredictionsPerps 钱包，平台显示累计约 +140 万美元、成交量约 1.664 亿，但可见持仓主要是方向性涨跌，不能归因到「只做比特币 15 分钟完整集合」。57 笔、546 美元未对账。继续带邀请链接。不能连接钱包或自动下单 | [「38MB 挂机套利机器人」沿用完整集合逻辑](2026/linda-polymarket-38mb-complete-set-bot/README.md) |
| 2026-11-30 | 宣传毛利 62.3 万美元、费用 31.2 万、返利 13.4 万、净利 44.5 万，加减自洽，但本轮未打开 thestingsnake 账本。机制是赛中双边成本低于 1 美元的完整集合，不是无风险收益，单边成交和费用风险仍在。跟帖带邀请链接。不能连接钱包或自动下单 | [Polymarket 网球高频「双边成本低于 1 美元」：宣传净赚 44.5 万美元，本轮未打开账本](2026/linda-polymarket-tennis-thestingsnake/README.md) |
| 2026-11-29 | 宣传的是 YES+NO 小于 1 美元并配 FOK 的完整集合机制，规则并不新。11 小时 56 笔、累计 3,083 美元没有钱包或对账单。跟帖带邀请和跟单链接。不是已验证套利系统，不能连接钱包或自动下单 | [「38MB 挂机套利机器人」沿用完整集合逻辑，11 小时 3,083 美元没有可核对账单](2026/linda-polymarket-38mb-complete-set-bot/README.md) |
| 2026-11-27 | Entropy（ticker io）是 Hyperliquid HIP-3 永续市场部署方，官方文档可核对。作者称在该所做价差收敛和延时套利、费用低机会多，本轮未独立复现价差、延迟、费用或实盘，也未观看教学视频。不是已验证套利系统，不能连接钱包或自动下单 | [EntropyIO 价差收敛与延时套利](2026/aprilone-entropyio-spread-latency/README.md) |
| 2026-11-24 | 既有结论不变：不是可执行无风险套利，不能把钱包盈亏归因到未公开或互相冲突的规则。新增三个宣传账户：@std0 官方累计 +$206.7K，可见样本几乎全是 5 分钟涨跌；@goodfallen 官方累计 +$280.5K，同一地址被写成五分钟策略和 YES+NO 套利 Bot，可见同一市场双边库存，不能证明锁定套利；第三地址页面累计 +$323.8K，可见样本还有 XRP/Solana/以太坊的 5 分钟和 15 分钟涨跌。带推荐链接，收益不相加，不能自动下单 | [五分钟 BTC](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-11-24 | 既有结论不变：YES+NO 小于 1 不是净利充分条件，平台累计盈亏不能自动等于锁定套利。新增：linda 把 @goodfallen 宣传为 YES+NO 套利 Bot，但公开页就是 GoodFallen，可见活动是五分钟涨跌（含同一市场双边库存），不是可以把平台盈亏归因到完整集合锁定套利的新样本。详细核对见五分钟 BTC 报告附录，收益不相加 | [mo-money 完整集合](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-11-23 | 既有结论不变：不是可执行套利，不能把钱包收益归因到所宣传规则。新增宣传账户 late-to-tomorrow 官方页累计约 +19.91 万美元、成交量约 940 万美元可核对，可见样本是已结算的五分钟涨跌且多为显示 −100% 的亏损单；「千台 Mac Mini、收益稳定」未验证，带推荐链接，不能自动下单 | [五分钟 BTC](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-11-23 | WrongBy1Degree 官方页累计 PnL 为 +$33.4K，账户真实，但这是天气邻档方向投注，不是无风险套利。公开持仓同时有 YES 和 NO。原帖的 11 月命中率、盈利日和天气榜第一本次未验证。Rivo 样本远小于官方市场数，不能拿来替代官方盈亏。带推荐链接，不应跟单或自动下单 | [WrongBy1Degree 邻档温度](2026/polymarket-wrongby1degree-adjacent-temp/README.md) |
| 2026-11-23 | 既有结论不变：YES+NO 小于 1 不是净利充分条件，平台累计盈亏不能自动等于锁定套利。新增：宣传样本 @bosona 是另一地址，官方页累计约 +$51.5 万可核对，但不能证明收益全部来自同时买入 YES+NO；公开持仓和第三方画像更像带库存的做市 | [mo-money 完整集合](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-11-23 | 2026-11-22 桥接铸币和随后的跨市场搬砖有公开报道交叉核对；The Block 追查到的例子是约 40 美元买入、约 17,670 美元卖出，不是「60 美元本金」的精确账本。桥储备当日已被搬空，存在回滚和合规风险，这不是可重复套利，不应参与或自动下单 | [Fusionist ACE 跨链桥 relabel 后的跨市场价差](2026/fusionist-ace-bridge-dislocation/README.md) |
| 2026-11-22 | 既有结论不变：不是可执行套利，深度极薄，价差超过 11%，不能把显示折价写成已锁定净利。新增：Kraken 官方称成交保留、未发现入侵；转述帖仍是同一张订单簿，「1.7 万美元」不是新的更低价 | [Kraken BTC/CAD 盘口折价](2026/kraken-btc-cad-dislocation/README.md) |
| 2026-11-20 | 已核验机制里没有可直接照搬的零风险套利；实盘执行边界是隔离的确定性程序，通用助手不持有私钥 | [跨策略风险与 Bot 架构评估](2026/cross-strategy-risk-and-bot-architecture/README.md) |
| 2026-11-20 | 天气账户经济口径为正，高价 NO 的胜率不是锁定收益；三段视频没有逐帧复核 | [天气市场](2026/polymarket-weather-markets/README.md) |
| 2026-11-20 | AI V2 是方向性价值投注；没有公开钱包、源码或样本外成绩 | [AI V2 价值投注](2026/polymarket-ai-v2-value-betting/README.md) |
| 2026-11-20 | 24 条链接收成 23 个独立帖；廉价 YES 完整地址已映射，100 笔买入中有 31 笔 NO | [2026-11-20 去重索引](2026/batch-2026-11-20-triage/README.md) |
| 2026-11-20 | 视频金额是 133.70 到 14,880.00 美元，与正文 68 到 75 万美元不一致 | [xmglia / FOMO](2026/xmglia-fomo-ai-arbitrage-claims/README.md) |
| 2026-11-20 | 回测图按 5 年无追加资金折算约 6.56%，不是标题 12% | [foodloss / EA](2026/foodloss-ai-trading-desk-ea-backtest/README.md) |
| 2026-11-20 | 胜率、夏普和纸面周收益均为作者自述，没有可复现账本 | [强化学习择时](2026/polymarket-rl-timing-claims/README.md) |
| 2026-11-20 | 历史原子多池交易已成功；没有当前池状态模拟，不构成持续收益 | [以太坊区块 21960556](2025/eth-21960556-multipool-atomic/README.md) |

固定跟踪分支名为 `latest-reports`，用来用固定路径阅读最新归档。新归档应在 4 小时内推到该分支。本提交只更新 `latest-reports`，不合并 `main`，也不从该分支打开 Pull Request。仓库没有已安装的定时写入任务。

## 分类目录

| 案例时间（UTC） | 链 | 策略类型 | 研究状态 | 报告 |
| --- | --- | --- | --- | --- |
| 2026-11-30 06:13:22（Asia/Shanghai 14:13:22） | Polygon 上的 Polymarket 网球市场；跟帖指向 thestingsnake，本轮未打开账本 | 赛中双边完整集合 / 价差，宣传高频。不是已验证套利 | 62.3 万−31.2 万+13.4 万=44.5 万算术成立，账本未打开。带邀请链接。不能连接钱包或自动下单 | [Polymarket 网球高频「双边成本低于 1 美元」：宣传净赚 44.5 万美元，本轮未打开账本](2026/linda-polymarket-tennis-thestingsnake/README.md) |
| 2026-11-29 01:29:49（Asia/Shanghai 09:29:49） | Polygon 上的 Polymarket 二元市场；本帖未给出钱包 | 完整集合 YES+NO 价差，并宣传 FOK。不是已验证实盘系统 | 机制与既有 mo-money 研究同类。11 小时 3,083 美元没有对账单。带邀请链接。不能连接钱包或自动下单 | [「38MB 挂机套利机器人」沿用完整集合逻辑，11 小时 3,083 美元没有可核对账单](2026/linda-polymarket-38mb-complete-set-bot/README.md) |
| 2026-11-26 05:02:33（本窗口作为 2026-11-27 新增书签纳入） | Hyperliquid 上由 Entropy（ticker io）部署的 HIP-3 永续市场 | 作者自述的价差收敛与延时套利。不是已复现的原子套利 | 官方文档确认部署方身份。费用、价差、延迟和实盘未复现，教学视频未观看。不能连接钱包或自动下单 | [EntropyIO 价差收敛与延时套利](2026/aprilone-entropyio-spread-latency/README.md) |
| 2025-03-02 17:02:47 | Ethereum mainnet | 同链单笔原子多池循环 | 历史执行已复核。场所数、币种数和原帖美元估值未独立复点。没有 2026 年池状态模拟 | [区块 21960556](2025/eth-21960556-multipool-atomic/README.md) |
| 2026-11-19 09:44:38 | Polygon 上的 Polymarket 账户；完整集合结算不限于单笔 | 二元完整集合。价差不是净利的充分条件 | 机制与四笔链上样本已复核。文末附录另有钱包 `0xfcda…eecc`，不与 mo-money 合并收益。2026-11-23 追加宣传样本 @bosona（另一地址）：官方页累计约 +$51.5 万可核对，但不能证明收益全部来自同时买入 YES+NO；公开持仓和第三方画像更像带库存的做市。2026-11-24：不要把 @goodfallen / `0x0ca4e9d2…` 当成新的完整集合样本，该地址公开页是五分钟涨跌账户，详细核对见五分钟 BTC 报告附录，收益不相加 | [mo-money 完整集合](2026/polymarket-mo-money-complete-set/README.md) |
| 2026-11-19 07:19:12 | 未给出结算链上的单笔 | 方向性强化学习择时。不是已证明的无风险套利 | 业绩数字均为作者自述。无钱包、代码、市场 ID 或可复现训练记录 | [强化学习择时自述](2026/polymarket-rl-timing-claims/README.md) |
| 2026-11-19 08:51:45 | 未给出可核验的链、钱包或交易 | 宣传为价差套利。可读材料混合信号、方向性交易和开发提示词 | 两段动态视频已对照。画面金额与正文 68 / 75 万不一致。没有可核验账本。FOMO 自动化授权仍是阻塞项 | [xmglia / FOMO](2026/xmglia-fomo-ai-arbitrage-claims/README.md) |
| 2026-11-19 15:59:57 | 未给出链上交易。回测图来自 MetaTrader | 量化系统需求提示词，加上未公开规则的 EA 历史回测宣传 | 截图字段已复核。按 5 年无追加资金的条件算术约为 6.56%，不是标题 12% | [foodloss / EA](2026/foodloss-ai-trading-desk-ea-backtest/README.md) |
| 2026-11-15 15:21:41 | 未给出钱包或成交。样本规则指向 Binance BTC 日线收盘 | 事件价值投注和尾部彩票。不是无风险套利 | 文章可读。没有公开源码、钱包和样本外成绩。没有附带视频 | [AI V2 价值投注](2026/polymarket-ai-v2-value-betting/README.md) |
| 报告未单列原帖 UTC。统计观察在 2026-11-19 至 2026-11-20 | Polygon 上的三个 Polymarket 天气账户 | 按站点规则买天气结果。高胜率不是锁定收益 | 三个账户的经济口径为正。宣传的胜率、周收益和“只买高价 NO”没有被样本证实。三段视频未逐帧复核。2026-11-23 文末交叉链接邻档温度报告，不改本行结论、不合并账户 | [天气市场](2026/polymarket-weather-markets/README.md) |
| 公开读取 2026-11-20 02:41–02:44；2026-11-22 补充读取约 00:13–04:40；2026-11-23 再读宣传账户 | Polygon 上的 BTC 五分钟和近到期市场 | 延迟、弱势侧、动量和尾盘微观结构。不是无风险套利 | 两个宣传指向同一钱包。结算样本写的是 Chainlink TWAP，不是 Binance 现货。视频未逐帧审查。2026-11-22 补充：@irongiantXBT 宣传的钱包真实，但公开持仓是月度方向性价位盘而非 5 分钟涨跌，配视频为 PAPER 动画，不能作为该规则的业绩证明，也不能把该钱包收益归因到所宣传规则。2026-11-23 追加宣传账户 late-to-tomorrow：官方页累计约 +19.91 万美元、成交量约 940 万美元可核对，可见样本是已结算的五分钟涨跌且多为显示 −100% 的亏损单；「千台 Mac Mini、收益稳定」未验证，带推荐链接，不把该账户盈亏加到其他钱包。2026-11-24 再追加 @std0（+$206.7K）、@goodfallen（+$280.5K，同一地址被同时写成五分钟策略和 YES+NO 套利 Bot，可见双边库存，不能证明锁定套利）和第三地址页（+$323.8K，可见样本不限于 BTC 五分钟）。带推荐链接，三个钱包盈亏不相加，也不把 goodfallen 并入完整集合样本 | [五分钟 BTC](2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-11-21 09:16:43（Asia/Shanghai 17:16:43）；官方帖 2026-11-21 11:12:15 UTC | Kraken 现货（BTC/CAD，对照 BTC/USD） | 中心化交易所跨计价货币的盘口错位 | 显示折价可核验，但价差和深度不支持可执行套利。2026-11-22 追加：官方称成交保留、未发现入侵；这不证明能按最低价买到并提币。转述帖不是新盘口 | [Kraken BTC/CAD 盘口折价](2026/kraken-btc-cad-dislocation/README.md) |
| 2026-11-22 美国东部时间下午（The Block 举例约 13:41–13:53 ET）；转述帖 2026-11-23 03:52:07 UTC | BNB Smart Chain 上的 ACE、Fusionist Endurance 桥，以及报道提到的中心化交易所 | 攻击发生后的跨链/跨场所搬砖。一次性结构破裂，不是可重复的无风险套利 | 公开报道交叉核对。The Block 追查的例子是约 40 美元买入、约 17,670 美元卖出，不是「60 美元本金」的精确账本。桥储备当日已被搬空，存在回滚和合规风险，不应参与或自动下单 | [Fusionist ACE 跨链桥 relabel 后的跨市场价差](2026/fusionist-ace-bridge-dislocation/README.md) |
| 2026-11-23 06:26:02 UTC（Asia/Shanghai 14:26:02） | Polymarket 天气市场。本轮只打开公开主页，没有打开该账户的链上交易哈希 | 方向性邻档温度定价。不是锁定收益的完整集合套利 | 官方主页累计 PnL 为 +$33.4K。公开持仓同时有 YES 与 NO。原帖命中率、11 月盈利日和天气榜名次未验证。与天气市场报告交叉链接，不合并 | [WrongBy1Degree 邻档温度](2026/polymarket-wrongby1degree-adjacent-temp/README.md) |

上表前八行仍是此前的八篇深度报告。第九行是 [Kraken BTC/CAD 盘口折价](2026/kraken-btc-cad-dislocation/README.md)。第十行是 [Fusionist ACE 跨链桥 relabel 后的跨市场价差](2026/fusionist-ace-bridge-dislocation/README.md)，案例在 2026-11-22，策略类型是攻击后的一次性跨链/跨场所结构破裂，不是可重复无风险套利。第十一行是 [WrongBy1Degree 邻档温度](2026/polymarket-wrongby1degree-adjacent-temp/README.md)，案例帖在 2026-11-23，策略类型是天气方向和邻档定价，不是锁定收益的完整集合套利，与天气市场报告交叉链接、不合并。mo-money 一行在 2026-11-23 追加了另一地址 @bosona，不新开目录。跨策略对照和自动化边界在 [跨策略风险与 Bot 架构评估](2026/cross-strategy-risk-and-bot-architecture/README.md)。它不新增行情或回测，只转述这八篇和下面的分拣记录。

2026-11-24 投资分类另有 [天气多模型价值投注](../investment/2026/chenke-polymarket-weather-multimodel-valuebet/README.md)。它与本索引里的天气市场、WrongBy1Degree、AI V2 机制不同，不并入上面的套利结论，也不改这三篇的原结论。

2026-11-24 20 时扫描还更新了五分钟 BTC 与 mo-money 的交叉说明：@goodfallen 被宣传为 YES+NO 套利 Bot，但公开页可见的是五分钟涨跌及双边库存，不能当作新的完整集合样本。投资分类同日另有 [破翅蝶式比特币期权](../investment/2026/soberoption-broken-wing-btc-butterfly/README.md)，那是方向/偏度上的期权结构，不写入本套利分类。

2026-11-20 的 24 条链接、23 个独立帖的去重索引在 [batch-2026-11-20-triage](2026/batch-2026-11-20-triage/README.md)。其中的 [廉价 YES 钱包核验](2026/batch-2026-11-20-triage/c7-cheap-yes-wallet-check.md) 使用完整地址 `0x6e1d5040d0ac73709b0621f620d2a60b80d2d0fa`。CasaVerilla 提到的另一个完整集合钱包写在 mo-money 报告末尾，不单独开案。

当前归档日：2026-11-24 Asia/Shanghai。本索引只在人工提交时改写。

后两案与上面的 Polymarket 笔记不是同一平台、同一业绩。xmglia 讨论的是 FOMO 宣传和一段重复使用的控制台视频；foodloss 讨论的是开发规格和一份未公开规则的回测图。两案都没有被证明为无风险套利。

## 2026 年两则帖文的对比

两帖都带推荐参数，也都配有视频。推荐参数只说明存在推广背景，不能据此推断帖文造假。两段视频都主要是自定义数据面板和交互界面。

| 问题 | [mo-money 完整集合](2026/polymarket-mo-money-complete-set/README.md) | [强化学习择时](2026/polymarket-rl-timing-claims/README.md) |
| --- | --- | --- |
| 收益从哪里来 | 同一条件的互补结果可以合并或赎回。YES+NO 低于 1 只是毛价差 | 买入后价格或结算是否朝持仓方向变化。帖文没有锁定差价的结构 |
| 已有的公开原始记录 | 官方档案接口记录，以及四笔可打开的 Polygon 交易 | 帖文长文本身。没有钱包、市场 ID、代码或训练日志 |
| 视频能证明什么 | 约 550,045.93 美元的累计展示，以及流动的单边成交。不能独立复核双腿同时成交、真实成交价和全成本收益 | 展示胜率、夏普和对比次数的界面。没有可复现训练过程，也没有独立业绩账本 |
| 和另一套数字为何不同 | 视频约 550,045.93、原帖 560,370、研究时点平台 `trade_pnl` 601,539.115804 可以来自不同时点或口径 | 67% 胜率、2.3 夏普、2,847 美元纸面周收益都还只有作者自述 |
| 这次没有做的事 | 没有重拉更晚的账户行情，没有把 pUSD 和 USDC.e 当成同一记账资产轧平 | 没有训练模型，没有回测，没有挑选一个“看起来相似”的市场代替原例 |
