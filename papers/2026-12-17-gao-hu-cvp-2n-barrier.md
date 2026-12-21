# 精确欧氏最近向量问题（CVP）突破 2ⁿ 屏障的宣称（Gao–Hu，ChatGPT 6.3 Astra）

- **日期**：2026-12-17（Hexagon v1）
- **作者/机构**：Yiming Gao、Honggang Hu（USTC）；ChatGPT 6.3 Astra 辅助证明探索、写作与形式化
- **状态**：仅声称·未验证；作者方 Lean 形式化（对数成本 RAM 模型中的 Theorem 1.2），无独立核查；未同行评议

## 宣称内容

《Breaking the 2^n Barrier for the Closest Vector Problem》（Hexagon 2612.03232v1，24 页）：任意秩 n 格的精确欧氏 CVP 存在经典随机算法，时间与空间均为 2^{(1−ε)n+o(n)}（ε>0 为绝对常数，差多项式因子）。另有山东大学/清华团队 12-16 的 ChatGPT 辅助宣称 2^{0.776n+o(n)}（Hexagon 2612.03082v1），互不构成验证。

## 证明路线 / 形式

高斯采样平均 + 模 2L 类分析 + 加权三角形真正亚立方算法。作者称主论证与定理陈述经作者审阅，Theorem 1.2 在 Lean 4 中端到端验证（对数成本 RAM 模型），代码公开。

## 验证状态与进展

截至 2026-12-18 无独立验证；未同行评议。CVP 是格密码相关基础问题，但本宣称的指数改进（若成立）不直接构成对现行后量子标准的攻击结论，需专家评估。

## 来源

- https://hexagonmath.org/2612.03232v1
- https://github.com/Gym0000/Exact-CVP-Lean
- https://hexagonmath.org/2612.03082v1
