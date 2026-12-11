# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-11 08:20 Asia/Shanghai（newestId 2131181241890390385）。
- 本轮时间线覆盖 2026-12-11 08:16 至 12:15 Asia/Shanghai，取回 229 条，没有缺口。
- 去重：仓库 main、latest-reports 没有 CoinTrick 或钱包 0x731a241767938bb23d1b2fac4c9cd2f3cea9033f 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131220798560161891](https://x.com/mash3ry/status/2131220798560161891) | 用户已连接的 X 主页时间线只读接口 | 2026-12-11 10:53 Asia/Shanghai | 「不足 1 美分」「1500 美元…17.5 万美元」「2025 年 8 月」「32.8 万美元」「胜率…95%」；三笔 ETH 举例；长文实体中的链接 https://polymarket.com/zh/@cointrick?via=wan | 策略描述 | A（原文）/ C（打法） |
| gamma-api public-search（q=cointrick） | HTTP GET | 2026-12-11 12 时 | CoinTrick → 0x731a241767938bb23d1b2fac4c9cd2f3cea9033f | — | A |
| Data API v2 user-stats | HTTP GET | 统计观察时间 2026-12-11 12:00 Asia/Shanghai | 加入 2025-08-31 21:28；市场 22,172；trade_pnl 330,211.53；realized_market_pnl 325,025.55；fees −8,504.23；fees_refunded 3,367.55；economic_pnl 329,104.08；biggest_win 75,314.60；volume_usdc 64,873,799 | 不证明打法 | A |
| Data API v2 trades（19,015 笔） | HTTP GET，游标翻页 | 2026-12-11 12 时 | 买入 18,690 笔约 11,711,880 美元；卖出 325 笔约 891,225 美元；买入价分档 | 不证明每笔动机 | A/B |
| Data API v2 positions status=CLOSED（15,000 条，达到翻页上限） | HTTP GET | 同上 | 三笔 ETH 10 月 22 日低价命中；返回记录全部为正 | 不是完整亏损记录 | A/B |

## 明确没有访问或没有采用的材料

- 帖子配图，未查看。
- 已平仓接口未返回的亏损仓位。
- 未编造胜率、收益率或回测。
