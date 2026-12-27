# OpenAI 手稿族 385：比尔猜想、费马大定理新证明与 Erdős–Mollin–Walsh 猜想

- **日期**：2026-12-14（手稿日期；2026-12-15 07:46 UTC 合入 openai/math 公开仓库）
- **作者/机构**：OpenAI（未具名未发布内部模型）
- **状态**：比尔猜想与费马大定理的 Lean 证明经 Sutherland 独立机器核查全部通过（2026-12-15）；未同行评议；其余主结果未形式化、仅声称

## 宣称内容

手稿族 385 共 4 篇，延续 12-12 批次的算术张量几何，研究完全幂之和与幂强整数（powerful numbers）之间的间隙：

- 《Beal's conjecture and primes of order three》（45 页）：宣称证明比尔猜想（1993 年提出，悬赏 100 万美元）——正整数 $x^i+y^j=z^k$、$i,j,k\ge 3$ 时 $x,y,z$ 必有公共素因子；等指数情形给出费马大定理的新证明；另宣称解决正 Nagell–Ljunggren 方程与有理数上的带符号 Catalan 方程。
- 《The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions》（187 页）：宣称不存在三个连续的幂强整数（每个素因子至少出现两次），且更强地，幂强数三项等差数列的公差至少为 3。
- 另两篇（162 页、207 页）为上述证明所用的高度不等式与算术张量几何基础：《Simultaneous adelic comparison and arithmetic tensor geometry》《Absolute spectral height inequalities on the projective line》。

仓库目录由此增至 752 篇手稿、380 个结果族。OpenAI 仍称这批为“原始研究数据、非打磨过的学术论文”，全库约 42% 顶层结果有 Lean 形式化，未形式化部分可能有误。

## 证明路线 / 形式

比尔论文的路线：无公共素因子的反例中各项均为 3-满数；至少两项为 4-满时各项小于 $2^{57}$，可由计算机穷举排除；剩余情形为两个立方之和 $x^3+y^3=z^k$，在 Eisenstein 整数中分解处理。论文称不使用 12-12 的 abc 显式界（该界为 2 的幂塔，远超可搜索范围）。

Lean 形式化只覆盖比尔猜想与费马大定理，且 OpenAI 自注“Lean 证明与第一篇论文的证明不同”，其余三篇的主结果（含 Erdős–Mollin–Walsh）不在形式化范围内。比尔目标陈述仅五行（源自 DeepMind Formal Conjectures 的表述），只用正整数、幂与最大公约数，陈述忠实性易于审计；费马大定理用 Mathlib 自有定义。

## 验证状态与进展

2026-12-15，Vibe Math Lab 作者（自述非数论专家）在其个人电脑上外部构建了该 Lean 证明：取仓库 12-14 提交 d8a83e9、钉住的 Lean v4.34.1 与库版本、未改动任何文件，比尔与费马目标共 5,240 个构建步骤 24 分钟无错误完成；`#print axioms` 显示仅依赖 Lean 三条标准公理（propext、Classical.choice、Quot.sound），无 sorry、无额外假设；目标陈述在仅加载 Mathlib 与加载全部 OpenAI 代码两种情形下展开逐字一致。构建日志与命令公开于 Zenodo，可复现。

限定：这是一台机器、一个 Lean 内核的一次构建；未运行 OpenAI 官方 Comparator（需 Linux 沙箱）；无第二独立检查器；尚无具名数论专家发表对证明（论文约 600 页或 Lean 路线）的审读意见。

2026-12-15 15:21 UTC（北京时间 23:21），MIT 的 Andrew Sutherland 公布独立核查结果：925 个模块、176,218 行 Lean，无网沙箱重建、Lean 内核与 lean4lean 等独立检查器重放全部通过，比尔与费马两定理仅依赖三条标准公理；比尔陈述与 DeepMind Formal Conjectures 表述逐字一致。Sutherland 同时注明：查的是 OpenAI challenge 文件里的陈述，陈述是否等于论文所称是另一问题；且 Lean 路线与 45 页论文路线不同，核查不为论文论证背书。状态由此由「一处外部构建通过」更新为「机器核查通过（独立复核）」；仍无专家审读、未同行评议，比尔奖的发表+两年接受条件未启动。Erdős–Mollin–Walsh、Nagell–Ljunggren、带符号 Catalan 等未形式化结果仍为未验证的声称。比尔奖按 AMS 规则要求在受尊重的同行评议期刊发表并获数学界普遍接受至少两年，仓库发布远未满足。

## 争议与限定

机器核查通过只说明 Lean 接受了该五行陈述的证明，不等于同行评议、不等于数学界接受；Lean 路线与论文路线不同且无人解释其为何成立，人类理解仍缺位。B站标题“AI又攻克了价值百万美元的数学难题：比尔猜想”为 UP主说法。

## 来源

- https://vibemathlab.com/news/beal-conjecture-fermat-last-theorem-openai-lean-claim-2026-12 （含外部构建记录与 Zenodo 日志链接）
- https://www.orcarouter.ai/zh-CN/blog/openai-unreleased-model-beal-conjecture-proof
- https://github.com/openai/math
- https://cairn-commons.com/guides/beal-conjecture-proof-claim-december-2026
- https://papex.org/blog/beal-conjecture-openai-proof-claim-lean

2026-12-26 更新：族 385 中的 Erdős–Mollin–Walsh 猜想（无三连续强整数，Erdős #364）获第三方 Lean 形式化（Xiru An，1,553 模块，作者称仅标准公理、leanchecker 重放与隔离重建；仓库 12-15 建、Formal Conjectures PR 12-22 开、12-26 公布）。状态：第三方形式核查（Lean 层）；Formal Conjectures 维护者未评审，论文未同行评议。来源：https://github.com/dawncx0825/JSP-000300-Lean 、https://github.com/jaredec/todayinai/issues/377 。
