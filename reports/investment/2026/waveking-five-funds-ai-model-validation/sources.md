# 来源：waveking 五家基金的 AI 模型验收方法

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，以 since_id 2132388975721816485（上一轮 newestId）读取主页时间线，共 247 条，4 页（98+100+49+0）取完，覆盖 2026-12-14 16:20 至 20:10 Asia/Shanghai，与上一轮覆盖（截至 16:15）相接，没有缺口。书签 95 条，与上一轮名单相同，没有新增或移除。
- 去重：引用的长文 2131802302554206231 已归档在 waveking-ai-prompt-trading-desk；本帖 2132409576561746239 此前没有记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@waveking1314 2132409576561746239](https://x.com/waveking1314/status/2132409576561746239) | 用户已连接的 X 主页时间线，只读 | 发布于 2026-12-14 17:37:15 Asia/Shanghai | 五家机构的说法、三步提问、9 份材料链接 | 机构说法的真实性 | A |
| 帖子配图 1、2 | https://pbs.twimg.com/media/HZfXMhCacAAv0_K.jpg 、 https://pbs.twimg.com/media/HZfXM7waEAE7qLI.jpg | 同上 | 五家机构对照表、分工表、桥水 78.2%/84.7%、Man Group 0.95/1.05 | 同上 | A |
| 桥水 AIA Labs | https://www.bridgewater.com/aia-labs/learning-to-replicate-expert-judgment-in-financial-tasks | 2026-12-14 20 时前后 Asia/Shanghai | 六个任务、最好提示词仍低于 80%、78.2%→84.7%、错误少 29.8%、成本降 13.8 倍 | 交易收益 | A |
| 高盛访谈 Ken Griffin | https://www.goldmansachs.com/insights/goldman-sachs-exchanges/citadels-ken-griffin-on-ai-us-china-tensions-and-us-data-centers | 同上 | 复现论文平均两到三小时，此前六到八周 | 复现质量 | A（自述为 C） |
| OpenAI：Balyasny 案例 | https://openai.com/index/balyasny-asset-management/ | 同上 | 约 180 个团队、2022 年底应用 AI 团队、12 个以上评估维度 | 评估结果 | A |
| Man Group AlphaTrend | https://www.man.com/insights/alphatrend-agentic-research-workflows | 同上 | 基准夏普约 0.95、提议约 1.05、差想法约 0.80；数据截至 2015-12-31，仅作示意 | 实际策略表现 | A |
| 摩根士丹利 AlphaLab | https://github.com/morganstanley/MSML/tree/main/projects/alpha-lab | 同上 | 自主研究代理说明、适用任务 | 金融收益 | A |

## 明确没有访问或没有采用的材料

- 城堡 EQR 页面已打开，但只核对了样本外表述；Man Group 另外两篇文章未打开。
- 没有运行 AlphaLab 代码。
- 没有编造收益或回测。
