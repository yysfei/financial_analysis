# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 主页时间线 `since_id` `2138488316198805778`，共 266 条（4 页完整拉取），覆盖 2026-12-31 12:13 至 16:13（UTC+8）。
- 书签 97 条，相对上次记录新增 6 条。本报告来自主页时间线帖子 `2138510091884392923`。

## 来源清单

| 来源 | 访问方式 | 时间（UTC+8） | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@Vincent42_biu 2138510091884392923](https://x.com/Vincent42_biu/status/2138510091884392923) | 用户已连接的 X 时间线只读接口 | 2026-12-31 13:38 | 中文解读与核心论点线索 | 论文原始数字本身 | C |
| [arXiv:2612.40535 — How Fair Can Auto-Deleveraging Be Without Increasing Risk?](https://arxiv.org/html/2612.40535) | 公开 HTTP GET 读取原文 HTML | 2026-12-31 16:17 抓取 | 2025-10-10 Hyperliquid 18 个市场 39,482 笔空单、52.33 亿美元名义、5.44 亿美元平仓、基尼 0.83、12,583/22 部分平仓、逐仓 53.7% vs 全仓 10.2%、同杠杆分档 37.2pp（50 档 38.9–41.7pp）、超额风险 $39.3M vs $18.0M、凸优化基尼 0.02/0.03/0.16 及描述性审计声明 | Hyperliquid 内部未公开的闭源引擎细节；其他交易所的同等比例 | A |
| [Hyperliquid Docs — Auto-deleveraging](https://hyperliquid.gitbook.io/Hyperliquid-docs/trading/auto-deleveraging) | 公开网页读取 | 2026-12-31 16:17 抓取 | 官方 ADL 排序公式 `(mark_price / entry_price) * (notional_position / account_value)` 与无仓位用户不分摊损失不变量 | 2025-10-10 当天是否存在未文档化的临时参数调整 | A |
