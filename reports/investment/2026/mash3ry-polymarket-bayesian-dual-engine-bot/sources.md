# Sources

- 原帖（`@mash3ry`，2026-12-19 14:02 UTC+8）：`https://x.com/mash3ry/status/2134167488023917022`
- 原帖所附 Polymarket 主页（含返佣参数 `?via=wan`）：`https://polymarket.com/zh/@0xb55fa1296e6ec55d0ce53d93b9237389f11764d4-1777575277609?via=wan`
- Polymarket Gamma Public Profile API（2026-12-19 16:16 UTC+8 实测）：`https://gamma-api.polymarket.com/public-profile?address=0xb55fa1296e6ec55d0ce53d93b9237389f11764d4`
  - `createdAt: 2026-04-30T18:54:37.957794Z`，`takerTierName: Platinum`，`weightedVolume: 2759824.849003`
- Polymarket Data API v2 Leaderboard（2026-12-19 16:16 UTC+8 实测）：
  - `ALL`：`https://data-api.polymarket.com/v2/leaderboard?user=0xb55fa1296e6ec55d0ce53d93b9237389f11764d4&timePeriod=ALL`（`pnl: -7224.005748`，`volume: 180132770.9931302`，`rank_pnl: 3307889`，`rank_volume: 106`）
  - `MONTH`：`pnl: +51480.963431`，`volume: 21025176.654128`（`rank_pnl: 413`，`rank_volume: 45`）
  - `WEEK`：`pnl: +42788.767891`，`volume: 5440038.540119`
  - `DAY`：`pnl: +4122.369114`，`volume: 292178.134212`
- Polymarket Data API v2 Value / Positions / Activity（2026-12-19 16:16 UTC+8 实测）：
  - `https://data-api.polymarket.com/v2/value?user=0xb55fa1296e6ec55d0ce53d93b9237389f11764d4`（`value: 22382.7021`）
  - `https://data-api.polymarket.com/v2/positions?user=0xb55fa1296e6ec55d0ce53d93b9237389f11764d4&limit=200&sizeThreshold=0`
  - `https://data-api.polymarket.com/v2/activity?user=0xb55fa1296e6ec55d0ce53d93b9237389f11764d4&limit=200`

- 2026-12-24 14:37 UTC+8 新帖（`@mash3ry` 改称「高频返佣套利」）：`https://x.com/mash3ry/status/2135988112769847304` 及跟帖 `https://x.com/mash3ry/status/2135988116272128073`（附 `?via=wan`）
- Polymarket Data API v2 复测（2026-12-24 16:20 UTC+8）：
  - `ALL`：`pnl: +18470.617182`, `volume: 185001889.26955912`, `rank_pnl: 9361`, `rank_volume: 104`
  - `MONTH`：`pnl: +98620.978832`, `volume: 22396683.715383`, `rank_pnl: 225`, `rank_volume: 38`
  - `value`：`10591.3331`
- Polymarket 官方 Maker Rebates 文档核验（2026-12-24）：`https://docs.polymarket.com/programs/maker-rebates`（确认每日 pUSD 发放、30 日加权做市量 $200,000 起步、由 Taker Fee 资助）
