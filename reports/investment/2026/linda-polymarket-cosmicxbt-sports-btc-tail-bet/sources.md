# 来源与核验记录：Polymarket @cosmicxbt 案例核验

核验时间：2026-12-23 12:15–12:25 Asia/Shanghai（UTC+8）

| 来源 | 类型 | 核验时间（UTC+8） | 关键摘录 / 数据 | 可信度 |
| --- | --- | --- | --- | --- |
| https://x.com/linda6248130564/status/2135573288051188036 | X 主帖 | 2026-12-23 12:16 | 称「低仓位选手」、年初至今 100 笔入场集中在体育赛事、净利约 50 万美元、「另有 50 万枚比特币持仓」 | C/D（含明显误译与引流） |
| https://x.com/linda6248130564/status/2135573290970460669 | X 跟帖（含 `?via=k3H86f8`） | 2026-12-23 12:16 | 指向 `https://polymarket.com/zh-hant/@cosmicxbt?via=k3H86f8` | C（含返佣） |
| https://gamma-api.polymarket.com/public-search?q=cosmicxbt&search_profiles=true | Polymarket 官方接口 | 2026-12-23 12:18 | `cosmicxbt` 对应 `proxyWallet = 0x9ee49c02ae1ade698bf9e06d4ca271f236b8697b` | A |
| https://data-api.polymarket.com/v2/user-stats?user=0x9ee49c02ae1ade698bf9e06d4ca271f236b8697b | Polymarket 官方接口 | 2026-12-23 12:20 | `trades: 102`, `trade_count: 2639`, `biggest_win: 117500`, `join_date: 1768288099` (2026-01-13), `realized_market_pnl: 466267.43`, `unrealized_pnl: 114256.00`, `economic_pnl: 601631.49`, `trade_pnl: 630335.37`, `fees_paid: -49811.94`, `volume: 24375946.12` (`volume_usdc: 15426219.03`) | A |
| https://data-api.polymarket.com/v2/leaderboard?user=0x9ee49c02ae1ade698bf9e06d4ca271f236b8697b&time_period=month | Polymarket 官方接口 | 2026-12-23 12:20 | 近 30 天 `pnl: 723355.77`, `volume: 5957422.40`, `rank_pnl: 85`（对比全历史 `pnl: 466267.43`，证伪「稳步低仓位」） | A |
| https://data-api.polymarket.com/v2/positions?user=0x9ee49c02ae1ade698bf9e06d4ca271f236b8697b&limit=50 | Polymarket 官方接口 | 2026-12-23 12:21 | 唯一在仓：`Will Bitcoin dip to $40,000 by December 31, 2026?` `No` 500,000 shares，`avg_price: 0.6299`，成本 $314,994.00，现价 $0.857，现值 $428,500.00，未实现盈亏 +$113,513.80 | A |
| https://data-api.polymarket.com/v2/user-pnl?user=0x9ee49c02ae1ade698bf9e06d4ca271f236b8697b&interval=1m | Polymarket 官方接口 | 2026-12-23 12:22 | 截断前 390 点实测：2026-11-23 13:00 (-$103,972) → **2026-11-30 08:00 (-$208,677 谷底)** → 2026-12-09 18:00 (+$236,067) | A/B |
