# AI × 数学论文与证明宣称追踪

整理 2026-11-20（Alpöge 与 Claude 公布黎曼猜想证明）至今，AI 参与的数学论文、手稿与证明宣称：宣称了什么、证明以什么形式存在、验证走到了哪一步。

本仓库只收录公开信息与链接，不转载论文 PDF 全文。条目来自每日 AI×数学动态追踪与黎曼猜想追踪的核查记录；B站 UP主「分析学爱好者」的视频标题是其个人表述，不作为事实依据，底层论文/证明的状态以本仓库标注为准。

## 状态分级（严格区分）

- **机器核查通过**：Lean 等形式化证明被独立重建/多重检查器接受。只说明形式化陈述被证明，**不等于**陈述等于所宣称的定理，**不等于**同行评议，**不等于**数学界接受。
- **预印本·未同行评议**：有完整文本公开，但未经期刊评审。
- **仅声称·未验证**：只有宣称（或只有定理陈述、无证明），外界无法核查。
- **条件性结果**：结论依赖未证假设（如 GRH），假设本身未被证明。
- **草稿·已发现问题**：作者或核查者已确认存在问题、需大改。

## 维护规则

- 新论文经 B站视频或检索发现后，核实原始来源（论文/仓库/作者声明）再追加：`papers/<YYYY-MM-DD>-<slug>.md` 一篇一文件，同步更新下方索引表与 `references.bib`。
- 状态变化（独立核查、同行评议、纠错、撤回、Clay 等机构决定）以新提交更新对应笔记，并保留变化日期。
- 纯新闻评论、回顾性文章不收录；只收有明确论文/手稿/证明宣称的条目。
- BibTeX 中信息不全的字段留空并注释，不编造 DOI/arXiv 号。

## 总索引（30 条，截至 2026-12-17）

| 日期 | 论文/宣称 | 作者/机构 | 状态 | 笔记 |
|---|---|---|---|---|
| 2026-11-20 | 黎曼猜想与 Dirichlet L-函数广义黎曼猜想的证明（Alpöge–Claude） | Levent Alpöge（Anthropic）与 Claude | 机器核查通过（独立复核）；未同行评议；Clay 未决定 | [笔记](papers/2026-11-20-alpoge-claude-riemann-grh.md) |
| 2026-11-20 | 广义黎曼猜想的 940 页人类手写证明（Masullo） | Alessandro Masullo（经斯坦福 Ravi Vakil 发布） | 草稿·已发现问题；未达投稿状态 | [笔记](papers/2026-11-20-masullo-grh-manuscript.md) |
| 2026-11-20 | 四维杨-米尔斯场严格构造的部分进展（OpenAI 与 Sussman–Alpöge） | OpenAI 内部模型；Ethan Sussman、Levent Alpöge（Claude） | 仅声称·未同行评议；千禧年奖未达成 | [笔记](papers/2026-11-20-yang-mills-partial-progress.md) |
| 2026-11-23 | VP ≠ VNP over every field（Anthropic / Claude） | Claude（Anthropic 内部研究模型） | 机器核查通过（仓库自检+外部重跑）；未同行评议 | [笔记](papers/2026-11-23-anthropic-vp-vnp.md) |
| 2026-11-23 | VP and VNP are different（OpenAI） | OpenAI（未具名内部模型） | 仅声称·未独立验证；未同行评议 | [笔记](papers/2026-11-23-openai-vp-vnp.md) |
| 2026-11-25 | Google Cogentic 六篇 AI 生成数学论文 | Google Research / DeepMind（Cogentic 多智能体系统，Gemini 4） | 仅声称·未验证；Lean 形式化未公开 | [笔记](papers/2026-11-25-google-cogentic-six-papers.md) |
| 2026-11-26 | 陈氏「1+2」在 GRH 下推广到全部偶数（Goldbach Research 等） | Zihao Shen、Nero Ziyu Li（Our Proof）；Goldbach Research 贡献者 | 条件性结果（依赖 GRH）；未同行评议 | [笔记](papers/2026-11-26-chen-1plus2-grh-extension.md) |
| 2026-11-27 | 黎曼猜想的完整人类可读书面证明（Baiying Liu） | Baiying Liu（普渡大学） | 预印本·未同行评议；阐释进展 | [笔记](papers/2026-11-27-liu-written-proof-rh.md) |
| 2026-11-30 | 格密码四篇论文（Anthropic） | Anthropic | 已发布；独立评估称无实质威胁 | [笔记](papers/2026-11-30-anthropic-lattice-cryptography.md) |
| 2026-12-01 | abc 猜想的次指数界（Pasten，人类作者·对照条目） | Héctor Pasten | 预印本·未同行评议（完整证明已公开） | [笔记](papers/2026-12-01-pasten-abc-bound.md) |
| 2026-12-01 | 有界素数间隙 H₁ ≤ 176（Song–Yue） | Zhao Song、Song Yue | 预印本·未同行评议 | [笔记](papers/2026-12-01-song-yue-bounded-gaps-176.md) |
| 2026-12-02 | 不变子空间问题反例（Claude 5 页论文）及后续（含陶哲轩 35 页阐释） | Claude（Anthropic，唯一署名作者） | 机器核查通过（仓库自检）；陶哲轩阐释非评议、仍有小步未走完；未同行评议 | [笔记](papers/2026-12-02-invariant-subspace-counterexample.md) |
| 2026-12-02 | 腾讯混元 Hy4 / HYM140 开放数学题基准 | 腾讯混元 | 厂商自报·待独立核验 | [笔记](papers/2026-12-02-tencent-hym140.md) |
| 2026-12-04 | 光滑四维庞加莱猜想证否宣称（OpenAI 六篇手稿） | OpenAI；Anthropic（Alpöge）有类似构造 | 单个 exotic 球面经独立机器复核；无穷族未验证；未同行评议 | [笔记](papers/2026-12-04-openai-smooth-poincare-disproof.md) |
| 2026-12-05 | DeepMind Formal Papers：约 2.8 万篇论文的 Lean 4 形式化库 | Google DeepMind | 工具/资源发布（自称预期有错） | [笔记](papers/2026-12-05-formal-papers.md) |
| 2026-12-06 | 正特征奇点消解的匿名 Lean 证明（约 450 万行） | 匿名寄件人（经 Bhargav Bhatt、János Kollár 公布） | 机器核查通过（Comparator 对照）；作者与 AI 参与未知；未同行评议 | [笔记](papers/2026-12-06-resolution-of-singularities-anonymous.md) |
| 2026-12-07 | Alpöge 宣称 abc 猜想等八项结果（41 项陈述经 Sutherland 独立机器核查，另 60 项未公布定理同规格通过） | Levent Alpöge 与一位匿名同事（重度使用 Claude） | 机器核查通过（独立复核 41/41，12-16 可读版后检查器全部跑完）；陈述忠实性仅部分桥接；未同行评议 | [笔记](papers/2026-12-07-alpoge-abc-claims.md) |
| 2026-12-07 | 对称 q-稳定性猜想全区间证明（Google 团队） | Adel Javanmard、Vahab Mirrokni、David P. Woodruff（Google） | 预印本·作者方机器核查；无独立重建；未同行评议 | [笔记](papers/2026-12-07-q-stability.md) |
| 2026-12-10 | 四圈检测的超线性量子查询下界（Troy Lee） | Troy Lee | 预印本·未同行评议 | [笔记](papers/2026-12-10-troy-lee-four-cycle.md) |
| 2026-12-10 | Nous Research Proof Finder 及 12 项结果 | Nous Research | 工具已发布；12 项结果为未验证的声称 | [笔记](papers/2026-12-10-nous-proof-finder.md) |
| 2026-12-11 | Corrádi–Kátai 猜想在 GRH 下的 Lean 4 形式证明 | Xidan Song 提交（Goldbach Open Conjecture Platform 与知乎 AI4S 社区） | 条件性结果（依赖 GRH）；预印本·未同行评议 | [笔记](papers/2026-12-11-corradi-katai-grh.md) |
| 2026-12-12 | OpenAI 手稿族 382：Schanuel 猜想等超越数论 8 篇 | OpenAI（未具名未发布内部模型） | 机器核查通过（独立复核，陈述层）；未同行评议 | [笔记](papers/2026-12-12-openai-schanuel-family.md) |
| 2026-12-12 | OpenAI 手稿族 383：abc 显式界、Vojta、有效 Zilber–Pink | OpenAI（未具名未发布内部模型） | 机器核查通过（独立复核，陈述层；12-12 被拒的五项挑战现全部通过）；未同行评议 | [笔记](papers/2026-12-12-openai-abc-vojta-zilberpink.md) |
| 2026-12-12 | OpenAI 手稿族 384：扩展黎曼猜想（Dedekind zeta）145 页 | OpenAI（未具名未发布内部模型） | 机器核查通过（两处独立复核）；未同行评议；Clay 未决定 | [笔记](papers/2026-12-12-openai-extended-riemann.md) |
| 2026-12-13 | 有界素数间隙 H₁ ≤ 168（Song Yue） | Song Yue | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-13-song-yue-bounded-gaps-168.md) |
| 2026-12-14 | OpenAI 手稿族 385：比尔猜想、费马大定理新证明与 Erdős–Mollin–Walsh 猜想 | OpenAI（未具名未发布内部模型） | 比尔/费马 Lean 证明经 Sutherland 独立机器核查全部通过；其余主结果仅声称；未同行评议 | [笔记](papers/2026-12-14-openai-beal-family.md) |
| 2026-12-14 | 有界素数间隙 H₁ ≤ 168 的第二条路线（Xinrui Li 等，Kimi 主导） | Xinrui Li 提交（Kimi K3.1 Pro 主导，GPT 6.2 Astra 审计） | 仅声称·未验证；Lean 组装非端到端；未同行评议 | [笔记](papers/2026-12-14-li-bounded-gaps-168.md) |
| 2026-12-15 | 有界素数间隙 H₁ ≤ 162（Song Yue）及附录蕴含 ≤158 | Song Yue；金杭 裘（GPT-6.3 Astra 实质参与） | 仅声称·未验证；158 为条件性蕴含、非独立验证；未同行评议 | [笔记](papers/2026-12-15-song-yue-bounded-gaps-162.md) |
| 2026-12-16 | Brocard–Ramanujan 问题（n!+1 为平方数）的 Lean 证明宣称 | Florent Tariolle（GPT-6.3 Astra 智能体）；Dave Goel、Alex Berish 等同期宣称 | 机器核查通过（独立重建，陈述与 Formal Conjectures 对照一致）；关键不等式人类论述未审；未同行评议 | [笔记](papers/2026-12-16-brocard-ramanujan-lean.md) |
| 2026-12-16 | 有界素数间隙 H₁ ≤ 158（Song Yue 全文版） | Song Yue | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-16-song-yue-bounded-gaps-158.md) |
