# Hartvigsen 猜想（1984）证明宣称：加权无三角 2-匹配多项式算法（Mömke）

- **日期**：2026-12-17 提交 arXiv、12-18 公布（arXiv:2612.28292）
- **作者/机构**：Tobias Mömke；ChatGPT 辅助（据 leads 记录）
- **状态**：预印本·作者方 Lean 形式化；未同行评议

## 宣称内容

《Weighted Triangle-Free 2-Matchings》宣称任意简单图有理边权下最大权无三角 2-匹配可多项式时间求解（Hartvigsen 1984 猜想），并给出最大权无三角 2-因子算法。

## 证明路线 / 形式

主结果为任一无三角 2-匹配处可行方向锥的多项式规模扩展表述；作者称已在 Lean 验证有理数上锥等式与两算法在给定精确有理 LP 求解器下的正确性（含 LP 调用与编码长度多项式界）。形式化为作者方提供。

## 验证状态与进展

截至 2026-12-19 无第三方独立核查；未同行评议。Lean 验证范围以作者陈述为准。

## 来源

- https://arxiv.org/abs/2612.28292
- https://github.com/tmoemke/trianglefree-lean/releases/tag/v1.0.1
