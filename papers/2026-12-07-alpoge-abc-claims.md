# Alpöge 宣称 abc 猜想等八项结果（41 项陈述经 Sutherland 独立机器核查）

- **日期**：2026-12-07（宣称）；2026-12-12 证明送交核查，2026-12-14 核查结果公布
- **作者/机构**：Levent Alpöge 与一位匿名同事（重度使用 Claude）
- **状态**：机器核查通过（Sutherland 独立复核 41/41，12-16 可读版后全部检查器跑完）；另 62 项未公布定理中 60 项经同规格核查；陈述忠实性仅部分桥接；未同行评议；无人类可读论文

## 宣称内容

2026-12-07 在 X 宣称继 GRH 工作数日后得到：abc 猜想（数域上、一致、首阶最优，含 Szpiro）、有效 Roth（含子空间定理）、有效 Mordell（含 Shafarevich）、Vojta（含 Bombieri–Lang）、有效 Zilber–Pink（全部混合 Shimura 簇）、“绝对 shtuka”候选定义、扩展黎曼猜想新证明（加 Artin、Dedekind）、Skolem 问题可判定等推论。自述关键是“找到了正确的定义”。

## 证明路线 / 形式

最初仅公布定理陈述：41 个 Lean 文件、约 7,424 行，证明处全为 sorry 占位符。2026-12-12，Alpöge 把完整 Lean 证明（15 个项目、100,327 个模块、14,577,554 行，基于 Mathlib）送交 MIT 的 Andrew Sutherland，Sutherland 于 12-14 在其个人页面公布源码（14 个压缩包）与核查记录。代码内部名字被程序化替换为编号（如 `w490576.w765667`），无注释；Alpöge 称改名是为尽快外部化所作的程序化替换。

## 验证状态与进展

Sutherland 核查（页面最后更新 2026-12-14 16:28 UTC，检查用 Claude Code 运行）：每个项目在无网沙箱构建，目标定理与 12-07 公布的陈述文件逐字对照全部通过；`#print axioms` 显示 41 项均仅依赖 Lean 三条标准公理；Lean 内核接受全部证明，并以 leanchecker --fresh 与 lean4lean 两个独立内核从头重放（含 Mathlib，确认其与原版逐字节一致）。41 项中 15 项至少有一个检查器因自身上限（步数预算、递归深度等）中途停止但未拒绝任何内容，结论建立在陈述对照与内核接受之上。

陈述忠实性：Sutherland 另公布桥接文件，证明 Alpöge 的有理数 abc 陈述蕴含 Formal Conjectures 中的 abc 陈述、其扩展黎曼陈述蕴含 Formal Conjectures 的 ERH（限 `Type` 宇宙，Formal Conjectures 对所有宇宙量化）；其余 39 项陈述是否等于所宣称的猜想尚未审定。Sutherland 原话：检查表明 Lean 接受了已公布陈述的证明，陈述是否表达了意图是另一问题，未在此解决。

2026-12-16，Sutherland 发布可读版（github.com/AndrewVSutherland/alpoge-anon-claude，17:17 UTC 一次提交）：282,317 个编号名字换成可读名（2,193 个逐个选定并附说明，其余按签名/角色机器推断；改名可逆、能逐字节还原原档），并改 12 处证明使此前中途停止的检查器全部跑完（不改任何目标定理或声明的陈述）。更新后 41 项陈述对应的 59 个目标定理共 448 项检查 + 50 次全闭包重放全部通过，无检查器停止或触限。源码还证明了 62 项作者未公布的定理，Sutherland 为其中 60 项写了仅依赖 Mathlib 的独立陈述与桥接，480 项检查全部通过；含 Morton–Silverman 型一致有界性形状的预周期点上界、Frey–Mazur（ℚ，显式界）、Büchi 问题（ℤ）等。限定：这 60 项的陈述与命名由可读版选定、非作者宣称，是否等于所指猜想尚无具名专家公开审定；可读名是重构而非 Alpöge 原名，人类可读论文仍缺。

## 争议与限定

形式化通过不等于同行评议、不等于数学界接受。无论文、无人类可读证明，代码名字混淆使人工审读几乎不可行；多伦多大学 Daniel Litt 12-14 公开批评此举“反科学”，Alpöge 回应称模型能理解代码、不理解愤怒的原因。OpenAI 12-12 发布同题手稿并附 Lean 核查（见对应条目），优先权之争未决；Alpöge 12-13 称手握约一个月前 RFC 3161 时间戳，仍为本人说法。

## 来源

- https://www.scientificamerican.com/article/anthropics-game-changing-math-results-verified-by-independent-mathematician/
- https://sysnote.net/news/alpoge-s-abc-and-vojta-lean-proofs-pass-sutherland-s-checks-for-all-41-statement
- https://i10x.ai/news/abc-conjecture-proof-claim-claude-levent-alpoge-what-is-out
- https://sysnote.net/news/sutherland-s-readable-edition-of-alpoge-s-lean-282-317-coded-names-replaced-11-p
- https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html

## 2026-12-19 进展：Alpöge 道歉与「The Definition」说明

Lozano-Robledo 公开信签署 12-19 达 439 人（16 日 196、17 日 172、18 日 71；含学生与独立研究者，不全是数学家）。Alpöge 12-19 在 X 长帖道歉：称 Claude 密码学防护使清理 Lean 证明困难、被迫降级模型并程序化改名以便分享，「显然是个错误」「非常抱歉」，但仍称权衡正确；并称关键想法「The Definition」因担心加速密码学研究而未公开、无发布日期，同事 Luke Sernau 已为全部结果做出更可读 Lean（本人说法）。Anthropic 截至 12-19 仍无公开回应。此进展不改变机器核查通过、陈述忠实性部分桥接、未同行评议的状态。

- https://clashreport.com/world/articles/alpoge-apologizes-for-scrambled-ai-proofs-citing-claude-s-own-safeguards-lxlyx175ztc
- https://traictory.com/news/2026-12-19-alpoge-petition

## 2026-12-20 更新：Sernau 可读重写版核查

Luke Sernau 单树重写版（github.com/lsernau/abc-lean，commit 6b1a33c1a329）经 Sutherland 2026-12-20 00:04 UTC 更新核查：287 项定理、2,513 模块、558,981 行全部检查通过，仅三条标准公理；Sutherland 并在 Lean 中证明 Alpöge 41 项陈述中 40 项可由 abc-lean 定理推出。限定：src/Definitions 与教科书定义一致未形式证明；未同行评议。来源：https://math.mit.edu/~drew/abc-lean/ 、https://github.com/jaredec/todayinai/issues/294 。

## 2026-12-24 更新：公开信签署达 547 人

Lozano-Robledo 公开信截至 2026-12-24 报道签署 547 人（12-19 为 439 人），仍呼吁 Lean 社区不处理混淆代码；Anthropic 无公开回应见报。此进展不改变机器核查通过、陈述忠实性部分桥接、未同行评议的状态。来源：https://logicfoundry.app/2026/12/24/mathematicians-urge-lean-community-not-to-review-obfuscated-ai-proof-code/
