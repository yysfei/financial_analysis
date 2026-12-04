# Gemini-TradingAgents：开源四模型委员会是投研工具，不是已验证对冲基金

- 最近更新：2026-12-05 Asia/Shanghai（04 时扫描）：Bober_smart 把同一类 Gemini-TradingAgents 工作流写成 Gemini 4 Neon「交易模型第一」，并重复 TimesFM 365 天 BTC 高 33%。至少有公开交易榜把 Neon 排在第 16、账户增长 0.00%，「第一」对不上。既有「不是已验证对冲基金」的结论不变，不能自动下单
- 归档日期：2026-11-28 Asia/Shanghai（00 时扫描）
- 市场与标的：开源命令行工具 `gemini-tradingagents`，可对股票等标的生成研究报告，并可选接入 Alpaca 模拟盘。原帖把它写成「AI 对冲基金」
- 策略类型：投研工具与多智能体工作流评估。不是套利，也不是已验证的实盘交易系统
- 案例时间：[@oragnes](https://x.com/oragnes/status/2126324486006095948) 发布于 2026-11-27 22:37:17 Asia/Shanghai（14:37:17 UTC）；仓库地址在回复 <https://x.com/oragnes/status/2126324490577818101>
- 研究状态：已打开 <https://github.com/51bodila/Gemini-TradingAgents> 的 README。四模型分工、KILL 文件、单笔最大亏损默认占资金 1%、`--fast` 模式价目约低于 0.50 美元、默认可达约 1.50–2.50 美元、Alpaca 仅限模拟盘，均可对上。原帖同时给出的 TimesFM 仓库，以及「365 天 BTC 预测比坚持基准高 33%」，在该 README 中没有出现
- 证据等级说明：A 本次打开的仓库 README 与原帖，C 原帖对 TimesFM 和 33% 的转述，D 未实际安装或运行该工具，也未复核 TimesFM 论文里的比特币实验
- 是否复用既有报告：否。与 [Grok Bot 八代理交易台](../bober-smart-grokbot-eight-agent-desk/README.md)、[waveking 的提示词交易台](../waveking-ai-prompt-trading-desk/README.md) 同属多智能体交易构想，仓库和规则不同，不合并
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。评估过程中没有安装该工具，没有调用 Gemini API，也没有向任何券商下单。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-11-27 20:24:38 至 2026-11-28 00:23:02 Asia/Shanghai。上一轮成功扫描的 newestId `2126290822584799700` 出现在 20:23:31，本轮完整取回，另有 7 条更早重叠帖回到 20:13:37，没有实质缺口。时间线共 256 条，其中重叠 8 条，新内容 248 条。书签仍是 98 条，与 20 时扫描的 id 及顺序完全相同。2026-11-27 是美国黑色星期五，美股为缩短交易日，本轮写稿时美股常规时段已结束；A 股已于当日 15:00 收盘。

## 结论

[@oragnes](https://x.com/oragnes/status/2126324486006095948) 称：用 Gemini 4 加两个 GitHub 仓库就能搭出「AI 对冲基金」；Neon 提出交易，Hydrogen 做 walk-forward 回测，Argon 模拟多空、风控和组合经理，Carbon 只给 GO、GO SMALLER 或 NO-GO，并给出入场价、止损和两个止盈。风控写成单笔最大亏损占资金 1%，一个 KILL 文件可终止流程；还可接入 TimesFM 预测波动率。开发者声称 365 天 BTC 测试比「明天等于今天」的基准高出 33%，完整委员会审议一次不到 0.50 美元；股票可接 Alpaca 模拟账户。回复里给出两个仓库：<https://github.com/google-research/timesfm> 和 <https://github.com/51bodila/Gemini-TradingAgents>。

**Gemini-TradingAgents 是真实存在的开源封装，不是谷歌官方产品。** README 写明它建立在 TauricResearch/TradingAgents、HKUDS/Vibe-Trading 和 google/adk-python 之上，与 Google 或 Tauric Research 均无隶属关系。命令行工具名为 `gemini-tradingagents`。Neon、Hydrogen、Argon、Carbon 的分工，以及 GO / GO SMALLER / NO-GO 的裁决，和原帖一致。硬性规则用 Python 在裁决之后再检查一遍，默认包括：止损处最大亏损 1%（`GD_MAX_RISK_PCT`）、仓位不超过 20%、最小盈亏比 1.5，以及名为 `KILL` 的文件作为总开关。`--paper --send` 只发往 `paper-api.alpaca.markets`。这些是工具说明，不是实盘成绩。

**「不到 0.50 美元」只对应 `--fast` 模式，不是默认价。** README 的成本表按谷歌标价、并根据 Vibe-Trading 的 token 日志估算：`--fast` 低于 0.50 美元；默认约 1.50–2.50 美元；`--deep` 可达数美元。并且明确要求 Gemini API 密钥所在的 Google 项目已开通计费，因为 Argon、Neon、Carbon 没有免费档。把「完整委员会审议一次不到 0.50 美元」写成通例，并不准确。

**TimesFM 和「高出 33%」不能从该仓库 README 得到支持。** 全文检索不见 TimesFM、volatility、BTC、bitcoin 或 33%。TimesFM 是谷歌研究的开源时间序列模型，可以单独讨论，但本轮打开的这份交易仓库说明并没有把它接进委员会，也没有给出 365 天比特币相对坚持基准 +33% 的实验。本轮也没有把这条声明写成 TimesFM 官方结论。

这不是已经验证过的对冲基金，也不能把开源星标或演示视频当成净利。Grok Bot 不应替用户安装后对真实账户下单，也不应保管 API 密钥去做无人值守实盘。

## 策略类型与可执行性

属于可讨论的投研自动化工具。它把多个大模型的研报、回测和规则过滤串在一起，输出的是带理由的交易计划，不是锁定收益。纸面上可以在模拟盘里复现工作流；本轮没有实际跑。确定性自动化的边界在于：模型输出不稳定，行情、费用和滑点不会自动进入规则引擎，实盘权限一旦打开就有下单和密钥风险。即便只做研究，也应先设费用预算，避免在日程里循环调用付费模型。

## 风险

- 模型风险：委员会否决或放行都不等于期望值为正。
- 成本风险：默认和深度模式明显贵于 0.50 美元，且依赖计费项目。
- 执行风险：Yahoo Finance 等数据源、回测和 walk-forward 都可能有前瞻偏差；README 并未提供经独立复核的样本外成绩。
- 归属风险：文中「Jane Street rules」来自公开材料的转写，README 自己写明与 Jane Street 无隶属，也提醒注意假冒。

## 2026-12-05 04 时扫描更新：Bober 宣传「Gemini 4 Neon 交易模型第一」，与至少一份公开榜单不符

本轮时间线出现 [@Bober_smart](https://x.com/Bober_smart/status/2128941133233348745) 于 2026-12-05 03:54:54 Asia/Shanghai 的长帖，稍后又在回复里称「看起来确实很像」。流程描述与既有笔记中的 Gemini-TradingAgents 高度重合：多模型互相拆台、KILL 文件、单笔亏损限制约 1%、`--fast`、Alpaca 模拟盘，以及把 TimesFM 和「365 天 BTC 测试比基准高 33%」写在一起。既有仓库 README 已能对上分工、KILL、1% 和模拟盘；33% 这一成绩当时就没有出现在 README 里，本轮仍不采信（D）。

**「claimed the #1 spot for trading AI models」对不上本轮看到的一份公开榜。** 检索到的 AI Trading Arena 排行把 Gemini 4 Neon 列在 28 个模型中的第 16，账户增长为 0.00%，且尚未出现已评分的交易（C）。这不是对该工具或该模型的全面评定，但足以说明：不能把原帖的「第一」当成已经核验的排位。推荐当天就接入实盘或把 API 密钥交给自动流程，仍然不合适。既有结论保留：这是投研工具，不是已验证对冲基金。Grok Bot 不能代为安装后自动下单。
