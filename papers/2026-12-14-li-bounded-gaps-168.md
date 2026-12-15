# 有界素数间隙 H₁ ≤ 168 的第二条路线（Xinrui Li 等，Kimi 主导）

- **日期**：2026-12-14（Hexagon 2612.01881 v1；v3 于 2026-12-15 更新标题）
- **作者/机构**：Xinrui Li 提交；来源声明称 Kimi K3.1 Pro 设计路线、完成主要推导与形式化组装，GPT 6.2 Astra 独立审计，MiniMax M4 参与形式翻译，Xinrui Li 提供提示并组织工作
- **状态**：仅声称·未验证；未同行评议；Lean 组装非端到端形式证明

## 宣称内容

《Prime gaps of at most 168 from a 37-dimensional sieve: Finite integral certification and a Lean assembly》（52 页）宣称无条件证明 $H_1\le 168$，与 12-13 Song Yue 的 168（见对应条目）同界、同为直径 168 的 37 元容许元组 $\{0,6,10,\ldots,168\}$，是同一纪录的第二条声称路线，不构成进一步刷新。

## 证明路线 / 形式

在 37 个除数坐标上构造固定筛法，用有限域、Fourier 与三因子估计的已发表结果的精确特化，加有限积分证书（归一化盈余 $0.000596362134$）。Lean 4.35.0 的“形式组装”把外部解析与数值陈述作为显式定理参数传入，只验证有限代数、分布接口、数值比较与到连续素数的传递——即解析输入本身不在 Lean 内证明，组装通过不等于全证明机器核查。源码与证书公开于 github.com/Clrs17/PrimeGaps168。

## 验证状态与进展

截至 2026-12-15 无独立验证报告、无同行评议；MathWorld 仍注 168 的完整论证未经独立验证。经同行评审的纪录仍是 Polymath8b 的 246；孪生素数猜想（$H_1=2$）远未解决。

## 争议与限定

与 Song Yue 版的区别：本条为 AI 主导（来源声明自述）、页数短得多且附 Lean 组装与可复现证书；但解析输入以参数形式假设，核查强度弱于端到端形式化。两条 168 声称互相不构成验证。

## 来源

- https://hexagonmath.org/2612.01881v1
- https://mathworld.wolfram.com/BoundedGapsBetweenPrimes.html
