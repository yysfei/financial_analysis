# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 主页时间线 `since_id` `2138488316198805778`，共 266 条（2026-12-31 12:13 至 16:13 UTC+8）。
- 本报告源于时间线帖子 `2138528088187380013`，并追查至英文一手原帖 `2138391420968837209` 及 Polymarket 公开 API。

## 来源清单

| 来源 | 访问方式 | 时间（UTC+8） | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@linda6248130564 2138528088187380013](https://x.com/linda6248130564/status/2138528088187380013) | 用户已连接的 X 时间线只读接口 | 2026-12-31 14:50 | 中文转述线索（同号附 Polymarket/跟单返佣链接） | 盈利数字真实性 | D |
| [@herman_m8 2138391420968837209](https://x.com/herman_m8/status/2138391420968837209) | X 公开归档检索 | 2026-12-31 05:46 | 英文原帖策略拆解、毛利/费用/返佣自述及短链 `https://t.co/1z9kHzV3UG`（跳转含 `?via=henrikh` 返佣） | 费用与返佣细分项的独立真实性 | C |
| Polymarket Gamma API `public-search?q=contentious-dinnerdate` | 公开 HTTP GET | 2026-12-31 16:19 实测 | 确认账号 `Contentious-Dinnerdate` 对应 `proxyWallet = 0x736539924a5602b37a03a54fc12c1cc8f98964da` | 历史每一笔平仓细节 | A |
| Polymarket Data API v2（`leaderboard` / `value` / `positions`） | 公开 HTTP GET | 2026-12-31 16:20 实测 | All-time PnL `$107,316.06`、Volume `$5,353,638.17`、月/周 PnL、总持仓市值 `$79,037.11` 及前 100 笔未平仓持仓明细 | 16 个月逐月胜率与 $15.6K 最大回撤（`v2/closed-positions` 与 `v2/traded` 实测返回 404，故未核实） | A |
