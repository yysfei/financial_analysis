# 来源与核验记录：Polymarket 四个公开钱包 API v2 实证核验与无钱包 Bot 宣称审计

- **原帖列表（2026-12-21 Asia/Shanghai）**：
  - `occasionalAwareness`（@mash3ry）：https://x.com/mash3ry/status/2134822142965665892 与钱包评论 https://x.com/mash3ry/status/2134822148393021655
  - `Kapii` / `0xb747`（@linda6248130564）：https://x.com/linda6248130564/status/2134828972940898451 与钱包评论 https://x.com/linda6248130564/status/2134828975218470950
  - `0x65f7` 天气（@linda6248130564）：https://x.com/linda6248130564/status/2134818939104600120 与钱包评论 https://x.com/linda6248130564/status/2134818941600166360
  - `pressff` 网球（@linda6248130564）：https://x.com/linda6248130564/status/2134833615561486371 与主页评论 https://x.com/linda6248130564/status/2134833617805431274
  - 5m/15m 高频薄利 Bot（无钱包，@linda6248130564）：https://x.com/linda6248130564/status/2134854493418496262
  - Grok + Astra 双 AI 7 天 400%（无钱包，@linda6248130564）：https://x.com/linda6248130564/status/2134843157552783745
- **Polymarket 公开 API 实时核验（2026-12-21 12:20 Asia/Shanghai）**：
  - `https://data-api.polymarket.com/v2/leaderboard?timePeriod=all&user=0x8a4c788f043023b8b28a762216d037e9f148532b` → `pnl: 1249225.67`, `volume: 110272699.34`, `rank_pnl: 151`, `rank_volume: 193`
  - `https://data-api.polymarket.com/v2/leaderboard?timePeriod=all&user=0xb74711992caf6d04fa55eecc46b8efc95311b050` → `pnl: 993036.42`, `volume: 31563746.98`, `rank_pnl: 198`, `rank_volume: 949`
  - `https://data-api.polymarket.com/v2/leaderboard?timePeriod=all&user=0x65f7226a82e093e5115e47ec2f4f7e733cd28b98` → `pnl: 156173.38`, `volume: 2554258.63`, `rank_pnl: 1398`, `rank_volume: 10027`
  - `https://data-api.polymarket.com/v2/leaderboard?timePeriod=all&user=0xadc1df72951c02bc37da9d8d27d4f2f3c782c19b` → `pnl: 25355.82`, `volume: 2184247.70`, `rank_pnl: 7120`, `rank_volume: 11575`

## 2026-12-24 20:20 UTC+8 更新来源
- 原帖（`@linda6248130564`，2026-12-24 18:51 UTC+8）：`https://x.com/linda6248130564/status/2136052039738429656` 与返佣跟帖 `2136052042800226494`（`?via=k3H86f8`）
- Polymarket Data API v2（2026-12-24 20:15 UTC+8 实测，`0x8a4c788f043023b8b28a762216d037e9f148532b`）：`ALL pnl: 1259420.593502`, `volume: 110688215.665045`; `MONTH pnl: 178749.467160`, `volume: 5948681.813650`; `value: 464443.0971`；近期 `activity` 检出多笔 Ornn B200/B300 `No` 合约成交。
