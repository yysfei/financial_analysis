# 参考来源与一手核验记录（Hyperliquid HIP-3 周末原油永续合约）

## 1. X 原帖
- `@Vincent42_biu`（2027-01-02 13:45 UTC+8）：https://x.com/Vincent42_biu/status/2139236736677171566

## 2. 一手协议文档与实时 API 核验（2027-01-02 16:15 UTC+8）
- trade[XYZ] 官方预言机机制文档（确认外部休市时 30 分钟连续时间 EWMA、1,000 USDC 冲击价、$c=0.1$ 截断及外部重开切回机制）：https://docs.trade.xyz/protocol/mechanics/oracle-price.md
- trade[XYZ] 官方资金费率文档（确认每整点 UTC 结算 USDC，含外部休市时段，无协议抽成）：https://docs.trade.xyz/protocol/mechanics/funding.md
- Hyperliquid 公开 Info API（`POST https://api.hyperliquid.xyz/info`，`{"type":"metaAndAssetCtxs","dex":"xyz"}`，2027-01-02 ~16:15 UTC+8 实时快照）：
  - `xyz:CL`：`oraclePx=87.873`, `markPx=88.042`, `prevDayPx=80.718` (+9.07%), `dayNtlVlm=$281,058,929`, `openInterest=2,066,119.242` (~$181.9M), `funding=0.0001033509`/h (~+90.54% 年化), `premium=0.001952`, `maxLeverage=20`
  - `xyz:BRENTOIL`：`oraclePx=96.92`, `markPx=97.07`, `prevDayPx=90.117` (+7.72%), `dayNtlVlm=$213,207,514`, `openInterest=2,148,271.96` (~$208.5M), `funding=0.0001255742`/h (~+110.00% 年化), `premium=0.001479`, `maxLeverage=20`

## 3. 第三方链上实证研究
- Allium Research（Alex Nin，2026-12-28）《Hyperliquid Oil: 24/7 Perps That Mostly Keep Exchange Hours》（证实 2026-11-09 至 12-08 合计成交 $5.343B、14,822 独立地址、周末占 26.7% 时长仅 6.1% 成交量、工作日小时成交为周末 5.6 倍，以及 11-09 周一重开占全月 41% 爆仓额）：https://www.allium.so/blog/hyperliquid-oil/
- Dune Research 相关查询入口（确认查询存在；原帖所引 20/20、74% 跳空方差、14x 执行成本数据本次未直接复跑 SQL，按二手引用标注）：
  - WTI perpetual weekend move against the futures reopen：https://dune.com/queries/8575101
  - Crude perp weekend moves since January 2026 (DST-corrected)：https://dune.com/queries/8476691