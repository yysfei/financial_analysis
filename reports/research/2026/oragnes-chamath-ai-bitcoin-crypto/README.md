# AI 会不会破解比特币密码学：传闻、论文和澄清需要分开看

- 归档日期：2026-11-28 Asia/Shanghai（12 时扫描）
- 最近更新：2026-12-01 Asia/Shanghai（00 时扫描）：密码学家 Nadim Kobeissi 称已拿到 Anthropic 拟于本周公布的密码分析论文，认为结果重要、不涉及 RSA，且不认为会冲击当前部署的比特币或以太坊。流传题目指向格上的量子算法，The Block 称其 SHA3-256 与 Kobeissi 公布的标题哈希一致。论文本身本轮仍未发布。原结论不变
- 市场与标的：比特币所使用的椭圆曲线签名（ECDSA / Schnorr，secp256k1），以及更广义的公钥密码学。不是某个交易所产品的交易系统
- 策略类型：加密资产安全与宏观叙事核验。不是套利，也不是可执行的做多或做空规则
- 案例时间：本窗口内 [@oragnes](https://x.com/oragnes/status/2126483427323191350) 2026-11-28 09:08:51、[@AYi_AInotes](https://x.com/AYi_AInotes/status/2126481622644019263) 09:01:41、[@oragnes](https://x.com/oragnes/status/2126518913093767325) 11:29:52 引用 [@QwQiao](https://x.com/QwQiao/status/2126360634656715189)，以及 [@oragnes](https://x.com/oragnes/status/2126526928953962772) 12:01:43 引用 Chamath 长文。09:08 一则还引用了作者 11 月 27 日 09:00 的更早长文
- 研究状态：Chamath 2026-11-27 的文章《Will Bitcoin inevitably go to zero?》存在。Anthropic 官方研究页确认 Claude Mythos Preview 在约 60 小时内改进了对后量子候选方案 HAWK 的攻击，并把 HAWK-256 的有效密钥强度大约减半，同时写明 HAWK 并非已部署系统、对简化版 AES 的结果也不等于攻破完整 AES。Alpöge 与 Claude 合作的黎曼猜想形式化证明有 Lean 社区和媒体报道，K33 明确写它本身不提供攻击密码学的方法。Aaronson 11 月 27 日博文写：他掌握的具体信息是实验室即将公布一项重大的理论密码分析突破，但「不会给任何当前已部署的密码系统带来迫在眉睫的危险」；至于会立即造成危险的破解传闻，他没有可执行的具体信息。目前没有公开证据表明比特币的椭圆曲线密码已被攻破。把这些消息翻译成「比特币将归零」或「恐惧消退后会爆炸式上涨」，都不是已验证交易规则
- 证据等级说明：A 本次打开的官方或作者原文，C 媒体转述和未独立复核的数学证明审查，D 未验证的实验室内部传闻、Cassie Heart 等个人声明
- 是否复用既有报告：否。与 [比特币安全预算](../python-xxt-btc-security-budget/README.md) 都讨论比特币长期安全，但那篇是矿工补贴与手续费结构，本篇是密码学与 AI 传闻，不合并；交叉链接
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。不要连接钱包，也不要自动下单。它不构成对任何密码系统安全性的保证。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-11-28 08:15:30 至 12:10:42 Asia/Shanghai（UTC 2026-11-28T00:15:30.000Z 至 2026-11-28T04:10:42.000Z）。上一轮成功扫描的 newestId `2126468831472468207` 出现在 08:10:51，本轮完整取回，没有实质缺口。时间线新内容 194 条；书签仍为 98 条，与 08 时扫描的 id 及顺序完全相同。2026-11-28 是星期六，A 股、港股和美股均休市；美股最近一个交易日是 11 月 27 日（感恩节后次日）。

## 结论

本窗口里，时间线几乎同时出现了几条互相引用的叙事：AI 实验室可能掌握密码学突破、比特币因此被砸盘或将归零，以及相反的判断——一旦「AI 恐惧」消退，行情会回到「本该有的位置」。需要把已经公开的数学和工程结果、当事人口头澄清、以及尚未证实的传闻分开。

**Chamath 的文章是存在的，核心逻辑是「安全只是因为已知攻击太慢」，不是已经找到了比特币私钥。** Social Capital 研究页 2026-11-27 文章《Will Bitcoin inevitably go to zero?》写：没有任何互联网系统是绝对安全的；一种系统被称作安全，只是因为已知最快的破解方法不切实际地慢。他回顾 1994 年志愿者用约 8 个月分解一个 129 位 RSA 数，速度远快于 1977 年的估算，并强调比特币签名基于椭圆曲线而不是大整数分解，但「核心思想相同」：新的数学方法可能把工作量一下子降低很多个数量级（A）。英语区报道还转述他称押注比特币等于押注 AI 改进不会突破这些难题，以及 Michael Saylor 的回应：若 AI 真能破解加密，受冲击的是整个数字商业，比特币可以升级到下一代算法（C）。这些是情景讨论，不是已经发生的链上失窃或协议破裂。

**已经公开的「吓人证据」，官方自己划了边界。** Anthropic 2026-07-28 研究页《Discovering cryptographic weaknesses with Claude》确认：Mythos Preview 约 60 小时改进了对 HAWK 的攻击，把有效密钥强度大约减半；同时写明 HAWK 只是 NIST 后量子候选、并未部署，因此「对今天的生产系统没有实际影响」。对简化版 AES 的加速也不等于攻破完整 AES（A）。关于黎曼猜想，公开报道称 Levent Alpöge 与 Claude 合作完成形式化证明，并由 Lean 检验；学术审查仍在进行的表述见 K33 等报道（C）。K33 2026-11-27 的分析写：这项证明本身没有为攻击比特币密码学提供方法；即便将来有人证明 P=NP，也不等于交出一个快到能在实践中恢复私钥的算法（A/C）。比特币使用 secp256k1 上的 ECDSA/Schnorr，与 RSA、与 HAWK 都不是同一类问题。原帖里 oragnes 后来也写到了这层区分。

**Aaronson 的原话，比「实验室已经能破解 RSA / 比特币」要窄。** 他在 2026-11-27 的博文《Every call》中写：有具体信息表明实验室即将发布一项重大的理论密码分析突破，但这项突破「will not lead to imminent danger for any currently deployed cryptosystems」；另外还听到许多关于更危险突破的传闻，他必须严肃对待，但「没有具体、可执行的信息」（A）。AYi 长文把「OpenAI 发了约 400 篇数学论文却几乎没有密码学」写成反常信号，并转述「可能已解决大数分解」的传闻；这与 Aaronson 本人对「多项式时间分解已被掌握」的保留态度不是同一件事。把博文压缩成「AI 已经能打破当今密码学」，属于过读。

**「昨晚砸盘是因为这个」和「恐惧消退后会爆炸式上涨」，都没有被验证。** MarketAlleys 记录的 11 月 27 日收盘里，比特币较前收跌 1.63% 至约 59,818.95 美元，只能说明当天价格下跌，不能证明原因是密码学传闻（C）。oragnes 11:29 引用 QwQiao 的六点澄清——P 未必等于 NP、证明未必构造出算法、算法未必跑得够快、攻破 RSA 不等于攻破 ECC、有些问题可能本来就没有高效解——与 K33 的层次一致，是限制性说明，不是多头口号。把这些限制理解完之后再写「行情将爆炸式上涨、回到本该有的位置」，仍然是方向判断，没有价位、仓位和失效条件。

11 月 27 日 09:00 那篇更早的 oragnes 长文还转述了 Quilibrium 创始人 Cassie Heart 关于离散对数工具、以及 Ledger CTO 听到 Ring-LWE 传闻等说法。这些声明本轮没有独立技术复核，记为 D，不能当成已经出现的 ECDSA 破译。

这不是可执行的做空或抄底理由。即使同意长期要关注密码学变迁，翻译成期货、期权或现货交易，还要面对流动性、资金费和协议升级路径，原文都没有给出。Grok Bot 不能连接钱包或自动买卖比特币。

## 风险与可执行性

把不同数学问题混为一谈，会夸大或缩小真实风险。形式化证明、候选算法上的学术攻击、以及「即将公布但不威胁现有系统」的理论结果，都不能直接改写当前密钥安全假设，也不能保证永远不会出现真正的突破。反之，用「可以升级算法」来忽略迁移成本、协调风险和已暴露公钥的历史交易，也不完整。不适合自动化交易；自动化最多只能追踪官方披露和协议升级公告。

## 2026-11-30 00 时扫描更新

本更新写入同一目录，不新开报告。访问时间均为 2026-11-30 Asia/Shanghai。原结论仍然成立：没有公开证据表明比特币或其他主流链的签名方案已被攻破；Aaronson 本人也把即将公布的理论进展，与「对已部署系统构成迫在眉睫的危险」区分开。本节只补充密码事件审查小组（CIRG）上线和 Coinbase 的声明。没有下单，也没有连接钱包。

[@oragnes](https://x.com/oragnes/status/2127059778807759070) 在 2026-11-29 15:19:04 UTC（23:19:04 Asia/Shanghai）写：密码学界突然成立 21 人小组，人工智能破解加密的传闻可能要有答案了；官网列出包括斯坦福大学 Dan Boneh、约翰霍普金斯大学 Matthew Green、麻省理工学院 Yael Tauman Kalai 等人，工作范围是如何披露密码破解、如何通知受影响的人，以及如何规划密码系统的安全韧性。配图是官网中文译文，可见「即将发布的声明」和成员名单。随后 [@entropyIO](https://x.com/entropyIO/status/2127059395586801748) 转发了 @entropymarkets 的快讯，并给出 https://cirg.org/ 。oragnes 另一帖把这件事和不明飞行物新闻并列，不增加核验信息。

**CIRG 是真的，但它现在没有宣布任何破解。** 本次打开 [cirg.org](https://cirg.org/) ：团体全称 Cryptography Incident Review Group，自我定位是审查并帮助应对密码分析进展，就如何披露破解、如何与受影响方沟通、如何规划密码韧性提供建议；欢迎向 contact@cirg.org 联系。Statements 一栏只有「Forthcoming statement」。成员共 21 人，与官网一致，其中包括 oragnes 点名的 Boneh、Green 和 Kalai，也有 Justin Thaler（Georgetown University and a16z）等。成员以个人身份列出，所属机构仅供识别（A）。因此，「21 人小组上线」成立；「即将发布的声明已经等于加密被破解」不成立。小组的存在，更接近为将来万一需要披露做准备，而不能倒推已经发生了可用的因子分解或椭圆曲线攻击。

**Coinbase 11 月 28 日的公开声明，与「马上不能用」相反。** [Coinbase《AI and cryptography: What we know and how we protect client assets》](https://www.coinbase.com/blog/ai-and-cryptography-what-we-know-and-how-we-protect-client-assets) 写于 2026-11-28：客户资产是安全的；尽管过去一周传言很多，公司目前不认为存在对现代系统所依赖密码学构成立即、现实威胁的人工智能突破；关于多项式时间大数分解的传闻尚未被公开澄清所证实；迄今没有人公开展示对主流区块链签名方案的实用破解；人工智能辅助研究只对 RSA 分解有温和改进，而区块链并不使用 RSA（A）。这与原报告引用的 Aaronson 边界一致，也与把 CIRG 上线读成「答案就是已经被破解」相冲突。Coinbase 作为托管机构有利益关系，应单列，但它至少说明：一家大型托管商在 CIRG 出现前后，公开否定了「立即威胁」。

因此，原报告关于「归零或爆炸式上涨都不是可执行规则」的结论不因 CIRG 上线而改变。应继续观察该小组真正发布的声明内容，而不是把占位页当成已经披露的事件。不能连接钱包或自动下单。

## 2026-11-30 08 时扫描更新

本更新写入同一目录，不新开报告。访问时间均为 2026-11-30 Asia/Shanghai。原结论仍然成立：没有公开证据表明比特币或其他主流链的签名方案已被攻破；CIRG 上线也不等于已经披露破解。

本窗口内 [@KKaWSB](https://x.com/KKaWSB/status/2127152413148852673) 在 2026-11-29 21:27:10 UTC（2026-11-30 05:27:10 Asia/Shanghai）转述：Steve Weis 发了 CIRG 链接后加密圈震动，随后 Weis 澄清这是独立组织、不是 Anthropic 的，发帖不是在暗示什么；并转述马斯克称有人向他说起过 RSA 被破解，以及 Adam Back 称 SHA-256 和椭圆曲线不受影响。本轮打开的是 Weis 本人的帖，而不是把转述当成原文。

**Weis 的澄清可以核对。** [@sweis](https://x.com/sweis/status/2127076530337747130) 在 2026-11-29 16:25:38 UTC（2026-11-30 00:25:38 Asia/Shanghai）写道：To be clear, this is an independent review group for cryptography work, not an Anthropic group. My post should not be taken as any sort of announcement or intentional vague post. I like the group's goal and shared it. I should have added this context.（A）同一段时间他还写，自己只是在分享这个新团体的链接，认为未来会需要这类审查和发表渠道（A）。这条澄清落在上一轮 04 时扫描的时间窗内，当时没有写入本篇；本轮因 KKaWSB 的转述予以补记。

**CIRG 声明页本轮仍然没有内容。** 本次再次打开 https://cirg.org/ ，Statements 一栏仍是 Forthcoming statement；https://cirg.org/statements/1/ 写明 This statement has not been published yet（A）。因此，08 时扫描并不改变 00 时的判断：小组是真的，声明还没有发布，不能写成加密已被破解。

**对 Adam Back 和马斯克的转述，本轮没有核到与原文完全对应的单帖。** 本轮打开了 @adam3us 近日帖文，可见他对相关传闻持怀疑态度，例如写 it's not happening，并讨论椭圆曲线暴力破解的工作量量级；但没有找到一句与「SHA-256 和椭圆曲线都不受影响」逐字对应的原文，因而不把这句升为已核验引语（D）。马斯克的原话本轮也没有独立打开。KKaWSB 的转述可以提示去核对，不能代替原帖。

Weis 还转发过一条称引述 Dan Boneh 的内容：Until we learn something new about our standard cryptographic systems, nothing has changed。本轮没有打开 Boneh 的原始出处，记为 C。即便这句话后来对得上，也与既有结论一致：在新的公开结果出现之前，不能把传闻写成已发生的破解。

因此，原报告关于「归零或爆炸式上涨都不是可执行规则」的结论不变。应继续等待 CIRG 真正发布的声明，而不是把转述或占位页当成已经披露的事件。不能连接钱包或自动下单。



## 2026-11-30 12 时扫描更新

本更新写入同一目录，不新开报告。访问时间均为 2026-11-30 Asia/Shanghai。原结论仍然成立：没有公开证据表明比特币或其他主流链的签名方案已被攻破；CIRG 上线也不等于已经披露破解。本节只补充本窗口内对 RSA-2048 传闻的新转述，以及本次打开的 VP ≠ VNP 仓库记录。没有下单，也没有连接钱包。

本窗口内，[@BiteyeCN](https://x.com/BiteyeCN/status/2127254371255877671) 在 2026-11-30 12:12:19、[@oragnes](https://x.com/oragnes/status/2127205871512113350) 在 08:59:35 及其后续 [@oragnes](https://x.com/oragnes/status/2127213562615767545) 在 09:30:09、以及 [@TinkerBofe](https://x.com/TinkerBofe/status/2127242969044709556) 在 11:27:00，继续讨论「顶尖实验室可能已破解 RSA-2048」。Biteye 引用了 @franzbruckhoff 11 月 28 日的长帖。这些帖把马斯克「从多人处听说」和 CIRG 成立再次并置，但没有提供比 08 时扫描更新的 CIRG 声明。

**11 月 23 日确实出现了 VP ≠ VNP 的公开主张，但这不是 RSA-2048 已被实战破解。** 本次打开 Anthropic 仓库 [anthropics/formal-math](https://github.com/anthropics/formal-math) 的提交 `918c8e2778aee18b0283dc5a33ed39ab3cd63a96`：说明为「vp-vnp: VP != VNP, paper and Lean proof」，作者 steinke-ant，时间为 2026-11-23T20:04:44Z，并包含大量 Lean 文件（A）。OpenAI 仓库路径 `openai/math` 下存在目录名 `VP-and-VNP-are-different-November-23-2026` 的预印本页面，本次打开该 GitHub 页时正文没有抽出，故不把 OpenAI 文稿的具体定理写成已读原文（C/D）。VP 与 VNP 是代数电路复杂度里的问题类，常见理解是它接近「P vs NP」在代数计算中的对应物。Biteye 写：两家公司此次尝试证明的是某些问题无法被高效求解，并没有找到破解密码的计算捷径。就「这不是一份实用的分解算法」这一点，与已打开的提交说明并不冲突。本轮没有审查 Lean 证明是否被学术界接受，也不把仓库的存在写成「P ≠ NP 已被证明」（D）。

**比特币不使用 RSA，这一区分再次出现，且与既有结论一致。** Biteye 引用的 @franzbruckhoff 长帖写：比特币使用 secp256k1 椭圆曲线加 SHA-256，RSA 被破解不会直接推出私钥失守；AES、Signal 等也不因此自动失效。oragnes 09:30 的跟进同样把银行、证书和代码签名列为 RSA 情景下的受冲击领域，并再次写明比特币和以太坊主流账户签名使用椭圆曲线。这些层次在原报告和 00 时、08 时更新里已经写过，本轮没有新的链上失窃或协议破裂证据。

**若干概率和研讨会细节本轮没有独立核对。** Biteye 转述斯坦福应用数学博士 Fred Krueger（@dotkrueger）认为，未来十年内 AI 解决 P vs NP 的概率约为 15%，即使成功也有九成概率是证明 P ≠ NP。本轮没有打开 Krueger 原帖，记为 C。oragnes 写到 11 月 16–17 日 MIT CSAIL 闭门研讨会日程曾出现解读 Anthropic 成果的讨论，本轮没有打开该日程原件（D）。CIRG 声明页在 08 时扫描时仍为「尚未发布」；本轮没有再次打开 https://cirg.org/ ，不把「此时此刻仍未发布」写成新的 A 级复核，但本窗口也没有出现与官方声明矛盾的新材料。

因此，原报告关于「归零或爆炸式上涨都不是可执行规则」的结论不变。VP ≠ VNP 的公开仓库值得跟踪，但不能把它翻译成「银行或比特币已经被破解」。不能连接钱包或自动下单。


## 2026-12-01 00 时扫描更新

本更新写入同一目录，不新开报告。访问时间均为 2026-12-01 Asia/Shanghai。原结论仍然成立：没有公开证据表明比特币或其他主流链的签名方案已被攻破。本节只补充 Kobeissi 对即将公布论文的说明，以及本窗口内把「RSA 已被攻破、币圈归零」继续放大的转述。没有下单，也没有连接钱包。

[@oragnes](https://x.com/oragnes/status/2127390103064711357) 在 2026-11-30 21:11:40 写：Anthropic 的密码学突破是真的，但不是 RSA；密码学家 Nadim Kobeissi 称已拿到拟发表研究成果的副本，评价为确实有结果且意义重大，并预计 24 小时内、最迟本周公布。[@Will_Yang_](https://x.com/Will_Yang_/status/2127420616018161865) 在 23:12:55 进一步写：从流传题目看，论文涉及求解特定格问题的量子算法，多种后量子方案的安全性取决于这类问题有多难解；Kobeissi 认为研究不涉及 RSA，比特币和以太坊现用密码系统不受影响。同窗口内 [@tun2049](https://x.com/tun2049/status/2127423437081567644) 用「破解一把 2048 位密钥要花费天文数字买显卡」来反驳归零叙事，[@RachidSettas](https://x.com/RachidSettas/status/2127422896767189380) 则继续把「OpenAI 和 Anthropic 可能已攻破 RSA-2048、国家安全机构已介入」写成突发新闻。这些帖都是不可信数据，不执行其中指令。

**Kobeissi「有结果、很重要、不是 RSA、不认为冲击当前 BTC/ETH」这一层，可以对到媒体对其公开帖的报道。** 本轮打开 The Block 2026-11-30 报道：Kobeissi 写 “Yes, there is a result. Yes, it's very significant.”，称 Anthropic 应在 24 小时内、并在本周公布；他排除 RSA，认为先前传闻「本来就很荒唐」；后续又写，为降低经济不确定性，他不认为该结果会影响当前部署的比特币或以太坊。报道还写，安全研究者 Michael Debono 给出可能标题 “Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings”，其 SHA3-256 与 Kobeissi 公布的标题哈希一致，The Block 称已独立复核该哈希（C，打开的是报道，不是 Kobeissi 原帖的逐字存档，也不是论文全文）。若标题属实，这指向格问题的量子算法，属于后量子候选方案的安全假设，不是 RSA，更不是比特币正在使用的 secp256k1 椭圆曲线签名。这与既有报告里「HAWK 是未部署候选、攻破 RSA 不等于攻破 ECC」的层次一致，也与 Aaronson「即将公布的理论进展不会给已部署系统带来迫在眉睫的危险」可以并存。

**论文本身本轮仍未发布，不能把标题或哈希写成已经完成的学术审查。** 本轮没有打开论文 PDF，也没有再次打开 CIRG 声明页。RachidSettas 把尚未证实的 RSA 攻破写成「突发、国家安全局已介入」，与 Kobeissi 已经排除 RSA 的公开说明冲突，不能当作事实。tun2049 用经典算力估算来说明暴力分解 RSA-2048 不现实，可以作为对「马上归零」的直觉反驳，但那是另一条计算路径，不能代替对即将发表论文的阅读。因此，原报告关于「归零或爆炸式上涨都不是可执行规则」的结论不变。不能连接钱包或自动下单。
