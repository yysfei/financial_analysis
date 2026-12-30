# 来源与核验记录

- 原帖（用户书签收录）：[@zhanx888 (2138208220132810807)](https://x.com/zhanx888/status/2138208220132810807)，发布于 2026-12-30 17:39（Asia/Shanghai）。
- 一手 GitHub API 与源码核验（核验时间：2026-12-31 04:20 Asia/Shanghai）：
  1. [anthropics/financial-services](https://github.com/anthropics/financial-services)：42,398 Stars，Apache-2.0，最近推送 2026-11-30T17:11:37Z；代码检索确认共 112 个 `SKILL.md`（含跨插件重复打包）；实读 `README.md`、`plugins/vertical-plugins/financial-analysis/skills/dcf-model/SKILL.md`、`plugins/vertical-plugins/equity-research/skills/earnings-analysis/SKILL.md`。
  2. [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant)：15,418 Stars，Apache-2.0，最近推送 2026-12-30T01:17:44Z；实读 `README.md`（明确要求高盛机构客户 Marquee `client_id/client_secret`）、`.claude/skills/README.md`、`gs_quant/skills/README.md`（标注 Experimental，目前仅含 `gs-quant-overview/`）。
  3. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)：44,979 Stars，MIT，最近推送 2026-12-30T19:30:54Z；实读 `README.md`（技术报告 `arXiv:2611.24845`，含 452+ Alpha Zoo 因子与 Shadow Account/PIT 模块）。
  4. [dgunning/edgartools](https://github.com/dgunning/edgartools)：3,139 Stars，MIT，最近推送 2026-12-30T01:00:44Z；实读 `README.md`（免 Key，需 `set_identity` 邮箱头，受 SEC 10 req/s 公平访问限流）。
  5. [akfamily/akshare](https://github.com/akfamily/akshare)：24,027 Stars，MIT，最近推送 2026-12-30T05:44:09Z（原帖称 2.8 万星）。
- 仓库内交叉引用与去重：
  - 检索本仓库历史报告，仅 [5 个高星开源量化与 AI 交易底座评估](../chenke-top5-opensource-quant-ai-trading-engines/README.md) 曾覆盖 `Vibe-Trading`，其余 4 个仓库（`anthropics/financial-services`、`gs-quant`、`edgartools`、`akshare`）及本组合均为首次归档。
