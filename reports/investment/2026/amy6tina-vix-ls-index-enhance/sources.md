# 来源

本目录对应报告：[README.md](README.md)。除标明者外，首次访问时间为 2026-11-23 Asia/Shanghai；2026-11-25 更新访问时间在相应行写出。下列材料只用于研究核验，不构成交易指令。

## A. 本次打开的原帖与已归档官方数字

| 编号 | 材料 | 地址 | 访问方式 | 用到的字段或内容 |
| --- | --- | --- | --- | --- |
| A1 | `@Amy6Tina` 周度净值帖 | https://x.com/Amy6Tina/status/2124480515008872841 | 用户已连接的 X 账号读取主页时间线全文 | 2026-11-22 12:30:00 UTC；两组收益率与基准；俱乐部标签 |
| A2 | 同作者关于 QQQ 抄底的外链帖 | https://x.com/Amy6Tina/status/2124477842474041397 | 同上 | 几乎只有问题，指向另一帖，不作为独立策略归档 |
| A3 | 仓库既有笔记中的标普 2026-11-20 收盘 | [../kkawsb-spx-4sigma-mean-reversion/README.md](../kkawsb-spx-4sigma-mean-reversion/README.md) | 读取 `latest-reports` | 收盘 6,910.39 |
| A4 | 同作者 2026-11-25 仓位与纪律帖 | https://x.com/Amy6Tina/status/2125377100932878767 | 用户已连接的 X 账号读取主页时间线全文；访问于 2026-11-25 Asia/Shanghai | 2026-11-24 23:52:00 UTC（2026-11-25 07:52 Asia/Shanghai）；VIX 多空 + QQQ 尾部；VIX 7.4 / 9.5 / 26.37 的自述；23 小时交易评论；俱乐部标签。配图未 OCR |
| A5 | 仓库既有笔记中的英伟达官方收盘 | [../komereji-mmoptions-nvda-125-dip-ark/README.md](../komereji-mmoptions-nvda-125-dip-ark/README.md)、[../bober-smart-grokbot-eight-agent-desk/README.md](../bober-smart-grokbot-eight-agent-desk/README.md) | 读取 `latest-reports` | 11-20 收盘 125.53 美元，11-23 收盘 165.05 美元 |

## B. 由已接受收盘价做的计算

若采用二次来源的 2026-01-02 收盘 6,858.47 与 A3 的 6,910.39，年初至今约 +0.757%。该计算依赖于未在本轮打开的 1 月 2 日官方原表，故不把 6,858.47 本身标为 A。

2026-11-25：按下面 C 组 VIX 收盘，11-20 较 11-19 升 35.89−28.44=7.45 点；11-23 较 11-20 降 35.89−26.62=9.27 点；11-24 较 11-23 降 26.62−26.36=0.26 点。NVDA 11-20 至 11-23 收盘到收盘：(165.05−125.53)/125.53≈31.48%。这些算术依赖所列收盘来源。

## C. 第三方叙述

媒体和行情摘要对周五收盘后标普年初至今的报道约 +0.9%；现货黄金约跌 19%。这些只用来说明与原帖 +5.61%、-20.11% 可能不一致，不是本报告的业绩数字。

2026-11-25 打开的二次 VIX 行情来源（均非本轮读完的 Cboe 官方历史文件）：

| 材料 | 地址 | 访问时间 | 用到的字段 |
| --- | --- | --- | --- |
| Yahoo Finance `^VIX` 历史表 | https://finance.yahoo.com/quote/%5EVIX/history/ | 2026-11-25 Asia/Shanghai | 11-19 收 28.44；11-20 开 28.63、高 40.03、低 26.94、收 35.89；11-23 开 31.38、高 35.08、低 15.39、收 26.62；11-24 开 26.52、高 32.38、低 25.98、收 26.36。页面写 At close: November 24 at 3:15:01 PM CST。11-23 最低 15.39 疑似异常，未引用 |
| Portfolio Terminal 2026 年 11 月 VIX 收盘表 | https://portfolio-terminal.com/markets/vix/november-2026 | 2026-11-25 Asia/Shanghai | 与上表收盘一致：11-20 收 35.89（+7.45）、11-23 收 26.62（−9.27）、11-24 收 26.36（−0.26）；并写 10 月末收盘 19.42 |

FRED 系列 VIXCLS 页面 https://fred.stlouisfed.org/data/VIXCLS 在 2026-11-25 打开时，页面字段写 Date Range 到 2026-11-23、Last Updated 2026-11-24 8:37 AM CST；本轮没有从该长表中抽出 11 月各日数值，也没有成功下载带日期过滤的 CSV。

## D. 未访问或未完整查看

- 期权俱乐部网站和完整实盘截图
- 作者所称交易邮件
- 周报两张配图，以及 2026-11-25 新帖配图的逐项 OCR
- 黄金、沪深 300、上证 50 的官方收盘表
- 标普 500 官方 2025 年年末或 2026-01-02 收盘的第一手页面
- Cboe 官方 VIX 历史 CSV 全文（https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv 已打开，但本轮只读到 1990 年代区段，没有取到 2026-11 的官方行）
- 「市值多出九千多亿」所需的官方股本或市值表

## 相关已有笔记

- [周五 VIX 盘中触及 40 与日历价差](../sober-vix40-structural-calendar/README.md)
- [VIX>40 逆向加仓与 QQQ/TQQQ 长期配置](../vix-contrarian-qqq-tqqq/README.md)
- [散户只买看跌期权](../amy6tina-kunge-put-only-retail/README.md)
- [纳斯达克与 NYSE Arca 的 23/5 夜盘](../../../research/2026/nasdaq-nyse-arca-23-5-trading/README.md)


## 16 时扫描补充

- https://x.com/Amy6Tina/status/2125807006883930128
  - 发布时间：2026-11-26T04:21:00.000Z（2026-11-26 12:21:00 Asia/Shanghai）
- X Article：https://x.com/i/article/2125806319731126272


## 2026-12-06 04 时扫描

| 材料 | 地址 | 访问时间 | 用到的字段或内容 |
| --- | --- | --- | --- |
| `@Amy6Tina` CAOS 实盘说明帖 | https://x.com/Amy6Tina/status/2129254547185103356 | 2026-12-06 04 时扫描，用户已连接的 X 账号读取主页时间线全文 | 2026-12-05T16:40:18.000Z（2026-12-06 00:40:18 Asia/Shanghai）；本周开始做 CAOS、尚未赚钱；VIX 晴雨表最高 10% 才进场；口罩那一波涨 39%；反转时损失温和；0.2–1.5 个百分点损耗；#QQQ尾部策略。可见正文无微信入口 |
| Alpha Architect CAOS 产品页 | https://funds.alphaarchitect.com/caos/ | 2026-12-06 Asia/Shanghai，`webFetch` | Tail Risk ETF；标普 500 保护性认沽、认沽价差、box spread；费用 0.63%/0.63%；AUM 787.10、股份 8,603,847；截至 2026-11-30 的净值：YTD 2.04%、1 年 1.86%、3 年年化 3.37%、成立以来年化 3.39%；截至 2026-09-30 的标准化净值：1 年 1.07%、3 年年化 3.62%、成立以来年化 3.34%；截至 2026-12-04 的 30 日中位买卖价差 0.08；持仓表标注 Effective Date 2026-12-07，可见以 SPY/SPX 为主、QQQ 腿很小 |
| CAOS 摘要说明书（2026-02-01） | https://etfarchitect.com/wp-content/uploads/compliance/etf/summary_prospectus/CAOS_Summary_Prospectus.pdf | 同上，下载后 `pdftotext` | 净费用 0.63%；截至 2025-09-30 财年换手率 90%；错位事件定义（数月内跌幅一般大于 25%、预期波动一般大于 50）；Protection Ratio 与保护性期权 1%–10% 资产；box spread 作为现金替代 |
| CAOS 投资案例 PDF（数据截至 2026-09-30） | https://funds.alphaarchitect.com/wp-content/uploads/compliance/etf/education/investment_case_caos.pdf | 同上 | 「through 3/16」+39.2%，同时标注美股「through 3/23」−30.2%；完整快崩窗口 2020-02-19 至 2020-03-23 净值为 +20.56%（美国 Large Blend −33.57%）；Liberation Day +4.25%；Volmageddon +2.50%；成立以来累计 53.58%、CAGR 3.34%（相对核心债券类别平均） |
| CAOS 事实说明书 PDF | https://funds.alphaarchitect.com/wp-content/uploads/compliance/etf/education/factsheet_caos.pdf | 同上 | 与产品页 2026-09-30 标准化收益一致；buy-and-hold 表述；费用 0.63%/0.63% |
