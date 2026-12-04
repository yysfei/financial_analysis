# 来源：xuanxuan008 与「第 8 版 AI 交易智能体」

所有时间在正文中换算为 Asia/Shanghai。抓取于 2026-12-04 12 时扫描核验阶段。

## 原帖

- https://x.com/linda6248130564/status/2128680008801833466
  - 发布时间：2026-12-04T02:37:17.000Z（2026-12-04 10:37:17 Asia/Shanghai）
  - 附件视频：https://x.com/linda6248130564/status/2128680008801833466/video/1 （本轮未转写）
  - 文中含跟单工具邀请链接
- https://x.com/linda6248130564/status/2128680011519668685
  - 发布时间：2026-12-04 10:37:18 Asia/Shanghai
  - 给出带邀请参数的主页 https://polymarket.com/zh/@0x8dxdxuanxuan008?via=k3H86f8
- https://x.com/linda6248130564/status/2128680014321439109
  - 发布时间：2026-12-04 10:37:19 Asia/Shanghai
  - 重复官网、永续合约和跟单机器人邀请链接

## 本轮打开的页面与接口

核验时使用不含邀请参数的官方地址和只读接口，没有登录，没有连接钱包。

- 官方主页：https://polymarket.com/@xuanxuan008
- 官方地址页：https://polymarket.com/profile/0xcfb103c37c0234f524c632d964ed31f117b5f694
- Data API v2 文档：https://docs.polymarket.com/api-reference/data-api/overview
- GET https://data-api.polymarket.com/v2/value?user=0xcfb103c37c0234f524c632d964ed31f117b5f694
- GET https://data-api.polymarket.com/v2/user-pnl?user=0xcfb103c37c0234f524c632d964ed31f117b5f694&interval=all （返回体超过抓取上限，只可靠读取可见起点；最末累计值改用 1m/1w）
- GET https://data-api.polymarket.com/v2/user-pnl?user=0xcfb103c37c0234f524c632d964ed31f117b5f694&interval=1m
- GET https://data-api.polymarket.com/v2/user-pnl?user=0xcfb103c37c0234f524c632d964ed31f117b5f694&interval=1w

## 对照但未作为主证据的材料

- 网页检索对公开页页眉的转述（加入时间、+$172.9K、约 1,800 万美元成交、约 19,898 个市场等），只用来对照 trade_pnl 与 volume 的量级，不替代 API 字段。

## 相邻报告

- [pspspsps5 与「Quant Tree Turnover」](../waveking-pspspsps5-quant-tree-turnover/README.md)
- [Polymarket sharky6999 的 99.2% 胜率宣传](../linda-polymarket-sharky6999-hermes-bot/README.md)
