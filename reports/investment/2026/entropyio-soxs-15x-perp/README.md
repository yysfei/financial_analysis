# Entropy 上新的是 SOXS 的 15 倍永续合约，不是把官方反向 3 倍 ETF 改成 15 倍

- 归档日期：2026-12-05 Asia/Shanghai（00 时扫描）
- 市场与标的：Direxion Daily Semiconductor Bear 3X Shares（SOXS）本身，以及 Entropy（Hyperliquid HIP-3，部署名 `io`）上以 SOXS 为标的、宣传最高 15 倍杠杆的永续合约
- 策略类型：杠杆交易产品核验。不是套利，不是已验证的交易系统，更不是「15 倍做空半导体」或「45 倍做空半导体指数」的等价物
- 案例时间：[@entropyIO](https://x.com/entropyIO/status/2128883562451755336) 发布于 2026-12-05 00:06:08 Asia/Shanghai（2026-12-04 16:06:08 UTC），随后在 [跟帖](https://x.com/entropyIO/status/2128883781507665970) 给出交易链接
- 研究状态：已阅读原帖和跟帖。Direxion 事实说明书确认，SOXS 寻求的是 NYSE Semiconductor Index 当日涨跌幅的反向 3 倍，且不应被预期在超过一天的时段提供 −3 倍累计收益。本轮打开的 `https://pro.entropy.io/trade/io:SOXS` 页面标题为「SOXS | Entropy」，描述写明「Trade SOXS-USD perpetual futures on Entropy」。这是叠加在已经每日重置的反向 3 倍 ETF 价格上的永续杠杆。静态 HTML 没有给出当时未平仓、成交或资金费率，本轮也不编造这些数字。不是可执行的盈利方法
- 证据等级说明：A 本轮打开的 Direxion 事实说明书 PDF、Entropy 交易页元数据和原帖链接；C 未在同一时点读取的盘口、资金费和未平仓；D 任何实盘盈亏，以及未做的 ETF 成交价与永续标记价套利核对
- 是否复用既有报告：否。与 [Entropy 上新的是 SOXL 的 15 倍永续](../entropyio-soxl-15x-perp/README.md)、[Entropy 上新的是 NVDL 的 15 倍永续](../entropyio-nvdl-15x-perp/README.md) 同属 Entropy 平台、同样是「杠杆 ETF + 宣传最高 15 倍永续」结构，但标的不同（SOXS 是半导体指数的每日反向 3 倍，SOXL 是每日正向 3 倍，NVDL 是英伟达股票的每日 2 倍），不合并；交叉链接
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。它不运行交易，不构成投资建议，也不会在以后自动改写自己。不要连接钱包或在 Hyperliquid、Entropy 上自动下单。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-12-04 20:12:07 至 2026-12-05 00:07:00 Asia/Shanghai（UTC 2026-12-04T12:12:07.000Z 至 2026-12-04T16:07:00.000Z）。上一轮成功扫描的 newestId 2128824082724774069 对应 2026-12-04 20:09:47，本轮重叠抓取精确返回该条及更早共 7 条，中间约 2 分 20 秒无新帖，不是抓取缺口。时间线本轮共取回 195 条，其中重叠 7 条，新内容 188 条。书签仍为 98 条：新增 2 条（@CHANGKONG58 的政治黑话图文、@since1795 的物理题材视频），均不是需要单独归档的金融方法；同时有 2 条最旧书签从顶部 98 条快照中移出。写稿时为 2026-12-05 周六凌晨，A 股和港股已收市且处于周末；对应美东 2026-12-04 周五上午，美股常规交易进行中（常规开盘约 22:30 北京时间，收盘约次日 05:00 北京时间）。

## 结论

[@entropyIO](https://x.com/entropyIO/status/2128883562451755336) 写：「New listing: Direxion Daily Semiconductor Bear 3X Shares ($SOXS) at 15x Leverage。」并配视频。约 52 秒后的跟帖给出交易链接 `https://pro.entropy.io/trade/io:SOXS`。字面很容易读成：官方 SOXS 这个反向 3 倍 ETF 现在能以 15 倍交易，甚至被改写成「45 倍做空半导体」。需要把 ETF 本身和平台上的永续合约分开。

**SOXS 仍然是寻求每日反向 3 倍的上市 ETF，不是 15 倍产品。** 本轮打开的 [Direxion 事实说明书](https://www.direxion.com/uploads/SOXL-SOXS-Fact-Sheet.pdf) 写明：Direxion Daily Semiconductor Bull and Bear 3X ETFs 寻求在扣除费用前，达到 NYSE Semiconductor Index 当日表现的 300%，或该表现的反向 300%；不保证达到目标。这些杠杆 ETF 寻求的是基准在**单个交易日**的 300% 或 −300%，不应被预期在超过一天的时段提供三倍或负三倍的累计收益。说明书给出：代码 SOXS，日内指示价值 SOXS.IV，Bloomberg 指数代码 ICESEMIT，CUSIP 25461H291，每日目标 −300%，总费用比率 1.00%，净费用比率 1.00%（若剔除获得基金费用，净费用比率会是 0.87%），成立日 2010-03-11。顾问 Rafferty 已签订运作费用限制协议，在 2027-09-01 前把总年度运作费用（按协议约定剔除税款、互换融资等相关项目后）限制在平均日净资产的 0.95%。NYSE Semiconductor Index 是规则加权、经流通市值调整的指数，跟踪在美国上市的 30 家最大半导体公司。等级 A。这些官方材料里没有「15 倍」份额类别。说明书中的历史业绩表不是本轮的交易依据，也不在这里转写成收益率承诺。

**Entropy 上新的是以 SOXS 价格为标的的永续合约。** 本轮打开 `https://pro.entropy.io/trade/io:SOXS`，页面标题为「SOXS | Entropy」，canonical 地址与跟帖链接一致，描述写「Trade SOXS-USD perpetual futures on Entropy. Live SOXS price, orderbook depth, and leveraged long or short exposure on hard-to-access markets。」这足以确认上新的是永续期货，而不是官方 ETF 的新份额类别。该页是前端应用，静态 HTML 没有给出当时标记价、未平仓、24 小时成交或资金费率；本轮也不编造这些数字。官方帖把杠杆写成 15 倍，与同一平台上 SOXL、NVDL 的既有宣传口径一致，但本轮没有从独立数据页核对最高杠杆、深度和费率。等级 C。

**这不是把反向 3 倍 ETF 再乘 15 倍之后的稳定空头敞口，更不是套利。** 即使最高杠杆用满，放大的也是 SOXS 自身价格，而 SOXS 已经对半导体指数做每日反向重置；再叠加上永续资金费率、强平、点差和盘后预言机规则，路径依赖会非常强，不能改写成「45 倍做空 ICESEMIT」。与既有 SOXL、NVDL 笔记一样，HIP-3 由部署者运行预言机，验证者可以罚没质押；主交易所常规时段之外，标记价规则和流动性都可能与日间不同。原帖没有给出开仓、平仓、资金费和强平规则，也没有可核对的业绩。

因此，本轮只把这条消息评为：**一次真实的平台上新，但宣传口径容易夸大，产品风险很高，不是已验证的盈利方法。** Grok Bot 不能连接钱包或自动下单。

## 盈利来源、成本、风险与可执行性

若有人交易该永续，盈亏来源是对 SOXS 价格路径的方向判断，外加资金费收支，而不是锁定的价差。完整成本至少包括交易手续费、滑点、资金费率、强平惩罚，以及 SOXS 自身的运作费和日重置损耗；税费未知。主要风险是方向和杠杆、流动性不足、盘后预言机与标记价限制、HIP-3 部署者预言机和罚没机制，以及把反向 3 倍 ETF 再杠杆化造成的路径依赖。所需本金随杠杆和维持保证金变化，本轮未见官方最低额。即使会写接口，也不应把这种高路径依赖、且本轮未见可靠深度数据的合约做成无人值守系统。

所有时间均为北京时间（UTC+8），除非另有注明。
