# @RohOnChain「Opus-5.6-Trader」TradingView JSON 指标 + Webhook + Claude 交易信号流水线代码审计

| 字段 | 值 |
| --- | --- |
| 核查时间 | 2026-12-25 00:18–00:30 Asia/Shanghai（UTC+8） |
| 市场 / 标的 | 通用图表资产（加密永续合约如 BTC/ETH/SOL、美股、外汇等 TradingView 支持品种与任意周期） |
| 策略类型 | 金融投研工具与半自动信号流水线（Pine Script v6 结构化特征提取 + LLM 规则打分分析；非套利，本身不自动下单） |
| 案例时间 | [@RohOnChain (2136123809237495949)](https://x.com/RohOnChain/status/2136123809237495949) 与回复 [(2136124147805852083)](https://x.com/RohOnChain/status/2136124147805852083) 发布于 2026-12-24 23:36–23:37 Asia/Shanghai；引用其 12-22 旧帖 [(2135396213910581658)](https://x.com/RohOnChain/status/2135396213910581658) |
| 关联旧报告 | [Claude Opus 5.6 24/7 自主量化交易架构评估](../rohonchain-claude-opus-56-autonomous-trader/README.md)（本报告针对 12-24 新开源的 GitHub 实作仓库独立审计） |
| 利益冲突声明 | 原帖含强情绪化流量话术（「destroyed trading as a profession」「results are INCREDIBLE」），但仓库本身为 MIT 开源、无付费墙或返佣链接；运行该流水线实际需要 TradingView 付费套餐（支持 Webhook）及 Anthropic API 费用 |
| 研究状态 | 已通过 GitHub API 一手审计仓库 `roan-maverick/Opus-5.6-Trader` 根目录、583 行 `claude-opus-5.6-indicator.pine`、`agent/OPUS_PROMPT.md`、`examples/webhook_receiver.py` 与 `examples/opus_agent.py` |

## 一句话结论

**这是一套工程规范度较高、完全开源的「TradingView K 线结构化 JSON → 本地 Webhook → Claude 结构化输出」辅助看盘流水线，而非已验证可盈利的自动化交易策略。** 一手代码审计确认其 Pine Script v6 正确采用了 `barstate.isconfirmed` 与 `[1]` 偏移防重绘写法，Python 接收端与推理端仅用标准库且明确声明「绝不自动下单、由人决策」；但作者仅凭「跑了 2 天结果惊人」作宣传，仓库没有任何历史回测、胜率/夏普统计或实盘交割单，且 LLM 推理延迟、Token 成本与提示词漂移决定了它只适合做低频辅助研报/告警，不可直接接实盘全自动下单。

## 1. 盈利来源与成立条件

- **宣称机制**：将视觉 K 线拆解为 LLM 可精确读取的 JSON 数据包（Schema `claude-opus-5.6/v1`），包含单根 K 线结构（实体/上下影线/相对 ATR 振幅/收盘分位/形态）、最近 5 根 K 线序列、市场状态（`TREND_UP` / `TREND_DOWN` / `RANGE` / `HIGH_VOLATILITY`）、EMA 20/50/200 排列与高周期偏置、RSI/MACD/ADX、量能与 ATR 分位、关键摆动高低点与 PDH/PDL/VWAP，并用 5 因子打分（0–100，收盘确认且 >70 触发告警），再由 Claude 按自定义交易规则输出 `LONG` / `SHORT` / `WAIT`、入场位、ATR 止损、双目标位、仓位建议及失效理由。
- **真正成立条件**：
  1. 底层 5 因子打分 + LLM 过滤在特定标的与周期上确实具备样本外正期望（**目前未证明**）；
  2. 交易者拥有稳定的执行纪律，且所选周期（如 1h/4h/1D）足以吸收 TradingView 收盘告警 + 隧道转发 + LLM API 响应的数秒至十余秒延迟；
  3. 胜率与盈亏比足以覆盖手续费、资金费率、滑点以及订阅/API 固定成本。

## 2. 一手代码审计与公开证据可信度

| 核查项目 | 证据等级 | 一手审计结果 |
| --- | --- | --- |
| 仓库真实性与许可 | A | `https://github.com/roan-maverick/Opus-5.6-Trader` 真实存在，MIT 许可，含 `claude-opus-5.6-indicator.pine`（583 行 / 33.4 KB）、`agent/OPUS_PROMPT.md`、`agent/opus-signal.schema.json`、`examples/webhook_receiver.py`、`examples/opus_agent.py` |
| 指标防重绘写法 | A | Pine 脚本使用 `barstate.isconfirmed` 控制信号与 `alert(packet, alert.freq_once_per_bar_close)`；调用 `request.security(..., high[1], lookahead = barmerge.lookahead_on)` 与 `[close[1], ta.ema(...)[1]]`，符合 Pine 防未来函数的标准偏移写法 |
| 接收端与调用端工程质量 | A | `webhook_receiver.py` 仅依赖 Python 标准库，内置 HMAC Token 校验、64 KB 包体上限与路径安全清洗，按 `packets/latest.json` 与 `history.jsonl` 落盘；`opus_agent.py` 通过 Anthropic Messages API 结构化输出落盘至 `signals/`，并明确标注「This script never places orders」 |
| 回测引擎与历史绩效 | D（缺失） | 脚本声明为 `indicator()` 而非 `strategy()`，仓库内无回测结果、无参数敏感性测试、无滑点/手续费扣减后的净值曲线 |
| 作者「跑了 2 天结果惊人」宣称 | D（极弱） | 2 天样本量统计效力近乎为零，且无成交记录、无账户验证，不能作为策略有效证据 |

## 3. 收益口径与完整成本

- **收益率**：**未知（未提供可核验回测或实盘数据）**。
- **完整成本结构**：
  - **工具与算力成本**：TradingView 启用 Webhook 告警需付费计划（Essential 及以上，月费视套餐而定）；`opus_agent.py` 每次触发均调用 Anthropic Messages API，若选择 `Every bar close` 模式并监控多标的低周期（如 5m/15m），Token 消耗将显著累积；建议至少改为 `--events-only`（仅高分信号触发）。
  - **交易成本**：加密永续合约双边 Taker 费率通常约 0.04%–0.10% + 盘口滑点 + 8 小时资金费率；美股/ETF 含佣金、点差与资本利得税。
  - **基础设施成本**：需常驻主机或云端轻量服务器 + HTTPS 反向代理 / `cloudflared` 隧道（TradingView 仅支持 80/443 HTTPS Webhook）。

## 4. 主要风险

- **策略与过拟合风险**：通用技术指标（EMA/RSI/MACD/ADX/VWAP）线性或规则打分本身高度公开、无独有信息优势；LLM 只是在既定规则之上做语义归纳，极易在震荡市反复发出假突破信号。
- **模型与非确定性风险**：即使启用 JSON Schema 结构化输出，LLM 对相同或近似行情的判断仍存在温度采样波动与提示词敏感性，难以做严格可复现的历史回测。
- **延迟与执行风险**：收盘后触发 Alert → 公网 Webhook → LLM 推理（2–15 秒）→ 人工/Telegram 确认，在剧烈波动 K 线收盘后往往已错过理论入场价，造成显著不利滑点。
- **运维与安全风险**：公网暴露 Webhook 端点若未妥善保管 Token 或未限制来源 IP，存在伪造信号注入风险；免费临时隧道（如随机 `cloudflared` URL）重启后地址变更会导致告警中断。

## 5. 可执行性、本金要求与 Bot 自动化边界

- **本金与门槛**：模拟盘/辅助看盘本金门槛极低（仅需覆盖 TradingView 套餐与 API 费用）；若实盘建议先模拟盘统计 ≥100 笔完整信号分布再决定是否投入小额风险资金。需具备基础 Python、命令行与 TradingView 操作能力。
- **开发部署难度**：**低至中等**（开箱即用代码已完备；预计环境搭建与联调工期约 **0.5–1 天（估计）**）。
- **确定性自动化可行性与 AI 辅助边界**：
  - **适合自动化**：数据采集（Pine JSON 打包）、Webhook 落盘、规则初筛（分数 ≥70）、Telegram 推送告警与日志归档——全部具备高确定性。
  - **AI 辅助边界**：用 LLM 生成多维度盘面摘要、列出「为什么这笔交易可能失败」的反方检查清单，有助于减少交易者情绪冲动。
  - **不适合全自动下单的原因**：缺乏经过样本外验证的正期望统计基础；LLM 输出非严格确定性且延迟偏高；缺少仓位对账、异常断网恢复与交易所硬风控模块。如要进一步研究，应先将 5 因子规则改写为确定性回测脚本做样本外检验，再决定是否引入 LLM 过滤层。
