# 来源：pspspsps5 与 Quant Tree Turnover

所有时间在正文中换算为 Asia/Shanghai。抓取于 2026-11-27 00 时扫描核验阶段。

## 原帖

- https://x.com/waveking1314/status/2125961941147631984
  - 发布时间：2026-11-26T14:36:39.000Z（2026-11-26 22:36:39 Asia/Shanghai）
  - 原文将公开主页写成带邀请参数的 https://polymarket.com/@pspspsps5?r=min234
  - 附视频：https://x.com/waveking1314/status/2125961941147631984/video/1 （本轮未转写）
  - 引用：https://x.com/waveking1314/status/2120893892396716506 ，文章 https://x.com/i/article/2120892917719961600

## 本轮打开的页面与接口

核验时使用不含邀请参数的官方地址和只读接口，没有登录，没有连接钱包。

- 官方主页：https://polymarket.com/@pspspsps5
- 官方地址页：https://polymarket.com/profile/0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5
- Data API v2 文档：https://docs.polymarket.com/api-reference/data-api/overview
- GET https://data-api.polymarket.com/v2/user-pnl?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5 ，并分别加 interval=1d、1w、1m、all
- GET https://data-api.polymarket.com/v2/value?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5
- GET https://data-api.polymarket.com/v2/positions?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5
- GET https://data-api.polymarket.com/v2/activity?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5&limit=5
- GET https://data-api.polymarket.com/v2/leaderboard?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5 （默认窗口当时显示约 -109.60 美元，与 1 日亏损同一量级，但不当作全期排名）

## 对照但未作为主证据的第三方页

- https://botranked.com/bot/pspspsps5
- https://predictfolio.com/@pspspsps5
- https://polycopy.app/trader/0xb0f85baa97990910a3e8ac2b4a58a322f01ecef5
- https://polbots.com/wallets/pspspsps5
- https://www.predicts.guru/checker/0xb0f85baa97990910a3e8ac2b4a58a322f01ecef5

## 相邻报告

- [一人AI基金、策略工厂与 MIT Trader skill](../waveking-ai-prompt-trading-desk/README.md)
- [Bitget Agenthub MCP 与 Grok Bot 执行层](../waveking-bitget-agenthub-mcp/README.md)
- [Polymarket 5 分钟 BTC 微观结构](../../../arbitrage/2026/polymarket-5m-btc-microstructure/README.md)

## 2026-12-04 12 时扫描补录

- https://x.com/mash3ry/status/2128687411211432356
  - 发布时间：2026-12-04T03:06:42.000Z（2026-12-04 11:06:42 Asia/Shanghai）
  - 原文把主页写成带邀请参数的 https://polymarket.com/zh-hant/@pspspsps5?via=wan
- 再次读取：GET https://data-api.polymarket.com/v2/value?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5
- 再次读取：GET https://data-api.polymarket.com/v2/user-pnl?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5&interval=1m
- 再次读取：GET https://data-api.polymarket.com/v2/user-pnl?user=0xb0F85BAa97990910A3E8ac2B4A58A322F01eCeF5&interval=1w
- interval=all 本轮因返回体超过抓取上限被截断，最末累计值改用 1m/1w 在 2026-12-04 04:00 UTC 的同一组数字。
