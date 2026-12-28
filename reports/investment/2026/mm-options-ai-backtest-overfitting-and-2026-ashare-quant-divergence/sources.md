# 来源与核验记录：AI 辅助量化回测过拟合陷阱与 2026 年 A 股量化分化

所有时间均为北京时间（UTC+8）。

## 1. X 原帖

1. **@mm_options**（AI trading 回测过拟合担忧）
   - 链接：https://x.com/mm_options/status/2137587389921218918
   - 时间：2026-12-29 00:32 UTC+8（2026-12-28T16:32Z）
   - 要点：指出 ChatGPT / Codex 让不懂编程的人几天即可搭建回测系统并测试 1,000 种策略，但尝试的参数组合越多，过拟合概率越高，AI 降低了开发门槛也降低了制造虚假信心的门槛。

2. **@mm_options**（2026 年 A 股量化行业概览）
   - 链接：https://x.com/mm_options/status/2137583050288660642
   - 时间：2026-12-29 00:14 UTC+8
   - 要点：列举 2026 年 A 股股票量化多头平均亏损 10%~13%、公募主动量化约 87% 未赚钱、部分头部亏损超 20%、市场中性接近盈亏平衡、部分期货量化盈利 8%~13%。

3. **@mm_options**（2026 中美头部量化收益对比附图）
   - 链接：https://x.com/mm_options/status/2137583480385175697
   - 时间：2026-12-29 00:16 UTC+8

4. **@mm_options**（普通人与量化思维）
   - 链接：https://x.com/mm_options/status/2137586807642726433
   - 时间：2026-12-29 00:29 UTC+8

## 2. 独立权威媒体与学术文献核验

5. **中国证券报 / 中证金牛座（2026-12-26 22:28）**《量化退潮、主观逆袭：2026私募江湖，一次罕见的攻守转换》
   - 链接：https://jnzstatic.cs.com.cn/zzb/htmlInfo/5cd5a845f4127f49dff8efcffb291f9a.html
   - 核验数据：盈米基金 MAIX 截至 2026-12-21 的 1,500 余只私募产品显示，主观多头正收益占比 35.3%（收益 >20% 占 14.1%），量化指增、量化选股正收益占比仅约 8.0%、7.6%（收益 >20% 仅 1.1%）；格上基金统计量化私募规模由年初约 3.2 万亿元降至 10 月末约 2.2 万亿元；截至 12 月初，中证 500 指增超额不足 4 个百分点、沪深 300 指增超额约 10 个百分点；CTA 与主量化融合策略成为突破方向；玄元投资、泓贝投资指出风险因子剧烈波动、小盘流动性收缩及 AI 平权摊薄同质化 Alpha。

6. **Bailey, D. H., & López de Prado, M. (2014)** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality*, The Journal of Portfolio Management, 40(5), 94–107.
   - DOI：https://doi.org/10.3905/jpm.2014.40.5.094

7. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2015)** *The Probability of Backtest Overfitting*, Journal of Computational Finance.
