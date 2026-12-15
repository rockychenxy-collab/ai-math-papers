# Alpöge 宣称 abc 猜想等八项结果（41 项陈述经 Sutherland 独立机器核查）

- **日期**：2026-12-07（宣称）；2026-12-12 证明送交核查，2026-12-14 核查结果公布
- **作者/机构**：Levent Alpöge 与一位匿名同事（重度使用 Claude）
- **状态**：机器核查通过（Sutherland 独立复核 41/41）；陈述忠实性仅部分桥接；未同行评议；无人类可读论文

## 宣称内容

2026-12-07 在 X 宣称继 GRH 工作数日后得到：abc 猜想（数域上、一致、首阶最优，含 Szpiro）、有效 Roth（含子空间定理）、有效 Mordell（含 Shafarevich）、Vojta（含 Bombieri–Lang）、有效 Zilber–Pink（全部混合 Shimura 簇）、“绝对 shtuka”候选定义、扩展黎曼猜想新证明（加 Artin、Dedekind）、Skolem 问题可判定等推论。自述关键是“找到了正确的定义”。

## 证明路线 / 形式

最初仅公布定理陈述：41 个 Lean 文件、约 7,424 行，证明处全为 sorry 占位符。2026-12-12，Alpöge 把完整 Lean 证明（15 个项目、100,327 个模块、14,577,554 行，基于 Mathlib）送交 MIT 的 Andrew Sutherland，Sutherland 于 12-14 在其个人页面公布源码（14 个压缩包）与核查记录。代码内部名字被程序化替换为编号（如 `w490576.w765667`），无注释；Alpöge 称改名是为尽快外部化所作的程序化替换。

## 验证状态与进展

Sutherland 核查（页面最后更新 2026-12-14 16:28 UTC，检查用 Claude Code 运行）：每个项目在无网沙箱构建，目标定理与 12-07 公布的陈述文件逐字对照全部通过；`#print axioms` 显示 41 项均仅依赖 Lean 三条标准公理；Lean 内核接受全部证明，并以 leanchecker --fresh 与 lean4lean 两个独立内核从头重放（含 Mathlib，确认其与原版逐字节一致）。41 项中 15 项至少有一个检查器因自身上限（步数预算、递归深度等）中途停止但未拒绝任何内容，结论建立在陈述对照与内核接受之上。

陈述忠实性：Sutherland 另公布桥接文件，证明 Alpöge 的有理数 abc 陈述蕴含 Formal Conjectures 中的 abc 陈述、其扩展黎曼陈述蕴含 Formal Conjectures 的 ERH（限 `Type` 宇宙，Formal Conjectures 对所有宇宙量化）；其余 39 项陈述是否等于所宣称的猜想尚未审定。Sutherland 原话：检查表明 Lean 接受了已公布陈述的证明，陈述是否表达了意图是另一问题，未在此解决。

## 争议与限定

形式化通过不等于同行评议、不等于数学界接受。无论文、无人类可读证明，代码名字混淆使人工审读几乎不可行；多伦多大学 Daniel Litt 12-14 公开批评此举“反科学”，Alpöge 回应称模型能理解代码、不理解愤怒的原因。OpenAI 12-12 发布同题手稿并附 Lean 核查（见对应条目），优先权之争未决；Alpöge 12-13 称手握约一个月前 RFC 3161 时间戳，仍为本人说法。

## 来源

- https://www.scientificamerican.com/article/anthropics-game-changing-math-results-verified-by-independent-mathematician/
- https://sysnote.net/news/alpoge-s-abc-and-vojta-lean-proofs-pass-sutherland-s-checks-for-all-41-statement
- https://i10x.ai/news/abc-conjecture-proof-claim-claude-levent-alpoge-what-is-out
