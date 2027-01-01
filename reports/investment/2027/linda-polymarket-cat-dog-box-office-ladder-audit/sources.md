# 来源与核验记录

- **归档时间**：2027-01-01（北京时间 UTC+8）

1. **X 原帖与返佣回复（A）**
   - 主帖：`@linda6248130564`（`https://x.com/linda6248130564/status/2138881267060146299`），2027-01-01 14:13 UTC+8
   - 主页链接回复：`https://x.com/linda6248130564/status/2138881270692405625`，含返佣链接 `https://polymarket.com/zh-hant/@cat-dog?via=k3H86f8`

2. **Polymarket 公开只读 API（A，2027-01-01 16:15–16:20 UTC+8 实测）**
   - 身份检索：`https://gamma-api.polymarket.com/public-search?q=cat-dog&search_profiles=true&limit_per_type=20&events_status=active` -> 确认 `cat-dog`（`Starry-Boudoir`）代理钱包为 `0x7056f248c5098cce2fb0a062cdd2ab0f8318c95c`
   - 活跃持仓估值：`https://data-api.polymarket.com/v2/value?user=0x7056f248c5098cce2fb0a062cdd2ab0f8318c95c` -> `$16,830.2975`
   - 历史日度 PnL 曲线：`https://data-api.polymarket.com/v2/user-pnl?user=0x7056f248c5098cce2fb0a062cdd2ab0f8318c95c&interval=all&fidelity=1d` -> 201 点（2026-06-16 至 2027-01-01，`economic_pnl = +$129,211.59`，`trade_pnl = +$131,947.21`，`fees = -$3,741.35`，`volume_usdc = $894,185.09`，`trade_count = 3,375`）
   - 活跃持仓与最近 100 条活动：`/v2/positions` 与 `/v2/activity` -> 核实 8 个未平仓电影/奥斯卡持仓及 2026-12-29 19:50:13–19:52:22 UTC 129 秒三笔第三周末阶梯成交与次日加减仓明细。
