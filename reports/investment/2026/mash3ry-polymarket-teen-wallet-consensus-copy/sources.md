# 来源：mash3ry「16 岁堂弟 Polymarket 大户跟单机器人」

对应报告：[README.md](README.md)

核查时间：2026-12-17 20 时前后，Asia/Shanghai。只读。

## 本轮扫描窗口

- 本轮扫描使用用户已连接的 X 账号 @FeiShen370926，主页时间线按 since_id 2133475544109101516（上一轮 newestId）拉取，共 257 条，4 页取完，最早一条 2026-12-17 16:19:08 Asia/Shanghai，最晚一条 2026-12-17 20:05:05 Asia/Shanghai。书签 97 条，与上一轮记录相比没有新增。

## 来源

| 来源 | 访问方式 | 时间（Asia/Shanghai） | 用到的内容 | 等级 |
| --- | --- | --- | --- | --- |
| [@mash3ry 2133480669263040701](https://x.com/mash3ry/status/2133480669263040701) | 用户已连接 X 主页时间线，只读 | 2026-12-17 16:33:24 | 少年故事、1.4 万个钱包、三个以上顶级钱包同向跟单、450 多万美元、四千多笔、0.37 美分例子 | A（文字）/ C（故事） |
| 钱包回复 [2133480672610468205](https://x.com/mash3ry/status/2133480672610468205) | 会话检索 | 2026-12-17 16:33 | 钱包链接 https://polymarket.com/zh-hant/@432614799197?via=wan | A |
| Polymarket gamma public-search | https://gamma-api.polymarket.com/public-search?q=432614799197&search_profiles=true | 2026-12-17 20 时前后 | 对应 0xdc876e6873772d38716fda7f2452a78d426d7ab6 | A |
| Data API v2 user-stats | https://data-api.polymarket.com/v2/user-stats?user=0xdc876e6873772d38716fda7f2452a78d426d7ab6 | 同上 | trades、盈亏、biggest_win、成交量、注册时间 | A |
| Data API v2 user-pnl | https://data-api.polymarket.com/v2/user-pnl?user=0xdc876e6873772d38716fda7f2452a78d426d7ab6&interval=all&fidelity=1d | 同上 | 日频已实现盈亏、回撤、最后变化 2026-04-02 | A |
| Data API v2 activity | https://data-api.polymarket.com/v2/activity?user=0xdc876e6873772d38716fda7f2452a78d426d7ab6&limit=200 | 同上 | 最近 200 条活动的市场、方向、价格 | A |
| Data API v2 value / leaderboard | https://data-api.polymarket.com/v2/value?user=… 与 leaderboard | 同上 | 当前持仓价值 0，排名 29 | A |
| 既有报告 | [PhoneDriver 国内新闻时差宣传](../linda-polymarket-phonedriver-news-latency/README.md) | 2026-11-24 归档 | 同一钱包曾被另一则故事链接 | A |

未访问：视频逐帧内容、全部历史成交、被跟随钱包名单。

## 去重

- 在本地 latest-reports（b006221）中按帖子 ID、「16 岁」「432614799197」「0xdc876e68」检索。帖子本身没有既有报告；钱包出现在 PhoneDriver 报告中，作为另一则故事的链接对象，本报告交叉链接而不合并。
