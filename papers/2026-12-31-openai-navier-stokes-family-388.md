# OpenAI 手稿族 388：无外力三维 Navier–Stokes 稳定有限时间爆破宣称（5 篇）

- **日期**：2026-12-31
- **作者/机构**：OpenAI（未具名未发布内部模型）
- **状态**：机器核查通过（2027-01-01 Jordan Last AI 辅助重建，六检查器接受两条无外力定理，陈述取自 Formal Conjectures）；五篇手稿无流体力学专家评审；未同行评议；Clay 未决定

## 宣称内容

2026-12-31 22:34 UTC 合入 openai/math（PR #12，a2bbc6f）55 篇手稿四族之一：5 篇宣称无外力三维 Navier–Stokes 在每个正黏度下存在稳定有限时间爆破，即千禧年问题以否定方向解决。Lean 形式化目录收录 5/5（7 个 Comparator 文件，第三方清点）；截至 2027-01-01 无独立核查、无同行评议，形式化陈述是否等于宣称定理待专家审定。注：Buckmaster–Alpöge 2026-11 已有 Claude 辅助的无外力爆破宣称，本族非首次。

## 来源

- https://github.com/openai/math/blob/main/history.md
- https://github.com/jaredec/todayinai/issues/414
- https://notes.suhaib.in/docs/insights/openai-math-new-years-eve-drop-55-papers-deep-analysis/

## 状态更新（2027-01-01）

Jordan Last 在 Lean 论坛报告 AI 辅助重建核查：3,742 文件、约 160 万行，六个检查器均接受全空间与周期两种无外力陈述，仅标准公理；报告自称「clear and convincing, not beyond reasonable doubt」，仍需独立人类分析。另竞争路线 Buckmaster–Alpöge 2026-12-31 晚发布其 11 月宣称所依赖的约 1.4 TB 数值证书（80,670 文件）、校验程序与新版论文；其 Lean 部分为条件性定理（证书有效则爆破），数值校验在 Lean 之外。两条路线均未同行评议、Clay 未决定。

- https://postcutoff.com/e/2026-12-31-openai-navier-stokes-unforced-stable-blowup-lean/
