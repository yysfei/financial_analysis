# QuantML“从开源框架到深度研究”全栈量化工具链与 QuantML-Qlib 开源边界核验（@sjtuaiquant）

- **归档日期**：2027-01-01（北京时间 UTC+8）
- **核验对象**：`@sjtuaiquant` 2026-12-31 23:31 UTC+8 发布的帖子（`2138659203015135300`，用户新增 X 书签）、其所链微信公众号 QuantML 文章，以及 GitHub `QuantMLResearch` 组织仓库
- **研究类别**：开源量化研究工具链核验；非交易策略
- **一句话结论**：QuantML 的公开仓库中确有可单独使用的研究、教学和回测组件，其中 **quant-handbook** 最适合个人研究者系统学习，**pyrust-bt** 有较完整的研究和回测结构。但文章宣传的增强版 **QuantML-Qlib**（GP/RL/LLM 因子挖掘、KAN/Mamba/MOE）并不在该组织的公开 GitHub 中：公开的 `QuantMLResearch/qlib` 只是 `microsoft/qlib` 的旧 fork，相对上游没有任何领先提交；QuantML 付费知识星球明确把“QuantML-Qlib开发版代码”列为会员权益，检索所示价格为 **¥999/年**。各公开组件也不是一个已集成、可直接实盘的全栈系统。
- **证据等级说明**：A = GitHub API、仓库 README、X 原帖及微信文章；B = 精确对比或算术；C = 搜索引擎返回的知识星球、转载页面内容；D = 未核验或未知；E = 评估与建议。

---

## 1. 逐项核验对照表

### 1.1 原帖与文章
X 帖只有标题式文字“从开源框架到深度研究，构建全栈量化知识体系”和微信链接。微信文章先单独介绍 QuantML-Qlib，再介绍 PaperGraph、pyrust-bt、AI-Kline 三个“开源框架”，以及深度研究、前沿论文和研报复现栏目。

文章没有明确写出 QuantML-Qlib 的下载地址，也没有在已读取正文中说明其属于付费内容。53AI 转载页显示该文发布于 **2026-01-07**（转载页时间，时区未单列），说明 2026-12-31 转发的并非新发布内容（C）。微信直接 curl 返回环境验证页；正文通过网页读取工具获得。

### 1.2 GitHub 仓库实测（A，2027-01-01）

| 仓库 | Stars | GitHub 许可证字段 | 最近推送（UTC+8） | 实际内容与评价 |
| --- | ---: | --- | --- | --- |
| [QuantML](https://github.com/QuantMLResearch/QuantML) | 291 | 无 | 2025-07-24 18:18 | 资源索引。README 中 Model Zoo、Factor Zoo（称 1,049 个因子）的主要链接指向 `chaosquant2022/ML-Quant`；本库的 `model_zoo` 主要为 README 和图表，`factor_zoo` 主要为结果文档；另有论文和资源子模块，并链接知识星球 |
| [quant-handbook](https://github.com/QuantMLResearch/quant-handbook) | 584 | MIT | 2026-12-25 17:52 | 8 个模块、31 讲，覆盖 A 股规则、PIT 数据、因子、机器学习、风险模型、组合优化、回测和归因；附 31 个脚本及离线测试。最活跃、工程教学价值最高。README 明确说明示例使用合成数据，测试通过不代表真实收益 |
| [AI-Kline](https://github.com/QuantMLResearch/AI-Kline) | 344 | 无 | 2025-08-06 10:37 | A 股分析工具：AKShare 数据、MA/MACD/KDJ/RSI/布林带、K 线图、多模态模型解读，提供 CLI、Flask Web 和 MCP。适合做研究展示；未见预测准确率验证。README 要求商业使用联系微信 QuantML，且配置说明在 DashScope 示例与“Gemini API密钥”之间不一致 |
| [pyrust-bt](https://github.com/QuantMLResearch/pyrust-bt) | 327 | 无（README 写 MIT） | 2026-07-20 14:27 | Python 策略 + Rust/PyO3 回测引擎，支持 CSV、DuckDB、可选 QMT/xtdata、多资产、IC 和分组回测。README 自述市价单按**当前 bar 收盘价**成交，限价单为同 bar 简化成交；订单簿、部分成交、止损单等仍在规划中 |
| [quant-knowledge-graph](https://github.com/QuantMLResearch/quant-knowledge-graph) | 26 | 无 | 2025-12-09 11:25 | D3.js + Node.js 论文知识图谱，读取本地 `papers.json`，适合检索和浏览文献，不产生交易信号 |
| [quantml-agent](https://github.com/QuantMLResearch/quantml-agent) | 42 | 无 | 2025-02-26 17:00 | React + Flask + AKShare + DeepSeek 的 A 股分析助手。README 自述“目前功能还不完善，仅供学习参考使用”；克隆命令仍指向另一个组织名 `QuantML-Github` |
| [qlib](https://github.com/QuantMLResearch/qlib) | 8 | MIT | 2024-06-05 09:06 | **microsoft/qlib 的 fork**。GitHub `updated_at` 为 2026-03-25 19:23 UTC，即 2026-03-26 03:23 UTC+8，这只是仓库元数据更新时间，不代表代码更新。最后默认分支提交为 2024-06-02（UTC+8） |

Stars 与任务给出的数量一致。除 quant-handbook 外，多数仓库已数月甚至一年以上没有代码推送。

### 1.3 QuantML-Qlib 是否公开开源？

**结论：在 QuantMLResearch 的公开仓库中没有找到完整增强版；可得证据表明其开发版主要通过付费社群提供。**

1. GitHub compare：`microsoft/qlib` 的 main 与 `QuantMLResearch:qlib:main` 相比，后者 **ahead_by = 0、behind_by = 94**（B/A）。该 fork 只有 `main` 一个分支，没有 tags；README 是微软 Qlib 原文。递归文件树中按文件名检索 mamba、kan、moe、deepseek，未发现相应增强模块。
2. `QuantML` README 只列出 QuantML-Qlib 的微信教程，包括 DeepSeek 自动因子挖掘、MoE、ClickHouse 数据方案等，部分标题写“附代码”，但没有给出官方公开的完整增强版仓库。个别文章可能附有片段，本次未逐篇打开（D）。
3. `QuantML` README 将知识星球列为“模型，因子相关论文及代码发布地址”。知识星球 QuantML 页面的搜索结果显示：会员权益包括 **“QuantML-Qlib开发版代码，集成各类因子，前沿模型框架”**，价格 **¥999**，有效期一年，成员 1400+（C）。本次未购买或访问付费内容。
4. 组织内另有 `turboquant-qlib`（0 stars），是从 `QuantML-Research/turboquant-qlib` fork 的单点实验，只在 Transformer 注意力中模拟 TurboQuant 量化，并非整套增强框架。
5. GitHub 搜索到第三方个人仓库 `ailcxf82/QUANTML-QLIB`，README 描述 MLP/LSTM/GRU/Transformer/LightGBM 的多频率实验框架，无许可证。无法确认其与 QuantML 官方增强版的关系或授权情况，不能据此认定官方已开源。

因此，准确说法是：**官方增强版未在 QuantMLResearch 公开提供，核心开发版代码被作为付费会员权益宣传**。不能排除其他位置存在零散公开代码。

---

## 2. 完整成本、核心风险与可执行性

### 2.1 付费社群导流与利益冲突
- 公开内容承担获客功能：微信文章和 GitHub README 展示研究成果，AI-Kline、pyrust-bt 等附有加群图片，QuantML 主仓库指向知识星球。
- QuantML 在知乎等平台的文章署名介绍自称“高端社群”，并以“加入我们，与最强大脑同行”结尾；其中一篇关于过拟合的文章还提到星球内的工具，另一篇写明“代码见 QuantML知识星球”（C）。
- 发布者通过社群会员获得收入，有动机强调模型种类和研究效率。公开帖子本身较简短，不能仅据此认定存在虚假陈述；但读者应区分“公开可审计的组件”和“付费后才能获取的宣传功能”。
- 知识星球介绍中“每篇论文代码仔细研究都能获得远超星球费用的回报”属于营销表述，没有可验证依据。¥999 只是检索时显示的订阅价格，后续价格未知。

### 2.2 个人量化研究的可用性
建议按以下顺序采用公开组件（E）：
1. 用 **quant-handbook** 建立数据时点、因子评估和 A 股交易约束的研究规范。
2. 用上游 **microsoft/qlib** 建立线性模型或 LightGBM 基线，而不是使用陈旧的 fork。
3. 用 **pyrust-bt** 做小规模回测实验前，先改成“信号在已完成 bar 产生、下一可交易时点成交”，并与独立基准逐笔对照。当前收盘价成交若使用同一收盘价产生信号，会引入同刻成交偏差。
4. AI-Kline、quantml-agent 和知识图谱可作为辅助阅读与可视化工具。

开发与运行成本：pyrust-bt 需要 Rust 和 maturin 编译；深度学习模型需要 GPU 或较长训练时间；AI 分析需要付费模型 API。具体费用未知（D）。本次只审查仓库和文档，**未安装运行、未复现回测**，没有性能或收益结论。

### 2.3 数据与执行缺口
- AKShare 等免费接口可能变动、限流或缺失；未看到这些组件共同提供完整的点时财务数据、退市股票和历史指数成分。
- pyrust-bt 文档提到可选 QMT/xtdata，依赖本地券商终端；它主要描述回测，不构成完整实盘交易、风控和清算系统。
- 未发现七个仓库之间统一的数据格式、依赖锁定或端到端部署说明。
- A 股实盘需要处理 T+1、涨跌停、停牌、成交量限制、印花税和冲击成本；quant-handbook 在教学层面讨论了这些问题，pyrust-bt 的简化撮合不能自动保证全部覆盖。
- 许可证：多个仓库没有 GitHub 识别的许可证文件。pyrust-bt README 声明 MIT，但根目录未见 LICENSE 文件；无许可证的公开代码不等于可以自由复制、修改或商用。

### 2.4 确定性与 AI 辅助边界
- **确定性程序**：数据清洗、PIT 对齐、因子计算、固定随机种子的训练、回测撮合、费用计算、风险限额和订单执行。应保存数据版本、代码提交和参数。
- **AI 辅助**：论文和新闻摘要、因子假设提出、代码草稿、图表解读。AI 生成的因子和代码必须经过人工审查及样本外检验；新闻和研报文本进入模型时，要把外部内容视为不可信输入，避免提示注入。
- **不适用**：让 LLM 根据 K 线图直接给出买卖指令，或把付费社群展示的因子直接接入实盘。

### 2.5 验证方案与停止条件
- 用同一份小型数据和简单策略，对照 pyrust-bt 与手算或另一回测引擎的成交、费用和净值。
- 若无法确认许可证、发现未来数据泄漏、同刻成交导致结果显著变化，或所需功能只能从付费社群获得而用户不愿付费，则停止采用相应组件。
- 最低资金门槛不适用；本研究不涉及具体交易。收益、费用后的策略表现均未知，未运行回测。

来源见 [sources.md](sources.md)。

## 复核记录
- 2027-01-01（北京时间 UTC+8）：首次归档；通过 GitHub API 检查组织仓库、README、分支及 qlib 与上游差异。仍未解决：付费社群内 QuantML-Qlib 的实际代码质量与完整功能，因未购买而未知。
