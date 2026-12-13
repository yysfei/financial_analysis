# oragnes 推荐的开源 AI 技能 Digital Oracle（komako-workshop/digital-oracle）：仓库、MIT 许可、中文 README、24 个免 API Key 数据源和 `npx skills add` 安装命令都可对；它把预测市场赔率与宏观、衍生品、持仓等数据整理成带日期的信号卡，交给大模型比较分歧并列出证伪条件。是金融投研工具，不产生交易信号或收益，「删掉一半行情软件」「降维打击」是宣传用语；README 自己也提醒薄盘口会被少数交易者推动、部分数据源从中国大陆需要代理

- 归档日期：2026-12-13 Asia/Shanghai（12 时扫描）
- 市场与标的：预测市场（Polymarket、Kalshi）、宏观利率与流动性、美股与期权、加密衍生品、A 股与中国宏观等公开数据的聚合。不是某一可交易标的
- 策略类型：金融投研工具评估。不是套利，也不是交易策略；工具本身不包含盈利逻辑或下单功能
- 案例时间：[@oragnes 2131962319819403341](https://x.com/oragnes/status/2131962319819403341) 发布于 2026-12-13 12:00 Asia/Shanghai（04:00 UTC），附 42 秒演示视频，本轮未观看
- 研究状态：已读帖子全文。已读取 GitHub 仓库 komako-workshop/digital-oracle 的英文 README、中文 README 开头和 LICENSE。GitHub API 查询返回 403 限流，星数未核。帖子称其为「MIT 开源」，许可证确为 MIT；「MIT」在这里是许可证，不是麻省理工学院发布。没有安装、没有运行、没有调用任何数据源
- 证据等级说明：A 帖子正文、仓库 README 与 LICENSE 的公开文字；C 帖子列出的实测数值（BTC 标记价、OI、费率等），本轮没有复现；D 星数、各数据源实际可用性、视频内容
- 是否复用既有报告：否，新开目录。相邻的投研工具笔记 [World Monitor 情报大屏](../oragnes-worldmonitor-intel-dashboard/README.md) 是信息聚合，主题相近但项目不同
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记，不是投资建议，也不运行交易。

## 结论

oragnes 写：把 AI「接上了全球 24 个真金白银赔率盘口（0 个 API Key，完全免费）」；推荐「MIT 开源神器 komako-workshop/digital-oracle（自带中文文档）」；「不看新闻，只读真金白银砸出来的市场赔率」；列出 Hyperliquid 的 BTC 标记价 47,451 美元、Polymarket「2027 年 1 月美联储降息 50bp+ 概率只剩 0.95%」等实测读数；称其「Python 代码先算完确定性信号卡，再交给大模型推演」「每次研判都强制列出跨市场分歧和证伪止损条件」；安装命令为 `npx skills add komako-workshop/digital-oracle`。

**项目与安装方式可对（A）。** 仓库存在，README 标示 MIT 许可，LICENSE 文件为 MIT License，并提供中文 README。README 写明这是「A prediction market and macro forecasting skill for AI agents. Compare Polymarket and Kalshi odds with signals from 24 financial data sources.」，安装命令与帖子一致，适用于 Claude Code、Cursor、Codex、Gemini CLI 等；要求 Python 3.10+。

**「24 个」「0 API Key」可对（A）。** README 的数据源表列出 24 个 provider，写明全部免费、都不需要 API key，状态来自 2026-12-09 的在线冒烟测试。其中包括 Polymarket、Kalshi、Yahoo Finance、Deribit、美国财政部、CFTC、SEC EDGAR、FRED、Cboe、纽约联储、Hyperliquid、DefiLlama、东方财富、中国货币网、FINRA、联邦基金期货等。其中 22 个只用 Python 标准库，Yahoo 价格历史和期权链需要 yfinance。

**「先算信号卡、再交给大模型」「列出分歧和证伪条件」与 README 描述一致（A）。** README 说明信号卡是每个信号的一条确定性记录，包含数值、数据日期、是否过期、7 天与 30 天变化和方向；流程包括按证据层级加权、寻找跨市场分歧、报告末尾给出证伪触发条件。示例衰退报告包含 Bottom line、Evidence、Key divergences、Falsification triggers。

**帖子里的实时读数未复现（C）。** BTC 标记价、未平仓量、资金费率、Polymarket 降息概率等都是帖子自述的当日读数，本轮没有调用数据源核对。

**它不产生收益。** 工具输出的是「市场正在如何定价」，README 的免责声明写明：这是研究报告市场定价的工具，市场经常出错，概率不是预测。它没有回测、没有交易规则，也不下单。所谓「证伪止损条件」是研判报告里的复核条件，不是交易止损指令。

## 使用价值与限制

- 价值：把分散的公开数据整理成带日期和新鲜度标记的信号卡，减少大模型凭空计算或引用过期数据的问题；强制列出分歧和证伪条件，有助于约束主观判断。适合做宏观和预测市场的研究辅助。
- 薄盘口：README 提醒成交额低于约 10 万美元的预测市场合约应视为弱证据，少数交易者就能推动价格。「真金白银的赔率」不等于可靠概率。
- 数据延迟：预测市场、加密和永续接近实时；财政部、FRED、Cboe、纽约联储多为每个工作日发布前一交易日数据；CFTC 持仓每周发布并滞后三天。
- 可达性：README 写明 Polymarket、Yahoo Finance、DuckDuckGo 等从中国大陆访问需要代理；东方财富在境外不稳定。免费接口有频率限制，且没有服务保证。
- 口径：联邦基金期货给出的是月均值，不拆成每次会议的概率；FINRA 每日卖空成交量不是空头持仓。

## 可执行性与自动化

- 安装与运行门槛低：一条命令安装技能，或克隆仓库后按 SKILL.md 使用；也可作为 Python 包和命令行工具运行。
- 自动化：适合定时生成研究快照，例如每天汇总宏观与预测市场分歧，属于确定性较高的数据整理；解读部分由大模型完成，结论会随模型和提示变化。示例工期（估计）：安装并跑通一个主题快照约一小时内，接入定时任务和结果存档约半天到一天，取决于网络可达性。
- AI 辅助边界：可用于整理数据、比较分歧、列出需要复核的条件；不应把输出直接当作买卖依据。

## 利益冲突

帖子没有给出推广链接或邀请码，但使用「彻底降维打击」「你会直接删掉一半行情软件」等夸张措辞。未见作者与项目的关系说明。

所有时间均为北京时间（UTC+8），除非另有注明。
