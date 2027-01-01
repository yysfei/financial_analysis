# 来源与核验记录

- **归档时间**：2027-01-01（北京时间 UTC+8）

1. **X 原帖与返佣回复（A）**
   - 主帖：`@linda6248130564`（`https://x.com/linda6248130564/status/2138855415828156472`），2027-01-01 12:30 UTC+8
   - 公开记录回复：`https://x.com/linda6248130564/status/2138855418294345782`，指向 `https://polymarket.com/zh/@antsaslyku?via=k3H86f8`
   - 返佣回复：`https://x.com/linda6248130564/status/2138855420802498698`，含 Polymarket / Perps / KreoPolyBot 返佣链接与 VPN 注册建议

2. **Polymarket 公开只读 API（A，2027-01-01 16:15–16:18 UTC+8 实测）**
   - 身份检索：`https://gamma-api.polymarket.com/public-search?q=antsaslyku&search_profiles=true` -> 确认 `antsaslyku`（`Periodic-Scrap`）代理钱包为 `0x3c58ef422754ff22c7e806336feba0064d8b776b`
   - 活跃持仓估值：`https://data-api.polymarket.com/v2/value?user=0x3c58ef422754ff22c7e806336feba0064d8b776b` -> `$0`
   - 历史日度 PnL 曲线：`https://data-api.polymarket.com/v2/user-pnl?user=0x3c58ef422754ff22c7e806336feba0064d8b776b&interval=all&fidelity=1d` -> 252 点（2026-04-25 至 2027-01-01，`trade_pnl = $335,631.73`，`fees = -$235,841.51`，`fees_paid = -$226,190.18`，`realized_market_pnl = $109,674.12`，`position_pnl = $109,441.54`，`wallet_income = $62,161.55`，`economic_pnl = $171,603.09`，`volume_usdc = $8,632,152.46`，`trade_count = 1,066,446`）
   - 最近成交记录：`https://data-api.polymarket.com/v2/activity?user=0x3c58ef422754ff22c7e806336feba0064d8b776b&type=TRADE&limit=50` -> 最新一笔成交为 2026-12-07T14:24:05Z（2026-12-07 22:24:05 UTC+8）。
