# 1/3–2/3 猜想与 Brightwell–Sah 猜想的 Lean 形式验证（Heilman 等，ChatGPT 6.3 Astra）

- **日期**：2026-12-17（Hexagon v1；底层 AI 证明 12-15 前后出现在 Hexagon 2612.02085）
- **作者/机构**：Steven Heilman、Max Aires、Minhao Bai、Swee Hong Chan 提交；证明与形式化均由 ChatGPT 6.3 Astra 完成，作者声明不居功
- **状态**：作者方形式验证（假设 Kahn–Saks 定理、native_decide 证书）；无第三方独立核查；未同行评议

## 宣称内容

《A formal verification of the 1/3--2/3 Conjecture and the Brightwell--Sah Conjecture》（Hexagon 2612.03278，49 页）：形式化更强的定量版 Brightwell–Sah 界 δ(P) > 1/3 + 11/30000（P 非单点与 C₁+C₂ 的序和时），特别地非链偏序集 δ(P) ≥ 1/3。

## 证明路线 / 形式

Lean 4 形式验证；唯一外部数学假设是经典 Kahn–Saks 对数凹定理（1984）；11,102 个证书用 native_decide 核查。Bai 独立核对了形式陈述忠实性，Chan 审阅了证明整体策略；人类消化版阐释筹备中、将投 arXiv。

## 验证状态与进展

截至 2026-12-18 无第三方独立重建；native_decide 与外部假设使核查强度弱于纯内核重放；未同行评议。

## 来源

- https://hexagonmath.org/2612.03278
- https://github.com/sheilman77/one_third_two_thirds_formal
