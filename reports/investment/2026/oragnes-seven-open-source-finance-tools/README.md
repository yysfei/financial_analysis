# @oragnes 列出的 7 个开源金融项目都存在，是绩效、回测、披露、新闻和数据工具；清单没有策略规则、回测或实盘成绩，不能当成已验证的私人量化系统

- 归档日期：2026-12-27 Asia/Shanghai（12 时扫描）
- 市场与标的：帖子面向加密货币和美股，并提到 A 股、期货、基金、债券和宏观数据
- 策略类型：金融投研工具链。不是套利，也不是一套可执行交易策略
- 案例时间：[@oragnes 2136996608437027160](https://x.com/oragnes/status/2136996608437027160)，2026-12-27 09:24 Asia/Shanghai
- 研究状态：已读帖子全文，并打开帖内短链指向的 GitHub 页面，确认仓库存在及页面描述。没有安装，没有运行回测。GitHub API 本轮返回 403，星标数不可用，页面显示的 0 stars 不可信，不采用
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。只做研究与报告，不构成投资建议。时间均为北京时间（UTC+8）。

## 结论

帖子按作者自己认为的交易实用性排序，列出 7 个项目，并建议把推文交给 AI Agent 搭建私人量化投研系统。作者说自己也在搭 AI 自动交易系统，若主要交易加密货币和美股，优先看前三个。

7 个链接对应的仓库都存在：

| 顺序 | 帖子名称 | 仓库 | 页面描述要点 |
| --- | --- | --- | --- |
| 1 | QuantStats | [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | Portfolio analytics for quants |
| 2 | Freqtrade | [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | 开源加密交易机器人 |
| 3 | EdgarTools | [dgunning/edgartools](https://github.com/dgunning/edgartools) | 读取 SEC EDGAR 文件，含 13F、Form 4 等，MIT |
| 4 | 私人策略回测 | [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Backtest trading strategies in Python |
| 5 | Horizon | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | AI 新闻雷达，生成中英文每日简报 |
| 6 | TradingAgents | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 面向智能体的金融研究 |
| 7 | AKShare | [akfamily/akshare](https://github.com/akfamily/akshare) | 开源财经数据接口库 |

第 4 项在帖子正文里显示为短链，展开后是 backtesting.py。

这些工具分别覆盖绩效统计、加密回测与自动交易、机构持仓与披露、策略回测、新闻汇总、多角色研究和公开数据。它们降低的是取数、复盘和检查成本，不提供经过费用后验证的超额收益。

Freqtrade 具备自动交易能力。把模型直接接到下单接口，会引入密钥权限、误判和提示注入风险。帖子没有给出策略、参数、费用假设或成交记录。

与既有笔记的关系：QuantStats 和 Freqtrade 已出现在 [Bober_smart 的 10 个开源交易台工具](../bober-smart-ten-open-source-trading-desk-tools/README.md)。TradingAgents 已有单独评估 [Tauric TradingAgents](../fanxing-tauric-tradingagents-cli-research/README.md)。本帖是另一份组合清单，新增的是 EdgarTools、backtesting.py、Horizon 与 AKShare 被放进同一套「私人量化投研系统」叙述。不把旧报告的结论改写成这 7 个项目都已实测。

## 盈利来源与成立条件

没有独立盈利来源。若使用者据此研究策略，收益仍取决于策略本身、费用、滑点和样本外表现。工具只能帮助计算夏普、回撤，或下载数据，不能证明策略赚钱。

## 成本、风险与自动化

- 软件本身开源，但数据源、交易所接口和模型调用可能另有费用。具体费用本轮未核。
- 回测风险包括未来函数、过拟合和忽略滑点。帖子提到 Freqtrade 的未来函数排查，这是检查手段，不是已经完成的检查。
- 新闻雷达和多角色辩论可能放大叙事，不能代替成交与风险约束。
- 自动化可行的部分是：下载数据、跑回测、生成绩效报告、整理披露和新闻。自动实盘下单不适合在没有经过纸面验证和权限隔离时打开。
- AI 适合写检查脚本和解释输出，不适合把未经验证的信号直接变成订单。

## 结论摘要

7 个仓库存在，是投研基础设施清单。没有策略成绩。可以用于研究和复盘，不能当成已经能稳定盈利的自动交易系统。
