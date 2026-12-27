# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 主页时间线 since_id `2137160069858890194`，共 194 条，2026-12-27 20:19 至 2026-12-28 00:10 Asia/Shanghai。
- 书签 98 条，没有新增。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [linda 2137180222688768009](https://x.com/linda6248130564/status/2137180222688768009) | 用户已连接的 X 主页时间线 | 2026-12-27 21:34 Asia/Shanghai | 双逻辑描述、日均约 2500 美元、示例数字 | 这些数字已经是扣费后日收益 | A |
| [回复钱包链接 2137180225209516279](https://x.com/linda6248130564/status/2137180225209516279) | 同一时间线 | 2026-12-27 21:34 Asia/Shanghai | 钱包 `0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9` | 推荐链接的收益 | A |
| 两段视频抽帧 | 下载 MP4 后按约每 2 秒取帧 | 2026-12-28 00 时扫描 | 0x50f7、0.24%、38%、四笔花费/兑付/利润、+$671K | 全历史归因利润 | A |
| [user-stats v2](https://data-api.polymarket.com/v2/user-stats?user=0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9) | 公开 HTTP GET | 统计时点 2026-12-27 23:14:08 Asia/Shanghai | trade_pnl、economic_pnl、费用、返佣、加入时间 | 每日盈亏序列 | A |
| [activity v2](https://data-api.polymarket.com/v2/activity?user=0xee65685de42f8de9a03b4c53ee77d56a20d2cfc9&limit=100) | 公开 HTTP GET，按 cursor 翻页 | 2026-12-27 15:39:34 至 2026-12-28 00:10:47 Asia/Shanghai | 1,200 条活动的买卖方向和价格分布 | 全历史 0.24% 与 38% | A |

## 明确没有做的事

- 没有重建全部历史成交来核对 38% 归因利润。
- 没有下单，没有连接钱包。
