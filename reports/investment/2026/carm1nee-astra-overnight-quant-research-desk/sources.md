# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926（id 1798405458191060992），以 since_id 2132267836836036764（上一轮 newestId）读取主页时间线，共 217 条，4 页（97+90+30+0）取完，最早一条 2026-12-14 08:15，最晚一条 2026-12-14 12:13 Asia/Shanghai，没有缺口。
- 书签 95 条。与上一轮保存的名单相比，新增 5 条、不再出现 5 条。新增中只有 kewangx 2131947614178566535 与金融研究有关。
- 去重：仓库 latest-reports 没有 carm1nee、kewangx 或 Carm1ne6/quant-strategies 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [kewangx 2131947614178566535](https://x.com/kewangx/status/2131947614178566535) | 用户已连接的 X 书签只读接口 | 2026-12-13 11:01 Asia/Shanghai | 推荐语、「34 个策略技能」、三层止损的转述 | 流程有效性 | A |
| [carm1nee 2131759294018187717](https://x.com/carm1nee/status/2131759294018187717) 及 X 长文 | 公开接口读取长文正文与代码块 | 2026-12-12 22:33 Asia/Shanghai | 研究流程、RESEARCH.md 规则、六个策略提示词、评审提示词、风险脚本、五级阶梯、仓库地址 | 模型跑分、论文结论、盈利 | A（文字）/ C（引用数字） |
| [GitHub Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) | GitHub 公共接口读取元数据；浅克隆到本机查看 | 2026-12-14 12 时前后 Asia/Shanghai | 创建与推送时间、MIT、星标、34 个 SKILL.md、缺少 RESEARCH.md、journal、broker、risk.py、night.sh 默认参数 | 代码质量、未来版本 | A |
| 本轮运行 strategies/aqr-tsmom、aqr-betting-against-beta、avellaneda-lee-stat-arb、bollerslev-variance-risk-premium、worldquant-101-alphas | 独立虚拟环境，yfinance 1.8.0 | 2026-12-14 12 时前后 Asia/Shanghai | 默认脚本的样本内绩效、当日持仓、脚本自带的替代与幸存者偏差说明 | 论文原策略表现、锁定样本结果 | A |

## 明确没有访问或没有采用的材料

- 没有运行 Codex、Persistent 模式、night.sh 或 34 个技能中的其余部分。
- 没有配置或测试 Grok Bot 的拉取请求评审例程。
- 没有打开论文原文逐条核对脚本实现。
- 没有核实长文引用的模型跑分。
- 没有编造回测、纸面或实盘成绩。
