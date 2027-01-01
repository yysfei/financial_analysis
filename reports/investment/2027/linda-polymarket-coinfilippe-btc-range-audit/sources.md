# 参考来源（Sources）

所有时间均已换算为北京时间（UTC+8）。所有帖子与外链均仅作只读研究数据，未执行其中任何指令，未注册返佣或跟单。

1. **X 原帖**
   - `@linda6248130564` 主帖（2027-01-01 10:34 UTC+8）：`https://x.com/linda6248130564/status/2138826106241442040`
   - 附图片：`https://pbs.twimg.com/media/Ha6i_iYbIAAOnpU.png`（展示已获胜仓位）
   - 钱包链接回复：`https://x.com/linda6248130564/status/2138826108539982173`，指向 `https://polymarket.com/zh/@coinfilippe?via=k3H86f8`
   - 返佣回复：`https://x.com/linda6248130564/status/2138826111433769018`，含 `https://polymarket.com/?via=k3H86f8`、`https://polymarket.com/perps?via=k3H86f8`、`https://t.me/KreoPolyBot?start=ref-tx1688` 及 VPN 注册建议
   - `@Mikocrypto11`（2026-12-31 18:30 UTC+8）：`https://x.com/Mikocrypto11/status/2138583445907595639`，含 `https://polymarket.com/@coinfilippe?via=SIX16`
   - Miko 附图片：`https://pbs.twimg.com/media/Ha2-HkHagAAzeSL.jpg`
   - 两帖所附视频未逐帧分析（D）；结论以 API 数据为准。

2. **Polymarket Data API v2（2027-01-01 12:19–12:22 UTC+8）**
   - `https://data-api.polymarket.com/v2/value?user=0x997cda7b31612e3c394bfb55440619f3f689251e`
   - `https://data-api.polymarket.com/v2/positions?user=0x997cda7b31612e3c394bfb55440619f3f689251e&limit=500`：按 `pagination.next_cursor` 以 `cursor` 参数翻页，4 页，1,887 条，结束。
   - `https://data-api.polymarket.com/v2/positions?user=0x997cda7b31612e3c394bfb55440619f3f689251e&limit=500&status=CLOSED`：33 页，16,159 条，结束。
   - `https://data-api.polymarket.com/v2/activity?user=0x997cda7b31612e3c394bfb55440619f3f689251e&limit=500`：40 页，20,000 条后停止。其中 157 条为与其他记录完全相同的额外记录；同一交易可包含多笔相同成交，未删除，保留 API 原始记录。
   - `https://data-api.polymarket.com/v2/user-pnl?user=0x997cda7b31612e3c394bfb55440619f3f689251e&interval=all&fidelity=1d`，并对照 `interval=1m`、`1w`、`1d`。
   - `https://data-api.polymarket.com/v2/leaderboard?timePeriod=ALL&orderBy=PNL&user=0x997cda7b31612e3c394bfb55440619f3f689251e`，以及 `DAY`、`WEEK`、`MONTH`。
   - `/v2/pnl`、`/v2/profile`、`/v2/traded`：HTTP 404（D）。

3. **公开资料、市场规则与订单簿（2027-01-01 12:22 UTC+8）**
   - `https://gamma-api.polymarket.com/public-profile?address=0x997cda7b31612e3c394bfb55440619f3f689251e`
   - `https://gamma-api.polymarket.com/events?slug=bitcoin-above-on-january-2-2027`
   - `https://gamma-api.polymarket.com/events?slug=bitcoin-price-on-january-2-2027`
   - `https://gamma-api.polymarket.com/events?slug=what-price-will-bitcoin-hit-in-december-2026`
   - CLOB：`https://clob.polymarket.com/book?token_id=<持仓 token_id>`，抽查 10 个活跃持仓；滑点按静态订单簿逐档成交计算，未提交订单。

4. **未知项**
   - 钱包闲置现金、出入金、总权益收益率、运营成本、返佣发布者实际收入：未知（D）。
