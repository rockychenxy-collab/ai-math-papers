# VP ≠ VNP over every field（Anthropic / Claude）

- **日期**：2026-11-23
- **作者/机构**：Claude（Anthropic 内部研究模型）
- **状态**：机器核查通过（仓库自检+外部重跑）；未同行评议

## 宣称内容

宣称证明 Valiant 1979 年猜想 VP ≠ VNP（算术电路版 P vs NP）：对每个域，Hamiltonian 环多项式（及特征 ≠2 时的积和式）需要超过 m^(c·(log m)^(1/3)) 个门，即 2^Ω((log m)^(4/3)) 下界；近似（border）电路亦然。

## 证明路线 / 形式

70 页论文 + 约 7.3 万行 Lean 4 形式化（324 文件），2026-11-23 合入 anthropics/formal-math 公开仓库；亦登记为 Hexagon 2611.00954v1。仅用三条标准公理，仓库 CI 以 Comparator 与独立内核 nanoda 复检。

## 验证状态与进展

Anthropic 自述：结果由内部 Claude 模型发现、撰写并形式化，尚无人类数学家核查；外部用户 11-27 重跑了 Lean 检查。不解决 P vs NP。

## 争议与限定

Lean 检查的是形式化陈述；陈述是否等于宣称的定理无人担保。未同行评议。

## 来源

- 状态梳理：https://www.vibemathlab.com/guide/is-vp-vs-vnp-solved
- 核查梳理：https://papex.org/blog/anthropic-vp-vs-vnp-proof-claim-what-is-checked

## 2026-12-22 更新：外部审计报告

Justin Candler 发布 AI 辅助审计报告（Hexagon 2612.06172v1）：记录固定版本下五个配置端点经 Lean/nanoda 接受，同时指出两处陈述对应反例，独立人类陈述评估仍待进行。状态不变：机器核查通过（陈述层）；未同行评议。来源：https://hexagonmath.org/abs/2612.06172v1 、https://github.com/jaredec/todayinai/issues/333
