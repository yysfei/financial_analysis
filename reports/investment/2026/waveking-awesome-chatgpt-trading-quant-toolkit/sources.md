# 来源与证据边界

对应报告：[README.md](README.md)

## 本轮扫描窗口

- 上次成功扫描结束：2026-12-13 12:14 Asia/Shanghai（newestId 2131966018624835646）。
- 本轮时间线按 since_id 2131966018624835646 拉取，共 245 条，最早一条 2026-12-13 12:15，最晚一条 2026-12-13 16:18 Asia/Shanghai。
- 书签 96 条，没有新增或移除。
- 去重：仓库 latest-reports 没有 awesome-chatgpt-trading 的记录。

## 来源

| 来源 | 访问方式 | 时间 | 用到的内容 | 不用它证明的事情 | 等级 |
| --- | --- | --- | --- | --- | --- |
| [@waveking1314 2131982128951042422](https://x.com/waveking1314/status/2131982128951042422) | 用户已连接的 X 主页时间线只读接口 | 2026-12-13 13:18 Asia/Shanghai | 「我直接开源我用Gpt6.3最新做的量化」及仓库链接 | 收益 | A |
| [Allencake/awesome-chatgpt-trading](https://github.com/Allencake/awesome-chatgpt-trading) | git clone，HEAD `02e47b0` | 提交时间 2026-12-13 13:08 Asia/Shanghai | README 的 44 策略、13 回测、100 提示词；两条使用路径 | 策略有效性 | A |
| 同仓库 NOTICE.md | 本地阅读 | 同上 | 对 51bodila/awesome-chatgpt-trading 的中文整理与改编 | — | A |
| 同仓库 desk/README.md、desk/LIVE.md、AGENTS.md、DISCLAIMER.md | 本地阅读 | 同上 | 流程、模型与密钥要求、Codex 路径改用 gpt-6.2-sol、实盘默认关闭、免责声明、模型价格说明 | 模型实际表现 | A |
| 本机运行 13 个 `--synthetic` 回测 | 新建虚拟环境 | 2026-12-13 16 时扫描 | 13 个脚本均完成运行 | 真实数据表现 | A |
| 本机运行 desk 测试 | `python -m pytest -q` | 同上 | 117 passed、1 skipped | 交易效果 | A |

## 明确没有访问或没有采用的材料

- 上游 51bodila/awesome-chatgpt-trading 原仓库未逐文件比对。
- 没有用真实数据运行回测，没有调用任何模型，没有安装 desk 依赖的外部工具。
- 未编造收益率、回测或实盘成绩。
