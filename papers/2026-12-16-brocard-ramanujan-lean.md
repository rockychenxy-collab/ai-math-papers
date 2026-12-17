# Brocard–Ramanujan 问题（n!+1 为平方数）的 Lean 证明宣称

- **日期**：2026-12-15（多条宣称）；2026-12-16（Tariolle arXiv 版）；2026-12-17（独立重建报告）
- **作者/机构**：Florent Tariolle（GPT-6.3 Astra 智能体撰写）；Dave Goel、Alex Berish、Kika Zen-U Hotta 等同期独立宣称（均用 AI 工具）
- **状态**：机器核查通过（独立重建，陈述与 Formal Conjectures 逐项对照）；关键高度不等式的人类论述未同行评议；未同行评议

## 宣称内容

Brocard 问题（1876，Ramanujan 1913 独立提出）：n!+1=m² 的正整数解只有 (n,m)=(4,5)、(5,11)、(7,71)。2026-12-15 起多组宣称解决该问题，共同依赖 OpenAI 12-14 比尔猜想工作中形式化的循环谱高度不等式：对 (m−1)/2 与 (m+1)/2 两个连续互素因子双向应用该不等式，把 n 压到有限范围，再以模证书排除剩余区间。

## 证明路线 / 形式

Tariolle《A Lean Proof of the Brocard-Ramanujan Conjecture》（arXiv:2612.26449v1，12-16 提交）：n≥15 时双向应用六次循环谱高度不等式得 n<10⁶，Lean 内核内模证书排除 8≤n<10⁶，完整分类仅依赖 Lean 三条标准公理、无额外假设。Goel 版（Hexagon，12-15，19 页）走 Q(√3) 十二次根构造，Lean 核查的是解析归约到引用结果与有限模检查；Berish、Hotta 版同为 12-15 发布。

## 验证状态与进展

2026-12-17，erdosproblemaday 独立重建 Tariolle 版：从源码构建、空环境重查、陈述与 Formal Conjectures 逐项对照一致、证书逐素数复核；Palomar Registry 12-15 管线以三个检查器（Lean 默认内核、con-ron、nanoda）接受。限定：所依赖的 OpenAI 高度不等式其人类可读论述尚无已知人类审阅者，形式化通过不等于同行评议、不等于数学界接受。

## 来源

- https://arxiv.org/abs/2612.26449v1
- https://erdosproblemaday.com/day/398-brocard-factorial-plus-one-square-lean-rebuilt
- https://hexagonmath.org/2612.02559
