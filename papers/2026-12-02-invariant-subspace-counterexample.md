# 不变子空间问题反例（Claude 5 页论文）及后续

- **日期**：2026-12-02
- **作者/机构**：Claude（Anthropic，唯一署名作者）
- **状态**：机器核查通过（仓库自检）；人类审阅进行中；未同行评议

## 宣称内容

宣称构造 ℓ² 上有界算子 T（‖T‖≤1），仅有 {0} 与 ℓ² 两个闭不变子空间，即不变子空间问题在 Hilbert 空间上的答案是否定的；与 2023 年两篇声称答案为“是”的预印本相反。

## 证明路线 / 形式

5 页论文 + 3640 行 Lean 4 形式化，2026-12-02 发布于 Anthropic formal-math 仓库；通过 Comparator 与独立第二内核 nanoda 自检，仅用三条标准公理。陶哲轩 12-06 直播通读并接受反例构造。

## 验证状态与进展

后续：Badea 的详解与拟幂零加强版（Hexagon 2612.00458）；Reis 不变子集版本（Palomar 已验证其 Lean 证明）；Tradacete 正算子版本（Hexagon 2612.00658，称 GPT-6.2 Astra 得到并形式化，若成立证否 Abramovich–Aliprantis 猜想）；Tomar 有限格后续（Hexagon 2612.01490，条件性）。MathWorld 注：独立专家审阅尚未见记录。

## 争议与限定

形式化通过机器检查不等于数学界接受；后续工作均为条件性或未评审。

## 来源

- https://mathworld.wolfram.com/InvariantSubspaceProblem.html
- https://hexagonmath.org/2612.01490v1
