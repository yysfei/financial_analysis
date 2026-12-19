# 来源与核验记录

1. **原帖**：`@mash3ry`（2026-12-19 16:26 UTC+8）— `https://x.com/mash3ry/status/2134203645969244247`
   - 原帖所附链接：`https://polymarket.com/zh-hant/@0xc9bfc7986767173b4f1c3fc9b2c6b255f?via=wan`（含返佣参数 `?via=wan`）
2. **Polymarket Gamma API 账户反查（2026-12-19 20:15 UTC+8）**：
   - `https://gamma-api.polymarket.com/public-search?q=0xc9bfc7986767173b4f1c3fc9b2c6b255f&search_profiles=true` → 确认 `proxyWallet` 为 `0xc9bfc7986767173b4f1c3fc9b2c6b255fc7381c0`，别名 `Stiff-Desktop`。
   - `https://gamma-api.polymarket.com/public-profile?address=0xc9bfc7986767173b4f1c3fc9b2c6b255fc7381c0` → 确认 `createdAt: 2026-05-29T12:20:00.165613Z`（2026-05-29 20:20 UTC+8），`takerTier: 4 (Platinum)`。
3. **Polymarket Data API v2 独立核验（2026-12-19 20:16 UTC+8）**：
   - `https://data-api.polymarket.com/v2/leaderboard?user=0xc9bfc7986767173b4f1c3fc9b2c6b255fc7381c0&timePeriod={DAY,WEEK,MONTH,ALL}`
     - `DAY`: `pnl=-34044.21`, `volume=278618.63`, `rank_pnl=289979`, `rank_volume=58`
     - `WEEK`: `pnl=-191579.07`, `volume=2611951.37`, `rank_pnl=485954`, `rank_volume=88`
     - `MONTH`: `pnl=-226145.40`, `volume=10837363.97`, `rank_pnl=616411`, `rank_volume=89`
     - `ALL`: `pnl=256429.43`, `volume=18952138.16`, `rank_pnl=880`, `rank_volume=1615`
   - `https://data-api.polymarket.com/v2/positions?user=0xc9bfc7986767173b4f1c3fc9b2c6b255fc7381c0&limit=100` → 返回 12 个未平仓 CS2 头寸，总建仓成本 `$114,162.43`，`entry_fees_usdc=$2,804.41`（2.46%），当前估值 `$92,983.84`，净未实现盈亏 `-$23,983.00`。
   - `https://data-api.polymarket.com/v2/activity?user=0xc9bfc7986767173b4f1c3fc9b2c6b255fc7381c0&limit=100` → 覆盖 `2026-12-19 14:15–19:37 UTC+8`，94 笔 TRADE + 6 笔 REDEEM，全部为 CS2 盘口。
