# @waveking1314 列出的 12 个 GitHub 项目都存在，是筛选、披露、估值、宏观、情绪、图表、回测、组合风险和看板工具；清单没有策略规则或收益成绩，不能把 Claude 说成已经能稳定盈利的华尔街分析师

- 归档日期：2026-12-27 Asia/Shanghai（16 时扫描）
- 市场与标的：帖子面向美股投研，工具覆盖筛选、内部人交易、13F、SEC 文件、预期与估值、宏观、新闻情绪、K 线、回测、组合风险和看板
- 策略类型：金融投研工具链。不是套利，也不是一套可执行交易策略
- 案例时间：[@waveking1314 2137078980381659570](https://x.com/waveking1314/status/2137078980381659570)，2026-12-27 14:51 Asia/Shanghai
- 研究状态：已读帖子全文和长文中的 12 个链接。逐个打开 GitHub 页面，确认仓库存在及页面描述。没有安装，没有运行回测。GitHub API 本轮返回 403，星标数不可用，不采用
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。只做研究与报告，不构成投资建议。时间均为北京时间（UTC+8）。

## 结论

帖子标题是「12 个 GitHub 开源项目，把 Claude 直接变成你的私人华尔街分析师」，随后只列出用途和链接，没有说明如何接入 Claude，也没有给出策略、参数、费用或成绩。

12 个链接对应的仓库都存在：

| 顺序 | 帖子用途 | 仓库 | 页面描述要点 |
| --- | --- | --- | --- |
| 1 | 股票筛选 | [lit26/finvizfinance](https://github.com/lit26/finvizfinance) | Finviz analysis python library |
| 2 | 内部人交易追踪 | [fnneves/insider-sec-forms](https://github.com/fnneves/insider-sec-forms) | 拉取任意美股代码的 SEC Form 4 |
| 3 | 机构 13F 持仓 | [toddwschneider/sec-13f-filings](https://github.com/toddwschneider/sec-13f-filings) | 查看 SEC 13F 持仓数据 |
| 4 | SEC 财报与公告 | [sec-edgar/sec-edgar](https://github.com/sec-edgar/sec-edgar) | 从 EDGAR 下载定期报告和表格 |
| 5 | 业绩预期数据 | [dpguthrie/yahooquery](https://github.com/dpguthrie/yahooquery) | 非官方 Yahoo Finance API 的 Python 封装 |
| 6 | 估值模型库 | [JerBouma/FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) | 比率、估值、风险、绩效、期权、债券等指标库 |
| 7 | 宏观经济数据 | [mortada/fredapi](https://github.com/mortada/fredapi) | FRED 与 ALFRED 的 Python API |
| 8 | 财经新闻情绪分析 | [ProsusAI/finBERT](https://github.com/ProsusAI/finBERT) | 用 BERT 做金融情绪分析 |
| 9 | K 线图表绘制 | [matplotlib/mplfinance](https://github.com/matplotlib/mplfinance) | 基于 Matplotlib 的金融市场可视化 |
| 10 | 策略回测框架 | [pmorissette/bt](https://github.com/pmorissette/bt) | Python 回测库 |
| 11 | 组合风险管理 | [skfolio/skfolio](https://github.com/skfolio/skfolio) | 组合优化与风险模型 |
| 12 | 自定义投研看板 | [streamlit/streamlit](https://github.com/streamlit/streamlit) | 数据应用与看板框架 |

这些项目降低的是取数、披露阅读、估值计算、回测和展示成本。它们不提供经过费用、滑点和样本外检验的超额收益。把它们交给 Claude，最多是让模型调用公开数据并整理研究笔记，不等于模型因此获得交易优势。

与既有笔记的关系：skfolio 已出现在 [Bober_smart 的 10 个开源交易台工具](../bober-smart-ten-open-source-trading-desk-tools/README.md)。上一轮的 [7 个开源金融项目](../oragnes-seven-open-source-finance-tools/README.md) 是另一份清单。本帖新增的是 finvizfinance、Form 4、13F、sec-edgar、yahooquery、FinanceToolkit、fredapi、finBERT、mplfinance、bt 和 streamlit 被放进同一套「私人华尔街分析师」叙述。不把旧报告的结论改写成这 12 个项目都已实测。

## 盈利来源与成立条件

没有独立盈利来源。若使用者据此研究股票，收益仍取决于所选策略、买卖价差、佣金、税费和样本外表现。工具只能帮助筛选、核对披露或计算指标，不能证明某只股票会上涨。

yahooquery 的页面写明它封装的是非官方 Yahoo Finance API。非官方接口可能变更、限流或与交易所正式数据不一致，不能当成已审计行情源。

## 成本、风险与自动化

- 软件本身是公开仓库，但 FRED、Yahoo、SEC 和模型调用可能另有使用条款或费用。具体费用本轮未核。
- 回测库可以算出历史曲线，但未来函数、过拟合和忽略成本仍会让结果偏乐观。帖子没有给出任何回测。
- 情绪模型和筛选结果容易被当成买卖信号。没有持仓约束和成本假设时，这只是研究输入。
- 可以自动化的部分是：下载披露和宏观数据、计算指标、画图、跑纸面回测、生成看板。自动实盘下单不适合，因为清单里没有经过验证的规则，也没有权限隔离。
- AI 适合解释输出、写检查脚本和标注数据缺口，不适合把未经验证的筛选结果直接变成订单。

## 结论摘要

12 个仓库存在，是投研基础设施清单。没有策略成绩。可以用于研究和复盘，不能当成已经能稳定盈利的私人分析师或自动交易系统。
