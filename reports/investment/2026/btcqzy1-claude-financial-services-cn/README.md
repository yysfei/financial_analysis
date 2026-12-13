# BTCqzy1 推荐的开源 A 股金融技能包 jwangkun/claude-for-financial-services-cn：仓库存在，Apache-2.0，六个垂直插件下共 63 个 SKILL.md，与「63 个 Skill」相符；附带 AkShare、Wind、iFind 三个数据 MCP 服务，AkShare 服务端脚本可通过语法编译。它是投研与建模工具，不产生交易信号或收益证据

- 归档日期：2026-12-13 Asia/Shanghai（20 时扫描）
- 市场与标的：A 股及国内金融市场的研究、估值建模、财报点评、投行与私募流程文档。不绑定单一标的
- 策略类型：金融投研工具与自动化研究方法。不是套利，也不是交易策略
- 案例时间：[@BTCqzy1 2132060684641067158](https://x.com/BTCqzy1/status/2132060684641067158) 发布于 2026-12-13 18:30:53 Asia/Shanghai（10:30:53 UTC），链接 http://github.com/jwangkun/claude-for-financial-services-cn；安装说明见回复 [2132061496402489383](https://x.com/BTCqzy1/status/2132061496402489383)
- 研究状态：已读原帖和回复。2026-12-13 20 时前后通过 GitHub 接口读取仓库元数据，并浅克隆仓库，HEAD `d7585ca`（2026-09-14 12:55:33 +08:00）。阅读 README、许可文件、插件市场配置和 MCP 服务目录；统计 SKILL.md 数量；`python3 -m py_compile` 编译 mcp-servers/akshare-mcp/server.py 通过；在临时虚拟环境安装 jsonschema 后运行 scripts/validate.py，输出未见失败项。没有安装 Claude Code，没有启动 MCP 服务，没有调用 AkShare、Wind 或 iFind 取数，没有让模型生成研报或估值
- 证据等级说明：A 原帖、仓库文件、本机统计与编译结果；B 由 A 归纳；C 仓库对数据源、上游项目和功能的描述；D 实际生成内容的质量、Wind/iFind 授权与费用、数据准确性
- 是否复用既有报告：否，新开目录。同一作者此前的 [zzshare 开源 A 股数据接口](../btcqzy-zzshare-ashare-data-api/README.md) 是数据接口库，不是技能包
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记，不是投资建议。没有连接任何交易账户。

## 结论

原帖写：「有人把华尔街那套 Claude 金融工具，直接改成了 A 股版！63 个开源 Skill，年报点评、公司估值、三张财务报表联动，连 Excel 模型和路演 PPT 都有专门的流程。」回复给出安装命令 `claude plugin marketplace add jwangkun/claude-for-financial-services-cn`，并写「数据源支持 Wind / 同花顺 iFind / AkShare，免费源也能跑基础功能」。

**仓库与数量（A）：**
- GitHub 描述：「63 个 Claude Skills，为 A 股金融从业者而生 基于 Anthropic 官方 claude-for-financial-services 深度适配国内市场」。查询时约 915 星、144 个 fork，许可 Apache-2.0，创建于 2026-06-07。
- vertical-plugins 下六个目录的 SKILL.md 数量：china-finance 31、investment-banking 10、private-equity 9、fund-admin 6、wealth-management 5、operations 2，合计 63，与宣传相符。仓库内 SKILL.md 文件总数为 188，多出的部分主要是 agent-plugins 中为各个代理复制的技能。
- china-finance 包含 china-comps、china-dcf、china-3-statement-model、china-earnings-analysis、china-lbo-model、china-morning-note、china-pptx-author、china-xlsx-author 等，与原帖列举的年报点评、估值、三表联动、Excel 和 PPT 相符。
- README 对比原版：数据源由 Bloomberg/FactSet 换为 Wind、同花顺 iFind 和 AkShare；会计准则改为中国会计准则；无风险利率改为中债；行业分类改为申万/中信。

**数据服务（A/C）：** mcp-servers 下有 akshare-mcp、wind-mcp、ifind-mcp、china-news-mcp。akshare-mcp 依赖 mcp、akshare、pandas，定义了 search_stock、get_quote、get_historical_data、get_financials、get_industry_stocks、get_index_data、get_stock_info、get_market_overview、get_fund_data 等工具，脚本语法编译通过。Wind 与 iFind 通常需要商业授权，本轮没有核对授权条件。

**没有收益证据。** 技能包输出的是研究文本、模型和文档，不是交易信号。估值结果取决于输入数据和模型假设，仓库没有提供预测准确性或投资收益的检验。

## 用途与成立条件

它的价值是把 A 股研究流程标准化：按国内格式生成财报点评、可比公司估值、DCF、三表模型、路演材料，并接入国内数据源。能否提高投资结果，取决于使用者如何解读和决策，工具本身不保证。

## 成本与风险

- 费用：Claude Code 或模型调用费用；Wind、iFind 可能需要付费授权；AkShare 免费但依赖公开网页数据。
- 模型风险：大模型可能生成错误数字、引用不存在的数据或错误计算，财务数字需要与原始公告核对。
- 数据风险：AkShare 数据可能延迟、缺失或口径不同；最近一次提交就是修复 akshare-mcp 的 get_financials 返回空列表的问题。
- 维护风险：最近提交在 2026-09-14，之后是否持续维护未知。
- 合规：研究报告与投资建议的发布受监管约束，生成内容不宜直接对外发布。

## 可执行性与自动化

- 部署难度低到中等：需要 Node.js 安装 Claude Code，按 README 添加插件市场并安装插件；使用数据服务还需 Python 环境和 MCP 配置。
- 适合自动化的部分：定期抓取财报与行情、生成点评初稿、更新估值模型、整理表格。适合作为研究助理流程。
- 不适合自动化的部分：最终投资判断、对模型输出数字的核验，需要人工复核。
- 可以在定时研究流程中调用，但输出应标注数据时间与来源，不能直接转成下单指令。

## 利益冲突

原帖写「仅做开源工具分享，非投资建议」。未见推广链接。

## 结论摘要

仓库真实，63 个技能的数量可对，结构和数据服务与描述一致。它是 A 股投研与建模工具，能提高研究效率，但不提供交易信号或收益证据，输出需要人工核对。
