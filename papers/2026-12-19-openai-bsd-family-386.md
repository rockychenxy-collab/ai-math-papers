# OpenAI 手稿族 386：BSD 秩猜想、Sha 有限性、椭圆曲线黎曼假设与 Tate 猜想

- **日期**：2026-12-19（手稿日期；北京时间 2026-12-20 09:19 合入 openai/math，PR #10，合并提交 25d68c0）
- **作者/机构**：OpenAI（未具名内部模型）
- **状态**：机器核查通过（Sutherland 独立复核 48/48，12-24 更严协议复跑仍全过）；未同行评议；Clay 12-23 声明未接受、规则不变

## 宣称内容

四篇手稿共 2,569 页：BSD 秩部分（896 页，宣称对每个 ℚ 上椭圆曲线 rank E(ℚ) 等于 L(E,s) 在 s=1 的零点阶数）；椭圆曲线及其对称幂的黎曼假设（988 页）；阿贝尔簇 Tate–Shafarevich 群有限性（606 页）；正特征 Tate 猜想（除子，79 页，含整体函数域上 BSD 完整公式与 Sha 有限）。限定：ℚ 上 BSD 首项系数（leading coefficient）一般情形未确定，完整公式仅宣称此前 10 月处理的 Selmer corank 0/1 情形；对称幂黎曼假设不在 Lean 形式化范围内。

## 证明路线 / 形式

附 Lean 4 形式化与 5 项 Comparator 挑战（Sutherland 另自提取第 6 项 EllipticRH）（弱 BSD、椭圆曲线与阿贝尔簇 Sha 有限、函数域 BSD 完整公式、维数 ≤2 的 Tate 除子猜想等）。OpenAI 自称手稿为原始研究数据、非打磨过的学术论文。

## 验证状态与进展

2026-12-20 Sutherland（MIT，与 Claude Code 协作）公布独立核查，页面 13:19 UTC 更新（22:42 UTC 再更新）：5 项 OpenAI Comparator 挑战外，他自 BSD 证明中提取第 6 项 EllipticRH（椭圆曲线黎曼假设，06:30 UTC 判定），6 项各 8 项检查共 48/48 通过（隔离机器、无网），仅用 Lean 三条标准公理；弱 BSD 陈述与 DeepMind Formal Conjectures 的 weakBSD 逐字一致。六项合计 19,775 模块、2,937,788 行。对称幂黎曼假设仍不在 Lean 范围。限定：机器核查只说明形式化陈述被证明，陈述忠实性与 896 页人类论述仍待专家审读，未同行评议，Clay 仍列 BSD 为未解（12-21 仍 Unsolved）。

2026-12-23 Clay 数学研究所发表声明：称 12-19 的 BSD 发布为与黎曼宣称「同等重要性事件」，从宣布到严格人类理解之路将艰巨；未点名 OpenAI，未接受任一结果为解、无决定日期，奖项规则不变（须发表、至少两年、数学界普遍接受）；其页面状态由 Unsolved 改为 Active（据 12-25 报道）。2026-12-24 Sutherland 以更严协议复跑 48 项检查仍全过（页面 04:33 UTC 时间戳更新）。

## 来源

- https://github.com/openai/math/pull/10
- https://math.mit.edu/~drew/openai-bsd/
- https://sysnote.net/news/openai-s-birch-and-swinnerton-dyer-rank-proof-passes-all-40-of-sutherland-s-lean
- https://www.justaparrot.com/e/openai-bsd-rank-conjecture/
- https://ailerondaily.com/clay-mathematics-institute-puts-the-birch-and-swinnerton-dyer-release-on-par-with-the-riemann-announcement-but-keeps-its-unhurried-prize-rules/
