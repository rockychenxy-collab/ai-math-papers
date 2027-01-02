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

## 总索引（168 条，截至 2027-01-02）

| 日期 | 论文/宣称 | 作者/机构 | 状态 | 笔记 |
|---|---|---|---|---|
| 2026-11-20 | 黎曼猜想与 Dirichlet L-函数广义黎曼猜想的证明（Alpöge–Claude） | Levent Alpöge（Anthropic）与 Claude | 机器核查通过（独立复核）；未同行评议；Clay 未决定 | [笔记](papers/2026-11-20-alpoge-claude-riemann-grh.md) |
| 2026-11-20 | 广义黎曼猜想的 940 页人类手写证明（Masullo） | Alessandro Masullo（经斯坦福 Ravi Vakil 发布） | 草稿·已发现问题；未达投稿状态 | [笔记](papers/2026-11-20-masullo-grh-manuscript.md) |
| 2026-11-20 | 四维杨-米尔斯场严格构造的部分进展（OpenAI 与 Sussman–Alpöge） | OpenAI 内部模型；Ethan Sussman、Levent Alpöge（Claude） | 仅声称·未同行评议；千禧年奖未达成 | [笔记](papers/2026-11-20-yang-mills-partial-progress.md) |
| 2026-11-23 | VP ≠ VNP over every field（Anthropic / Claude） | Claude（Anthropic 内部研究模型） | 机器核查通过（仓库自检+外部重跑）；未同行评议 | [笔记](papers/2026-11-23-anthropic-vp-vnp.md) |
| 2026-11-23 | VP and VNP are different（OpenAI） | OpenAI（未具名内部模型） | 仅声称·未独立验证；未同行评议 | [笔记](papers/2026-11-23-openai-vp-vnp.md) |
| 2026-11-25 | Google Cogentic 六篇 AI 生成数学论文 | Google Research / DeepMind（Cogentic 多智能体系统，Gemini 4） | 仅声称·未同行评议；12-18 Google 官方博客称专家验证或 Lean 核查（自述） | [笔记](papers/2026-11-25-google-cogentic-six-papers.md) |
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
| 2026-12-15 | Carmichael 数计数 Erdős 猜想的第二证明（Granville 与 Claude） | Andrew Granville with Claude | 预印本·未同行评议；Pomerance 部分条件性 | [笔记](papers/2026-12-15-granville-claude-carmichael.md) |
| 2026-12-16 | Brocard–Ramanujan 问题（n!+1 为平方数）的 Lean 证明宣称 | Florent Tariolle（GPT-6.3 Astra 智能体）；Dave Goel、Alex Berish 等同期宣称 | 机器核查通过（独立重建，陈述与 Formal Conjectures 对照一致）；关键不等式人类论述未审；未同行评议 | [笔记](papers/2026-12-16-brocard-ramanujan-lean.md) |
| 2026-12-16 | 有界素数间隙 H₁ ≤ 158（Song Yue 全文版） | Song Yue | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-16-song-yue-bounded-gaps-158.md) |
| 2026-12-16 | Hadwiger 猜想方向首个线性界 χ(G) ≤ 3t−2（Norin，GPT-6.3 Astra） | Sergey Norin | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-16-norin-hadwiger-linear-bound.md) |
| 2026-12-16 | Maddux 灵活原子猜想（1994）证明宣称（Winkler，ChatGPT 6.3 Astra） | Paul Winkler | 预印本·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-16-winkler-flexible-atom.md) |
| 2026-12-16 | Bhargava 等三篇 AI 辅助论文：S6 六次域判别式密度、Cohen–Lenstra 3/5-挠情形 | Manjul Bhargava、Robert Lemke Oliver、Fatemehzahra Janbazi（Claude Fable、ChatGPT 辅助） | 预印本·未同行评议；人类理解「some parts」 | [笔记](papers/2026-12-16-bhargava-three-papers.md) |
| 2026-12-17 | 精确欧氏 CVP 突破 2ⁿ 屏障宣称（Gao–Hu，ChatGPT 6.3 Astra） | Yiming Gao、Honggang Hu | 仅声称·未验证；作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-17-gao-hu-cvp-2n-barrier.md) |
| 2026-12-17 | 1/3–2/3 与 Brightwell–Sah 猜想的 Lean 形式验证（Heilman 等） | Heilman、Aires、Bai、Chan（证明与形式化为 ChatGPT 6.3 Astra） | 作者方形式验证（假设 Kahn–Saks、native_decide）；未同行评议 | [笔记](papers/2026-12-17-one-third-two-thirds-formal.md) |
| 2026-12-17 | Onsager 猜想临界指数 Besov 情形构造宣称（Cheskidov，Codex 辅助） | Alexey Cheskidov | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-17-cheskidov-onsager-critical.md) |
| 2026-12-17 | 加性基猜想证明公告（Lowen–Zhu，重度 AI 辅助） | Chayim Lowen、Daniel G. Zhu | 仅声称·未验证（1 页公告，阐释撰写中） | [笔记](papers/2026-12-17-lowen-zhu-additive-basis.md) |
| 2026-12-17 | Anthropic Rattle / AnTT 可验证系统语言与证明助手 | Anthropic | 工具发布（研究预览，未审计、自承有漏洞） | [笔记](papers/2026-12-17-anthropic-rattle-antt.md) |
| 2026-12-17 | Cheng–Yau 猜想解决宣称（Hsiao 等，ChatGPT 6 实质协助） | Chin-Yu Hsiao、Xiaojun Huang、Xiaoshan Li、Guokuan Shao | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-17-cheng-yau-conjecture.md) |
| 2026-12-17 | Hartvigsen 猜想证明宣称：加权无三角 2-匹配（Mömke） | Tobias Mömke（ChatGPT 辅助） | 预印本·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-17-hartvigsen-conjecture.md) |
| 2026-12-17 | 加性基猜想完整证明宣称（Keevash，ChatGPT 合作） | Peter Keevash | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-17-keevash-additive-basis.md) |
| 2026-12-17 | 半定规划可行性几乎总是多项式时间宣称（Tang–Lim） | Tianyun Tang、Lek-Heng Lim（AI 辅助） | 预印本·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-17-sdp-feasibility-polynomial.md) |
| 2026-12-17 | MMSE 猜想证否宣称（Lara Benitez，多模型辅助） | Jose Antonio Lara Benitez | 预印本·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-17-mmse-conjecture-disproof.md) |
| 2026-12-18 | k-full 数本原等差数列 A(k)=2（k≥4）Lean 内核验证宣称（Heddon） | Chris Heddon（GPT-6/Gemini 4/Claude 5） | 作者方机器核查（lean4checker 重放）；未同行评议 | [笔记](papers/2026-12-18-heddon-kfull-ap.md) |
| 2026-12-18 | Erdős–Nešetřil 猜想大 Δ 情形证明宣称 | Ramon I. Garcia、Bernard Lidický、Abhishek Methuku | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-18-erdos-nesetril-strong-edge-colouring.md) |
| 2026-12-18 | 三维 Euler 有限时间爆破构造宣称（Bang–Cheskidov） | Jeaheang Bang、Alexey Cheskidov（Codex 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-18-bang-cheskidov-euler-blowup.md) |
| 2026-12-18 | 确定性动态字典近紧界宣称（GPT 6.3 Astra） | Yang Hu、John Kuszmaul、William Kuszmaul、Jingxun Liang | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-18-dynamic-dictionaries.md) |
| 2026-12-18 | Erdős 平面不同距离猜想证明宣称（GPT-6.3 Astra） | Liam Price 投稿（GPT-6.3 Astra） | 仅声称·未验证；人类理解 none | [笔记](papers/2026-12-18-erdos-distinct-distances.md) |
| 2026-12-18 | Erdős #393 Lean 解决宣称（Hartley，Claude Opus 5.5） | Jonathan S. Hartley | 仅声称·作者方形式化；未同行评议 | [笔记](papers/2026-12-18-erdos-393-hartley.md) |
| 2026-12-18 | 非对称 root-bit 重构完整相界 Lean 宣称（McCracken） | Gavin McCracken（LLM 辅助） | 仅声称·作者方形式化；未同行评议 | [笔记](papers/2026-12-18-root-bit-reconstruction.md) |
| 2026-12-19 | 四项 Erdős–Woods 猜想宣称（Codex，条件性） | justin（OpenAI Codex） | 条件性·仅声称·未验证；未同行评议 | [笔记](papers/2026-12-19-erdos-woods-four-term.md) |
| 2026-12-19 | OpenAI 手稿族 386：BSD 秩猜想、Sha 有限性、椭圆曲线黎曼假设与 Tate 猜想 | OpenAI（未具名内部模型） | 机器核查通过（Sutherland 独立复核 48/48，12-24 更严协议复跑仍全过）；首项系数一般情形未定；未同行评议；Clay 12-23 声明未接受、规则不变 | [笔记](papers/2026-12-19-openai-bsd-family-386.md) |
| 2026-12-19 | Jacobson 猜想（1956）反例宣称 | Jason Bell、Jason Fang（Claude Fable 5.2 发现） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-jacobson-conjecture-counterexample.md) |
| 2026-12-19 | van der Waerden 猜想（1936）完整证明宣称 | Alexei Entin（ChatGPT Astra、Claude Opus 5.5） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-van-der-waerden-galois.md) |
| 2026-12-19 | 单一固定递推 Holonomic Positivity 不可判定宣称 | Bacik、Ouaknine、Wieser、Worrell（ChatGPT Astra） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-holonomic-positivity-undecidable.md) |
| 2026-12-19 | 隐子群问题与黑盒有限群阶量子多项式算法宣称 | Jonas Haferkamp、Simon Schmidt（ChatGPT、Claude Fable） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-hidden-subgroup-quantum.md) |
| 2026-12-19 | 双曲 Stoker 猜想全维证明宣称 | Jinmin Wang、Zhizhang Xie、Bo Zhu（ChatGPT） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-hyperbolic-stoker-conjecture.md) |
| 2026-12-19 | Macdonald–Kostka 多项式正组合公式宣称 | Ziyang Jiang、Naihuan Jing、Ning Liu（ChatGPT 6.3 Astra） | 预印本·未同行评议；仅声称·未验证 | [笔记](papers/2026-12-19-macdonald-kostka-tableau.md) |
| 2026-12-19 | Erdős–Fishburn 猜想大 k 情形条件性解决与数域距离常数宣称 | Alon Amit（Claude Fable 5.2） | 条件性·仅声称·未验证；未同行评议 | [笔记](papers/2026-12-19-erdos-fishburn-conditional.md) |
| 2026-12-19 | 丢番图四元组正则性猜想证明宣称 | Andrej Dujella、Matija Kazalicki、Sinisa Slijepcevic（Cantab Pi Aleph、ChatGPT Astra 6.3） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-19-diophantine-quadruples-regularity.md) |
| 2026-12-19 | Dykema–Schultz 猜想（2006）证否宣称 | Soumyashant Nayak、Renu Shekhawat（AI 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-19-dykema-schultz-disproof.md) |
| 2026-12-20 | Erdős 问题 #713 有理 Turán 指数猜想否定解决宣称 | Liying Kang、Yuanpei Wang、Xiamiao Zhao（ChatGPT 6.3 Astra、Gemini Carbon） | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-20-erdos-713-rational-turan.md) |
| 2026-12-20 | Kneser–Poulsen 猜想（1954/1955）全维证明宣称 | Heng Ma（ChatGPT GPT-6.3 Astra） | 仅声称·未验证；人类理解 none | [笔记](papers/2026-12-20-kneser-poulsen.md) |
| 2026-12-20 | Fejes Tóth 三维强香肠猜想（1975）证明宣称 | Zihan Liu（ChatGPT GPT 6.3 Astra） | 仅声称·未验证；人类理解 none | [笔记](papers/2026-12-20-fejes-toth-sausage.md) |
| 2026-12-20 | Upper Matching 猜想（2008）大 n 一致证明宣称 | Sidhartha Mani、Pranjal Mittal（Cosecant AI） | 仅声称·作者方 Lean 验证；未同行评议 | [笔记](papers/2026-12-20-upper-matching-conjecture.md) |
| 2026-12-20 | Plurality is Stablest 与 Standard Simplex 猜想证否宣称 | Yutong Zhang、Yaoran Yang（AI 生成） | 仅声称·未验证；人类理解 none | [笔记](papers/2026-12-20-plurality-is-stablest-disproof.md) |
| 2026-12-20 | Broué 阿贝尔亏群猜想（1990）归约宣称 | Baoyu Zhang（AI 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-20-broue-abelian-defect-reduction.md) |
| 2026-12-21 | GPT-Ada 在 FrontierMath Erdős 基准解出 25/68 道开放问题（Epoch AI 独立评测） | OpenAI（GPT-Ada）；Epoch AI | 机器核查通过（独立评测 + Lean Comparator）；未同行评议 | [笔记](papers/2026-12-21-gpt-ada-frontiermath-erdos.md) |
| 2026-12-21 | Gilbert–Pollak Steiner 比猜想（1968）证明宣称 | Ji Zeng（ChatGPT-6.3 Astra 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-21-steiner-ratio-conjecture.md) |
| 2026-12-21 | Colmez 猜想（CM 域）证明宣称 | Romyar T. Sharifi（Codex） | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-21-colmez-conjecture-cm.md) |
| 2026-12-21 | 希尔伯特第十问题（ℚ 上）锐化至 17 个未知数宣称 | Zhi-Wei Sun（AI 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-21-hilbert-tenth-17-unknowns.md) |
| 2026-12-21 | 只读一次布尔公式随机查询复杂度下界宣称 | Sebastian Ben Daniel（Claude Opus 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-21-read-once-formula-query-complexity.md) |
| 2026-12-21 | Erdős 问题 #585（边不交圈）解决宣称 | Xiaolin Wang、Guangmiao Yu（AI 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-21-erdos-585-edge-disjoint-cycles.md) |
| 2026-12-21 | Brauer 问题 41（1963）解决宣称 | Baoyu Zhang（AI 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-21-brauer-problem-41.md) |
| 2026-12-22 | Anthropic 222 篇 Claude 署名密码学/理论 CS 笔记（crypto-notes，含 Aaronson–Ambainis、P 超线性电路下界、加性基猜想等宣称） | Anthropic（Claude） | 仅声称·未验证；作者方 Lean 未独立重放；未同行评议 | [笔记](papers/2026-12-22-anthropic-crypto-notes.md) |
| 2026-12-22 | Erdős 问题 #23 奇围长二分化猜想 k=3 情形 Lean 证明宣称 | ahrazzle（Claude Opus 5.6、Gemini Neon） | 仅声称·作者方形式化（第三方抽查）；未同行评议 | [笔记](papers/2026-12-22-erdos-23-odd-girth-bipartization.md) |
| 2026-12-22 | Erdős 问题 #137（Erdős–Selfridge）证否与 Lean 形式化宣称 | Xiru An（Claude、ChatGPT） | 仅声称·未验证（依赖 OpenAI 未评审预印本）；未同行评议 | [笔记](papers/2026-12-22-erdos-137-powerful-consecutive-products.md) |
| 2026-12-22 | 稳定域猜想条件性反例（特征 0 稳定非代数闭域） | Conant、Freitag、Terry、Tran、Walsberg、Ye | 条件性（依赖 OpenAI 几何 Lang 宣称）；未同行评议 | [笔记](papers/2026-12-22-stable-fields-conjecture-conditional.md) |
| 2026-12-22 | Saks–Wigderson 猜想（1986）只读一次公式证明宣称 | Sebastian Ben Daniel（Claude Opus 辅助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-22-saks-wigderson-read-once-formulas.md) |
| 2026-12-22 | Szemerédi–Trotter 界逆定理宣称（Tidor，Codex） | Jonathan Tidor | 仅声称·未验证；人类理解 none；未同行评议 | [笔记](papers/2026-12-22-szemeredi-trotter-inverse.md) |
| 2026-12-23 | Thompson 群 F 不是自动群宣称（Belk 等，ChatGPT 6.2/6.3） | James Belk、Collin Bleak、MJ Johnson、Francesco Matucci | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-23-thompson-group-f-not-automatic.md) |
| 2026-12-23 | Pisier 二分法（1981）证明宣称（AI 生成、作者仅阐释） | Dylan J. Altschuler、Konstantin Tikhomirov | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-pisier-dichotomy.md) |
| 2026-12-23 | 三维能量超临界散焦非线性波方程有限时间爆破宣称（Choi–Lindblad） | Hyungjun Choi、Hans Lindblad | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-23-supercritical-wave-blowup.md) |
| 2026-12-23 | 任意高斯混合最优密度估计宣称（Chen–Kalavasis） | Sitan Chen、Alkis Kalavasis | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-gaussian-mixture-density-estimation.md) |
| 2026-12-23 | 三角格单位权 Quantum Max Cut 的 QMA 完全性宣称 | Gharibian、Hecht、Rayudu、Rudolph、Takahashi | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-quantum-max-cut-qma.md) |
| 2026-12-23 | 不变子集问题双边 Hilbert 空间反例宣称（Walmsley，Claude Fable） | David Walmsley | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-23-invariant-subset-two-sided.md) |
| 2026-12-23 | 九个单位正方形装圆最优半径 Lean 证明宣称（Sadaka/Toluna） | Roy Sadaka、Toluna（Astra/Codex） | 仅声称·作者方 Lean 证明；未同行评议 | [笔记](papers/2026-12-23-nine-squares-circle-packing.md) |
| 2026-12-24 | 多项 abc…d 猜想等条件性推导宣称（Granville，依赖 OpenAI Vojta） | Andrew Granville | 条件性·仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-granville-multi-term-abc.md) |
| 2026-12-22 | Smale 第 13 问题否定回答与 Koiran 实 τ 猜想证否宣称（Gerko，Codex/Claude） | Alex Gerko（OpenAI Codex、Claude） | 仅声称·作者方 Lean 形式化；未独立重放；未同行评议 | [笔记](papers/2026-12-22-smale-13-koiran-tau.md) |
| 2026-12-23 | 量子拓扑 Lean 4 形式化库（Jordan 与 Anthropic，约 7700 万行） | David Jordan、Shayne Longpre 等（Anthropic，Claude Opus 5.5/5.6、Fable 5.2） | 形式化库已发布（作者方核查）；定义忠实性未独立审定；未同行评议 | [笔记](papers/2026-12-23-quantum-topology-golden-library.md) |
| 2026-12-23 | Our Goldbach 大规模协作报告（arXiv:2612.38135） | Our Goldbach（36 位作者附录名单） | 预印本·未同行评议；结果多为条件性（依赖 GRH 形式化宣称） | [笔记](papers/2026-12-23-our-goldbach-collaborative.md) |
| 2026-12-24 | 三次域类群 2-挠二阶矩宣称（Bhargava–Shankar–Swaminathan） | Manjul Bhargava、Arul Shankar、Ashvin Swaminathan（Claude Fable、ChatGPT、AxiomProver） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-cubic-class-group-2torsion.md) |
| 2026-12-23 | 一维局域哈密顿问题 QMA 完全性宣称（Gharibian 等） | Sevag Gharibian、Georgios Karaiskos、Dorian Rudolph（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-1d-local-hamiltonian-qma.md) |
| 2026-12-24 | QMA 非交互零知识证明宣称（Shmueli） | Omri Shmueli（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-nizk-qma.md) |
| 2026-12-24 | QNC⁰_f = QNC¹ 量子电路深度塌缩宣称（Folkertsma–Speelman） | Marten Folkertsma、Florian Speelman（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-qnc-depth-collapse.md) |
| 2026-12-23 | Knuth MOD₃ 门复杂度猜想证明宣称（Kojevnikov 等） | Arist Kojevnikov、Nikolai Chukhin、Alexander S. Kulikov、Alexander Golovnev（ChatGPT、Codex、Claude） | 仅声称·作者方 Lean 形式化；未同行评议 | [笔记](papers/2026-12-23-knuth-mod3-gate-complexity.md) |
| 2026-12-24 | Kepler 猜想 Flyspeck 单核闭合宣称（Urban） | Josef Urban（Claude Opus 5.5、Codex Astra 6.3） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-kepler-one-kernel.md) |
| 2026-12-24 | 有限型映射无不变线场与双曲稠密性推广宣称（Rempe） | Lasse Rempe（Codex） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-finite-type-no-line-fields.md) |
| 2026-12-23 | 虚二次域 GL₂ 型阿贝尔簇模性宣称（Dembélé 等，条件性） | Lassina Dembélé、Luis Dieulefait、Nuno Freitas、Ariel Pacetti（未指明 AI） | 条件性·仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-gl2-modularity-imaginary-quadratic.md) |
| 2026-12-24 | 非一致粗 Hadwiger 猜想与 Scott 猜想松弛宣称（Walczak，GPT-6.3 Astra） | Bartosz Walczak（GPT-6.3 Astra） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-coarse-hadwiger-scott.md) |
| 2026-12-25 | 无单位子句加权 MAX SAT 的 7/8 近似算法宣称（Brakensiek 等） | Joshua Brakensiek、Neng Huang、Aaron Potechin、Uri Zwick（ChatGPT/Codex Astra 6.3） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-25-maxsat-7-8-approximation.md) |
| 2026-12-25 | E^NP 布尔公式超多项式下界等四篇套件宣称（JetBrains Research） | Grigorii Braulov、Nikolai Chukhin、Alexander S. Kulikov、Maksim Levitskii、Georgie Levtsov、Ivan Mihajlin、Alexander V. Smal（Claude Opus 5.6、ChatGPT Astra 6.3、Gemini Neon） | 仅声称·未验证；人类理解 none；未同行评议 | [笔记](papers/2026-12-25-enp-formula-lower-bounds.md) |
| 2026-12-25 | Hofbauer–Sigmund 复制子动力学猜想反例宣称（Biggar–Papadimitriou） | Oliver Biggar、Christos Papadimitriou（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-25-hofbauer-sigmund-counterexample.md) |
| 2026-12-25 | 弱 Hermitian Campana–Peternell 猜想证明宣称（Liu–Yang–Zhang） | Kefeng Liu、Xiaokui Yang、Liangdi Zhang（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-25-weak-hermitian-campana-peternell.md) |
| 2026-12-24 | K3#K3 微分同胚保持模 2 连通和分裂宣称（Kronheimer） | Peter Kronheimer（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-24-k3k3-diffeomorphisms-splitting.md) |
| 2026-12-25 | 二维小非无散随机漂移扩散定量均匀化宣称（Armstrong 等） | Scott Armstrong、Ahmed Bou-Rabee、Tuomo Kuusi（未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-25-quantitative-homogenization-2d-drift.md) |
| 2026-12-23 | 完全图 K_n 的 d 维立方体分解谱完成宣称（El-Zanati，ChatGPT） | Saad I. El-Zanati（ChatGPT） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-23-cube-decompositions-kn-spectrum.md) |
| 2026-12-24 | Ramulus 多智能体系统与 Delaunay 三角剖分最坏拉伸因子精确值宣称（Mo–Cheng–Ding） | Guanlin Mo、Kangke Cheng、Hu Ding（中国科学技术大学） | 预印本·未同行评议；仅声称·未独立验证 | [笔记](papers/2026-12-24-ramulus-delaunay-stretch.md) |
| 2026-12-25 | OpenAI 手稿族 387：完整 BSD 公式（首项系数，数域上阿贝尔簇）宣称 | OpenAI（未具名内部模型） | 机器核查通过（Sutherland 12-29：88/88；Rubinstein 12-30 两补丁版核查 100% 完成）；陈述忠实性待审；未同行评议；Clay 未决定 | [笔记](papers/2026-12-25-openai-bsd-family-387.md) |
| 2026-12-26 | Schur 数超指数下界宣称（Korsky，ChatGPT） | Samuel Korsky（ChatGPT） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-schur-numbers-super-exponential.md) |
| 2026-12-26 | 非对角 Ramsey 数 r(4,t) 量级确定宣称（Chen） | Kaizhe Chen（Princeton，未指明 AI） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-off-diagonal-ramsey-r4t.md) |
| 2026-12-26 | Borsuk 猜想 44 维有限反例宣称（Kolpakov，Codex） | Alexander Kolpakov（OpenAI Codex） | 仅声称·未独立验证；作者方 Lean；未同行评议 | [笔记](papers/2026-12-26-borsuk-dimension-44.md) |
| 2026-12-26 | 泛包络代数同构问题（特征零）解决宣称（García-Lucas–García-Martínez） | Diego García-Lucas、Xabier García-Martínez（Claude Fable 5.2、Codex Astra 6.3、Claude Opus 5.5） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-enveloping-algebra-isomorphism.md) |
| 2026-12-26 | S₄ 四次域类群 2-挠平均宣称（Bhargava） | Manjul Bhargava（Claude Fable、ChatGPT） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-s4-quartic-class-group-2torsion.md) |
| 2026-12-26 | NEXP ⊄ TC⁰ 与 NSUBEXP ⊄ NC¹ 电路下界宣称（Kintali，Codex） | Shiva Kintali（OpenAI Codex、GPT Astra） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-nexp-tc0-lower-bound.md) |
| 2026-12-26 | Erdős #388 等积不交连续块有限性宣称（Banthia，GPT-6.3 Astra） | Rahil Banthia（GPT-6.3 Astra） | 仅声称·未独立验证；作者方形式核查；未同行评议 | [笔记](papers/2026-12-26-erdos-388-equal-products.md) |
| 2026-12-25 | Mandelbrot 集局部连通（MLC，1982）Lean 形式证明宣称（Kurik，Claude Opus 5.6） | Kaarel Kurik（Claude Opus 5.6 智能体；形式化 Manvir Jaswal 预印本） | 作者方机器核查；无人类专家评审；未同行评议 | [笔记](papers/2026-12-25-mandelbrot-mlc-lean.md) |
| 2026-12-23 | Borodin–Kostochka 猜想（1977）Lean 证明宣称（Rabern–Vlessis，Codex 与 Claude） | Brian Rabern、Chris Vlessis（OpenAI Codex、Claude） | 作者方机器核查；未同行评议 | [笔记](papers/2026-12-23-borodin-kostochka-lean.md) |
| 2026-12-26 | Target Pebbling 猜想（2009）反例宣称（Lundberg） | William Lundberg（AI 参与未指明，Hexagon 标混合文本） | 作者方机器核查；未同行评议 | [笔记](papers/2026-12-26-target-pebbling-counterexample.md) |
| 2026-12-26 | Justin T. Moore 问题 14.4 回答宣称（Batzoglou，GPT-6.3 Astra） | Serafim Batzoglou（GPT-6.3 Astra in Codex） | 部分机器核查；仅声称·未独立验证；未同行评议 | [笔记](papers/2026-12-26-moore-problem-14-4.md) |
| 2026-12-26 | Cecotti–Vafa 引力光子实在性猜想反例宣称（Long，ChatGPT） | Christopher D. Long（ChatGPT） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-26-cecotti-vafa-counterexample.md) |
| 2026-12-21 | Woodin Ultimate-L 猜想失败宣称（Poveda，人类作者）及 AI Lean 形式化 | Alejandro Poveda（论文称未用 AI）；Lean 形式化 The-Anh Vu-Le 与 Claude Code | 预印本·未同行评议；形式化为条件性机器核查 | [笔记](papers/2026-12-21-ultimate-l-failure.md) |
| 2026-12-27 | Alon–Jaeger–Tarsi 猜想 F₅ 情形证明宣称（Wang–Yang） | Guoqing Wang、Wenkai Yang（未指明语言模型辅助探索与核查） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-27-alon-jaeger-tarsi-f5.md) |
| 2026-12-27 | Erdős–Hajnal 猜想证否宣称（Zhao–Ma–Wang–Dai，GPT-6.3 Astra） | Ziyuan Zhao、Jie Ma、Yanmohan Wang、Tianyue Dai | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-27-erdos-hajnal-disproof.md) |
| 2026-12-27 | Thurston 双圆盘格猜想证明宣称（Wise） | Daniel T. Wise（ChatGPT、Claude Fable） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-27-thurston-bidisk-lattice.md) |
| 2026-12-27 | 三维连续对称性相变连续性宣称（Cao–Yu–Li，Gemini/Codex） | Shuaifan Cao、Xinyang Yu、Xiaopeng Li | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-27-continuous-symmetry-breaking-transition.md) |
| 2026-12-27 | 四智能体篱笆巡逻等分非最优宣称（Miroshnichenko） | Artem Miroshnichenko（AI agents） | 仅声称·未独立验证；作者方 Lean；未同行评议 | [笔记](papers/2026-12-27-fence-patrolling-four-agents.md) |
| 2026-12-27 | Lazorec–Tărnăuceanu 有限群元素平均阶猜想证否宣称（Alaoui） | Marouane Lamharzi Alaoui（Astra 6.3） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-27-lazorec-tarnauceanu-average-orders.md) |
| 2026-12-28 | GL(n) 扭曲伴随 L 函数整性宣称（Axiom Math） | Axiom Math（AxiomProver） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-28-twisted-adjoint-l-functions.md) |
| 2026-12-28 | 二维 Lorentz 镜面模型无无穷轨迹宣称（Cai–Liu） | Zhenhao Cai、Haoyu Liu（GPT-6.3 Astra） | 仅声称·未独立验证；作者称 Lean 无公开仓库；未同行评议 | [笔记](papers/2026-12-28-lorentz-mirror-model.md) |
| 2026-12-28 | Hartshorne 相交猜想宣称（Wan） | Xueyuan Wan（Codex） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-28-hartshorne-intersection-conjecture.md) |
| 2026-12-28 | Olson 猜想：EGZ 定理对一切有限群宣称（Wang） | Guoqing Wang | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-28-olson-conjecture-egz.md) |
| 2026-12-28 | Λ(2) 问题（Rudin Λ(p) 集 p=2）宣称（Lewko） | Mark Lewko（ChatGPT） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-28-lambda2-rudin-problem.md) |
| 2026-12-28 | 函数域上全局 Langlands 函子性宣称（Liu，2,596 页） | Jihao Liu（Danus_v6.3 / GPT 6.3-Astra） | 仅声称·未验证；无 Lean；未同行评议 | [笔记](papers/2026-12-28-global-langlands-function-fields.md) |
| 2026-12-29 | 匿名 constantterm/gln：GL(n) Langlands 互反性、大黎曼猜想等宣称（约 1,816 万行 Lean） | 匿名 constantterm（AI 参与未声明，身份未确认） | 仅声称·未验证；独立核查 6/8 通过、2 无判定（Sutherland 至 12-30）；陈述忠实性待审；未同行评议 | [笔记](papers/2026-12-29-constantterm-gln-langlands.md) |
| 2026-12-30 | 任意有限染色下单色勾股三元组宣称（Leng 通讯，GPT-6.3 Astra） | James Leng（通讯；全文由 GPT-6.3 Astra 撰写） | 仅声称·未验证；无人类核查；无 Lean；未同行评议 | [笔记](papers/2026-12-30-pythagorean-triples-any-colours.md) |
| 2026-12-30 | MIP*=RE 新路线与 LIN-MIP*=RE 宣称（Fu 等两团队） | Fu、Qin、Xu、Yao；Fu、Yu、Zhang、Zhao；Haochen Xu（GPT-6.2/6.3 Astra 给出首个证明） | 仅声称·未独立验证；作者部分核查；未同行评议 | [笔记](papers/2026-12-30-mip-star-re-linear-games.md) |
| 2026-12-30 | 幂零群拟等距刚性宣称（Sauer，GPT-6.3 Astra） | Roman Sauer（Karlsruhe；证明由 GPT-6.2/6.3 Astra 找到） | 仅声称·未独立验证；作者方 Lean；未同行评议 | [笔记](papers/2026-12-30-nilpotent-quasi-isometric-rigidity.md) |
| 2026-12-30 | 近线性时间最大匹配：专家阐释确认（Chuzhoy–Khanna–Song） | Julia Chuzhoy、Sanjeev Khanna、Junkai Song（阐释 OpenAI 2026-10-06 手稿） | 专家阐释确认（人类重写核查）；未同行评议 | [笔记](papers/2026-12-30-maximum-matching-almost-linear-exposition.md) |
| 2026-12-30 | 三角移除引理双指数界宣称（Ma–Xie，GPT-6.3 Astra） | Jie Ma、Shengjie Xie（证明由 GPT-6.3 Astra 开发） | 仅声称·未独立验证；作者方 Lean；未同行评议 | [笔记](papers/2026-12-30-triangle-removal-double-exponential.md) |
| 2026-12-30 | Kelvin 胞在格泡沫中最优宣称（Jin，Codex） | Kaiwen Jin（Codex / GPT-6.3 Astra） | 仅声称·未验证；作者部分核查；未同行评议 | [笔记](papers/2026-12-30-kelvin-lattice-foam.md) |
| 2026-12-30 | John–Nirenberg 不等式与维数无关宣称（Xie，GPT-6） | Xinyuan Xie（GPT-6.2 Astra 与 GPT-6 Pro 协助） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-30-john-nirenberg-dimension-free.md) |
| 2026-12-30 | Stanley P-分拆猜想（1972）证明宣称（Li–Liao–Yu） | Teresa Xueshan Li、Yong Liao、Houyi Yu（部分经与 ChatGPT 讨论） | 仅声称·未独立验证；作者自称已核查；无形式证明；未同行评议 | [笔记](papers/2026-12-30-stanley-p-partition.md) |
| 2026-12-30 | 阶为 6 的多联方块（Graham，Lean） | Peter Graham（AI 模型搜索+Lean 证明） | 有限核查经第三方程序复算一致；无专家评论；未同行评议 | [笔记](papers/2026-12-30-polyomino-order-six.md) |
| 2026-12-31 | OpenAI 手稿族 388：无外力三维 Navier–Stokes 稳定有限时间爆破宣称（5 篇） | OpenAI（未具名未发布内部模型） | 机器核查通过（Jordan Last AI 辅助重建，六检查器接受，2027-01-01；陈述为 Formal Conjectures 官方陈述）；五篇手稿无专家评审；未同行评议；Clay 未决定 | [笔记](papers/2026-12-31-openai-navier-stokes-family-388.md) |
| 2026-12-31 | OpenAI 手稿族 389：算术张量曲线——大黎曼猜想、Ramanujan 与 GL(n) Langlands 宣称（39 篇） | OpenAI（未具名未发布内部模型） | 仅声称·未独立验证；作者方 Lean 目录收录 11/39；未同行评议；Clay 未决定 | [笔记](papers/2026-12-31-openai-arithmetic-tensor-curve-family-389.md) |
| 2026-12-31 | OpenAI 手稿族 390：真空引力坍缩中弱/强宇宙监督均失效宣称（6 篇） | OpenAI（未具名未发布内部模型） | 仅声称·未独立验证；作者方 Lean 目录收录 6/6；未同行评议 | [笔记](papers/2026-12-31-openai-cosmic-censorship-family-390.md) |
| 2026-12-31 | OpenAI 手稿族 391：牛顿多体爆炸与 Simon 猜想宣称（5 篇） | OpenAI（未具名未发布内部模型） | 仅声称·未独立验证；作者方 Lean 目录收录 5/5；未同行评议 | [笔记](papers/2026-12-31-openai-newtonian-explosions-family-391.md) |
| 2026-12-30 | Sanso 宣称 AI 辅助椭圆曲线攻击在 P-521/P-384 上优于 Pollard rho（方法未公开） | Antonio Sanso（Ethereum Foundation，Project ManhattAIn） | 仅声称·未验证；方法保密、仅公布论文哈希；无实际攻破宣称 | [笔记](papers/2026-12-30-sanso-elliptic-curve-p521-p384.md) |
| 2026-12-31 | Auslander 猜想（1964）全维宣称（Peng–Wu） | Qian Peng、Peiwei Wu（Hexagon 2612.12836，mixed/some） | 仅声称·未验证；主论证不在 Lean；未同行评议 | [笔记](papers/2026-12-31-auslander-conjecture-all-dimensions.md) |
| 2026-12-31 | Virasoro 猜想全亏格宣称（Liu–Xu，Codex 辅助） | Kefeng Liu、Hao Xu（Hexagon 2612.13261，mixed/some） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-31-virasoro-conjecture-gromov-witten.md) |
| 2026-12-31 | 自由群稳定换位子长度谱良序宣称（Calegari，证否自身猜想） | Danny Calegari（Hexagon 2612.129782，AI/some） | 仅声称·未验证；作者已读第一部分大部；未同行评议 | [笔记](papers/2026-12-31-calegari-stable-commutator-length-spectrum.md) |
| 2026-12-31 | 超越 Turán 密度 3-图宣称（Li–Liu–Liu，答 Fox 2011） | Heng Li、Hong Liu、Xizhi Liu（Hexagon 2612.12316，mixed/all） | 仅声称·未验证；作者称完全理解；未同行评议 | [笔记](papers/2026-12-31-transcendental-turan-density-3graph.md) |
| 2026-12-31 | 八面体 Ramsey–Turán 密度 1/8 宣称（Balogh 等） | József Balogh、Ce Chen、Suyun Jiang、Hong Liu、Ningyuan Yang（Hexagon 2612.12259，AI/some） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-31-ramsey-turan-octahedron-density.md) |
| 2026-12-31 | Harary–Kainen–Schwenk 猜想（1973）交叉数宣称（Fang） | Yiheng Fang（Hexagon 2612.12231，AI/some） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-31-harary-kainen-schwenk-crossing.md) |
| 2026-12-31 | Zhu 代数决定有理性宣称（Gibney–Krashen） | Angela Gibney、Daniel Krashen（Hexagon 2612.12815，mixed/all） | 仅声称·未验证；作者称完全理解；未同行评议 | [笔记](papers/2026-12-31-zhu-algebra-rationality-voa.md) |
| 2026-12-31 | Walsh–Hadamard/Fourier 最优电路宣称（Alman，Astra 发现） | Josh Alman（Hexagon 2612.127324，mixed/some） | 仅声称·未验证；未同行评议 | [笔记](papers/2026-12-31-walsh-hadamard-fourier-optimal-circuits.md) |
| 2026-12-28 | 管道泊肃叶流转捩阈值：Goel 的 AI 预印本与陈琦–Masmoudi–韦东奕–章志飞 422 页 arXiv | Dave Goel（AI 主导）；陈琦等 | Goel 仅声称·未验证（none）；四人预印本·未同行评议 | [笔记](papers/2026-12-28-goel-pipe-poiseuille-wei-team.md) |
| 2027-01-01 | Earth–Moon 问题十一色宣称（Volec，Lean） | Jan Volec（Hexagon 2612.13496，AI/none） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-earth-moon-eleven-colours.md) |
| 2027-01-01 | 立方体不能切成恰好 47 个小立方体宣称（Tang） | Jinqi Tang（Hexagon 2612.134024，AI/none） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-cube-47-dissection.md) |
| 2027-01-01 | 8/24 维球填充无 magic functions 简化证明宣称（Song） | Lark Song（Hexagon 2701.00234，mixed/all） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-sphere-packing-no-magic-functions.md) |
| 2027-01-01 | Kadison–Kastler 1972：接近的可分 C* 代数不必同构宣称（Wang） | Sichen Wang（Hexagon 2612.13315，mixed/all） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-kadison-kastler-close-cstar.md) |
| 2027-01-01 | 平面图树宽多项式时间宣称（van der Zanden） | Tom van der Zanden（Hexagon 2612.13463，AI/none） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-planar-treewidth-polynomial.md) |
| 2027-01-01 | AES-192 十一轮攻击宣称（Shen–Yu） | Yantian Shen、Hongbo Yu（Hexagon 2612.13508，AI/none） | 仅声称·未验证；完整版不受影响；未同行评议 | [笔记](papers/2027-01-01-aes192-11-rounds-attack.md) |
| 2027-01-01 | Weiss 可顺从群问题宣称（Wang，Lean） | Ruijun Wang（Hexagon 2701.00126，AI/none） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-weiss-amenable-groups.md) |
| 2027-01-01 | Stokes 1880 水波 120 度尖角宣称（Kriventsov–Weiss） | Dennis Kriventsov、Georg Weiss（Hexagon 2701.004982，mixed/all） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-01-stokes-wave-corner.md) |
| 2027-01-02 | Artin 猜想：同奇数次对角型组宣称（Nguyen-Dang） | Khai-Hoan Nguyen-Dang（Hexagon，mixed/some） | 仅声称·未验证；未同行评议 | [笔记](papers/2027-01-02-artin-diagonal-forms.md) |
