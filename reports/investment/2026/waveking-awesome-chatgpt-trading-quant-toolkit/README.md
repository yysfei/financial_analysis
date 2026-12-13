# waveking 称「开源我用 GPT-6.3 最新做的量化」并给出 Allencake/awesome-chatgpt-trading：仓库是 51bodila/awesome-chatgpt-trading 的中文整理与改编，含 44 篇策略指南、13 个离线可运行的回测脚本和一个默认纸面交易的多智能体交易台；desk 测试 117 项通过、1 项跳过，13 个脚本在随机数据上都能跑完。这是量化学习资料和投研工具，没有收益或实盘成绩，不能当成已验证的盈利方法

- 归档日期：2026-12-13 Asia/Shanghai（16 时扫描）
- 市场与标的：策略指南覆盖股票、ETF、商品、外汇、加密货币、期权与波动率、市场微观结构和预测市场；desk 示例标的为美股（AAPL），实盘路径只允许股票
- 策略类型：金融投研工具与学习资料，外加一个多智能体研究交易台。不是套利，也不是交易策略本身
- 案例时间：[@waveking1314 2131982128951042422](https://x.com/waveking1314/status/2131982128951042422) 发布于 2026-12-13 13:18 Asia/Shanghai（05:18 UTC），链接 https://github.com/Allencake/awesome-chatgpt-trading
- 研究状态：已读原帖。2026-12-13 16 时前后浅克隆仓库，HEAD `02e47b0`（2026-12-13 13:08:17 +0800，「Add desk/.env.example」）。阅读 README.md、NOTICE.md、DISCLAIMER.md、AGENTS.md、desk/README.md、desk/LIVE.md、code/README.md。在本机新建虚拟环境安装 code/requirements.txt 与 pytest，13 个脚本均以 `--synthetic` 离线运行完成；desk 目录 `python -m pytest -q` 结果 117 passed、1 skipped。没有配置任何 API 密钥，没有调用模型，没有安装 Vibe-Trading、TradingAgents 或 ai-hedge-fund，没有运行真实数据回测，没有连接券商
- 证据等级说明：A 原帖、仓库文件、本机运行结果；B 由 A 归纳；C 仓库对模型能力和上游项目的描述；D 真实数据回测结果、模型实际输出质量、API 费用
- 是否复用既有报告：否，新开目录。同一作者此前的 [Grok Bot 七智能体纸面交易台](../waveking-grok-bot-paper-desk/README.md)、[订单流看板](../waveking-orderflow-dashboard/README.md)、[量化交易数学库](../waveking-quant-trading-math-library/README.md) 是不同仓库。desk 自称移植自 51bodila/Gemini-TradingAgents，后者已在 [Gemini-TradingAgents 交易台](../oragnes-gemini-tradingagents-desk/README.md) 评估为投研工具；本仓库是更大的合集，单独归档
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。没有运行实盘，也没有连接任何交易账户。

## 结论

waveking 写：「OpenAI 这波是真狠 GPT-6.3 Astra 一出，之前那些交易代理全被干翻了。我直接开源我用Gpt6.3最新做的量化」，并附 GitHub 链接。

**仓库存在，但不是 waveking 原创。** NOTICE.md 写明：本仓库是对 51bodila/awesome-chatgpt-trading 的「中文整理与改编」，原作 © 2026 @51bodila，并给出 CC BY 4.0 署名示例（A）。「我……做的量化」与仓库自己的署名说明不完全相符。

**内容是学习资料加工具链（A）：**
- README 称包含 44 个策略、13 个可运行回测、100 条 ChatGPT 提示词。本轮数到 strategies/ 下 44 篇策略指南（不含各目录 README），code/strategies/ 下 13 个脚本，与之相符。
- 策略指南分为商品、加密、外汇、股票、市场微观结构、多资产、期权与波动率，包括动量、均值回归、风险平价、资金费率基差、做市、预测市场定价偏差等公开因子与方法。
- code/README.md 说明回测引擎 qtlib.py 在信号出现后的下一根 bar 收盘交易（lag=1），计入成本（默认 10 bps，加密 20 bps），输出完整样本和最后 30% 留出集，并可用 `--synthetic` 离线运行。
- 本轮 13 个脚本用随机数据全部运行完成。随机数据上的结果不代表策略有效，仓库自己也写明「随机数据上的好策略也不应显得特别出色」。例如 time_series_momentum 在随机数据上全样本净 Sharpe −0.24。这些数字只说明脚本可运行。
- DISCLAIMER.md 写明仅用于教育和研究、不构成金融建议、回测不是预测。

**desk 是多智能体研究流程，默认纸面交易（A）：**
- 流程：GPT-6.3 Astra 写交易思路 → Vibe-Trading 取数据并回测、做 walk-forward → 委员会多空辩论 → Astra 裁判给出 GO、GO SMALLER 或 NO-GO 及入场、止损、目标位和仓位 → Python 硬性风控规则只能否决或缩小仓位。
- 需要 Python 3.11–3.13，以及 OpenAI API key 或带 Codex CLI 的 ChatGPT 套餐；可选 ai-hedge-fund 需要 FINANCIAL_DATASETS_API_KEY。desk/README.md 写明 Codex 路径「不会运行 GPT-6.3 Astra」，改用 gpt-6.2-sol。
- desk/LIVE.md：`--live` 默认只做本地检查并打印订单，不发送；`--live --send` 还要启用标志、实盘密钥和手动确认，才向 Alpaca 提交订单。只允许买入股票。AGENTS.md 要求除非用户明确要求，否则不运行 `--live` 或 `--send`。
- desk 测试 117 项通过、1 项跳过。测试通过只说明代码逻辑，不说明交易效果。

**没有收益证据。** 原帖和仓库都没有给出实盘成绩或真实数据回测结果。多智能体给出的 GO/NO-GO 是模型判断，不是经过验证的信号。

## 盈利来源与成立条件

仓库本身不产生收益。它的价值在于：整理公开的量化策略与因子，提供计入成本和留出集的回测模板，以及一个把研究、辩论和风控串起来的流程。使用者是否盈利，取决于自己选择的策略、数据质量、成本假设和执行，仓库没有提供这方面的证据。

## 成本与风险

- 费用：API 路径按 token 计费。desk/README.md 写 GPT-6.3 Astra 标价每百万输入 token 8 美元、每百万输出 token 40 美元，并提醒以官方价格页为准；一次多智能体流程会多次调用模型。
- 模型风险：模型可能生成错误代码、数字或解释，DISCLAIMER.md 已提示。
- 数据风险：行情来自 Yahoo Finance，README 说明可能限流或拦截。
- 回测风险：指南中的公开因子可能已被套利或失效；参数选择和多重检验仍需使用者自己控制。
- 实盘风险：虽然默认关闭，但 `--live --send` 能向 Alpaca 提交真实订单；开启前需要自己核对风控参数。
- 供应链：安装脚本会拉取多个第三方项目，使用前应查看代码与权限。

## 可执行性与自动化

- 学习与回测部分容易上手：Python 环境加 pandas、numpy、yfinance，离线也能跑。
- desk 部署难度中等：需要安装多个独立环境的工具，配置模型访问；本轮没有完整安装 desk 的外部工具。
- 自动化边界：适合自动化的是数据整理、回测、报告生成和研究流程；把它接到真实资金需要额外的风控、监控和人工确认。模型裁判不能替代样本外检验。
- 适合作为学习量化研究和回测规范的参考，不适合作为自动盈利系统。

## 利益冲突

仓库 README 和输出中带有关注 @waveking1314 的引导；原帖以「之前那些交易代理全被干翻了」宣传。引流不否定资料本身的参考价值。
