# 来源：mash3ry 所称 aswfadq1555「YES+NO 总价不足 1 美元」套利

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-12 12:09 Asia/Shanghai（newestId 2131602433910657462）。
- 本轮时间线按 since_id 2131602433910657462 拉取，共 240 条，4 页（97+97+46+0）取完，最早一条 2026-12-12 12:10，最晚一条 16:14 Asia/Shanghai，没有缺口。
- 书签 98 条，没有新增或移除。
- 去重：仓库 latest-reports 本地分支没有 aswfadq1555 或 0x7e5d2991c2647de2348287e2f499329fc6a6c3 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@mash3ry 2131648503659274261](https://x.com/mash3ry/status/2131648503659274261) | 用户已连接的 X 主页时间线，只读 | 2026-12-12 15:13 Asia/Shanghai | 「几百美元」「32 万美元」「两边的买入价加起来不足 1 美元」「交易返佣」「两边同时吃进」「近乎零成本」；主页链接 https://polymarket.com/zh-hant/@aswfadq1555?via=wan | 实际成交方式、初始本金 | A（文字）/ C（打法描述） |
| Gamma API public-search（q=aswfadq1555） | HTTP GET | 2026-12-12 16 时扫描 | 用户名对应代理钱包 0x7e5d2991c2647de2348287e2f499329fc6a6c3 | — | A |
| Data API v2 user-stats | HTTP GET | 统计时间 2026-12-12 16:00 Asia/Shanghai | trade_pnl、realized_market_pnl、wallet_income 及各返佣分项、fees、economic_pnl、volume_usdc、trade_count、join_date | 各字段定义原文 | A |
| Data API v2 user-pnl（interval=all，fidelity=1d，246 点） | HTTP GET | 2026-12-12 16 时扫描 | 2026-04-12 首点、月初快照、最大回撤 | 资金流水 | A/B |
| Data API v2 positions?status=closed&sortBy=TIMESTAMP（67,794 条，452 页取完） | HTTP GET，游标分页 | 2026-12-12 16 时扫描 | 每个结果的 total_size、avg_price、total_pnl、first_entry_at、slug | 逐笔成交顺序 | A/B |
| Data API v2 positions 默认（可赎回 2,488 条，另 1 条 OPEN） | HTTP GET，游标分页取完 | 同上 | 尚未赎回的持仓 | — | A/B |
| Data API v2 activity（最近 20,000 条） | HTTP GET，游标分页 | 同上 | 2026-12-09 01:24 至 12-12 16:20；BUY 19,335、SELL 0、REDEEM 661；抽查市场的分时买入 | 全历史成交、maker/taker 身份 | A |
| [@mash3ry 2131628078556402136](https://x.com/mash3ry/status/2131628078556402136)、[跟帖 2131628082071306558](https://x.com/mash3ry/status/2131628082071306558) | 用户已连接的 X 主页时间线，只读 | 2026-12-12 13:51 Asia/Shanghai | 足球预测机器人再次介绍；跟帖主页链接为 stepahead | 新证据 | A |
| [@qingchuan8688 2131660812712607776](https://x.com/qingchuan8688/status/2131660812712607776) | 同上 | 2026-12-12 16:01 Asia/Shanghai | 回复 linda 足球帖「感谢分享」 | — | A |

## 数据处理说明

- 默认排序的已平仓列表按 realized_pnl 降序，前段偏向盈利持仓；本报告改用 sortBy=TIMESTAMP 并分页到末尾，避免只取到盈利部分。
- 市场配对按 condition_id 合并两个结果；数量比 = 较小一边 total_size / 较大一边 total_size；均价之和 = 两边按 total_size 加权的 avg_price 之和。
- 月份按市场首次建仓时间（北京时间）划分。

## 明确没有访问或没有采用的材料

- 帖子提到的「完整教程」，帖内无链接，未找到。
- 历史订单簿、每笔成交的对手方、maker/taker 标记。
- 账户充值与提现记录（接口返回 null）。
- 未编造初始本金、收益率或回测。
