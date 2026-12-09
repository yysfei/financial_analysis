# irongiant 的 5 页「一人对冲基金」蓝图：六个 Bot 的隔夜分工、六道样本外与成本门槛和「先纸面 30 天」写得具体，但门槛数值内部有出入、示例简报是 illustrative，没有纸面或实盘成绩，不是已验证系统

- 归档日期：2026-12-10 Asia/Shanghai（04 时扫描）
- 市场与标的：未锁定品种。蓝图里的 mandate 示例写 “US large caps”, “BTC”, “ETH”；纸面账户写 Alpaca paper（模拟股票与加密）
- 策略类型：多智能体投研与纸面交易流程（投研工具和自动化方法）。不是套利，也不是已验证实盘系统
- 案例时间：[@irongiantXBT](https://x.com/irongiantXBT/status/2130743281721974847) 发布于 2026-12-09 19:16:00 UTC（2026-12-10 03:16:00 Asia/Shanghai）。附 5 张图，页脚 “ONE-PERSON HEDGE FUND · 01–05 / 05”，“Built from Grok Bot docs · published research · 8 Dec 2026”。引用的是作者 2026-11-01 00:05 Asia/Shanghai 的文章帖《10 Bots That Work While You Sleep(Prompts Attached)》，不是这份 5 页蓝图
- 研究状态：已通过 X 接口读取帖文全文，并下载查看 5 张蓝图图片。蓝图含角色提示词、门槛表、风险参数示例和一段可粘贴的启动提示词。图中的 07:00 简报标明 “EXAMPLE”，漏斗计数标明 “illustrative”。没有任何 Bot 实际运行记录、纸面账户或实盘账单。没有下单，没有连接券商
- 证据等级说明：A 帖文与蓝图图片上的文字；B 由 A 对照得出的出入；C 蓝图引用的论文结论（本轮未打开论文）；D 任何运行结果
- 是否复用既有报告：否，本目录是新报告。与同一作者的 [七智能体 Grok Bot 交易台](../irongiant-grok-bot-seven-agent-desk/README.md)、[隔夜三机器人纸面量化台](../irongiant-overnight-three-bot-quant-desk/README.md) 同属交易台流程宣传；那两篇分别没有 deflated Sharpe 的临界值、没有可粘贴提示词，本篇补上了具体门槛数值和启动提示词，但角色数量又变成六个。不合并，只交叉链接
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。它不运行交易，不构成投资建议。不要把宣传图里的提示词直接接到实盘接口。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-12-10 00:13 至 04:13 Asia/Shanghai。

## 结论

[@irongiantXBT](https://x.com/irongiantXBT/status/2130743281721974847) 写：“AI trading is probably the fastest way to make millions in 2027”，自己写了一份 5 页蓝图，讲怎样把 Grok Bot 变成 24/7 寻找盈利策略的交易台；六个 Bot 上夜班，读 X 和 filings，把每个想法写成计入费用的代码，淘汰回测不过关的，07:00 留一份简报；并“begging you to send this tweet to your Grok Bot”。

**蓝图内容（A，图片原文）：**

- 角色：You（操作者）、Chief of Staff（22:00 读 mandate、ledger，规划夜晚，07:00 复核并写简报）、Scout（X、网页、filings，≤10 条线索）、Analyst（每条线索一张想法卡）、Quant（每个想法一个模板，最多 3 个参数，成本从第一行计入）、Skeptic（前推检验，默认 KILL）、Risk Officer（按波动率目标定仓位，掌握 kill switch）。共六个 Bot 加操作者。
- 时间表（纽约时间）：22:00 Chief → 22:10 Scout → 23:15 Analyst → 00:30 Quant → 02:00 Skeptic → 05:30 Risk → 06:30 Chief 复核 → 07:00 简报 → 09:35 Risk 在开盘后 5 分钟下纸面单。
- 上线门槛（Gates）：

| 门槛 | 数值 |
| --- | --- |
| out-of-sample Sharpe | ≥ 1.0 |
| deflated Sharpe | ≥ 0.95 |
| t-stat, net of costs | ≥ 3.0 |
| still profitable at 2× costs | yes |
| max drawdown in test | ≤ 20% |
| trades in test | ≥ 100 |

- 示例对照：H-0413「BTC funding earns tone」样本外 Sharpe 1.35、deflated 0.97、t 3.4、2 倍成本 Sharpe 0.9、回撤 8%、212 笔 → PASS；H-0409「earnings tone」1.80、0.71、2.5、−0.2、12%、64 笔 → KILL。图注：“The prettiest backtest died first … on 2 years of data and the 214th trial it was luck.”
- 风险参数示例（risk.yaml）：每笔风险 1% 本金、日亏 3% 停、最大回撤 10% 停掉所有策略、单仓上限 25%；按 10% 波动率目标定仓；市场状态乘数 calm 1.0、ranging 0.7、nervous 0.4、free fall 0。
- 流程：PASS → 30 天纸面（同一套 API）→ 纸面跟踪回测则进入实盘，每笔实盘单都要审批卡；否则退回 Skeptic。
- 启动提示词：建立 chief-of-staff、scout、analyst、quant、skeptic、risk 六个 Bot，放入名为 Fund Floor 的群聊，创建 mandate.json、ledger.json、risk.yaml，全部纸面，实盘单、risk.yaml 修改和资金转移都加 Ask first。

**研究纪律本身是常见且合理的量化流程，不是新的盈利来源。** 下一根 K 线成交、计入费用、样本外检验、deflated Sharpe 修正多重检验、纸面先行、人工审批，这些是公开文献里的回测卫生做法。蓝图脚注引用 Harvey、Liu & Zhu（2016）t>3.0、Bailey & López de Prado（2014）deflated Sharpe、Novy-Marx & Velikov（2016）交易成本、Moskowitz, Ooi & Pedersen（2012）时间序列动量。本轮没有打开这些论文（C）。蓝图没有给出任何一条具体交易规则的完整定义，所以没有可计算的收益来源。

**门槛数值内部有出入（B，图片对照）。**

- 第 1 页门槛表写 max drawdown in test ≤ 20%；第 4 页 risk.yaml 示例写 max_drawdown: 0.10。两者可以解释为「回测准入」和「运行中停机」两个不同口径，但图中没有说明。
- 第 1 页门槛表把 out-of-sample Sharpe 定为 ≥ 1.0；[RohOnChain 在 2026-12-10 02:04 Asia/Shanghai 发布的 8 页同类蓝图](https://x.com/RohOnChain/status/2130725280687980836)（不在本轮时间线内，本轮为溯源打开）七道检查里写的是样本外 Sharpe > 0.5（最近 30% 数据），并多了 walk-forward「6 个滚动窗口至少赢 5 个」。两份蓝图的样本外 Sharpe 门槛相差一倍，说明这些数值是作者设定，不是统一标准。
- 角色数：本篇六个 Bot；同作者 12 月 5 日七个智能体、12 月 8 日三个机器人。流程宣传的架构持续变化。

**示例不是成绩。** 第 1 页 “One night of the fund” 标 EXAMPLE BRIEF：ideas 10、cards 10、coded 9、killed 8、survived 1。第 5 页 07:00 简报示例写 “ideas: 10, coded: 9, passed: 1, killed: 8, trials_total: 214”，胜出者 H-0413 “oos_sharpe: 1.35, deflated_sharpe: 0.97”。这些是演示数据。帖文宣称 “fastest way to make millions”，但没有任何纸面或实盘结果（D）。

**安全边界提醒有价值，但同一台电脑上的多 Bot 不是隔离。** 图中写 API key 只交易、关闭提现、放在 Vault；实盘单、risk.yaml 修改、资金转移都要 Ask first；“Keep payment cards out of Vault”。图中也承认 “AI Bots share one computer, so separate Bots are no security wall.” 这与既有笔记对多 Bot 共享环境的判断一致。

因此：**这是一份写得较具体的多智能体投研流程蓝图，补充了门槛数值和启动提示词，研究纪律可以借鉴；但它本身不产生收益，示例是演示，没有任何纸面或实盘成绩，不是已验证盈利系统。** 不能自动下单或连接券商。

## 策略类型与适用环境

- 属于：隔夜自动化投研流水线：找线索 → 写成规则 → 含成本回测 → 怀疑者复核 → 风控定仓 → 纸面 → 人工审批。
- 适用环境：有历史数据、能写回测、愿意长期做纸面验证的研究者。对短样本、低流动性或难以计入成本的品种，门槛很难满足。
- 不属于：套利，或已经证明能赚钱的交易系统。

## 盈利来源与成立条件

蓝图不包含具体策略。若流水线产出通过门槛的策略，盈利来自该策略自身（例如图中示例的资金费率相关想法），成立条件是样本外表现在计入 2 倍成本后仍为正、交易笔数足够、且纸面 30 天能跟上回测。蓝图没有展示任何通过门槛的真实策略（D）。

## 收益口径与完整成本

没有收益率。成本方面，蓝图要求回测计入费用、点差、滑点，并用 2 倍成本做稳健性检查，这是合理要求；但没有给出具体费率。运行成本还包括模型调用、云电脑和数据订阅，蓝图未列。

## 风险

- 过拟合与多重检验：一夜测试多个想法，试验次数越多，偶然通过的概率越大；deflated Sharpe 正是为此设计，但实现方式图中没有给出代码。
- 门槛任意性：同类蓝图的样本外 Sharpe 门槛从 0.5 到 1.0 不等。
- 纸面与实盘差异：纸面成交不等于实盘成交。
- 宣传风险：标题式宣称 “make millions”，没有证据。
- 平台与权限：多 Bot 共享电脑，审批卡是流程约束，不是技术隔离。

## 本金、期限、专业与可执行性

mandate 示例写资金 10,000、最大回撤 0.10；Alpaca 纸面默认 100k 模拟资金。需要能写 Python 回测、理解统计门槛的人。30 天纸面是蓝图自己设定的最短观察期。

## Bot 与自动化

技术上可以把这些角色做成定时任务：Scout 搜索、Quant 回测、Skeptic 复核、Chief 汇总简报。难点是数据授权、回测引擎的正确性（前视偏差、幸存者偏差）、多重检验计数的记录，以及失败处理。Grok Bot 可以辅助整理线索、写回测和生成简报，但不应在没有样本外记录和人工审批的情况下连接券商或自动下单。蓝图本身也把实盘限定为逐单审批。

## 利益冲突

帖文以 “fastest way to make millions in 2027” 和 “i am begging you to send this tweet to your Grok Bot” 引流。没有产品链接。

所有时间均为北京时间（UTC+8），除非另有注明。
