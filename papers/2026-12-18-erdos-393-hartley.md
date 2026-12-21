# Erdős 问题 #393 Lean 4 解决宣称（Hartley，Claude Opus 5.5）

- **日期**：2026-12-18 首次公开（GitHub 仓库；12-19 leads 记录）
- **作者/机构**：Jonathan S. Hartley；Claude Opus 5.5，基于 OpenAI openai/math 比尔高度不等式形式化
- **状态**：仅声称·作者方 Lean 形式化；无公开 CI、无独立审读；未同行评议

## 宣称内容

宣称以 OpenAI 比尔工作的谱高度不等式在 Lean 4 形式化解决 Erdős #393（f(n)→∞、f(n)/n→1、n−f(n) 无界但 O(log n) 等），并独立重证 Brocard–Ramanujan（#398），另有 #373、#977 与 Dąbrowski 方程部分结果。

## 证明路线 / 形式

作者自报 Challenge.lean 外 0 sorry、仅三条标准公理；leads 抽查两文件无 sorry/自加公理，但无公开 CI 运行或独立数学审读。依赖的比尔高度不等式人类论述本身未审（见 Brocard 条目）。

## 验证状态与进展

截至 2026-12-19 未同行评议；作者方形式化不等于独立验证。

## 来源

- https://github.com/jon-hartley/brocard-ramanujan-erdos393
- https://github.com/jaredec/todayinai/issues/267
