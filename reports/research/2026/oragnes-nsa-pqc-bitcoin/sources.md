# 来源：NSA 后量子密码指引与比特币破解传言

所有时间在正文中换算为 Asia/Shanghai。抓取于 2026-12-03 12 时扫描。

## 原帖

- https://x.com/oragnes/status/2128283364155384235
  - 发布时间：2026-12-03T00:21:10.000Z（2026-12-03 08:21:10 Asia/Shanghai）
  - 附件：三张图片，本轮未把配图中的截图逐帧 OCR 成独立证据，结论以官方网页原文为准
- https://x.com/oragnes/status/2128307421743575378
  - 发布时间：2026-12-03T01:56:46.000Z（2026-12-03 09:56:46 Asia/Shanghai）
- https://x.com/KKaWSB/status/2128338296824901989
  - 发布时间：2026-12-03T03:59:27.000Z（2026-12-03 11:59:27 Asia/Shanghai）
  - 引用：https://x.com/anthropicai/status/2128328091781226844

## 本轮打开的页面

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| [NSA 2026-12-02 新闻稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | 本次打开全文开头及要领 | 前沿 SI 公司负责任披露影响部分现用密码系统的发现；要求 NSS 立即加速转向 PQC；提到 harvest now, decrypt later 和固件签名难以事后更新；继续落实 CNSA 2.0 | 未宣布比特币或 secp256k1 已被破解 |
| [CISA 联合声明 2026-12-02](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) | 本次打开 | ONCD、NSA、CISA 联合发布；当前评估认为近期 SI 进展不构成对现有相关密码技术的即时、广泛威胁；同时要求加快升级 | 不能把「不构成即时广泛威胁」读成「没有任何影响」 |
| [八家公司联名声明](https://openai.com/index/joint-statement-post-quantum-cryptography/) | 本次打开全文 | Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 支持加速迁移到 NIST PQC 标准 | 不是对某个币种的买卖建议 |
| [Satoshi：Re: Dealing with SHA-256 Collisions](https://satoshi.nakamotoinstitute.org/posts/bitcointalk/119/) | 本次打开全文 | 2010-06-14 20:39:50 UTC；完全破裂则可锁定事发前诚实链并换哈希；渐进削弱则可在预定高度切换并保存旧块新哈希 | 不能证明今天已经换算法，或 SHA-256 现已不安全 |

## 未打开

- 公司向美国政府披露的技术报告或漏洞细节
- 2015/2016 年 CNSA 套件官方 PDF 原文
- Anthropic 被作者称为「涉及格密码学」的那篇研究原文
- 各主要交易所、托管人或比特币客户端的 PQC 路线图

## 2026-12-03 16 时追加

- https://x.com/elonmusk/status/2128358091607642482 （「Very important to upgrade your cryptography...」，链接 NSA 新闻稿）
- https://x.com/elonmusk/status/2128373091260633307 （「Ur btc is safe (for now)」）
- https://x.com/oragnes/status/2128379107503403088
- https://x.com/oragnes/status/2128365296817938789
- https://x.com/miles_mazy/status/2128399085296066781
- https://x.com/KKaWSB/status/2128372705028366843
- https://bitcoin.org/bip/360/
- https://bip361.org/


## 2026-12-03 20 时追加

### 原帖与转述

- https://x.com/oragnes/status/2128421595085689262 （长文：https://x.com/i/article/2128408077972209664）
- https://x.com/BiteyeCN/status/2128404428218863677
- https://x.com/entropyIO/status/2128408550942855522 及被转发的 https://x.com/i/status/2128407538853159025
- https://x.com/entropyIO/status/2128408840421171652
- https://x.com/tychozzz/status/2128421423903600955
- https://x.com/chenke20266/status/2128421662634992084
- https://x.com/innomad_io/status/2128451578759958877
- https://x.com/yijiangren/status/2128462667841192152
- https://x.com/MinLiBuilds/status/2128462017757659555
- https://x.com/HoodyLiu/status/2128446182771044523
- https://x.com/AlchainHust/status/2128443809612919279

### 本轮打开的页面

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography | 本次打开新闻稿 | 2035 年总体目标；高价值和高影响系统 2030 年完成密钥建立、2031 年完成数字签名迁移 | 不是比特币已被破解的证据 |
| https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf | 本次检索并阅读官方 PDF 中关于时间表的段落 | 历史迁移通常 10–20 年；EO 14412 与 OMB M-26-15 的 2030/2031 截止日期 | 不能把联邦系统时间表写成比特币协议激活日 |
| https://blog.cloudflare.com/pq-is-still-safe | 本次打开 2026-12-01 全文 | Anthropic 格密码论文为理论研究；已部署 ML-KEM/ML-DSA 仍被评估为安全；发文日人类流量的 73% 已使用后量子加密 | 不能用这篇博客否定 NSA 要求提前迁移 |
| https://www.coindesk.com/markets/2026/12/03/bitcoin-sinks-to-lowest-since-2024-as-nsa-and-cloudflare-warnings-stoke-cryptography-fears | 本次打开，文内时间为 2026-12-03 06:48 ET | 报道自 UTC 午夜最多约跌 11%、一度跌破 53,000 美元；清算、ETF 流入和贵金属对比 | 文章里同时出现过约 55,211.79 美元的页面行情戳，不能指定唯一现价 |
| crypto.news 等对 Hunter Beast 减持的报道 | 本次检索并阅读转述 | @cryptoquick 称因无法承受波动卖出一部分，并称没有内幕 | 不能把未证明归属的大额转入写成他的卖单 |

## 2026-12-04 00 时追加

- https://x.com/oragnes/status/2128504292642562150
- https://x.com/EV_Trapper/status/2128368929223438652
- https://x.com/MrRyanChi/status/2128514576891166866
- https://x.com/chenke20266/status/2128522123136442421

本轮打开了 EV_Trapper 原帖和 MrRyanChi 长文全文。挑战图中的题目格式与 oragnes 转述方向一致，但本轮没有把图片中的全部数学符号做成逐字校对表。各链迁移时间表、CIRG 估算和 Coinbase 约 690 万枚统计未打开原始来源。



## 2026-12-04 04 时追加

- [@yijiangren 2026-12-04 00:16:51 Asia/Shanghai](https://x.com/yijiangren/status/2128523870730944812)，引用 CZ 原帖。已读全文。
- [CZ 原帖](https://x.com/cz_binance/status/2128499619986657387)。已读全文。
- BNB Chain 官方博客 2026-12-03：https://www.bnbchain.org/en/blog/bnb-chains-next-steps-in-post-quantum-security 本次打开全文。支撑：4–8 周是测试网目标，约 2027 年 1 月；尚未宣布主网激活日；BEP-713 / BEP-736；用户现阶段不必转移资金。不支撑：把 CZ 的「4 到 8 周转向 PQC」写成主网已经切换。
- [@RachidSettas 01:00:02](https://x.com/RachidSettas/status/2128534736201212296)。已读全文；联名声明和论文与既有材料重复，RSA-2048 传闻在原文中也写明未证实。
- [@blackanger 引用 oragnes 减持帖](https://x.com/blackanger/status/2128555119474274679)；[@blackanger 蜜罐帖](https://x.com/blackanger/status/2128543173421195445)。未超出既有补充范围。
- [@MrRyanChi 转发 connectfarm1](https://x.com/MrRyanChi/status/2128554012471386397)，https://x.com/connectfarm1/status/2128509587531968556 。已读可见正文。

## 2026-12-04 08 时追加

- [@oragnes 04:19:53](https://x.com/oragnes/status/2128585034064167256)，引用联盟原帖。已读全文。
- [Bitcoin Security Consortium 原帖](https://x.com/BTCconsortium/status/2128559616460194182) 发布于 2026-12-03T18:38:53.000Z。本次打开全文（含 note_tweet）。支撑：公开材料未证明对 secp256k1 的可实际执行攻击，也未把 SHA-256 卷进公开声明；区分 harvest-now-decrypt-later 与比特币授权花费。不支撑：把联盟声明写成新的破解证明或「已经绝对安全」。
- [@oragnes 08:00:01](https://x.com/oragnes/status/2128640429356695883)。已读正文；配图未逐帧做成语录年表。
- [@tvytlx 07:05:00](https://x.com/tvytlx/status/2128626584911519769)，引用 Cloudflare 联名声明帖。已读全文；联名声明与既有材料重复，基础设施换锁时间表是评论。
- Strategy 2026-07-23 新闻稿：https://www.strategy.com/press/leading-financial-institutions-bitcoin-companies-launch-the-bitcoin-security-consortium_07-23-2026 本次打开全文。支撑：九家创始成员名单；三年合计 1500 万美元为成员各自独立认捐；联盟不主导协议。不支撑：把 1500 万写成已到账的统筹资金池，或本轮新承诺。
- CNBC 2026-12-03 收盘综述，页面更新 4:34 PM EST：https://www.cnbc.com/2026/12/03/stock-market-today-live-updates.html 本次依据检索到的收盘段落核对主要股指和部分个股。道指、标普、纳指收盘可对美联社同日整理：https://apnews.com/article/wall-street-stocks-dow-nasdaq-0db2db40f8cd6c091c4a099bd5dea407
- 本轮未打开 Anthropic、闪迪或量子概念小盘的交易所官方收盘价单，也未打开各成员 1500 万美元认捐的拨付账单。

## 2026-12-04 12 时扫描补录

- https://x.com/oragnes/status/2128649228260130874 （2026-12-04 08:34:59 Asia/Shanghai）
- https://x.com/oragnes/status/2128650991667204553 （2026-12-04 08:41:59 Asia/Shanghai）
- https://x.com/oragnes/status/2128662418243145818 （2026-12-04 09:27:23 Asia/Shanghai）
- https://x.com/oragnes/status/2128682209901261220 （2026-12-04 10:46:02 Asia/Shanghai）
- Matt Corallo 原帖：https://x.com/TheBlueMatt/status/2128598941738709310
- CoinDesk，2026-12-03：https://www.coindesk.com/markets/2026/12/03/bitcoin-core-developers-promise-quantum-fix-proposals-by-end-january-2027
  - 本轮打开。核对「最高优先级」和「2027 年 1 月底前起草提案」的表述；并转述金融时报称联合宣布的发现未破解 RSA-2048。
- Rob Joyce 的公开评论本轮只对照了 TokenPost 等报道的转述，未打开讲话逐字稿。


## 2026-12-05 00 时扫描补录

- https://x.com/oragnes/status/2128829646519349555 （2026-12-04 20:31:54 Asia/Shanghai）
- https://x.com/oragnes/status/2128839147234468092 （2026-12-04 21:09:39 Asia/Shanghai）
- https://x.com/dario_nakamoto/status/2128830798987993449 （2026-12-04 20:36:28 Asia/Shanghai）。假设演算原文。本轮未核其是否为 Lightning Labs 开发者。
- Stacks Labs 博客，2026-12-04：https://www.stacks.co/blog/next-on-the-stacks-pq-roadmap-protected-block-production-and-assets-by-april-2027
  - 本轮打开。核对 2027 年 4 月区块授权与可选择加入的资产保险库目标，以及原生签名排在 2027 年下半年。

## 2026-12-05 16 时扫描补充

- https://x.com/AYi_AInotes/status/2129096242084925740 及其跟帖 https://x.com/AYi_AInotes/status/2129096249462649154
- 被引用原帖 https://x.com/star_okx/status/2129049239540146647
- 二次报道只作存在性背景，例如 https://thedefiant.io/news/security/okx-offers-10-million-or-more-for-proposed-quantum-fund
- 本轮没有打开一份已经设立的基金章程或拨款凭证。

## 2026-12-06 00 时扫描补充

- https://x.com/Xuegaogx/status/2129229524890157330 ，引用的币安中文账号文章 https://x.com/i/article/2129129096710074368
- https://x.com/yijiangren/status/2129245218868511050 ，再次引用 https://x.com/star_okx/status/2129049239540146647
- https://x.com/oragnes/status/2129226949650461020 ，并引用其此前已在笔记中出现的 https://x.com/oragnes/status/2128307421743575378
- https://x.com/AYi_AInotes/status/2129231038505189792 及跟帖 https://x.com/AYi_AInotes/status/2129231045450944673
- 币安官方公告（本轮请求返回 202、正文为空，故不以逐句文本为 A）：https://www.binance.com/en/support/announcement/detail/b22b2ee7892c40daa7033f7c9298955a
- 二次报道只作方向对照，例如 Investing.com、The Defiant、Cointelegraph 对冷钱包迁移和至少 1000 万美元承诺的转述。
- 中本聪关于丢失比特币和签名算法迁移的 Bitcointalk 档案页本轮未重新打开。

## 2026-12-06 08 时扫描补充

- OpenAI 联合声明全文，2026-12-05：https://openai.com/index/joint-statement-recent-advances-cryptography/
- Anthropic 同文：https://www.anthropic.com/news/joint-statement-cryptography
- https://x.com/AnthropicAI/status/2129264898932899987
- https://x.com/oragnes/status/2129326659484737666
- https://x.com/KKaWSB/status/2129332232850735448
- https://x.com/dotey/status/2129365734069329958 （正文转述声明，但引用帖 2128932614069444731 是预训练 loss 曲线，不是声明原帖）
- https://x.com/Smartpigai/status/2129341230794596674
- AP、BBC、The Verge 同日报道只作存在性对照，结论以两家官网声明原文为准。

## 2026-12-06 20 时补充

| 来源 | 访问结果 | 支撑的主张 | 明确不支撑的主张 |
| --- | --- | --- | --- |
| [Matt Huang 长文](https://x.com/matthuang/status/2129274509308088643)（2026-12-06 01:59:37 Asia/Shanghai） | 已读全文 | 理论性、经典而非量子；今天尚非迫在眉睫；威胁取决于「如果被改进」；这是简报后的理解 | 不是已发表的实用攻击，也没有点名某一条曲线已被攻破 |
| [转发摘要 @entropymarkets](https://x.com/entropymarkets/status/2129491424857231697) / [@entropyIO](https://x.com/entropyIO/status/2129492395133927462) | 已读 | 方向上对应「普通计算机上的理论攻击」 | 省略了「尚非迫在眉睫」和「若被改进」 |
| [马斯克 12-03 14:17](https://x.com/elonmusk/status/2128373091260633307)、[12-04 18:19](https://x.com/elonmusk/status/2128796425622552680)、[12-05 回复 Tyler](https://x.com/elonmusk/status/2129035369157210433) | 已读原文 | 「暂时安全」「目前没有即时风险」以及对 Winklevoss 升级时间表的 💯 | 不是技术证明或买卖信号 |
| [@tetsuoai 密钥空间原帖](https://x.com/tetsuoai/status/2129182671544947039) | 已读全文 | 作者给出约 10^77 的密钥空间和暴力穷举估算 | 本轮未取到马斯克对该帖英文原回复的 ID |
| [KKaWSB 转述 DocumentingBTC 视频](https://x.com/KKaWSB/status/2129509373550702635) | 已读帖文 | 「一天一把则约 60 年」的算术可以复算 | 不能把假设速率写成安全边界，也未独立核对地址清单 |
| 特斯拉股东大会转述，如 [Bitcoin.com](https://news.bitcoin.com/featured/elon-musk-bitcoin-long-term-future-good-engineered-scarcity-tesla/) | 本轮打开二次报道 | 「长期前景是好的」「工程化稀缺性」的引述 | 未打开官方逐字稿 |
| [@tvytlx 对联合声明的长文](https://x.com/tvytlx/status/2129550170006409642) | 已读 | 与 08 时已核声明同向 | 无新的可核事实，不单开段落 |


## 2026-12-07 04 时扫描补充

- [@AYi_AInotes 主帖](https://x.com/AYi_AInotes/status/2129621322460541058)，2026-12-06T16:57:44.000Z（2026-12-07 00:57:44 Asia/Shanghai）。已读全文，并引用 Anthropic 原帖。
- [@AYi_AInotes 跟帖](https://x.com/AYi_AInotes/status/2129621325287473363)，2026-12-06T16:57:45.000Z（2026-12-07 00:57:45 Asia/Shanghai）。
- [@AnthropicAI 原帖](https://x.com/AnthropicAI/status/2129264898932899987)，2026-12-05T17:21:26.000Z（2026-12-06 01:21:26 Asia/Shanghai）。正文指向 Anthropic 官方页。
- [OpenAI 联合声明全文](https://openai.com/index/joint-statement-recent-advances-cryptography/)，标注 December 5, 2026。本轮再次打开全文。
- [Anthropic 同文](https://www.anthropic.com/news/joint-statement-cryptography)，标注 Dec 5, 2026。本轮再次打开全文。
- [@Crypto_146827](https://x.com/Crypto_146827/status/2129613434719485952)，2026-12-06T16:26:23.000Z（2026-12-07 00:26:23 Asia/Shanghai）。已读全文。附件为视频，本轮未逐帧核验，记为 D。
- [@KKaWSB 转述特斯拉股东大会](https://x.com/KKaWSB/status/2129626249081520450)，2026-12-06T17:17:18.000Z（2026-12-07 01:17:18 Asia/Shanghai）。配视频来自 https://x.com/ZhouTalks/status/2128687045543596224/video/1 ，不是特斯拉官方逐字稿。
- 未打开：孙宇晨采访原片或逐字稿、美国加密资产立法进度的官方说明、任何「华尔街因这份声明卖币」的持仓或成交数据。
