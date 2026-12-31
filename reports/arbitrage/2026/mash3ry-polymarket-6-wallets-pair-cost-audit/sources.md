# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 主页时间线 `since_id` `2138549164955021643`，共 233 条（2026-12-31 16:15 至 20:13 UTC+8）。
- 本报告源于时间线帖子 `2138565800118419662`，并解析全部 6 条 `t.co` 短链后通过 Polymarket 官方公开 API 逐一核验。

## 来源清单

| 来源 | 访问方式 | 时间（UTC+8） | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2138565800118419662](https://x.com/mash3ry/status/2138565800118419662) | 用户已连接 X 时间线只读接口 | 2026-12-31 17:19 | 原帖宣称的 6 账号名单、「月赚 60 万+」说法及 6 条短链（跳转后均带 `?via=wan` 返佣） | 实际月度盈利、当前活跃状态及策略无风险性 | D |
| Polymarket Gamma API `public-search?search_profiles=true` | 公开 HTTP GET | 2026-12-31 20:18 实测 | 6 个主页用户名对应的 `proxyWallet` 地址映射 | 历史盈利或活跃状态 | A |
| Polymarket Data API v2（`v2/leaderboard` ALL/MONTH/WEEK、`v2/value`、`v2/positions`、`v2/activity`） | 公开 HTTP GET | 2026-12-31 20:18–20:20 实测 | 6 账号全历史 PnL/成交额、近 30 天与近 7 天 PnL、当前持仓市值、最近链上活动时间及 `Sharky6999` 实盘持仓明细 | 未公开的逐笔历史总成交次数与胜率百分比 | A |
