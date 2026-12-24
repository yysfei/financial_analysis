# 来源：MrRyanChi 推荐的 Warhol MCP

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，时间线按 since_id 2131422254097727771（上一轮 newestId）拉取，共 91 条，1 页取完，最早一条 2026-12-12 00:20:10 Asia/Shanghai，最晚一条 2026-12-12 04:14:01 Asia/Shanghai，没有缺口。书签 98 条，与上一轮名单相同，没有新增或移除。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@MrRyanChi 2131480572526559239](https://x.com/MrRyanChi/status/2131480572526559239) | 用户已连接的 X 主页时间线，只读 | 发布于 2026-12-12 04:05:44 Asia/Shanghai | 「投研 / 交易必装 Mcp」「数据聚合物」的说法，链接 https://warhol.trade/mcp | 产品功能、收益、是否合作推广 | C（对产品性质的描述）/ A（帖文文字） |
| [@WarholTrade 2131051663431450951](https://x.com/WarholTrade/status/2131051663431450951) | X 公开帖读取，只读 | 发布于 2026-12-10 23:41:24 Asia/Shanghai | 在 Claude 中添加自定义连接器的四步说明 | 钱包托管方式、交易能力 | A |
| [Warhol 官网首页](https://warhol.trade/) | HTTP 读取公开页面文字 | 2026-12-12 04 时扫描，Asia/Shanghai | 「Give your AI a wallet」、Solana 钱包、Jupiter 兑换、Phoenix 116 个永续、质押、World 预测市场、pump.fun、托管说明、确认卡片与限额、1.5% 价格检查、120 秒报价、一次批准后的自动化、测试期免费 | 这些机制是否按描述实现；手续费率 | A（厂商自述） |
| https://warhol.trade/mcp | 未授权 HTTP 访问 | 同上 | 返回 401「No authorization provided」 | 工具清单内容 | A（状态码）/ D（工具清单） |

| [@MrRyanChi 2135835262760755257](https://x.com/MrRyanChi/status/2135835262760755257) | X 时间线读取，只读 | 转发于 2026-12-24 04:29 Asia/Shanghai | 转发 @WarholTrade BNB Chain 发薪日工作流演示；个人简介标明 `Try @WarholTrade`（确认利益冲突） | 实盘收益与安全性 | A |
| [@WarholTrade 2135659596739903507](https://x.com/WarholTrade/status/2135659596739903507) | X 公开帖读取，只读 | 发布于 2026-12-23 16:51 Asia/Shanghai | 宣布 Claude 支持 BNB Chain 20 个应用及 400 USDT 发薪日复合指令示例（附 50 秒视频，本轮未观看） | 实际滑点与手续费 | A（文字）/ D（视频） |
| [Warhol 官网首页](https://warhol.trade/) | HTTP 读取公开页面文字 | 2026-12-24 08 时扫描，Asia/Shanghai | 扩展至 8 条链、60+ 应用、Autopilot 自动执行模式、Gasless 说明、托管钱包新版 FAQ、隐私转账与代币化美股列表 | 审计报告、收费细则、运营主体与合规地区 | A（厂商自述） |
| [warhol-trade/warhol GitHub](https://github.com/warhol-trade/warhol) | HTTP 读取公开仓库与 README | 2026-12-24 08 时扫描，Asia/Shanghai | 0 Stars / 0 Forks；60+ 应用与 8 链说明、Claude/ChatGPT/Claude Code 接入方式 | 后端闭源签名服务实现 | A |
| [Warhol 实时指标页](https://metrics.warhol.trade/kpis-light.svg) | HTTP 读取 SVG 指标 | 2026-12-24 08:09 Asia/Shanghai（00:09 UTC） | 累计用户 137（本周 +65）、总成交额 $52,723（本周 $52,183）、总交易 914 笔（本周 774）、AI 工具调用 8,675 次 | 数据口径与真实交易去重规则 | A（厂商自报） |

## 明确没有访问或没有采用的材料

- 官方帖所附 41 秒接入演示视频未观看。
- 没有登录 Warhol、没有创建钱包、没有授权任何 AI 客户端、没有入金或下单。
- Phoenix 费率页、服务条款和隐私政策未读取。
