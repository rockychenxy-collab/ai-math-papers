# k-full 数本原等差数列 A(k)=2（k≥4）的 Lean 内核验证宣称（Heddon，多模型）

- **日期**：2026-12-18（Hexagon v1）
- **作者/机构**：Chris Heddon（人类指导与审阅）；GPT-6 家族开发论证与 Lean 证明，Gemini 4 辅助，Claude 5 家族独立审阅
- **状态**：作者方机器核查（lean4checker 重放、标准公理）；无第三方独立核查；未同行评议

## 宣称内容

《An Unconditional Kernel-Verified Proof of A(k) = 2 for k ≥ 4 and Odd-5-Full Coprime Sums in Lean 4》（Hexagon 2612.03495v1）：k≥4 时不存在 k-full 正整数的本原三项等差数列，即 A(k)=A^∞(k)=2；并分类 odd-5-full 互素和 a+b=c 的唯一正解 a=b=1。

## 证明路线 / 形式

建立在 OpenAI openai/math 的循环谱高度比较基底上（移植适配 783 个文件），新增 1,564 个 Lean 模块；全部 2,351 个模块在 Lean 4.34.1 从零构建并经 lean4checker 以三条标准公理重放，无 sorry、无外部假设。作者明言并非每行证明都经人工阅读，正确性依赖 Lean 内核。

## 验证状态与进展

截至 2026-12-18 无第三方独立重建或专家审读；未同行评议。形式化通过不等于陈述忠实性经专家审定。

## 来源

- https://hexagonmath.org/2612.03495v1
- https://github.com/9mdlr975/coprime-three-ap-kfull
