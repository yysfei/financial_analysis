# 来源：「暴跌 20% 买 Call」四笔账期权风控与参数框架核验（@Amy6Tina）

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 使用用户已连接的 X 账号 `@FeiShen370926` 读取主页时间线（`since_id=2136315283493065087`），共 263 条（4 页完整取完），覆盖 **2026-12-25 12:17 至 16:14 Asia/Shanghai**，与上一轮无缝衔接；书签 99 条，无新增。

## 来源清单

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@Amy6Tina 2136316847901519912](https://x.com/Amy6Tina/status/2136316847901519912)（X Article `2136316583673053184`） | X 主页时间线只读 API（含完整 `article.plain_text`） | 2026-12-25 12:23 Asia/Shanghai | 四笔账框架、IV 分位/移仓/仓位规则、QQQ/VIX 算例、付费星球与微信引流信息 | 付费版完整参数有效性、历史实盘回报 | A（原文）/ C（业绩叙述） |
| The Leverage Wire VIX 行情页（[theleveragewire.com/tickers/vix](https://www.theleveragewire.com/tickers/vix)）与 Nasdaq 收盘报道 | 公开网页搜索 | 2026-12-24 EST | 2026-12-24 VIX 收盘 `14.82`（-5.48%）、QQQ 收涨 +0.50% | 期权链实时隐含波动率曲面 | A |
| 独立 Black-Scholes 定价脚本（本轮 TypeScript 验算） | 本地确定性公式计算 | 2026-12-25 16:16 Asia/Shanghai | 复算 3m ATM IV Crush（-37.2%）、1y 680 Call 定价与 Theta 衰减曲线、`3σ²` 损耗 | 真实盘口买卖价差与美式期权提前行权溢价 | A（数学验算） |
