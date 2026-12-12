# oragnes 推荐的开源情报大屏 World Monitor：项目、网页版、终端、SDK 与 MCP 确实存在，但 MCP 数据工具并非「完全免费」，多数调用需要账号，部分需要 Pro；它是信息聚合工具，不产生交易信号或收益

- 归档日期：2026-12-12 Asia/Shanghai（20 时扫描）
- 市场与标的：宏观、大宗商品、能源、航运与地缘事件等公开情报的聚合展示，以及国会议员交易披露等。不是某一可交易标的
- 策略类型：金融投研工具评估。不是套利，也不是交易策略；工具本身不包含盈利逻辑
- 案例时间：[@oragnes](https://x.com/oragnes/status/2131694549932073182) 发布于 2026-12-12 18:16:00 Asia/Shanghai（10:16:00 UTC），附视频，本轮未观看
- 研究状态：已读帖子全文。已读取 GitHub 仓库 koala73/worldmonitor 的 README 原文与 LICENSE 文件，以及 worldmonitor.app 的 MCP 文档页。GitHub API 查询仓库星数返回 403，星数未核。没有部署、没有注册账号、没有连接 MCP
- 证据等级说明：A 帖子正文、仓库 README、LICENSE、MCP 文档页的公开文字；D 星数、各数据源的更新延迟与准确性、Pro 价格、视频内容
- 是否复用既有报告：否，新开目录。相邻的投研工具笔记 [Warhol MCP 托管 Solana 钱包](../mrryanchi-warhol-solana-wallet-mcp/README.md)、[自然语言交易工具对比](../mm-options-natural-language-trading-tools/README.md) 涉及执行或托管，本篇是只读情报聚合，不合并
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记，不推荐或反对使用该工具，不构成投资建议。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，时间线按 since_id 2131663847106764849（上一轮 newestId）拉取，共 181 条，2 页有数据、第 3 页为空后结束，最早一条 2026-12-12 16:15 Asia/Shanghai，最晚一条 2026-12-12 20:13 Asia/Shanghai，与上一轮覆盖（截至 16:14）相接，没有缺口。书签 98 条，与上一轮名单相同，没有新增或移除。

## 结论

[@oragnes](https://x.com/oragnes/status/2131694549932073182) 写道：「这玩意居然完全免费？！」并称 koala73/worldmonitor 是「GitHub 狂飙 93,007 星的华尔街级全球上帝视角情报大屏」，聚合 500+ 实时开源情报源，包含 31 个核心国家的动荡指数、航运咽喉与能源、FRED 宏观与国会议员公开买卖；列出网页版、命令行「npx worldmonitor」、MCP 服务器和 Python SDK 三种以上用法（A）。

**项目和主要入口存在。** 仓库 README 列出 worldmonitor.app 及 tech、finance、commodity、happy、energy 等变体，桌面端（Tauri）、终端面板「npx worldmonitor」、命令行客户端、Python/npm/gem/Go/Rust SDK，以及 MCP 服务器地址 https://worldmonitor.app/mcp；国家动荡指数覆盖 31 个 Tier-1 国家（A）。LICENSE 文件是 GNU AGPL v3（A）。

**「完全免费」对 MCP 不成立。** MCP 文档写明：公开的 tools/list 之外，tools/call 需要 X-WorldMonitor-Key 或 OAuth；get_sources 是唯一不需要凭证的数据工具；标记为 free-account 的工具可使用已确认免费账号的小额额度，标记为 subscription 的工具需要 Pro（A）。帖子说把 MCP 填进 Claude Code / Cursor 后即可让 AI 调实时情报库，省略了账号、额度和付费层级。网页版和自托管可以使用，README 写自托管时 API key 是可选的（A）。

**星数未核。** GitHub API 本轮返回 403，不能确认「93,007 星」。

**它是信息聚合，不是交易信号。** 汇总地缘、航运、宏观和国会交易披露，可以帮助更快发现事件，但国会交易披露本身有滞后，开源情报也有误报和延迟。把情报转成交易需要另行判断，工具不会给出经过验证的买卖规则。「华尔街基金经理级别」是宣传措辞。

**结论：** World Monitor 是一个真实存在、入口丰富的开源情报聚合工具，可作为宏观和事件研究的辅助信息源；帖子对免费程度的描述对 MCP 不准确，星数未核，工具本身不产生收益。

## 成本

- 网页版与开源代码可免费访问或自托管；自托管需要服务器资源。
- MCP 的数据调用按账号层级计量，部分工具需要 Pro；Pro 价格本轮未核（D）。
- 使用 AI 客户端调用会产生模型调用成本。

## 风险

- 数据质量：开源情报的延迟、误报和来源偏差。
- 解读风险：把事件汇总直接当作交易依据。
- 许可：AGPL v3 对修改后通过网络提供服务有开源义务，二次开发或集成时需注意。
- 依赖：托管服务的额度和价格可能变化。

## 可执行性与自动化

作为只读数据源，Bot 可以通过网页、REST API 或 MCP 定时获取事件摘要，用于研究简报；MCP 需要账号授权，部分功能需付费。自动化适合做信息收集和提醒，不适合据此自动下单，因为工具没有提供可验证的交易规则。
