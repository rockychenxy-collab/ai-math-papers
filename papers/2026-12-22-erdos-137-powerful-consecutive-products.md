# Erdős 问题 #137（Erdős–Selfridge 强数连续乘积猜想）证否与 Lean 形式化宣称

- **日期**：2026-12-15 预印本、12-17 Lean 伴随版、12-22 在 X 公布
- **作者/机构**：Xiru An（Claude 与 ChatGPT 辅助，建于 OpenAI 12-14 两篇 openai/math 预印本）
- **状态**：仅声称·未验证；未同行评议

## 宣称内容

宣称否定回答 Erdős Problem #137：对任意正整数 a 与 k≥3，乘积 a(a+1)…(a+k−1) 中总有素数恰整除一次，故永不为 powerful 数（每素因子指数 ≥2）。

## 验证状态与进展

作者 Lean/AUDIT.md 报告 Lean 4.34.1 在 3,564 个打包模块上验证、仅三条标准公理，erdosproblems.ai 列为「Claimed, Disproved」；但论证依赖未经评审的 OpenAI 12-14 谱高度预印本，未经独立接受或重放。作者方形式化不等于独立验证。

## 来源

- https://github.com/dawncx0825/jsp-000141-erdos-137
- https://github.com/jaredec/todayinai/issues/318
