# 匿名 constantterm/gln：GL(n) Langlands 互反性等宣称（约 1,816 万行 Lean）

- **日期**：2026-12-29
- **作者/机构**：匿名 GitHub 账号 constantterm（AI 参与未在仓库中声明；Scientific American 称其为使用 AI 的匿名研究者，作者身份与所用模型未确认）
- **状态**：仅声称·未验证（独立机器核查进行中：Sutherland 页更新至 12-30 15:40 UTC：6/8 通过（comparator 12-30 13:01 UTC 通过）、2 项 con-ron 因导出过大无判定（前缀接受约 72% 声明）、无一被拒）；陈述忠实性待人类审定；未同行评议

## 宣称内容

2026-12-29 公开仓库 constantterm/gln（内容提交 00:00 UTC，README 06:49 UTC）：129,496 个 Lean 文件、18,164,373 行，无论文、无方法说明，README 仅三行并署名 anonymous、标注「12/25/66–12/25/26」。Challenge.lean 共 3,858 项定理，其中 29 项为头条结果，宣称包括数域上 GL(n) 的 Langlands 互反性（双向）、大黎曼猜想（GRH）、Ramanujan 与 Selberg 猜想、阿贝尔簇的 Fontaine–Mazur 等。注意范围：Langlands 纲领涉及一切约化群，本宣称以 GL(n) 为主，超出 GL(n) 的定理只处理特定提升与分裂群；即使全部确认也不等于纲领完成。

## 验证状态与进展

MIT Andrew Sutherland 独立核查（隔离机器构建、导出 99.7 GB / 2,314,919 声明后在新机器多内核重查），其页面 2026-12-29 15:31 UTC 更新：8 项检查中 5 项通过（challenge 导出、con-leche 及 --compare、nanoda、Lean paranoid 内核）、comparator 仍在跑、con-ron 两项因导出超出检查器容量无判定（前缀探查接受前 1,598,150 项声明、约 69%），无一被拒。检查只证明形式化陈述被证明；Challenge 在 Mathlib 之上自带 37,779 行作者定义，定义与陈述是否等于所宣称的经典猜想尚无已发表的人类审定。未同行评议。机器核查（部分）通过不等于同行评议或数学界接受；作者身份（有猜测指向 Alpöge）未经确认，不作事实记录。

## 来源

- https://github.com/constantterm/gln
- https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/
- https://sysnote.net/news/constantterm-gln-anonymous-18m-line-lean-library-claims-langlands-reciprocity-fo
- https://github.com/jaredec/todayinai/issues/405
- https://aifrontierpost.com/articles/langlands-lean-audit-6-of-8-checks-dec30/
- https://sysnote.net/news/constantterm-gln-passes-sutherland-s-comparator-after-an-allocator-fix-its-abc-f

## 2026-12-31 更新：陈述解读工作

Hexagon 12-30/31 清单收录三项针对本库的解读：Martin Raum（2612.12112）以程序把 29 项头条定理还原为普通数学陈述并列出待比对处（AI/none）；Clayton Conway（2612.12649）称两内核接受全部 3,858 项陈述并附含义备注（mixed/some）；justin（2612.13211）称其中一条等价于 Grothendieck–Teichmüller 猜想。这些是陈述忠实性审定的初步材料，非专家裁定；6/8 机器核查、未同行评议状态不变。来源：https://postcutoff.com/e/2026-12-31-hexagon-results-december-31-listing/
