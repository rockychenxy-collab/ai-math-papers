# Erdős 问题 #23（奇围长二分化猜想）k=3 情形 Lean 证明宣称

- **日期**：2026-12-22（首次公开）
- **作者/机构**：ahrazzle（Claude Opus 5.6 与 Gemini Neon 辅助）
- **状态**：仅声称·作者方形式化（第三方抽查文件）；未同行评议

## 宣称内容

宣称解决 Erdős 1986 年奇围长二分化猜想（Erdős Problem #23，Füredi–Simonovits 猜想 14.12）的 k=3 情形：奇围长 ≥7（无 K3、无 C5）的 N 顶点简单图删至多 N^2/49 条边即可二分化，平衡 C7 膨胀达到该界（紧）；且无三角形、至多 N^5/60000 个五圈的图满足 D2(G) ≤ N^2/25。以零导入 Lean 4 文件（307 KB）给出。

## 验证状态与进展

jaredec/todayinai 抽查 Erdos23EndToEnd.lean：0 sorry、0 自定义公理、0 native_decide；作者报告 leanchecker --fresh 在 Lean 4.36.0/4.37.1 通过、仅三条标准公理，另有精确有理 Python 证书核查。PR 仍 open，未同行评议；抽查不等于独立重建或数学界接受。

## 来源

- https://github.com/Foundation-0/math0/pull/309
- https://github.com/jaredec/todayinai/issues/319
