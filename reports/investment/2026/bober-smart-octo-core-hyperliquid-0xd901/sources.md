# 来源记录：Bober_smart OCTO CORE 与 Hyperliquid 0xd9012a0c 核验

- 扫描与核验时间：2026-12-19 04:13–04:20 Asia/Shanghai（UTC+8）
- 原帖（A）：
  - [@Bober_smart 2134008408760095146](https://x.com/Bober_smart/status/2134008408760095146)（2026-12-19 03:30 Asia/Shanghai，宣称 OCTO CORE $94 → $5,180.40 及 Hyperliquid 地址 `0xd9012a0c82242b04ee09e45e98b24903f982d975`）
  - [@Bober_smart 2091901718061531571](https://x.com/Bober_smart/status/2091901718061531571)（2026-08-24 22:53 Asia/Shanghai，被引用的历史长文链接 `http://x.com/i/article/2091896419699347456`）
- 官方链上 API 核验（B，2026-12-19 04:15 Asia/Shanghai 实测）：
  - Hyperliquid Info API `https://api.hyperliquid.xyz/info` 查询地址 `0xd9012a0c82242b04ee09e45e98b24903f982d975`：
    - `clearinghouseState`（主永续）：accountValue `$914,980.79`，仅 1 仓 BTC 空单 `-213.66098 BTC`（entryPx `46478.2`，名义 `$9,750,397.46`，20x cross，unrealizedPnl `+$180,181.96`）
    - `clearinghouseState`（`dex: "xyz"` HIP-3 永续）：accountValue `$274,609.62`，5 仓空单（`xyz:XYZ100` -$30,054.58、`xyz:SP500` -$25,325.91、`xyz:AAPL` +$7,401.14、`xyz:ANT` -$2,492.22、`xyz:COST` +$4,042.76）
    - `spotClearinghouseState`：USDC 余额 `3,942,633.01`（hold `1,260,390.56`）
    - `portfolio`：`day` = `-$45,814.13`，`perpDay` = `-$45,940.34`，`week` = `+$154,053.02`，`month` = `+$1,399,497.84`，`allTime` = `+$7,373,131.78`，`perpAllTime` = `-$1,601,143.20`
    - `userFills`（最近 2,000 笔，2026-12-18 02:11 至 2026-12-19 04:03 UTC+8）：`closedPnl` 合计 `-$15,812.04`，SUI 成交 0 笔
- 未取得数据（D）：
  - 作者自称的 `$94 → $5,180.40` 账户地址、交易所对账单、OCTO CORE 源码及完整日志。
