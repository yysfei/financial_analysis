# 资料来源与核验记录：Sober 第 42 期 BTC 双日历价差（Double Calendar）

所有核验均于 **2026-12-23 08:11–08:20（北京时间 UTC+8）** 完成，所有外链与社媒帖文均作为不可信数据处理，未执行任何下单、点赞、回复或私信操作。

## 1. 一手社媒来源
- **原帖（X 长文）**：[`@soberoption` — 第42期 | Double Calendar（双日历价差）：我付了 $3,808，买的是三十八天](https://x.com/soberoption/status/2135181818710380708)
  - 发布时间：2026-12-22 09:13 UTC+8（`2026-12-22T01:13:09Z`）
  - 公开互动（抓取时）：`1,087` 浏览、`10` 赞、`5` 书签、`1` 引用、`1` 回复
  - 利益冲突记录：文末附带 Coinbase 联盟链接 `https://www.coinbase.com/affiliate/sober`
- **转发引用帖**：[`@Amy6Tina` 引用推介帖](https://x.com/Amy6Tina/status/2135513526425031141)
  - 发布时间：2026-12-23 07:11 UTC+8（`2026-12-22T23:11:00Z`）

## 2. 独立市场数据与 API 核验（Deribit Public API v2）
- **BTC 现货指数**：`GET https://www.deribit.com/api/v2/public/get_index_price?index_name=btc_usd`
  - 核验时间：2026-12-23 ~08:14 UTC+8；实测 `index_price = $47,823.90`
- **四腿合约实时盘口与 IV**：`GET https://www.deribit.com/api/v2/public/get_book_summary_by_instrument?instrument_name=<INSTRUMENT>`
  - `BTC-29JAN27-42000-P`：期货 `$47,970.4`，Mark `$1,726.3`，Bid/Ask `$1,703.0 / $1,750.9`（点差 `$48.0`），Mark IV `70.43%`，OI `4,325.9`，24h Vol `441.3`
  - `BTC-29JAN27-48000-C`：期货 `$47,970.4`，Mark `$3,843.6`，Bid/Ask `$3,813.6 / $3,861.6`（点差 `$48.0`），Mark IV `63.13%`，OI `747.1`，24h Vol `546.2`
  - `BTC-26MAR27-42000-P`：期货 `$48,207.7`，Mark `$3,386.2`，Bid/Ask `$3,350.4 / $3,422.7`（点差 `$72.3`），Mark IV `66.18%`，OI `363.5`，24h Vol `47.4`
  - `BTC-26MAR27-48000-C`：期货 `$48,206.3`，Mark `$6,055.5`，Bid/Ask `$6,025.8 / $6,098.1`（点差 `$72.3`），Mark IV `61.58%`，OI `2,266.0`，24h Vol `954.9`
- **DVOL 过去 1 年日线历史**：`GET https://www.deribit.com/api/v2/public/get_volatility_index_data?currency=BTC&resolution=1D`（覆盖 366 天至 2026-12-23）
  - 2026-12-04：开 `74.11` / 高 `139.31` / 低 `73.89` / 收 `132.15`
  - 2026-12-22：开 `65.72` / 高 `67.40` / 低 `63.50` / 收 `66.75`
  - 2026-12-23 最新收盘值：`67.09`
  - 1 年区间 `33.59–132.15`；`65.6` 高于 `94.3%` 的日收盘（仅 `5.7%` 高于它）

## 3. 仓库内相关历史报告（去重与延续对照）
- [Sober 第 39 期「斜向价差」：净付 124 美元，风险在上涨一侧](../soberoption-diagonal-btc-call-spread/README.md)
- [Sober 第 40 期对手方风险](../soberoption-counterparty-risk-crypto-options/README.md)
- [周五 VIX 盘中触及 40 与日历价差](../sober-vix40-structural-calendar/README.md)
