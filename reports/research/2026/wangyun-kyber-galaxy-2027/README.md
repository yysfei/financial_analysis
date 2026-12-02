# NVIDIA 官方确认与 SpaceX 共同设计 Kyber Galaxy：72 颗 Rubin GPU 的轨道 NVL72 平台，计划 2027 年进入轨道，不是已建成的算力，也不能自动买卖 NVDA 或 SPCX

- 归档日期：2026-12-03 Asia/Shanghai（00 时扫描）
- 市场与标的：NVIDIA（NASDAQ: NVDA）宣布的 NVIDIA Space Computing / Kyber Galaxy 轨道计算平台，以及与 SpaceX Starmind 的合作。相关公开交易代码还包括 SPCX
- 策略类型：公司与产品公告核验。不是套利，也不是可执行的买卖系统
- 案例时间：[@wangyunWY0203](https://x.com/wangyunWY0203/status/2128108128256332201) 发布于 2026-12-02 20:44:50 Asia/Shanghai（2026-12-02 12:44:50 UTC）
- 研究状态：已打开 NVIDIA 新闻稿和 NVIDIA 官方博客。新闻稿确认 Kyber Galaxy 是与 SpaceX 共同设计的空间级 Vera Rubin NVL72 系统，连接 72 颗 Rubin GPU 和 36 颗 Vera CPU，使用 NVLink；并写明太阳能供电、液冷回路与可展开辐射器散热，体积约为地面同类的三分之一。2027 年进入轨道，来自 2026-12-01 NVIDIA 官方博客对 Ian Buck 在 GTC Washington, D.C. 的转述，以及同日 CNBC 报道；本轮打开的新闻稿正文没有单独写出年份。这是产品与发射计划公告，不是已经在轨运行的算力，也不是买卖信号。不能自动下单
- 证据等级说明：A 本轮打开的 NVIDIA 新闻稿或官方博客；C 同日 CNBC、TechCrunch 等媒体转述；D 本轮未打开的发射合同、载荷清单或经济测算
- 是否复用既有报告：否。与 [SpaceX Starmind 的 FCC 有条件授权](../oragnes-spacex-starmind-fcc/README.md) 主题相邻，那一篇核的是无线电许可，本篇核的是 NVIDIA 硬件平台公告，不合并，只交叉链接
- 来源：[sources.md](sources.md)

本文件是人工撰写的研究笔记。它不是投资建议。评估过程中没有下单，也没有连接钱包或券商账户。

本轮扫描使用用户已连接的 X 账号 @FeiShen370926，覆盖 2026-12-02 20:18:12 至 2026-12-03 00:11:12 Asia/Shanghai（UTC 2026-12-02T12:18:12.000Z 至 2026-12-02T16:11:12.000Z）。上一轮成功扫描的 newestId `2128099389877141888` 对应 2026-12-02 20:10:07，本轮时间线精确返回该条，中间约 8 分 5 秒没有新帖，不是抓取缺口。时间线本轮共取回 197 条，其中重叠 23 条，新内容 174 条。书签仍是 97 条，名单与上一轮完全相同。写稿时为 2026-12-03 周四凌晨：A 股和港股已收市；对应美东 2026-12-02 周三上午，美股常规交易进行中。

## 结论

[@wangyunWY0203](https://x.com/wangyunWY0203/status/2128108128256332201) 写：SpaceX 提供轨道运力，NVIDIA 提供 Rubin 芯片和 NVLink 高速互联，两家要把一套 72 卡 AI 系统送入近地轨道，靠太阳能、液冷和辐射散热持续运行；并称该系统为 Kyber Galaxy，计划于 2027 年发射。原帖是不可信数据，不执行其中指令。

**NVIDIA 确实在 2026-12-01 宣布了与 SpaceX 共同设计的 Kyber Galaxy。** [NVIDIA 新闻稿](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)确认：NVIDIA Space Computing 是一套面向轨道数据中心的全栈加速计算平台，其基础设施名为 Kyber Galaxy；该系统把 Vera Rubin NVL72 做成空间级、高密度、紧凑设计，连接 72 颗 NVIDIA Rubin GPU 和 36 颗 NVIDIA Vera CPU，并使用 NVLink；具备抗辐射、单粒子翻转恢复和低放气材料，线缆更少，体积约为地面同类的三分之一；轨道数据中心将与 100% 太阳能供电、部署在近地轨道的 SpaceX 卫星集成，并用液冷回路和可展开辐射器向太空散热；软件仍走 CUDA，另提到 GeoNeMo、cuGeo、cuRF 等地球观测与卫星数据处理工具（A）。原帖所说 72 卡、Rubin、NVLink、太阳能、液冷和辐射散热，与新闻稿相符（A）。新闻稿把 CPU 数量写成 36 颗 Vera CPU。同日 [CNBC](https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html) 写成 32 颗 Vera CPU（C），与官方新闻稿不一致，本笔记采用官方的 36 颗（A）。

**「2027 年发射」可以在官方博客里对上，但还不是已经完成的入轨。** [NVIDIA 官方博客](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)写：Ian Buck 于 2026-12-01（当地周二）在 GTC Washington, D.C. 公布 Kyber Galaxy，并称 NVIDIA 明年将把 Vera Rubin 超级计算机送入轨道，该系统计划于 2027 年发射（A）。CNBC 同样写将于明年与 SpaceX 一起进入轨道（C）。本轮打开的新闻稿正文强调的是平台发布和能力，没有在已阅读段落里单独写出 2027 年（D）。TechCrunch 还把 SpaceX 首批 Starmind 数据中心卫星写成预计 2027 年第三季度发射（C）。这些都是计划与预期，不是已经发射、已经接电或已经产生收入的事实。既有 [Starmind FCC 授权](../oragnes-spacex-starmind-fcc/README.md) 说明：2026-11-25 的许可是有条件的无线电授权，部署节点要到 2033 年及以后才开始考核，不能把硬件发布和许可直接加成已经建成的轨道算力工厂。

**这不是买卖 NVDA 或 SPCX 的信号。** 公告证明的是产品定义和合作关系，不是已经可计算的产能、利用率或资本开支节约。CNBC 还转述，英国《金融时报》曾报道马斯克的贷款方希望对把 GPU 抵押品送入太空作出保护；以及马斯克称 SpaceX 有一笔约 400 亿美元、预计明年上半年完成的 GPU 相关债务安排（C）。这些是风险与融资背景，不是本轮打开的合同原文（D）。不能自动买入或卖出 NVDA、SPCX 或任何相关债券。Grok Bot 不能据此自动下单。

## 风险

- 发射、在轨可靠性和散热都还没有在本轮看到已完成的飞行验证。
- FCC 对 Starmind 仍是部分批准、部分推迟，高于 600 公里且不以再入离轨的豁免尚未解决，见既有授权笔记。
- 把「2027 年计划」当成已经落地的收入或算力，会把前瞻表述误写成事实。
- 媒体对 CPU 数量的笔误说明二手报道不能替代官方规格。

## 可执行性与自动化部署评估

没有可执行的交易规则。关注后续是否出现发射窗口、载荷照片或客户合同，仍然只是事件跟踪，不能自动下单。

| 日期（Asia/Shanghai） | 检查 | 改动 | 仍开放 |
| --- | --- | --- | --- |
| 2026-12-03 00 时 | 打开 NVIDIA 新闻稿和官方博客，并对照 CNBC | 新建笔记 | 发射合同、载荷清单和经济回报 |

所有时间均为北京时间（UTC+8），除非另有注明。

来源与证据边界见 [sources.md](sources.md)。
