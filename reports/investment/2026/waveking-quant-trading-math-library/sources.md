# 来源

核查日：2026-12-10 Asia/Shanghai（20 时扫描）。

## 原帖

- [@waveking1314](https://x.com/waveking1314/status/2130952404325851186)，2026-12-10T09:06:59Z（2026-12-10 17:06:59 Asia/Shanghai）。本轮新增书签
- 正文：「最近研究量化交易机器人背后的数学，直接公开吧 我做了一个免费工具直接开源！」「Jane Street、Citadel 那边的量化，看见了别骂我」
- 链接：https://github.com/Allencake/quant-trading-math

## 仓库

| 材料 | 结果 |
| --- | --- |
| 克隆 HEAD | `75eadde`，2026-12-10 13:40:24 +0800，提交说明「补上 .github/workflows/tests.yml」 |
| README | 「10 个层级，50 个公式」「205 个测试，148 个函数，只用 numpy + scipy」；「基于 51bodila/quant-trading-math 的中文整理」；MIT |
| 本机测试 | 新建虚拟环境，`pip install -e ".[dev]"`，`pytest -q`：205 passed |
| 示例复算 | `qm.kelly_fraction(p=0.55, b=1.0)` = 0.10 |
| 原仓库 | https://github.com/51bodila/quant-trading-math ，页面可访问（HTTP 200），未逐行比对 |

## 未核对

- 148 个函数是否全部有测试
- 中文整理与原仓库的差异

## 交叉链接

- [waveking 的 20 个 GitHub 交易工具清单](../waveking-20-github-ai-trading-tools/README.md)
