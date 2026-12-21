# OpenAI 手稿族 382：Schanuel 猜想等超越数论 8 篇

- **日期**：2026-12-12
- **作者/机构**：OpenAI（未具名未发布内部模型）
- **状态**：机器核查通过（独立复核，陈述层）；未同行评议

## 宣称内容

2026-12-12 向 openai/math 新增 12 篇手稿（手稿日期 12-11），其中超越数论族 382 共 8 篇，声称证明 Schanuel 猜想（21 页，若成立则 e、π、log π、e^π、π^e 联合代数无关）、p 进 Schanuel、阿贝尔簇 Mumford–Tate、奇 zeta 值代数无关、Leopoldt 与 Gross–Kuz'min 等。

## 证明路线 / 形式

OpenAI 自称这批为“原始研究数据、非打磨过的学术论文”，全库约 42% 顶层结果有 Lean 形式化，未形式化部分可能有误。

## 验证状态与进展

Sutherland（MIT）独立机器核查：Schanuel 陈述通过多重检查器、仅用三条标准公理。2026-12-19 20:13 UTC 更新：全部检查完成，9 项挑战（含与 Formal Conjectures 一致的 Schanuel、AlgebraicIndependenceEPi、FourExponentials）在 5,993 模块、1,410,020 行 Lean 上全过，14 个定理仅依赖三条标准公理，全闭包 lean4lean 重放通过（单进程 Lean 内核全闭包重放内存不足）。核查者明确：查的是 challenge 文件里的陈述，陈述是否等于论文所称的猜想尚未由数学家审定。

## 争议与限定

形式化通过不等于数学界接受；数学结论仍为未验证的声称层级（陈述忠实性待审）。

## 来源

- https://github.com/openai/math/blob/main/history.md#december-12-2026

- https://math.mit.edu/~drew/schanuel/
