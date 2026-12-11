# 来源：mash3ry 与钱包 0x6e1d…d0fa 的 96–99 美分说法

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，时间线按 since_id 2131301683418542307（上一轮 newestId）拉取，共 230 条，最早一条 2026-12-11 16:14:54 Asia/Shanghai，最晚一条 20:12:42 Asia/Shanghai，4 页取完，没有缺口。书签 98 条，与上一轮名单相同，没有新增或移除。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131302759492448727](https://x.com/mash3ry/status/2131302759492448727) | 用户已连接的 X 主页时间线，只读 | 2026-12-11 16:19 Asia/Shanghai | 91.8 万美元、2197 笔、单笔最高 18.3 万、几乎集中在 96–99 美分、机器人还在跑 | 交易风格 | A（文字）/ D（视频） |
| 帖中链接 https://polymarket.com/zh/profile/@0x6e1d5040d0ac73709b0621f620d2a60b80d2d0f | 用户名少一位，完整地址沿用既有核验的映射 | 既有核验 | 完整地址 0x6e1d5040d0ac73709b0621f620d2a60b80d2d0fa | — | A |
| [user-stats](https://data-api.polymarket.com/v2/user-stats?user=0x6e1d5040d0ac73709b0621f620d2a60b80d2d0fa) | 公开接口只读 | 2026-12-11 20 时扫描读取；快照时间 2026-06-24 08:00 Asia/Shanghai | trade_pnl 926,637.06、realized_market_pnl 712,276.68、economic_pnl 765,829.29、biggest_win 146,415.37、trades 2,189、trade_count 197,268 | 当前净值 | A |
| [v2 activity TRADE](https://data-api.polymarket.com/v2/activity?user=0x6e1d5040d0ac73709b0621f620d2a60b80d2d0fa&type=TRADE&limit=500) | 公开接口分页只读，395 页 | 2026-12-11 20 时扫描读取 | 197,271 条记录；买入价格分布；2,197 个市场；1,484 个两边都买过；最后成交 2026-06-07 02:48 Asia/Shanghai | 各价格档的利润归因 | A/B |
| [既有廉价 YES 钱包核验](../../../arbitrage/2026/batch-2026-11-20-triage/c7-cheap-yes-wallet-check.md) | 仓库文件 | 2026-11-20 | 地址映射、旧宣传口径、旧统计 | — | A |

## 明确没有访问或没有采用的材料

- 视频未逐帧观看，TikTok 原视频未访问。
- 没有按价格档重建盈亏。
- 原始成交文件保存在本机扫描目录，没有提交到仓库。
