# Sources

## 1. X 原帖与溯源链（时间均已换算为 Asia/Shanghai，UTC+8）

1. **触发本轮扫描的主帖**：[@chenke20266](https://x.com/chenke20266/status/2134776356378710130)
   - 发布时间：2026-12-21 06:22 UTC+8（2026-12-20T22:22Z）
   - 正文：「没有一劳永逸的 今天能正数 也许明天就不行了 自己可以按文章步骤操作下」
   - 关联内容：引用自身 X Article `2133552846402687159`，并附带 @rikittan 视频 `https://x.com/rikittan/status/2134657655582961970/video/1`（本轮未下载观看视频本体，已直接核验原帖正文与引用链）。
2. **引用长文（只读风控扫描工作流）**：[@chenke20266《AI 不替你下单，它替你管住那4秒》](https://x.com/chenke20266/status/2133552846402687159)
   - 发布时间：2026-12-17 21:20 UTC+8（2026-12-17T13:20:12Z）
   - 内容：改写自高浏览原帖的 Solana meme / pump.fun 四层 AI 辅助风控与只读 Helius RPC 扫描器完整提示词与流程（TRADING DESK 规则、60 秒尸检、毕业抛压计算、叙事扫描、15 秒轮询脚本、周度 CSV 复盘与 Tilt 提示词）。
3. **附带视频源帖（高杠杆永续宣传）**：[@rikittan](https://x.com/rikittan/status/2134657655582961970)
   - 发布时间：2026-12-20 22:30 UTC+8（2026-12-20T14:30:19Z）
   - 内容：宣称用 Claude Fable 5.2 一夜在 "pump fun perps" 从 $100 做到 $1,940（19.4x，25 笔 22 胜 3 负，10x–40x 杠杆，含 `pump.fun` 邀请码 `RIKITAN`），并引用 `2120258414542573669`。
4. **视频源帖所引用的长文**：[@ludoonchart《How to build a self-improving trading terminal with Claude Fable 5.2》](https://x.com/ludoonchart/status/2120258414542573669)
   - 发布时间：2026-11-11 04:52 UTC+8（2026-11-10T20:52:53Z）
   - 内容：基于 Claude Code、DSPy 提示词优化、风控闸门（Risk Gate）与锁定测试集的 7 个开源仓库纸面交易终端构建教程，与 pump.fun perps 实盘无直接对应。

## 2. 第三方公开数据与官方文档核验

5. **Hidden Hand Research — pump.fun 毕业率链上统计**：[How many pump.fun coins graduate? About 1 in 67](https://hiddenhand.trade/research/pump-fun-graduation-rate)
   - 统计口径：2026-12-07 测算，覆盖 2026-11-06 至 2026-12-05 共 1,223,306 个新币；真实交易 24 小时内毕业至 PumpSwap 比例 1.49%（1/67），日均发币 40,777 个，中位毕业耗时 4 分钟，另有 3,973 个（占全部毕业的 18%）为 2 秒内单包瞬间迁移。
6. **pump.fun Perps 前端与标的核验**：
   - [Perps | Pump](https://pump.fun/perps)
   - [NVDA perps | Pump](https://pump.fun/perps/io%3ANVDA)（确认路由至 Hyperliquid 逐仓永续，支持 NVDA、SILVER、CL、BRENTOIL 等跨资产合约）
7. **pump.fun 官方费率文档**：[Pump.fun fees | Pump](https://pump.fun/docs/fees)
   - 核验 Perpetuals Feature 通过默认 Pump Bridge 划转时按开/加/平仓**名义价值 0.05%** 计收 Perps Fee（受邀请码影响）。
8. **Helius RPC 速率限制文档**：[Helius Rate Limits - Helius Docs](https://www.helius.dev/docs/billing/rate-limits)
   - 核验 Free 档 RPC 为 10 req/s（DAS 2 req/s），Developer 为 50 req/s，Business 为 200 req/s。

## 3. 仓库历史去重核对

- 核对 `yysfei/financial_analysis` 本地 `latest-reports` 分支（commit `2a3560d`）与 `reports/` 目录：
  - 相关历史记录：[Grok Bot 做 pump.fun 扫描终端（2026-11-29）](../chenke-grokbot-pumpfun-terminal/README.md)（曾记录 @chenke20266 纸面盘未跑正）；
  - [OKX 官方三大开源 AI 交易与 Agent 技能库核验（2026-12-21）](../chenke-okx-official-ai-trading-agent-skills/README.md)；
  - 本次所涉长文 `2133552846402687159` 与 `2134657655582961970` 此前均未归档，故新建独立报告。
