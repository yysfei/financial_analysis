# 来源：waveking 推荐的 TradingView 指标 + GPT-6.3 Astra 读盘

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，以 since_id 2132448015126606217（上一轮 newestId）读取主页时间线，共 279 条，4 页（100+98+81+0）取完，覆盖 2026-12-14 20:17 至 2026-12-15 00:15 Asia/Shanghai，与上一轮覆盖（截至 20:10）相接，没有缺口。书签 95 条，与上一轮名单相同，没有新增或移除。
- 去重：本帖 2132498221360652674 此前没有记录；它引用的长文 2131802302554206231 已在 waveking-ai-prompt-trading-desk 评估。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@waveking1314 2132498221360652674](https://x.com/waveking1314/status/2132498221360652674) | 用户已连接的 X 主页时间线，只读 | 发布于 2026-12-14 23:29:30 Asia/Shanghai | 9 步用法、「相当准」说法、仓库链接 | 信号准确性 | A（说法为 C） |
| 回复 [2132498224212799531](https://x.com/waveking1314/status/2132498224212799531) | 同上 | 2026-12-14 23:29 Asia/Shanghai | 「思路参考 @RohOnChain」 | 原作者身份 | A |
| 引用帖 [2131802302554206231](https://x.com/waveking1314/status/2131802302554206231) | 时间线展开 | 已在前报告评估 | 「GPT-6.3 Astra 就是来做交易的」推广语 | 模型交易能力 | A |
| Allencake 仓库 | https://github.com/Allencake/tradingview-indicator-for-GPT-6.3-ASTRA ，下载 tarball 到 /workspace/fa-scan-2026-12-15-0015/astra/ | 2026-12-15 00 时前后 Asia/Shanghai | README、Pine 源码、提示词、接收脚本、测试 | 交易收益 | A |
| GitHub 接口 | https://api.github.com/repos/Allencake/tradingview-indicator-for-GPT-6.3-ASTRA | 同上 | 创建于 2026-12-14T14:47:45Z（22:47 Asia/Shanghai），0 星 | — | A |
| 原仓库接口 | https://api.github.com/repos/roan-maverick/tradingview-indicator-for-GPT-6.3-ASTRA | 同上 | 创建于 2026-12-13T09:15:57Z（17:15 Asia/Shanghai），72 星 | — | A |
| 仓库自带测试 | `python3 -m unittest discover -s tests` | 同上 | 21 项通过 | 信号盈利能力 | B |

## 明确没有访问或没有采用的材料

- 没有在 TradingView 上加载 Pine 脚本。
- 没有调用 OpenAI API。
- 没有做任何回测，没有编造胜率或收益。
