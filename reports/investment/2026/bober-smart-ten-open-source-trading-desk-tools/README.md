# Bober_smart 的「Grok + 10 个开源工具搭 24/7 AI 交易台」：10 个 GitHub 仓库都存在且近期仍有更新，是数据、回测、组合、绩效和调度的基础设施清单；没有策略规则、回测或实盘成绩，CCXT 与 Freqtrade 具备下单能力，不是可直接接入实盘的系统

- 归档日期：2026-12-14 Asia/Shanghai（04 时扫描）
- 市场与标的：原帖写加密货币和预测市场的自动交易。清单本身不绑定具体标的或交易所
- 策略类型：金融投研工具与自动化方法评估。不是套利，也不是已验证的交易策略
- 案例时间：[@Bober_smart 2132199495777829118](https://x.com/Bober_smart/status/2132199495777829118) 发布于 2026-12-13T19:42:28Z（2026-12-14 03:42:28 Asia/Shanghai），附一段约 20 秒视频，并引用同一账号 2026-08-24 的 Grok Agents 教程
- 研究状态：已读原帖全文和被引用的 Grok Agents 教程正文。2026-12-14 04 时前后通过 GitHub 接口读取 10 个仓库的元数据：全部存在、均未归档，最近推送时间在 2026-11-02 至 2026-12-13 之间。没有克隆仓库、安装依赖或运行任何代码，没有观看附件视频
- 证据等级说明：A 原帖全文、被引教程正文、GitHub 仓库元数据；B 由 A 归纳；C 原帖对各工具用途的描述；D 各库当前版本的实际功能、性能、维护质量和许可证细节，以及附件视频内容
- 是否复用既有报告：否，新开目录。同一账号的 [八代理交易台绩效宣传](../bober-smart-grokbot-eight-agent-desk/README.md) 和 [TipRanks MCP](../bober-tipranks-claude-mcp/README.md) 是不同内容。相邻的工具清单有 [waveking 的 20 个 GitHub 投研库](../waveking-20-github-ai-trading-tools/README.md) 和 [waveking 的 20 个 Grok Bot 交易仓库](../waveking-20-grokbot-trading-repos/README.md)，项目集合不同，交叉链接，不合并
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记，不是投资建议。没有连接交易所、钱包或券商账户。

## 结论

原帖开头写：「While most traders still stare at charts all day trading crypto and prediction markets manually, you can pair Grok with free open-source tools to run a 24/7 AI trading desk」，并称「GitHub is already full of proven projects you can plug together into a complete automated system」。

**仓库核验（A，GitHub 元数据，查询于 2026-12-14 04 时前后）：**

| # | 原帖名称 | 仓库 | 星标 | 许可证 | 最近推送（UTC） | 原帖描述的用途 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Cryptofeed | bmoscon/cryptofeed | 3,092 | NOASSERTION | 2026-12-04 | 实时成交、价格和订单簿数据流 |
| 2 | CCXT | ccxt/ccxt | 45,210 | MIT | 2026-12-13 | 统一多家加密交易所接口，可查行情、余额并下单 |
| 3 | Freqtrade | freqtrade/freqtrade | 57,909 | GPL-3.0 | 2026-12-13 | 加密交易机器人框架，含回测、纸面交易和面板 |
| 4 | VectorBT | polakowo/vectorbt | 10,148 | NOASSERTION | 2026-11-28 | 向量化回测，批量测试进出场组合 |
| 5 | TA-Lib | TA-Lib/ta-lib-python | 12,524 | BSD-2-Clause | 2026-12-05 | 技术指标 |
| 6 | skfolio | skfolio/skfolio | 2,765 | BSD-3-Clause | 2026-12-13 | 组合优化，考虑费用、换手和仓位上限 |
| 7 | QuantStats | ranaroussi/quantstats | 8,015 | Apache-2.0 | 2026-11-02 | 策略绩效报告 |
| 8 | DuckDB | duckdb/duckdb | 43,969 | MIT | 2026-12-11 | 交易数据存储与审计 |
| 9 | APScheduler | agronholm/apscheduler | 7,764 | MIT | 2026-11-21 | 定时任务调度 |
| 10 | TradingView Lightweight Charts | tradingview/lightweight-charts | 18,288 | Apache-2.0 | 2026-12-11 | 行情与交易可视化 |

10 个链接都指向真实存在的开源项目，用途描述与仓库简介大体一致（B）。星标是查询时的数值，会变化。Cryptofeed 与 VectorBT 的许可证在接口中显示为 NOASSERTION，本轮没有打开许可证文件核对具体条款。

**「proven projects」不等于已证明能赚钱。** 这些仓库是基础设施：数据接入、交易所接口、回测、指标、组合优化、绩效统计、存储、调度和图表。它们不包含任何入场、出场或仓位规则，原帖也没有给出策略、回测结果或实盘记录。「the real edge isn't guessing the next candle, it's building a system that trades while you sleep」是宣传语，没有证据表明这样的系统有正期望收益。

**风险提示本身合理，但不完整。** 原帖结尾写「Before going live, always backtest and paper-trade first, and never give an AI unrestricted access to your wallet」，这一点与被引教程一致：教程引用官方文档「Do not use separate Bots as a security boundary」，并说明同一账号下的 Bot 共享一台持久云电脑。但原帖没有讨论 API 密钥权限、交易所提币权限、回测过拟合、滑点与手续费。

## 盈利来源与成立条件

清单本身没有盈利来源。用它搭出来的系统能否盈利，取决于使用者放入的策略，而策略的收益需要样本外检验和扣除成本后的实盘记录。工具链只能降低搭建成本，不能创造优势。

## 成本

- 软件：10 个仓库均为开源，软件本身免费。Freqtrade 为 GPL-3.0，若对外分发修改版需注意许可证义务；Cryptofeed 与 VectorBT 许可证本轮未核。
- 其他成本：模型或 Grok 订阅、服务器、交易所手续费、滑点、资金费率（若做合约）、数据服务费用，原帖均未提及，金额未知。

## 风险

- 执行风险：CCXT 和 Freqtrade 可以真实下单。把 AI 代理接到这些接口，若密钥权限过大，模型误判或提示注入都可能造成实际亏损。
- 模型风险：大模型生成的策略代码可能有逻辑错误、未来函数或错误的成本假设，回测结果需要人工复核。
- 过拟合：VectorBT 可以批量测试大量参数组合，挑出历史最优组合容易过拟合，参见既有 [回测卫生](../vincent42-backtest-hygiene/README.md) 笔记。
- 平台与运维：交易所 API 限频、断线、维护，以及定时任务失败，都可能让无人值守的系统处于未知状态。
- 利益冲突：原帖没有附带邀请链接或付费产品，但同一账号此前多次发布 Grok Bot 交易台成绩宣传，那些成绩没有可核对账单，见既有八代理交易台笔记。

## 可执行性与自动化

- 数据与接口：Cryptofeed、CCXT 提供行情和交易所接口，技术上可自动化。
- 开发难度：把 10 个库拼成完整闭环需要编写和调试不少代码，「You don't have to code anything from scratch」低估了集成、测试和风控的工作量。工期无法从原帖判断。
- 确定性自动化：数据拉取、定时调度、记录和报表适合确定性程序；策略决策如果交给大模型，结果不稳定，也不易复现。
- AI 辅助边界：适合让 AI 协助写代码、整理回测报告和排查日志；不应让 AI 持有可提币或无限制下单的密钥，也不应无人监督地实盘运行。
- 结论：可作为学习量化基础设施的目录，先在纸面或测试环境验证；不是可以直接投入实盘的交易系统。
