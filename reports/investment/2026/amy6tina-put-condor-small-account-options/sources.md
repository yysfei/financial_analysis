# 来源与核验记录 — `@Amy6Tina` Put Condor 期权策略

## 原始 X 帖子

1. **主贴**：[@Amy6Tina（2136257788154388482）](https://x.com/Amy6Tina/status/2136257788154388482)
   - 发布时间：2026-12-25 08:28 Asia/Shanghai（UTC+8）
   - 核心内容：概括 Put Condor 四腿方向（卖-买-买-卖）、小账户定位、「不怕暴跌、怕温和下跌」、按最大亏损定仓、不持有到期与三条出场规则，并引导至付费知识星球查看执行卡片与 SPY 算例。
2. **引用原帖**：[@Amy6Tina（2134927790411837817）](https://x.com/Amy6Tina/status/2134927790411837817)
   - 发布时间：2026-12-21 16:23 Asia/Shanghai（UTC+8）
   - 核心内容：推广 YouTube 视频《账户小不是问题，这个策略能让你稳定滚雪球：91% 胜率 Put Condor 全拆解》（`https://youtu.be/a95IolU9jeQ`），简介含微信助教引流与 `sober-club.com` 链接。

## 独立核验要点（2026-12-25 12:20–12:30 UTC+8）

- **结构代数核验**：验证四腿 `-P(K4) + P(K3) + P(K2) - P(K1)`（K4 > K3 > K2 > K1）的到期损益函数，确认最大亏损区间确为 [K2, K3]，且等宽条件下 S_T <= K1 时两层损益抵消回到净权利金 +C。
- **仓库去重核验**：已检索 `reports/investment/2026/` 下既有 `@Amy6Tina` 相关报告（`amy6tina-kunge-put-only-retail`、`amy6tina-vix40-dispersion-vol-selling`、`soberoption-amy6tina-vix-crash-gamma-pin-buy-vol`），确认本 Put Condor 策略为全新主题。
- **证据缺口**：未见公开可核验实盘对账单、完整回测数据及具体 Delta/DTE/Gap/出场阈值参数。
