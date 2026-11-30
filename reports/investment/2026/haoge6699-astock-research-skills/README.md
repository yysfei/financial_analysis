# 六个股票投研开源工具仓库大多能打开，但回测和 Agent 辩论不是未来收益；easy_tdx 的 GitHub 主页本轮打不开

- 归档日期：2026-11-30 Asia/Shanghai（12 时扫描）
- 最近更新：2026-11-30 Asia/Shanghai
- 市场与标的：一组面向 A 股、港股、美股和期货的开源行情、量化与多 Agent 投研工具。不是某个可交易品种
- 策略类型：金融投研工具与自动化方法观察。不是套利，也不是已验证的选股或交易系统
- 案例时间：用户新书签 [@haoge6699](https://x.com/haoge6699/status/2126881837616390392)，原帖发布于 2026-11-29 11:32:00 Asia/Shanghai（2026-11-29 03:32:00 UTC）；本轮 12 时扫描时出现在书签列表顶部
- 研究状态：六个链接中，五个仓库本轮可通过 GitHub 元数据打开：simonlin1212/a-stock-data（约 12,119 星，Apache-2.0）、simonlin1212/global-stock-data（约 1,956 星，Apache-2.0）、lzwme/finance-quant-skills（约 507 星）、shy3130/tick-stock-panel（约 8,433 星，MIT）、simonlin1212/TradingAgents-astock（约 4,068 星，Apache-2.0）。星标时点为本次查询，随后会变。handsomejustin/easy_tdx 的 GitHub 主页本轮返回不可访问或 404，不能写成已确认在线的仓库；公开检索仍能看到该名称的发布标签和第三方介绍。原帖已写明：回测和 AI 分析都不代表未来收益，交易决策须自行承担。这些是数据与研究工具，不能自动下单
- 证据等级说明：A 本次打开的 GitHub 仓库元数据；C 原帖描述和第三方对 easy_tdx 的介绍；D 未安装、未跑通、未核对数据源条款和实盘接口的部分
- 是否复用既有报告：否。与 [A 股数据 API](../btcqzy-zzshare-ashare-data-api/README.md)、[A 股回测工具](../btcqzy-oskhquant-ashare-backtester/README.md)、[TradingAgents 工作台](../oragnes-gemini-tradingagents-desk/README.md) 同属投研工具，但名单和仓库不同，不合并；交叉链接
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。它不构成对任何开源项目质量或安全性的保证，也不构成投资建议。不要把这些工具接到实盘账户。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-11-30 08:12:00 至 12:14:29 Asia/Shanghai。上一轮成功扫描的 newestId `2127193460411359370` 对应 2026-11-30 08:10:16，本轮时间线精确返回该条，中间约 2 分钟，没有实质内容缺口。时间线本轮共取回 193 条，其中新内容 165 条。书签仍是 98 条，与 08 时扫描相比新增本帖、去掉 1 条旧书签。写稿时为 2026-11-30 周一中午。

## 结论

[@haoge6699](https://x.com/haoge6699/status/2126881837616390392) 介绍六个「股票投研方向的 Skill 与开源项目」，并写：不要再让 AI 只猜涨跌，而应把工具和数据备齐、让它做投研。文末明确：回测和 AI 分析都不代表未来收益，最终交易决策仍得自己承担。这条帖子是本轮书签里唯一新增、且属于金融投研工具的内容。

**五个仓库可以打开，功能描述与原帖方向大体一致，但星标和能力清单不是收益证明。** 本次读到的仓库元数据如下（A）：

| 原帖名称 | 仓库 | 本次读到的星标 / 许可证 | 仓库自述与原帖是否同向 |
| --- | --- | --- | --- |
| a-stock-data | https://github.com/simonlin1212/a-stock-data | 约 12,119 星，Apache-2.0 | 是。自述覆盖 A 股行情、逐笔、研报、资金流、新闻、财务、公告、ETF 期权、宏观、期货、可转债等 |
| global-stock-data | https://github.com/simonlin1212/global-stock-data | 约 1,956 星，Apache-2.0 | 是。自述覆盖美股与全球数据、期权、SEC Form 4/13F、宏观等，并自称标注合规级别 |
| finance-quant-skills | https://github.com/lzwme/finance-quant-skills | 约 507 星，许可证字段本次未返回 | 是。自述为面向金融量化、主要聚焦 A 股的 Agent Skills 仓库。原帖提到打包 AKShare、Tushare、Backtrader，本轮没有打开 README 逐条核对依赖（D） |
| tickflow-stock-panel | https://github.com/shy3130/tick-stock-panel | 约 8,433 星，MIT | 是。自述为自托管的 A 股策略、监控与回测工作台。原帖写作 tickflow-stock-panel，仓库名是 tick-stock-panel |
| TradingAgents-Astock | https://github.com/simonlin1212/TradingAgents-astock | 约 4,068 星，Apache-2.0 | 是。自述为 A 股多 Agent 投研框架，含多名「分析师」辩论。最后一次推送约在 2026-10-30，比另外几个仓库更早 |

星标会变化，以上只是本次查询时的快照。本轮没有克隆仓库、没有安装依赖、也没有用它们拉取行情或做回测（D）。

**easy_tdx 本轮不能写成已经确认在线的 GitHub 仓库。** 原帖链接是 https://github.com/handsomejustin/easy_tdx 。本次通过 GitHub 接口和网页抓取都没有稳定打开该主页（一次为不可访问，一次为 404）。公开检索仍能看到以 handsomejustin/easy_tdx 为名的发布标签和第三方介绍，把项目说成通达信协议的 Python/CLI 行情与指标工具（C）。在主页无法打开之前，只把它记作「原帖给出的链接本轮打不开」，不判断仓库是否被改成私有、更名或删除（D）。

**这些工具最多降低数据整理成本，不能把回测或 Agent 辩论当成盈利来源。** 原帖自己的免责声明成立。数据源可能有许可、频率和准确度限制；Tushare 等常见接口往往需要积分或令牌，是否「免 Key」要以各仓库当前文档为准，本轮未逐条核对（D）。多 Agent「互相辩论」仍然是语言模型输出，没有被本轮验证为可重复的超额收益。把它们接到券商柜台或自动下单，还会叠加接口、合规和误下单风险。Grok Bot 可以协助阅读文档或做只读核验，但不能替用户下单，也不应绕过各数据源条款去做爬取。

与既有笔记的关系：[zzshare A 股数据 API](../btcqzy-zzshare-ashare-data-api/README.md) 和 [oskhquant 回测](../btcqzy-oskhquant-ashare-backtester/README.md) 是另一些 A 股工具；[Gemini TradingAgents 工作台](../oragnes-gemini-tradingagents-desk/README.md) 是另一条 TradingAgents 使用案例。名单不同，不合并结论。

## 盈利来源、成本、风险与可执行性

原文没有给出收益率。工具本身的成本包括准备环境、数据源许可或积分、模型调用费用，以及错误数据导致的决策成本。主要风险是数据许可与反爬条款、接口中断、回测过拟合，以及把 Agent 输出误当成交易信号。可执行性限于研究环境：本轮没有验证任一仓库能稳定、合规地取出生产级数据。不适合在未人工确认的情况下自动化下单。

所有时间均为北京时间（UTC+8），除非另有注明。
