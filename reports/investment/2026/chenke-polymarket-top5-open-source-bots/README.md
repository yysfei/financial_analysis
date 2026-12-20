# chenke20266 整理 Polymarket 预测市场开源 AI 交易工具 TOP5 核验与工程评估

- 归档日期：2026-12-20 Asia/Shanghai（12 时扫描）
- 市场与标的：Polymarket（及部分兼容 Kalshi）预测市场自动化交易与投研工具链
- 策略类型：金融投研与自动化交易开源工具评估（涵盖 AI 概率估计、均值回归、跟单与执行框架）。不是单一可验证盈利策略
- 案例时间：[@chenke20266 2134500574095880544](https://x.com/chenke20266/status/2134500574095880544) 发布于 2026-12-20 12:06 Asia/Shanghai
- 研究状态：已通过 GitHub API（仓库最近提交与官方 README 原文）逐一核验全部 5 个仓库的存在性、技术栈、维护时间、功能边界与利益冲突（B）；未运行实盘回测或审计全部源码（D）。
- 证据等级说明：A 帖子主张；B 仓库源码与官方 README/提交记录；C 权威媒体报道；D 未取得

## 一、核心结论

原帖列举的 5 个 Polymarket 开源工具仓库全部真实存在，但**无一提供经独立审计的长期实盘正收益证明**，且在**维护活跃度、功能宣传准确性与利益冲突**上存在明显差异：

1. **整体维护滞后**：除 `polycrab`（2026-11-06 更新）外，其余 4 个项目最近提交均停留在 3–9 个月前（2026-03 至 2026-09），在 Polymarket CLOB 规则、费率与流动性结构快速演变背景下，直接复用存在接口失效与参数过期风险。
2. **宣传与实际存在偏差**：
   - `alsk1992/CloddsBot`：README 顶部显眼挂出 pump.fun Meme 币合约地址（`Clodds CA: 2puc76ehVHyPXhZmDprtP2phDSFE4kzZKDT4JgAWpump`），存在明确发币/拉盘利益冲突风险。
   - `pallaoro/polymarket-ai-trading`：**默认纯模拟盘（无私钥、无真实下单）**，附带一键部署引流至商业托管平台 Clawnify（`app.clawnify.com`）。
   - `DrunkTrader/polycrab`：原帖称为「跟单与套利工具包」，但官方 README 明确仅实现 **copy-trading（跟单）**，未见套利模块。
   - `DarriEy/Auramaur`：确为 2026-04 Bloomberg Opinion 报道的水文学家用 Claude Code 6 天搭建的实验项目，但作者在 README 首段明确警告「It is an experiment, not a money machine」，默认模拟盘并设梯度毕业门槛。
   - `Drakkar-Software/OctoBot-Prediction-Market`：依托老牌开源机器人 OctoBot，界面友好、本地自托管，但最新提交停留在 `2026-03-30`（`v2.1.1`），近 9 个月未更新。

**总体评级**：适合作为预测市场工程架构与模拟盘研究参考（优先参考 `Auramaur` 的概率校准/梯度毕业风控思路与 `polycrab` 的 Rust 监听架构）；**严禁未经完整代码审计直接导入大额钱包私钥运行实盘**。

## 二、5 个开源仓库逐项核验对照表

| 工具 | GitHub 仓库 | 技术栈 / 许可 | 最近提交（UTC） | 原帖核心宣称 | 核验事实与关键红旗 |
| --- | --- | --- | --- | --- | --- |
| CloddsBot | `alsk1992/CloddsBot` | TypeScript / Node ≥22 / MIT | 2026-09-12 | 全自动 AI 交易 Agent、跨平台套利、可跑 15m/BTC 轮次 | README 顶部挂 pump.fun 代币 CA（`...pump`），存在显著发币引流/利益冲突；已 3 个月未更新；未见经审计实盘收益 |
| Auramaur | `DarriEy/Auramaur` | 预测市场 Bot（Polymarket + Kalshi） | 2026-08-10 | Claude NLP 校准概率偏差、模拟盘梯度毕业 | 确曾登 2026-04-28 Bloomberg Opinion；含 Platt scaling 与对抗性二次评估；作者明确声明系实验品非印钞机；已 4 个月未更新 |
| Polymarket AI Trading | `pallaoro/polymarket-ai-trading` | React + Hono + Cloudflare Workers + D1 | 2026-06-08 | 多头偏见/冷门失效 + LLM 风控桌 + 凯利仓位 + D1 账本 | 默认**纯模拟盘、不接钱包私钥**；顶部挂 Clawnify 一键部署商业引流按钮；已停更超 6 个月 |
| OctoBot-Prediction-Market | `Drakkar-Software/OctoBot-Prediction-Market` | Python（基于 OctoBot） | 2026-03-30 (`v2.1.1`) | 界面友好、自动化跟单与套利、密钥自托管 | 依托老牌 OctoBot 生态，自托管方向合理；但已停更近 9 个月，兼容性与策略时效性待核 |
| PolyCrab | `DrunkTrader/polycrab` | Rust (`ratatui/crossterm`) / MIT | 2026-11-06 | Rust 高性能跟单与套利工具包、模拟/实盘路由 | 监听 Polygon `OrderFilled` + Gamma 元数据，支持模拟/EIP-712 L2 CLOB 实盘与熔断；**无套利功能，仅做跟单**；5 项目中更新最新 |

## 三、盈利来源、成本结构与核心风险

### 1. 潜在盈利来源与成立条件
- **NLP 概率定价偏差（Auramaur / polymarket-ai-trading）**：仅当模型对新闻/民调的校准概率显著优于市场隐含概率，且扣除滑点、手续费与 LLM API 成本后仍有正期望（EV > 0）时成立。
- **链上跟单（PolyCrab / OctoBot）**：依赖目标钱包持续具备正向 Alpha 且跟单延迟不会导致严重吃单滑点；此前仓库多篇实测表明，高热度 Polymarket 钱包普遍存在幸存者偏差与跟单滑点吞噬收益问题。

### 2. 完整成本（易被忽略）
- **交易成本**：Polymarket CLOB 吃单/挂单点差、动态费率与大单冲击成本；Polygon 链上 gas（虽低但高频仍累积）。
- **AI 与基础设施成本**：高频调用 Claude 等大模型的 API 费用（按轮次扫描 1000+ 市场时成本极易超过小资金预期收益）、云端 Worker/RPC 节点订阅费。
- **未知数据**：上述 5 个仓库均未提供扣除全部交易费、滑点与 API 成本后的长期样本外实盘审计账单（未知，不可估算收益率）。

### 3. 核心风险
- **私钥与供应链安全风险**：除默认模拟盘项目外，任何要求配置 Polygon/CLOB 私钥的开源交易 Bot 若未经逐行审计（含第三方 npm/cargo/pip 依赖），均存在资金被盗风险；挂靠 pump.fun 代币的项目尤须警惕。
- **策略失效与过拟合风险**：LLM 概率输出常存在过度自信与幻觉，且公开开源策略一旦被广泛复制，微弱边际将迅速归零。
- **合规与平台风险**：Polymarket 对美国及部分司法辖区存在访问限制，自动化高频请求可能触发 API 限流或风控。

## 四、Bot 自动化可行性与 AI 辅助边界

- **确定性自动化可行性**：数据抓取（Gamma API / Polygon RPC）、风控硬约束（单笔上限、日最大回撤、熔断器、模拟盘账本）完全适合确定性代码实现，部署难度中等（本地 Docker/Rust 二进制或 Cloudflare Workers，参考工程量 1–3 天可跑通模拟盘，属工期估计）。
- **AI 辅助边界**：LLM 适合作为**信息结构化提取、事件摘要与二次反驳（adversarial review）**辅助模块，**不应直接拥有无硬风控上限的实盘下单与资金划转权限**。
- **实操建议**：若研究预测市场自动化，可先在纯模拟盘模式下借鉴 `Auramaur` 的校准评分与 `PolyCrab` 的事件监听架构，严守「先独立审计代码、先跑样本外模拟盘、再小额隔离钱包验证」三步原则。
