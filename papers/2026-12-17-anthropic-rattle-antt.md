# Anthropic Rattle / AnTT：可验证系统语言与证明助手（研究预览）

- **日期**：2026-12-17（GitHub anthropics/rattle 初始提交，Apache 2.0）
- **作者/机构**：Anthropic（Sujay Jayakar 等）
- **状态**：工具/资源发布（研究预览，未维护、未安全审计、自承有已知漏洞）

## 宣称内容

Rattle 为类 Rust 依赖类型系统语言，函数以 AnTT（Cartesian cubical 类型论证明助手）写 requires/ensures 契约，宣称可验证至 x86 Linux 可执行字节；仓库含编译器、AnTT、x86-TSO 与 Linux 进程的 Lean/AnTT 模型。AnTT 库含 Lean Mathlib 近乎全部定理的翻译（230,940 个中除 88 个外），及 Alpöge GRH Lean 证明的 AnTT 证明项翻译（约 1.4 GB，作者方称约 10 分钟、26 GiB 内存可检查）。

## 证明路线 / 形式

威胁模型明言：AnTT 内核/展开器未经审计、表面语言无形式语义（前端翻译可信）、栈溢出可满足任意契约、实际运行的编译器二进制未经验证、证明终点是 x86/Linux 模型而非真实硬件。

## 验证状态与进展

发布本身可核验；上述规模与检查时间为作者方自报，无第三方审计。GRH 翻译不改变其未同行评议状态。

## 来源

- https://sysnote.net/news/anthropic-releases-anthropics-rattle-verified-x86-binaries-antt-proofs-and-an-un
- https://aifrontierpost.com/articles/anthropic-rattle-rust-like-verified-language-dec18/
