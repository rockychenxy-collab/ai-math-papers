# Google Cogentic 六篇 AI 生成数学论文

- **日期**：2026-11-25
- **作者/机构**：Google Research / DeepMind（Cogentic 多智能体系统，Gemini 4）
- **状态**：仅声称·未同行评议；2026-12-18 Google Research 官方博客汇总 Cogentic 结果，称经人类专家验证或 Lean 4 端到端机器核查（Google 自述，无独立核查报道）

## 宣称内容

2026-11-25 向 google-research 公开仓库 cogentic_research_papers 新增六篇论文（共 274 页），宣称：整数分解无条件 L_N[1/3, O(1)] 算法；小特征有限域离散对数亚拟多项式算法；双矩阵博弈 1/5-近似 Nash 均衡精确多项式算法；确定性亚指数整数分解与二次非剩余构造；突破 log-rank 猜想平方根屏障；线性密度简单图的无条件边重构（推进 Harary 1964 年猜想）。

## 证明路线 / 形式

论文称除初始提示外无人类参与，由 Cogentic 框架以 Gemini 4 为基座模型完成；每篇称已完成仅用 Mathlib 的 Lean 4 形式化，将在配套提交中发布。

## 验证状态与进展

截至发布时 Lean 形式化未公开、无外部评审、Google 未官方宣布；仓库标注“非 Google 官方产品”。论文 CC-BY-4.0。

## 争议与限定

在 Lean 文件公开并被独立重建之前，六项均为未验证的声称。

## 来源

- 报道：https://aifrontierpost.com/articles/google-cogentic-six-math-papers/
- 报道：https://www.epyhia.com/google-posts-six-ai-generated-math-papers-in-one-day-proofs-promised

## 2026-12-18 进展：Google Research 官方博客

Google Research 12-18 发表《Mathematical proof discovery with Gemini》（Aranyak Mehta 代表 Cogentic 团队，Gemini 4 Argon/Carbon/Neon），汇总数月结果：与 11-25 六篇重叠者含整数分解可证 L_N[1/3]（自称首个可证匹配数域筛启发式指数的算法，但实际远慢于现有方法）、首个亚指数确定性分解 L_N[3/4]、小特征有限域离散对数突破 12 年屏障、1/5-近似 Nash 均衡、log-rank 平方根屏障、图边重构密度屏障；新增汇总含 Cohen–Lenstra 首个 1971 年以来新精确情形（与 Carlo Pagano，5-挠平均恰为 2）、虚拟博弈慢收敛、Erdős–Hajnal 路径情形、VC 类多项式样本压缩。Google 称结果「经人类专家验证或 Lean 4 端到端形式机器核查」，但博客未给各结果 arXiv 号/论文题名/作者名单（据报道），截至 2026-12-19 无独立核查或同行评议报道；分解结果为理论可证界改进，不构成对 RSA 的实际攻击结论。

- https://officechai.com/ai/googles-cogentic-multi-agent-system-uses-gemini-to-crack-decades-old-problems-in-number-theory-game-theory-and-complexity/
- https://airun.live/en/article/google-cogentic-gemini-math-proof-discovery-20153bca5622
