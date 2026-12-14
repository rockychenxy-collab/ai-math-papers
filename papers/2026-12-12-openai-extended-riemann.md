# OpenAI 手稿族 384：扩展黎曼猜想（Dedekind zeta）145 页

- **日期**：2026-12-12
- **作者/机构**：OpenAI（未具名未发布内部模型）
- **状态**：机器核查通过（两处独立复核）；未同行评议；Clay 未决定

## 宣称内容

《The extended Riemann hypothesis for Dedekind zeta functions》145 页：任意数域 Dedekind zeta 函数非平凡零点实部均为 1/2，经典黎曼猜想为有理数域特例；Lean 形式化另含 GRH、Hecke 与 Artin L-函数陈述。

## 证明路线 / 形式

继 Alpöge–Claude（11-20）之后第二个独立的、机器已验的黎曼猜想证明路线，范围更广（ERH），并附人类可读手稿。

## 验证状态与进展

Sutherland 核查全部通过：1,081 个模块、199,784 行 Lean，沙箱构建 0 错误，5 个定理仅依赖三条标准公理，Lean 内核与 lean4lean 重放及 Comparator、nanoda 等独立核查器均通过；Rubinstein 独立复核亦全过。限定：所核查的是 challenge 文件中的陈述，陈述与论文宣称是否一致未被核查定论，ERH 等自写定义的忠实性仍待专家审读。Clay 仍列 Active，无新表态。

## 争议与限定

不是同行评议发表，不是 Clay 决定；机器已验 ≠ 数学界接受。

## 来源

- https://github.com/openai/math/blob/main/history.md#december-12-2026
- https://math.mit.edu/~drew/erh
