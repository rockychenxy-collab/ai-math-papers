# OpenAI 手稿族 383：abc 显式界、Vojta、有效 Zilber–Pink

- **日期**：2026-12-12
- **作者/机构**：OpenAI（未具名未发布内部模型）
- **状态**：机器核查通过（独立复核，陈述层）；未同行评议

## 宣称内容

丢番图问题族 383 共 3 篇，声称给出 abc 猜想显式常数界（82 页）、有效截断 Vojta 高度不等式（及强 Bombieri–Lang）、混合 Shimura 簇有效 Zilber–Pink。与 Alpöge 12-07 同题声称同期、独立完成，OpenAI 注明不争优先权。

## 证明路线 / 形式

Sutherland 独立机器核查：abc 三项核心陈述通过、仅用三条标准公理；四项 Comparator 挑战中一项（MinimalFourTermException）因辅助证明项不一致被拒，不改变定理陈述本身。

## 验证状态与进展

2026-12-15，OpenAI 修正后的 MinimalFourTermException 陈述文件（仅改陈述文件、证明未动）通过全部核查，abc 四项 Comparator 挑战至此全部通过；经典 abc 陈述与 Formal Conjectures 逐字一致。2026-12-13 起已有第三方（M. V. Prizmic）用 OpenAI 的 abc 定理在 Lean 中推出 Fermat–Catalan、Pillai 等经典推论（机器核查链，与 abc 本身同进退，不单列为已解决）。陈述是否等于论文所称的猜想（尤其有效界与数域版）尚未由数学家审定；截至 2026-12-16 无专家审读发表，未同行评议。

## 争议与限定

与 Alpöge 版的关键区别：OpenAI 版附可核查的 Lean 证明。

## 来源

- https://github.com/openai/math/blob/main/history.md#december-12-2026
- https://cairn-commons.com/guides/abc-conjecture-proof-claims-december-2026
