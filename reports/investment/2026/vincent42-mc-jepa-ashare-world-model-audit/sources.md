# 来源与核验记录：HKU MC-JEPA A 股金融世界模型

- 原帖（2026-12-29 14:38 UTC+8）：[@Vincent42_biu (2137800281693827081)](https://x.com/Vincent42_biu/status/2137800281693827081)
- 关联原帖（2026-12-29 15:38 UTC+8）：[@Vincent42_biu (2137815605390762164)](https://x.com/Vincent42_biu/status/2137815605390762164)（摩根大通 AI Market Lab，Chi Nzelu / Xi Chen）
- 原始论文（2026-12-29 16:15 UTC+8 实测读取 HTML 全文）：[arXiv:2611.13572 — Market-Conditioned JEPA: Learning from Unpredictable Market Shocks](https://arxiv.org/abs/2611.13572)（HTML 版：[https://arxiv.org/html/2611.13572v1](https://arxiv.org/html/2611.13572v1)）
  - 核验要点：作者 Yuqi Wang, Fengyuan Liu, Mukai Li, Haochen Luo, Lei Li, Qi Liu；11 年中国 A 股分钟级数据；2023-01 至 2025-12 样本外测试；Table 2 沪深 300 Point-in-Time 每日选 7–8 只持 20 交易日、5/15 bp 交易成本下，MC-JEPA AER `0.135 ± 0.011`、Sharpe `1.19 ± 0.08`、IR `1.32 ± 0.09`、MDD `0.117 ± 0.001`，优于 Per-asset JEPA (`0.117`)、Alpha158 (`0.103`)、TimesFM-2.5 (`0.096`)、Chronos-2 (`0.092`)。
- 开源代码仓库（2026-12-29 16:15 UTC+8 实测读取 README.md）：[OpenFinMind/MC-JEPA](https://github.com/OpenFinMind/MC-JEPA)
  - 核验要点：核心模型 `mc_jepa/models/qtsmfjepa`，训练入口 `mc_jepa/trainer/panel_jepa_trainer.py`，环境要求 Python >= 3.12、PyTorch 2.6 + CUDA 12.6；不含原始 A 股分钟级数据集。
- 关联既有报告：[LeJEPA-WM 金融世界模型核验](../vincent42-lejepa-wm-financial-world-model-quant/README.md)
