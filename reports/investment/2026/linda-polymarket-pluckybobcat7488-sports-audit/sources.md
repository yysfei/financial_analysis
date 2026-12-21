# 来源与核验记录：Polymarket pluckybobcat7488 链上实证核验

| 来源 | 类型 | 链接 / 接口 | 核验结果 |
| --- | --- | --- | --- |
| @linda6248130564 主帖 | 来源 X 帖 | https://x.com/linda6248130564/status/2134984630071927183 | 2026-12-21 20:09 Asia/Shanghai，宣称 10¢ 买热门球队、不到一周赚 $65K、757 笔 |
| @linda6248130564 钱包回复 | 来源 X 帖（含返佣） | https://x.com/linda6248130564/status/2134984632508801038 | 指向 `@pluckybobcat7488`，带返佣参数 `?via=k3H86f8` |
| Gamma Public Search API | 官方公开 API | `https://gamma-api.polymarket.com/public-search?q=pluckybobcat7488&search_profiles=true` | 解析出唯一 Proxy Wallet：`0xc78ef957a12f8f4aa1d055c782bee5a4d9ead6ff` |
| Data API v2 Leaderboard | 官方公开 API | `https://data-api.polymarket.com/v2/leaderboard?timePeriod=ALL|WEEK|MONTH&user=0xc78ef957...` | ALL: +$172,655 / $3.22M vol；WEEK: +$157,472；MONTH: +$87,786 |
| Data API v2 User PnL | 官方公开 API | `https://data-api.polymarket.com/v2/user-pnl?user=0xc78ef957...&interval=all` | 285 个数据点（12-10 00:00 至 12-21 20:00 UTC+8）：realized +$172,655、unrealized -$87,430、economic_pnl +$86,177、trade_count 2,195、fees -$2,557、maxDd -$46,628 |
| Data API v2 Positions & Activity | 官方公开 API | `https://data-api.polymarket.com/v2/positions` 与 `/v2/activity?limit=200` | 100 条在途仓位、200 条最新活动（114 BUY 中 0 笔 ≤20¢，中位价 0.490，均值 0.501），直接证伪“10¢ 抄底”说法 |
