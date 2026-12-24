# Thompson 群 F 不是自动群宣称（Belk–Bleak–Johnson–Matucci，ChatGPT 6.2/6.3）

- **日期**：2026-12-23（arXiv 12-23 公布，12-22 提交）
- **作者/机构**：James Belk、Collin Bleak、MJ Johnson、Francesco Matucci
- **状态**：仅声称·未验证（作者方 Lean 形式化）；未同行评议

## 宣称内容

宣称证明 Thompson 群 F 不是异步自动群、从而不是自动群：F 的任一正则正规形语言都含端点相邻而 Hausdorff 距离任意大的路径对。问题由 Rips 1994 年提出（Kourovka 21.143）。作者披露结果由 ChatGPT 6.2 与 6.3 按作者建议的路线得到，作者负责稿件。

## 验证状态与进展

作者报告全部结果在 Lean 4.36.0 中验证（公开代码 FNotAutomatic，两版形式化、仅三条标准公理）；未经第三方独立重放、未同行评议，形式陈述是否等于所宣称定理待专家审定。F 是否可平均（amenable）仍开放。

## 来源

- https://arxiv.org/abs/2612.37669
- https://github.com/jaredec/todayinai/issues/333
