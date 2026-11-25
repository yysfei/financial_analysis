# financial_analysis
Financial Analysis

历史交易研究笔记。套利笔记在 [reports/arbitrage/README.md](reports/arbitrage/README.md)，投资、配置、期权、择时与收益策略笔记在 [reports/investment/README.md](reports/investment/README.md)，金融传闻核验在 [reports/research/README.md](reports/research/README.md)，三者并列。套利写作规则在 [docs/arbitrage-archive.md](docs/arbitrage-archive.md)。

## 最新报告（按时间倒序）

日期是报告写入或最近一次实质更新的 Asia/Shanghai 日历日。下面按这个更新顺序排列，不是按案例发生时间。

| 更新日期 | 一句话结论 | 报告 |
| --- | --- | --- |
| 2026-11-26 | 欧易 11 月 25 日公告可核对：在部分支持地区上线 TENCENT、MEITUAN、KUAISHOU、JD 的 USDT 结算 TradFi 永续合约，交易时间为 7×24，资金费通常每 8 小时结算，触及上下限时可能改为每小时。这是高杠杆、跨市场、分地区可用的衍生品，不是现货股票，也不能自动开户或下单 | [OKX 上线腾讯、美团、快手、京东 TradFi 永续合约](reports/investment/2026/chenke-okx-tradfi-china-stock-perps/README.md) |
| 2026-11-26 | 灰度 ZECX（2026-11-23 上市）寻求单日 2 倍跟踪现货 ETF ZCSH，而非直接 2 倍 ZEC。首日开盘至收盘跌幅逾 13% 可核对；次日官方市价 -15.74%、净值 -18.41%，与原帖「第二天跌 17.4%」对不上。首日净值甚至录得上涨，市价与净值口径不同。费用净 0.95%，规模很小。不能自动下单 | [灰度 2 倍 Zcash ETF（ZECX）上市后的价格与净值偏离](reports/investment/2026/chenke-grayscale-zecx-2x-zcash/README.md) |
| 2026-11-26 | BEA 确认 10 月 PCE 同比 3.8%、核心同比 3.3%，当月实际 PCE 环比 0.0%。USTR 同日对 14 个经济体提出 301 关税提案，部分上限税率可对照，但这是征求意见的提案。纳指开盘 -3.31% 与原帖一致；标普开盘 -1.95%、道指开盘 -548.8 点，与「标普跌 2.3%、道指近 800 点」不符；黄金「跌超 2.6%」未与 CNBC 现货约 -2% 对上。这是宏观核验，不是交易信号 | [2026-11-25 美国关税提案、PCE 与开盘跌幅核验](reports/research/2026/oragnes-nov25-tariff-pce-riskoff/README.md) |
| 2026-11-26 | 拼多多三季度收入约 +0.1%、京东零售 +2.9%，可与官方报表核对。阿里官方是客户管理收入同比 -5%，同口径调整后 +1%，不能写成「中国电商业务下降 5%」。乘用车少卖约 524 万辆、降 22% 是乘联会 10 月对全年国内零售的预测，不是已结束的年报。这不是可执行系统 | [中国消费与电商增长放缓的公开数据核验](reports/research/2026/python-xxt-china-consumption-downgrade/README.md) |
| 2026-11-25 | 开源 Windows 桌面回测软件 OSkhQuant（看海量化 2.2）的仓库和功能说明可核对：当时 1654 星、435 次 fork，许可为 CC BY-NC 4.0，内置 BaoStock 并可配置 T+1 与费用。本轮未安装、未复跑。这是投研工具，不是已验证盈利策略，不能自动下单 | [OSkhQuant A 股量化回测桌面工具](reports/investment/2026/btcqzy-oskhquant-ashare-backtester/README.md) |
| 2026-11-25 | MiniMax 上市初期流通盘约 5.4%、2026-03-10 港股总市值约 3826 亿港元超过京东约 3459 亿港元，可与报道对照；7 月解禁和 10 月破发已经发生，「Renew」帖里的闪崩警告不宜当成尚未发生的新信号。智谱 3.9%–4% 与另一些报道的约 2.67% 口径不一致。这不是可执行系统，不能自动下单 | [港股 AI 新股的名义市值与稀薄流通盘](reports/investment/2026/python-xxt-hk-ai-ipo-free-float/README.md) |
| 2026-11-25 | 观察池和 50U / 1500U / 1 万U、至少 1 SOL 的门槛可以讨论，但字段没有定义，也没有回测或可核对钱包；同一秒是 GMGN / FOMO 邀请链。不是已验证系统，不应自动买币 | [Insentos「千倍 Meme」筛选框架](reports/investment/2026/linda-insentos-meme-screen/README.md) |
| 2026-11-25 | 既有结论保留：转债配置逻辑可讨论，业绩和债券代码仍无法核对。新增：11-25 上证收 3476.47 点（-2.03%）创年内新低，深成指、创业板亦大跌，与「指数新低」相符；1988 / 2273 只跌破 924 价和「27 日见低点」未复算或尚未发生。小垃圾仓自称 1/10、ETF 加 2%、转债未动。不能自动下单 | [转债接近历史最大回撤后的「三角」再配置](reports/investment/2026/z007-cb-maxdd-triangle-allocation/README.md) |
| 2026-11-25 | 既有盘前结论和 11-24 收盘核验保留。11-25 上证收 3476.47 点、创年内新低，作者改口称 27 日前后见低点再反弹到 12 月。这不是对「反弹已确立」的验证，不能自动下单 | [黄仁勋回归后的 A 股反弹与板块轮动](reports/investment/2026/z007-huang-return-ashare-rebound/README.md) |
| 2026-11-25 | 既有结论保留：一天纸面 +10.35 USDC 和页面累计盈亏不能写成这套公式已经验证。新增：作者称 10u 权限、亏 50% 停机、赚 20u 再升级、只做天气，并说当晚出实盘结果；本轮扫描结束时尚未核到该成绩。不应连接钱包或自动下单 | [天气多模型价值投注](reports/investment/2026/chenke-polymarket-weather-multimodel-valuebet/README.md) |
| 2026-11-25 | Burry 11 月内多次披露加仓京东、腾讯、比亚迪，有 Yahoo 与 Benzinga 转述。京东「243 亿美元净现金、约占市值 71%、约 3 倍所有者收益」来自 11 月 2 日对更早 Substack 的转述，不是本轮重算；三季报 9 月 30 日现金类资产 320 亿美元，若只减有息债务约得 255 亿美元，同一量级但定义不同。本轮未打开 Substack，也未核市值。这不是可执行组合，不能自动下单 | [Burry 加仓京东、腾讯、比亚迪](reports/investment/2026/oragnes-burry-jd-tencent-byd/README.md) |
| 2026-11-25 | 优质龙头股的分批加减仓台阶写得很清楚，但「优质龙头」和加减仓分母都没有定义，也没有回测或账单。与既有黄金金字塔规则不同，不合并。不是已验证系统，不能自动下单 | [优质龙头股分批加减仓规则](reports/investment/2026/oragnes-quality-leader-scale-rules/README.md) |
| 2026-11-25 | 甲骨文 5 年期 CDS 355.68 个基点、CoreWeave 5 年期 CDS 逾 1,200 个基点和 2031 年债券收益率破 17%，与 11 月 24 日 CNBC 报道一致。公司债务、评级、积压订单和 OpenAI 亏损本轮未打开原始文件。CoreWeave「收跌 11.85%」与 CNBC 所写 13% 不一致，未核官方收盘。这是信用风险观察，不能自动交易债券或 CDS | [AI 信用债与甲骨文 CDS](reports/investment/2026/kkawsb-ai-credit-orcl-cds/README.md) |
| 2026-11-25 | 11 月 24 日 15:19 ET 现货黄金 3,556.82 美元、跌逾 2%，白银约 40.84 美元、跌约 5%，与原帖和 CNBC 一致；更高利率提高持有成本、股市清算或会连带卖出金银，也有报道支持。97%–98% 加息概率、10 年期 4.90%、ETF 流出 20 吨等本轮未核原页。「避险失灵直到加息预期见顶」没有可编码规则，不能自动买卖黄金 | [黄金「避险失灵」与现金需求](reports/investment/2026/kkawsb-gold-safe-haven-fail/README.md) |
| 2026-11-25 | Farside 日度表核对：11 月 2–24 日共 17 个交易日，仅 11 月 4 日 +74.6、16 日 +7.9 两天净流入，合计净流出 49.381 亿美元，与「49.38 亿」一致；20 日 6.692 亿、连续六日 25.99 亿、占比 88.24% 均可加总对上。chenke 的 47.1 亿和连续五天是截至 23 日的口径。AUM 缩水 29.58% 未核。这是流量核验，不是交易信号 | [美国比特币现货 ETF 11 月净流出](reports/research/2026/oragnes-btc-etf-nov-outflow/README.md) |
| 2026-11-25 | 特斯拉与 SpaceX 已成立独董特委会、谈论全股票合并、合计约 3.5 万亿美元，与《金融时报》经 Electrek 的转述相符；五名董事和三家投行也能对上名单。报道同时写明协议并不接近达成。xAI、Terafab 和 10 万亿美元不是已公布的交易范围。没有换股条件，不能做并购套利 | [特斯拉与 SpaceX 合并谈判核验](reports/research/2026/oragnes-tesla-spacex-merger/README.md) |
| 2026-11-25 | 中国科培 11 月 23 日港交所盈警可核对：2026 财年收益和毛利预计增 10%–15%，纯利较 7.484 亿元下降 35%–40%，主因税务重新评估和滞纳金。法规条文、「三家公司」和年报里的税务确认本轮未打开原文。这不是买卖信号，也不能当作税务意见 | [港股民办教育补税与科培盈警](reports/investment/2026/chinatax-kepei-private-education-tax/README.md) |
| 2026-11-25 | 美卡 C1 的时间线和「推荐奖励 225 美元对一次性费用约 200 美元、净赚约 25 美元」是作者自述，算术在窄口径上成立，但每月 35.5 美元的地址和电话费被排除在「已回本」之外。没有独立票据。这不是可持续套利，不能当办卡教程，也不能自动执行 | [美卡 C1 申请与回本记录](reports/investment/2026/hejushang-us-c1-card-payback/README.md) |
| 2026-11-25 | 官方发行价 83 美元、含绿鞋公开发行毛额约 935 亿美元、同期定增 260 亿美元（英伟达、微软、Google、AMD、博通、美光、台积电）可核对。11-19 开盘 111.50，11-24 最低 75.61、收 81.91，已跌破发行价。七名联创各卖 3,378,378 股之和等于售股股东总数，按 83 美元约 19.63 亿美元，但本轮未从招股书表直接抽出名单。「供应商买单、二级接盘」和「短期守不住 83 美元」是推论，不能自动下单 | [Anthropic IPO 公开定价与循环融资](reports/investment/2026/kkawsb-anthropic-ipo-public-pricing/README.md) |
| 2026-11-25 | 11-24 官方收盘 HPE −16.31%、ADI −17.37%、DELL −11.83%、DLTR +11.18% 均可核对。HPE 非 GAAP 毛利率 38.2% 环比降 220 个基点，2027 财年营收增速指引上调至 27%–35%；ADI 四季度营收同比 +42%，调整后 EPS +80%。Dell 官方 AI 积压 1,323 亿美元。资金从硬件换到「有定价权的老经济」是推论，不能自动下单 | [AI 硬件毛利压力与 Dollar Tree 对照](reports/investment/2026/kkawsb-ai-hardware-margin-rotation/README.md) |
| 2026-11-25 | 五家公司最新季度营收等数字大体能对上，但本轮没有找到阿克曼把「股票已经便宜」说成这份 NVDA/GOOGL/AMZN/AVGO/MSFT 清单的原文。三季度 13F 二级汇总可见微软和亚马逊，未见英伟达和博通。这不是已验证的阿克曼组合，不能自动下单 | [阿克曼「美股便宜了」与五只 AI 巨头](reports/investment/2026/oragnes-ackman-ai-five-stocks/README.md) |
| 2026-11-25 | 公开经济口径盈亏约 +102.2 万美元，与宣传的 1,500U 做到 89.5 万U、胜率 99.2%、三天 323% 对不上。没有起始入金和流水线证据。带邀请链接。不是已验证系统，不应连接钱包或自动下单 | [Polymarket sharky6999 的 99.2% 胜率宣传](reports/investment/2026/linda-polymarket-sharky6999-hermes-bot/README.md) |
| 2026-11-25 | CRS 是信息交换不是征税，自己转账通常不构成收入，这两点方向正确。各账户申报阈值本轮未用官方文件逐条核对。这是跨境账户与申报教育，不是避税或盈利系统，不能当税务建议，也不能自动执行 | [年底 CRS 与跨境账户申报口径](reports/investment/2026/oxmason-crs-account-reporting/README.md) |
| 2026-11-25 | 既有结论保留：125 美元不是已验证安全抄底，高开后追买没有新规则。新增：特朗普向《纽约邮报》表示考虑过美国政府持有英伟达股权，并称「现在可能还不算太晚」；报道写明尚未提出方案、也尚未与公司讨论。这是言论，不是已公布的持股计划，不能当成交易信号 | [NVDA 125 美元抄底与 ARK 减持](reports/investment/2026/komereji-mmoptions-nvda-125-dip-ark/README.md) |
| 2026-11-25 | 同一作者新增仓位说明：美股是「VIX 多空 + QQQ 尾部」，黄仁勋回归行情中未改仓。上周五 VIX 收盘升约 7.45 点可核对；「昨天掉 9.5 点、收 26.37」把周一的约 −9.27（收 26.62）和周二收盘 26.36 写到了同一天。框架是量化管纪律、主观管风险，仍无合约、仓位细则和账单。带俱乐部标签。不是已验证系统，不能自动下单 | [VIX 多空与 A 股指数增强周报](reports/investment/2026/amy6tina-vix-ls-index-enhance/README.md) |
| 2026-11-25 | 同一作者把几乎同一套八代理文案从「加密代币上周净赚 7,185 美元」改写成「睡着时根据英伟达新闻 10 倍做多 NVDA，133.70 美元变成 7,238 美元、64 笔、费用后 +7,104 美元」。仍无对账单。11-23 官方收盘 165.05 美元；周一收盘到收盘涨 31.48%，即使按 10 倍杠杆也远到不了约 54 倍本金。发帖时星期二尚未收盘，投资者关系页 15:00 延迟报价 152.48 美元（−7.62%），10 倍做多应对应大幅亏损而不是暴利。不是已验证系统。不应连接钱包或券商账户，不能自动下单 | [Grok Bot 八代理交易台](reports/investment/2026/bober-smart-grokbot-eight-agent-desk/README.md) |
| 2026-11-25 | @oragnes 对摩根大通私人银行《Outlook 2027: The Price of Progress》的整理，多数核心数字能在官方 PDF 对上（企业潜在收入 2.431 万亿美元、合计 3.571 万亿美元、订阅 620 亿美元、表外承诺约 1,650 亿美元等）。官方偏向超大规模云厂商、投资级 AI 相关债券和私募应用层，对半导体/基础设施层更谨慎；原文写明这不是 J.P. Morgan Research Report。「革命成功与泡沫破裂可以同时发生」是转述者评论，不是官方原文。这是配置研究，不是可执行系统，不能自动下单 | [摩根大通 2027 展望《进步的代价》](reports/investment/2026/oragnes-jpm-2027-price-of-progress/README.md) |
| 2026-11-25 | 截图是 NVDA Feb19'27 120 Put 与 Jan15'27 180 Call，作者写买入看跌、卖出看涨并称 easy money。两个到期日不同，不是标准同期风险逆转。本轮未核到权利金、成交或官方期权链，无法计算净收或到期盈亏。「easy money」没有账单。11-23 官方收盘 165.05 美元；11-24 盘中延迟报价不是收盘。不是已验证系统，不能自动下单 | [NVDA 120/180 日历不匹配风险逆转](reports/investment/2026/retiredxu-nvda-120p-180c-risk-reversal/README.md) |
| 2026-11-25 | 这是按「亏损预算÷(买入价−退出价)」计算股数上限的仓位工具，不是买卖信号。示例 25 元买入、预算 500 元、退出 23 元得到 250 股，退出改 22 元得到约 166 股，算术成立。截图还给出占用资金 6,250 元、占账户 12.5%、风险 1%。工具本身提示跳空、滑点和费用可能加大实际亏损。不能自动下单 | [仓位尺以损定仓计算器](reports/investment/2026/yijiangren-position-sizer-ruler/README.md) |
| 2026-11-24 | 结构与到期盈亏公式可以讨论，但原文是 Deribit 比特币期权的信用破翅蝶式（62,000/60,000/56,000 Put，1/−2/1），不是原油也不是 VIX。按作者报价净收 279，最大盈利 2,279、最大亏损封顶 1,721 的算术成立，腿价和 DVOL=40 未独立核验；11-30 与 12-9 是尚未执行的提议。带 Coinbase 联盟链接。不是无风险套利，不能自动下单 | [破翅蝶式比特币期权](reports/investment/2026/soberoption-broken-wing-btc-butterfly/README.md) |
| 2026-11-24 | 既有结论不变：不是可执行无风险套利，不能把钱包盈亏归因到未公开或互相冲突的规则。新增三个宣传账户：@std0 官方累计 +$206.7K，可见样本几乎全是 5 分钟涨跌；@goodfallen 官方累计 +$280.5K，同一地址被写成五分钟策略和 YES+NO 套利 Bot，可见同一市场双边库存，不能证明锁定套利；第三地址页面累计 +$323.8K，可见样本还有 XRP/Solana/以太坊的 5 分钟和 15 分钟涨跌。带推荐链接，收益不相加，不能自动下单 | [五分钟 BTC](reports/arbitrage/2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-11-24 | 既有结论不变：YES+NO 小于 1 不是净利充分条件，平台累计盈亏不能自动等于锁定套利。新增：linda 把 @goodfallen 宣传为 YES+NO 套利 Bot，但公开页就是 GoodFallen，可见活动是五分钟涨跌（含同一市场双边库存），不是可以把平台盈亏归因到完整集合锁定套利的新样本。详细核对见五分钟 BTC 报告附录，收益不相加 | [mo-money 完整集合](reports/arbitrage/2026/polymarket-mo-money-complete-set/README.md) |
| 2026-11-24 | 既有结论保留：125 美元不是已验证安全抄底，高开后追买没有新规则，治理与调查未结束。新增：11-23 官方收盘 165.05 美元（高 171.50、低 156.93）；11-24 盘前 156.10 不是星期二收盘。标普 11-23 收 7,237.17、最高 7,295.60，未触及也未站稳 7,300；期货 7320 未核。CNBC 评级上调对照的是周五收盘 125.53，不是买入信号。不能自动下单 | [NVDA 125 美元抄底与 ARK 减持](reports/investment/2026/komereji-mmoptions-nvda-125-dip-ark/README.md) |
| 2026-11-24 | 补上 11-23 官方收盘：开 655.98、高 657.53、低 641.95、收 651.03（+7.00%）。687 周一未被触及；盘中最低已低于作者新说的 645，收盘站回 651.03。11-24 盘前 639.38 不是星期二收盘。作者由观察 687 后二次做空转为等待标普 7300、到 12 月逢低做多。这是立场更新，不是完整交易系统，不能自动下单 | [QQQ 606/687/587 短线看法](reports/investment/2026/komereji-qqq-606-687-587-timing/README.md) |
| 2026-11-24 | Kronos 是可克隆的开源 K 线基础模型，仓库和论文都在，但不是外汇自动盈利工具。论文年化超额收益本轮没有复跑，效果最好的 large 权重未开源，官方代码没有下单接口。源码已下载，ZIP 已复制到用户电脑。不应自动下单 | [Kronos K 线基础模型](reports/investment/2026/foodloss-shiyu-kronos-candlestick-fm/README.md) |
| 2026-11-24 | @Amy6Tina 的长文讨论散户只买看跌：下跌时隐含波动率常上升、下跌更快、put skew 可能被拉开，并写明高分位买 Put 是送钱、连续亏损后加仓会一次亏光。文末署名「期权坤哥」。资格、十倍和亏 31% 均未独立核验，也没有标的、期限和仓位。知识星球涨价和微信引流单列。这不是已验证交易系统，不能自动下单 | [散户只买看跌期权](reports/investment/2026/amy6tina-kunge-put-only-retail/README.md) |
| 2026-11-24 | 公开钱包页累计盈亏 +$4.5M、最大单笔 $1.5M，可见市场主要是体育盘，与「22 岁大学生用 PhoneDriver 做国内新闻时差、月赚 1.47 万美元」对不上。不能把该钱包盈亏归因到这套故事。像素识别绕过限制只记条款风险。带邀请参数和跟单机器人。这不是已验证的信息时差套利，不应连接钱包或自动下单 | [PhoneDriver 国内新闻时差](reports/investment/2026/linda-polymarket-phonedriver-news-latency/README.md) |
| 2026-11-24 | 公开页显示 neo7777 以各城市最高气温档为主，累计盈亏 +$47.9K，与宣传的约 48,031 美元同一量级，但城市比「只盯五座」更广，4,739 次预测不能等同 7,958 个市场，三笔高倍单未定位。没有八模型公式。这不是已验证可复制系统，不能自动下单，也不应连接钱包 | [neo7777 天气钱包](reports/investment/2026/linda-polymarket-neo7777-weather/README.md) |
| 2026-11-24 | 书签中的十页提示词描述默认纸面的五机器人 FOMO 跟单台，并提到非官方接口和浏览器会话令牌。4,000 美元课程未核到来源，没有公开实盘或可核对钱包。标的是 Meme / 链上交易。不应让 Grok Bot 无人值守下单，也不应连接钱包 | [FOMO 跟单台提示词](reports/investment/2026/tgweb-grokbot-fomo-copy-desk/README.md) |
| 2026-11-24 | 既有盘前结论保留：没有代码和仓位，不能自动下单。同日收盘核验：台湾加权收涨 8.99%，是指数大涨加大量个股涨停，不是指数本身涨停；KOSPI 收涨 6.32%，报道中的「熔断」对应侧车暂停程序化买盘；日经收涨 3.91%。沪指收涨 0.27%，深成指跌 0.29%，创业板跌 0.05%。「反弹已确立、海外链批量涨停」没有在 A 股指数级别兑现 | [黄仁勋回归后的 A 股反弹与板块轮动](reports/investment/2026/z007-huang-return-ashare-rebound/README.md) |
| 2026-11-24 | 既有结论保留：125 美元不是已验证安全抄底，高开后追买没有新规则。新增：常用收盘仍是 2026-11-23 的 165.05 美元。按扫描记录，滚动市盈率约 17.73，不是 10 倍以下；远期市盈率一处约 11.38、另一处约 9.94，取决于盈利预测。不能把「10 倍市盈率以下」写成已验证事实，也不能自动下单 | [NVDA 125 美元抄底与 ARK 减持](reports/investment/2026/komereji-mmoptions-nvda-125-dip-ark/README.md) |
| 2026-11-24 | 作者把 MIT 18.S096/18.642 公开课的数学包装成 Claude skill `mit-trader`，仓库 README 展示在截至 2026-11-20 的真实数据上 51 条策略全部 REJECTED。课程存在，但不是 MIT 官方产品，也不是已验证交易系统；默认纸面、必须对该笔订单说 yes，不能自动下单 | [一人AI基金、策略工厂与 MIT Trader skill](reports/investment/2026/waveking-ai-prompt-trading-desk/README.md) |
| 2026-11-24 | 原帖给出「自相关为正且方差比＞1」才做 Polymarket 小时级 BTC 涨跌的规则，可讨论，但窗口未公开。所宣传的 119 天总盈利 259,925 美元与「单日最高 2,184 美元」在算术上互冲（259925÷119≈2184.24），且没有可核对钱包。这不是套利，不应连接钱包或自动下单 | [Polymarket 小时级自相关与方差比](reports/investment/2026/linda-polymarket-hourly-acf-vr/README.md) |
| 2026-11-24 | 既有结论保留：复职已由 8-K 与新闻稿证实，125 美元不是已验证安全抄底，高开后追买没有新规则。新增：官方 Q3 营收 1,158 亿美元、同比 103%，按直接客户总部计中国（含香港）110.50 亿美元约 9.54%；Q4 指引 1,300 亿美元且不计入中国数据中心计算收入。循环融资和期权暴利传闻不是可执行信号，后者未核证，不能自动下单 | [NVDA 125 美元抄底与 ARK 减持](reports/investment/2026/komereji-mmoptions-nvda-125-dip-ark/README.md) |
| 2026-11-24 | 黄仁勋回归后，作者称 A 股反弹已确立，光模块和 PCB 或将批量涨停不宜追，高开则等分歧做物理 AI。纳斯达克周一收盘较 10 月高点回撤 12.72%、NVDA 收涨 31.48% 可核对，但没有代码、仓位和可编码规则，这不是已验证机会，不能自动下单 | [黄仁勋回归后的 A 股反弹与板块轮动](reports/investment/2026/z007-huang-return-ashare-rebound/README.md) |
| 2026-11-24 | 反向并购、Q3 营收 742.7 万美元、RWA 640 万美元和 84% 毛利率可核对，但约 89% 的 Q3 营收是关联方，GAAP 净亏 1,020 万美元，逾 11 亿美元只是非约束性 LOI。0.28 倍 PS 不能证明低估，也不是已验证交易机会，不能自动下单 | [OPNW RWA 微盘股观察](reports/investment/2026/retiredxu-opnw-rwa-microcap-rerate/README.md) |
| 2026-11-24 | 事件新闻确实存在到达时差，B-PIPE 与 ApeWire 也是真实产品，但本轮未核「彭博独家早于官方」的时戳，也不能证明 ApeWire 直连彭博专线。Quote 上的一键交易面向链上市场，不等于美股 0DTE。这不是已验证优势，不能自动下单 | [0DTE 新闻时差与 ApeWire](reports/investment/2026/mm-options-nvda-0dte-newswire-latency/README.md) |
| 2026-11-24 | 作者用 8 个 Open-Meteo 模型给 Polymarket 城市最高气温档估概率，edge 达到 0.08 才用 1 USDC 买卖。规则公开、可讨论，但一天纸面 72 笔、+10.35 USDC 不是已验证盈利。shamubronze3 官方累计 +$10.2K 可见，不能证明这套公式，也不能证明扣费后的可复制净利。这不是套利，不应连接钱包或自动下单 | [天气多模型价值投注](reports/investment/2026/chenke-polymarket-weather-multimodel-valuebet/README.md) |
| 2026-11-24 | 既有核验保留：11-20 收盘 125.53 美元、贝森特 CBS 原话、特朗普希望请回的媒体引文不改写，「125 美元是已验证安全抄底」仍不成立。新增：8-K 与 11-23 新闻稿确认 11-22 起恢复黄仁勋职务，取代此前媒体所称董事长拒绝。Yahoo 在北京时间 11-24 00:12 的 167.87（+33.73%）是盘中价，不是 11-23 官方收盘。治理与合规调查未结束，高开后追买没有新规则，不能自动下单 | [NVDA 125 美元抄底与 ARK 减持](reports/investment/2026/komereji-mmoptions-nvda-125-dip-ark/README.md) |
| 2026-11-24 | 既有结论保留：成功标准是可解释的 results.tsv，不是可盈利策略，仓库写明不是实盘建议，本轮仍未独立复跑。新增：下载页公开了 v0.5.1 上 GLM-5.4（R31）对 Muse Spark 1.3 与 GLM-5.3（均为 R100）的对比，页面自述巅峰 Robust Sharpe 2.4524 / 1.8618 / 1.7246。轮次不同，作者称设计不严谨，且未打开 results.tsv。这只提高「做过对比并公开数据包」的证据，不能自动下单 | [Auto-Quant 研究循环](reports/investment/2026/traderalice-auto-quant-loop/README.md) |
| 2026-11-23 | 作者称 Grok Bot 用 5 个钱包和代理把 500 美元做到 6310 美元，但只提供加速录屏，没有公开规则和可核对钱包；文末是 GMGN/FOMO 邀请链。这不是已验证系统，也不是套利，不应自动下单 | [Grok Bot 全天自动交易 Meme 币](reports/investment/2026/linda-grokbot-meme-intraday/README.md) |
| 2026-11-23 | 把部分 ETF 仓位转到可转债、称接近历史最大回撤，有可讨论的债底保护逻辑；周五剔除双高后转债中位数 119.24 元、万得可转债等权本周 −7.24% 可核对，但自称年化 43% 和 14.79% 回撤无法独立验证，且带圈子/VIP 推广。这不是已验证系统，不能自动下单 | [转债接近历史最大回撤后的「三角」再配置](reports/investment/2026/z007-cb-maxdd-triangle-allocation/README.md) |
| 2026-11-23 | 一半 QQQ、一半个股与行业 ETF、闲钱持续投入美股的配置思路说得通，但自称周跌 11.76% 无法核对，也没有再平衡规则；标普周跌 8.61%、纳指周跌 10.02%、QQQ 同周约 −10.51% 可核对。这不是已验证系统，不能自动下单 | [一半 QQQ、一半个股与行业 ETF](reports/investment/2026/charles77xixi-qqq-half-stock-etf/README.md) |
| 2026-11-23 | 周五 QQQ 盘中低点 606.23 美元、收盘 608.45 美元可核对，「606 止跌」是盘中低点不是收盘；687 接近 11 月 13 日高点一带，587 与 TD6、约 3 周目标未独立复算。这是短线看法，不是完整交易系统，作者也写可以看空不做空，不能自动下单 | [QQQ 606/687/587 短线看法](reports/investment/2026/komereji-qqq-606-687-587-timing/README.md) |
| 2026-11-23 | 既有结论不变：官方债务表仍支持 2027-09-15 约 10.1 亿美元和 2028 年合计约 49 亿美元回售窗口，跌破成本不会自动强平。新增：@python_xxt 9 月长文讨论优先股现金成本和溢价可独立于 BTC 收缩，但当时结论是不适合做多也不适合做空；今日称 9 月起轻仓做空。9 月 17 日收盘 132.25 美元、11 月 20 日收盘 77.80 美元可核对，这不是可自动执行的规则 | [微策略回售窗口与卖压](reports/investment/2026/mstr-convertible-put-reserve/README.md) |
| 2026-11-23 | 既有结论不变：不是可执行套利，不能把钱包收益归因到所宣传规则。新增宣传账户 late-to-tomorrow 官方页累计约 +19.91 万美元、成交量约 940 万美元可核对，可见样本是已结算的五分钟涨跌且多为显示 −100% 的亏损单；「千台 Mac Mini、收益稳定」未验证，带推荐链接，不能自动下单 | [五分钟 BTC](reports/arbitrage/2026/polymarket-5m-btc-microstructure/README.md) |
| 2026-11-23 | 熊市 Meme 跌 70%–90% 后再按五项主观标准低吸，有可讨论的逆向逻辑，但没有公开回测和可核对钱包，多数暴跌币可能归零。文末是 GMGN 邀请链。这不是已验证系统，也不是套利，规则补全前不适合自动下单 | [熊市 Meme 低吸复利](reports/investment/2026/linda-meme-bear-dip-compound/README.md) |
| 2026-11-23 | WrongBy1Degree 官方页累计 PnL 为 +$33.4K，账户真实，但这是天气邻档方向投注，不是无风险套利。公开持仓同时有 YES 和 NO。原帖的 11 月命中率、盈利日和天气榜第一本次未验证。Rivo 样本远小于官方市场数，不能拿来替代官方盈亏。带推荐链接，不应跟单或自动下单 | [WrongBy1Degree 邻档温度](reports/arbitrage/2026/polymarket-wrongby1degree-adjacent-temp/README.md) |
| 2026-11-23 | 既有结论不变：YES+NO 小于 1 不是净利充分条件，平台累计盈亏不能自动等于锁定套利。新增：宣传样本 @bosona 是另一地址，官方页累计约 +$51.5 万可核对，但不能证明收益全部来自同时买入 YES+NO；公开持仓和第三方画像更像带库存的做市 | [mo-money 完整集合](reports/arbitrage/2026/polymarket-mo-money-complete-set/README.md) |
| 2026-11-23 | 仓库是 MIT 许可的 TradingView 指标，规则公开，并声明不下单、没有回测成绩。这是开盘首小时的方向性框架，不是已验证交易系统，也不应让 Grok Bot 自动下单 | [开盘首小时「两根K线定方向」回踩指标](reports/investment/2026/waveking-coil-reclaim-opening-hour/README.md) |
| 2026-11-23 | 2026-11-22 桥接铸币和随后的跨市场搬砖有公开报道交叉核对；The Block 追查到的例子是约 40 美元买入、约 17,670 美元卖出，不是「60 美元本金」的精确账本。桥储备当日已被搬空，存在回滚和合规风险，这不是可重复套利，不应参与或自动下单 | [Fusionist ACE 跨链桥 relabel 后的跨市场价差](reports/arbitrage/2026/fusionist-ace-bridge-dislocation/README.md) |
| 2026-11-23 | 摩根大通 11 月 20 日把行业生产成本中枢估在约 8.6 万美元，周五价格跌破 6 万美元、MARA 卖出 13,597 枚（约占 9 月 30 日持仓 40%）可核对。生产成本不是自动底部，「等最后一批矿机关机」只是推论，不能自动抄底 | [比特币「生产成本 8.6 万美元、市价约 6 万美元」与矿工卖币](reports/investment/2026/kkawsb-btc-miner-cost-gap/README.md) |
| 2026-11-23 | 纳斯达克与 NYSE Arca 计划于 2026-12-06 增加美东 21:00–04:00 夜盘、以限价单为主，使交易日接近 23 小时。这是市场结构变化，不是交易策略；原帖所引浑水「赌场」原话本轮未独立核到 | [纳斯达克与 NYSE Arca 的 23/5 夜盘（2026-12-06）](reports/research/2026/nasdaq-nyse-arca-23-5-trading/README.md) |
| 2026-11-23 | 对多数没有信息优势的个人，用低费率宽基指数、短期国债或现金、黄金或商品做分散配置并再平衡，是说得通的长期思路，但原文没有权重和产品，不能写成唯一数学最优解，也不能自动下单。牛顿「亏损两万英镑」和文中个股亏损案例本轮均未核成确定事实 | [跨资产低费率被动配置的“哑铃”思路](reports/investment/2026/python-xxt-barbell-passive-allocation/README.md) |
| 2026-11-23 | 官方仓库是 Apache 2.0 回测引擎和 51 个教学示例，自己写明不是实盘系统、不是投资建议、不保证样本外有效。托管页 2026-07-11 批次中，45 份绩效表有 7 个总收益为负、19 个夏普≤0、没有夏普≥1；原帖「全部盈利、用 Grok Bot 几分钟接入实盘」与官方说明和演示视频不符。这是投研工具，不能自动下单 | [QuantJourney 开源回测库](reports/investment/2026/irongiant-quantjourney-bt-library/README.md) |
| 2026-11-23 | 特朗普 11 月 20 日公开催降息有多家媒体引述，但未直接观看发布会录像；美联储公开文件未支持中国即将爆雷或高利率意在逼中国承压。公开文件无证据不等于证明内部绝无讨论。与美元潮汐报告交叉链接，不合并。这是宏观叙事核验，不是交易策略 | [白宫催降息与逼中国承压](reports/research/2026/wangyun-whitehouse-fed-china/README.md) |
| 2026-11-23 | 格力滚动税前股息率 7.32% 和本金算术基本成立，但年度现金分红折算不等于每月实际派息，历史股息率不保证未来，税后与持有期有关，新预案未实施。这是高股息本金测算，不是套利，也不是完整交易系统 | [格力 7.32% 股息率躺平测算](reports/investment/2026/kongyigc-gree-dividend-yield/README.md) |
| 2026-11-23 | 美债总额和付息压力可核对，但加息路径被夸大，主席讲话的情景分析被改写为刺泡承诺，全球收割没有证据。这是宏观叙事核验，不是交易策略 | [美联储加息与美元潮汐叙事](reports/research/2026/leelee-fed-dollar-tide/README.md) |
| 2026-11-23 | 部分交易所欧元 SEPA 充值确实暂停，但 KuCoin 明确提现及其他支付方式仍可用；没有银行名、文件或监管通报证明欧洲主流银行无差别封杀或全球出入金关闭。谨慎保留的限制：其他平台帮助页不是实际到账测试；机构托管上线也不直接证明零售出入金可用，不能拿其夸大反证。这是金融传闻核验，不是套利，也不是可执行策略 | [小电欧洲银行法币通道传闻](reports/research/2026/xiaodian-eu-bank-fiat-rails/README.md) |
| 2026-11-23 | 官方文档确认 Grok Bot 可接 Bitget 云端 MCP，独立账户且下单前确认；这只是执行层，不创造交易优势。原文与 Bitget 合作并带邀请码，标的是代币化美股而非股票直连。本研究未授权、未下单，不应无人值守交易 | [Bitget Agenthub MCP](reports/investment/2026/waveking-bitget-agenthub-mcp/README.md) |
| 2026-11-23 | VRT / CEG / VST 的多项官方财报、合同和周五跌幅可核对；亚马逊 20 年协议含 690MW（其中约 190MW 为新增），谷歌协议支持 890MW 新增核电。这是方向性板块观点，没有进出场规则，不能视为已验证机会 | [AI 电力与基础设施：VRT / CEG / VST](reports/investment/2026/python-xxt-ai-power-infra/README.md) |
| 2026-11-23 | 中国融资保证金 100% 降至 80% 由上交所公告确认，但 11 月 30 日才生效，周一开盘并不适用。台湾金管会限空措施 11 月 23 日起生效，财政部称国安基金已进场但未公布金额。韩国是约 10.76 万亿韩元稳定基金准备启动、并非已经买入。「黑色星期一能躲过」只是推论 | [周末亚洲稳市措施](reports/investment/2026/oragnes-asia-weekend-stabilization/README.md) |
| 2026-11-22 | 多 Bot 分工可用于受监督编程，但原帖的模型锁定和 API 标价省费假设不适用于 Grok Bot；Jev 脚本未实现，尚无可核验账单。这是投研/工程工具方法，不是交易策略 | [Grok Bot Harness 文件夹](reports/investment/2026/savvy-luvvvv-grok-bot-harness/README.md) |
| 2026-11-22 | 既有结论不变：黄金金字塔是方向性摊低成本规则，不是已验证交易系统。新增：作者晒出 BTCUSDT 永续 3 倍做多截图，开仓均价 58,344、标记价 61,247.8、未实现约 +14.90%，与价格变动乘 3 倍大体相符，但不是已实现收益，也没有仓位和交易所；杠杆与清算风险未出现在原黄金表中，不应自动下单 | [黄金金字塔式越跌越买](reports/investment/2026/yijiangren-gold-btc-pyramid-dca/README.md) |
| 2026-11-22 | 期权坤哥讨论周五 VIX 盘中触及 40 后的结构与日历价差。部分极值可核对，但绩效未复现，2022 年标普跌幅口径错误，规则不完整，不能当成已验证机会，不应自动下单 | [周五 VIX 盘中触及 40 与日历价差](reports/investment/2026/sober-vix40-structural-calendar/README.md) |
| 2026-11-22 | 既有结论不变：VIX 收盘阈值按 11-20 收盘尚未触发，QQQ 截图 +1.57% 是相对成本不是日历年收益，规则仍不完整。新增：公开的 TQQQ 长期收益宣传高于官方 2026-10-31 月末年化，400 倍与官方年化折算倍数不一致，不能自动下单 | [VIX>40 逆向加仓与 QQQ/TQQQ 长期配置](reports/investment/2026/vix-contrarian-qqq-tqqq/README.md) |
| 2026-11-22 | 既有结论不变：不是可执行套利，深度极薄，价差超过 11%，不能把显示折价写成已锁定净利。新增：Kraken 官方称成交保留、未发现入侵；转述帖仍是同一张订单簿，「1.7 万美元」不是新的更低价 | [Kraken BTC/CAD 盘口折价](reports/arbitrage/2026/kraken-btc-cad-dislocation/README.md) |
| 2026-11-22 | 源码与公开规则可核对：这是 VWAP 与 15 分钟 Supertrend 加成交量、实体过滤的方向性日内信号，默认每天最多 3 次；仓库与脚本页没有可核验的收益或完整进出场规则，不能视为已验证交易系统，不应自动下单 | [VWAP + 多周期 Supertrend 限次日内短线指标](reports/investment/2026/systemic-quant-vwap-supertrend-scalp/README.md) |
| 2026-11-22 | Kobeissi 图把周五标普标在 50 日均线下方 4.1 个标准差；周五收盘 6,910.39、约低于 50 日均线 9.4% 可核对，但 4.1 的公式未复算，「均值回归是大概率」只是推论，不是可执行交易系统 | [标普低于 50 日均线 4.1 个标准差](reports/investment/2026/kkawsb-spx-4sigma-mean-reversion/README.md) |
| 2026-11-22 | 文章给出了 BTC 5 分钟永续的双模型规则，但正文与交易舱截图规则不一致；展示的 +18.70% 写明是模拟盘且无回测，不能视为已验证交易系统，50 倍杠杆下不应自动下单 | [BTC 5 分钟双模型（GPT + Grok）](reports/investment/2026/chenke-btc5m-dual-model-bot/README.md) |
| 2026-11-22 | 0xboan 给出先用公开规则过滤、再让 Grok 读 X、最后由人签字的 Solana meme 币流程；文中成绩图标明不是真实运行，公开 GitHub 仓库为 0，且带有 FOMO 推荐链接，不能视为已验证交易系统 | [0xboan Solana meme 币筛查台](reports/investment/2026/oxboan-solana-rug-filter-desk/README.md) |
| 2026-11-21 | 作者黄金框架把黄金视为储值资产，并写明当前价位偏高、个人不会参与；文中 9 月 1 日 4434 美元更接近盘中价而非收盘，不能当成买入信号 | [黄金宏观周期框架](reports/investment/2026/jonylin-gold-macro-framework/README.md) |
| 2026-11-21 | 财报后 IV 回落可让方向正确的 Call 仍亏损；文中约 40% 亏损与 90%→50% 的 IV 没有交割单核验，这是风险教育不是已验证交易系统 | [财报 IV 回落与 VIX/IV/HV](reports/investment/2026/soberoption-earnings-iv-crush/README.md) |
| 2026-11-21 | Kobeissi 认为这是正常调整而不是 AI 泡沫破裂，并明确说不认为已经见底；文中多项数字未逐项复核，且作者推广付费订阅，不能自动执行 | [AI 调整还是泡沫破裂](reports/investment/2026/kobeissi-ai-correction-not-bubble/README.md) |
| 2026-11-21 | 作者承认公开 AI 实盘测试中亏钱的模型更多；提示词给出研究闸门和风控清单，但没有可独立核验的收益，不能视为已验证交易系统；通用助手不应按提示词自动下单 | [一人AI基金、策略工厂与预测市场提示词交易台](reports/investment/2026/waveking-ai-prompt-trading-desk/README.md) |
| 2026-11-20 | 已核验的机制里没有零风险、可直接照搬的稳定套利；实盘执行若要做，只能是隔离的确定性程序，通用助手不持有私钥、不下单 | [跨策略风险与 Bot 架构评估](reports/arbitrage/2026/cross-strategy-risk-and-bot-architecture/README.md) |
| 2026-11-20 | 三个天气账户经济口径为正，但高价 NO 的高胜率不是锁定收益；三段视频没有逐帧复核 | [天气市场](reports/arbitrage/2026/polymarket-weather-markets/README.md) |
| 2026-11-20 | AI V2 是方向性价值投注，不是无风险套利；没有公开钱包、源码或样本外成绩 | [AI V2 价值投注](reports/arbitrage/2026/polymarket-ai-v2-value-betting/README.md) |
| 2026-11-20 | 24 条链接收成 23 个独立帖；廉价 YES 的完整地址是 `0x6e1d5040d0ac73709b0621f620d2a60b80d2d0fa`，100 笔买入里有 31 笔 NO | [2026-11-20 去重索引](reports/arbitrage/2026/batch-2026-11-20-triage/README.md) |
| 2026-11-20 | 视频看板是 133.70 到 14,880.00 美元，与正文 68 到 75 万美元不一致；FOMO 未授权自动化仍是阻塞项 | [xmglia / FOMO](reports/arbitrage/2026/xmglia-fomo-ai-arbitrage-claims/README.md) |
| 2026-11-20 | 回测图按连续 5 年、无追加资金折算，复合年化约 6.56%，不是标题上的 12% | [foodloss / EA](reports/arbitrage/2026/foodloss-ai-trading-desk-ea-backtest/README.md) |
| 2026-11-20 | 67% 胜率、夏普 2.3 和 2,847 美元纸面周收益都是作者自述，没有钱包、代码或市场 ID | [强化学习择时](reports/arbitrage/2026/polymarket-rl-timing-claims/README.md) |
| 2026-11-20 | 区块 21960556 的原子多池循环历史上已成功；构建者转账远大于发起地址的净增加，没有 2026 年池状态模拟 | [以太坊区块 21960556](reports/arbitrage/2025/eth-21960556-multipool-atomic/README.md) |

套利分类总表、案例时间和证据状态见 [reports/arbitrage/README.md](reports/arbitrage/README.md)。投资类报告见 [reports/investment/README.md](reports/investment/README.md)。金融传闻核验见 [reports/research/README.md](reports/research/README.md)。

固定跟踪分支 `latest-reports` 已存在。它提供不随 PR 分支改名的阅读入口：套利索引是该分支上的 `reports/arbitrage/README.md`，投资索引是该分支上的 `reports/investment/README.md`，传闻核验索引是该分支上的 `reports/research/README.md`。本提交只更新 `latest-reports`，不合并 `main`。仓库里没有会自己写报告的定时任务，也没有自动监控或自动交易。

## 套利研究

新案例使用 [templates/arbitrage-report.md](templates/arbitrage-report.md)。这些文件只记录研究，不运行交易。

## 投资研究

方向性投资、配置、期权、择时、收益策略和投研方法放在 [reports/investment/README.md](reports/investment/README.md)，与 `reports/arbitrage/` 并列。这些笔记记录研究，不构成交易指令。

## 传闻核验

金融传闻与公开事实核验放在 [reports/research/README.md](reports/research/README.md)，与 `reports/arbitrage/`、`reports/investment/` 并列。这些笔记记录核验，不是套利，也不是可执行策略，不构成交易指令。
