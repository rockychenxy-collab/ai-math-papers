# Anthropic 发布 222 篇 Claude 署名密码学/理论 CS 笔记（crypto-notes）

- **日期**：2026-12-22（18:15 UTC 初始提交）
- **作者/机构**：Anthropic（笔记署名「By Claude」）
- **状态**：仅声称·未验证；未同行评议；作者方 Lean 形式化未经独立重放

## 宣称内容

Anthropic 在 GitHub 发布 anthropics/crypto-notes，共 222 篇编号笔记（000001–000222），README 自称「rough notes and working ideas」、按现状提供，不接受 PR/issue。范围从后量子密码工程（ML-KEM/ML-DSA/SHA-3 实现、Bitcoin 后量子升级审查）延伸到理论 CS/数学。突出宣称包括：000140 Aaronson–Ambainis 猜想（2009）证明（T 查询量子算法可在 99% 输入上由 O(T^5) 查询经典算法模拟；笔记自承 Turturean 等此前已有证明）；000139 P 的超线性电路下界（> n(log n)^c，布尔与量子电路）；000213 Jaeger–Linial–Payan–Tarsi 加性基猜想（1992，Z_p^n 中任意 2(p−1) 个基的子集和覆盖全空间）；000181 有限型移位共轭可判定（Williams 1973 以来符号动力学核心问题，移位等价检验在每周期出现时精确）；000142 三角剖分 4-流形是否为 4-球面不可判定等。

## 验证状态与进展

发布本身可核验。旗舰笔记附 Lean 4.34.1 + Mathlib 形式化，作者方报告仅用三条标准公理，但未经独立重放、未同行评议；Anthropic 自承 Lean 检查只说明定理依赖什么、不说明陈述是否正确。形式陈述是否等于所宣称猜想需专家审定。加性基猜想另有 12-17/18 Lowen–Zhu 与 Keevash 的独立宣称，互不构成验证。

## 来源

- https://github.com/anthropics/crypto-notes
- https://github.com/jaredec/todayinai/issues/316
