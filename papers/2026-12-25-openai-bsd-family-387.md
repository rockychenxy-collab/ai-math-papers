# OpenAI 手稿族 387：完整 BSD 公式（首项系数，数域上阿贝尔簇）宣称

- **日期**：2026-12-25
- **作者/机构**：OpenAI（未具名内部模型）
- **状态**：机器核查通过（Sutherland 12-29：88/88 全过；Rubinstein 12-30 两补丁版独立核查 100% 完成）；陈述忠实性待人类审定；未同行评议；Clay 未决定

## 宣称内容

八篇手稿（落款 2026-12-25，共 2,478 页）2026-12-27 06:53 UTC 提交、07:10 UTC 经 PR #11 合入 openai/math（提交 5fb5af03），宣称对数域上每个阿贝尔簇，L 函数在 s=1 的首项系数恰为 BSD 公式预测值、消失阶等于 Mordell–Weil 秩，补上族 386（12-19）未定的首项系数，并推广到数域阿贝尔簇；含四篇「合成算术上同调」与 Artin 全纯性等。附 11 项 Lean Comparator 挑战。限定：全局亚纯延拓与函数方程一般情形仍开放；等变 Tamagawa 数猜想仅部分。阿贝尔簇陈述为 OpenAI 自行定义、未经外界审定。作者方 Lean 不等于独立机器核查，更不等于同行评议或数学界接受；Clay 12-23 声明（未接受、规则不变）之后无新决定。

## 验证状态与进展

2026-12-27 Sutherland 上线专项核查页（17:27 UTC 更新）：11 项挑战共 88 项检查中 70 项通过、0 拒绝，椭圆曲线黎曼假设与 MonodromyIndependence 各 8/8 全过，主 NumberFieldBSD 与 strong-BSD 的 comparator/paranoid kernel 仍在跑；Rubinstein 独立核查 18,108 模块编译零报错，comparator 2/11（12-28 00:03 UTC）。检查只覆盖 challenge 文件陈述，陈述是否等于论文宣称不在范围内。未同行评议；Clay 未决定。机器核查不等于同行评议或数学界接受。

2026-12-29 更新：Sutherland 核查页 06:46 UTC 更新，11 项挑战 88 项检查全部通过（每项 8 项：comparator、两项 --compare 与四内核等，仅三条标准公理）；其中 2 项（椭圆曲线黎曼假设、MonodromyIndependence）在已发布提交上全过，余 9 项在已发布提交加作者 12-28 邮件送达的两补丁后全过——已发布版上 Lean 自身内核因内存（至 1.5 TB）无法完成检查，非拒绝，补丁不改 challenge 文件、所查陈述不变，仓库当时仍停在已发布提交。Rubinstein（滑铁卢）独立核查：18,108 模块编译零报错，11/11 challenge/solution 导出对经 con-ron 与 con-leche --verified --compare（Lean v4.37.1）全过，合并导出经 nanoda/con-ron/con-leche 接受，leanchecker 重放 18,085/18,108、官方 Comparator 2/11 仍在跑（12-29 00:57 UTC 页）。Sutherland 明言：所查为 OpenAI challenge 文件陈述，是否表达范围文件与论文宣称不在检查范围内；Rubinstein 页称 Kato 陈述需专家人类审计。未同行评议；Clay 未决定。机器核查通过不等于同行评议或数学界接受。

2026-12-30 更新：Rubinstein（滑铁卢）独立核查页 04:00 UTC 更新，两补丁版核查 100% 完成——18,108/18,108 模块重放、11/11 Comparator（10 项补丁版 + 未改动的 MonodromyIndependence）、6/6 合并导出内核、10/10 paranoid 检查全过；已发布提交上 11/11 导出对 --compare（con-ron 与 con-leche，Lean v4.37.1）此前已全过，官方 Comparator 在已发布版为 2/11、leanchecker 重放 18,085/18,108（0 拒绝），两补丁仍未合入 openai/math 仓库。陈述忠实性（尤其 Kato 陈述需专家审计）与未同行评议、Clay 未决定状态不变。机器核查通过不等于同行评议或数学界接受。

## 来源

- https://sysnote.net/news/openai-s-openai-math-adds-family-387-claimed-full-bsd-formula-for-abelian-variet
- https://neuralbrew.ai/en/articles/2026/12/openai-bsd-full-formula-abelian-varieties/
- https://math.mit.edu/~drew/full-bsd/
- https://mrubinst.github.io/openai-bsd-lean-check/
- https://github.com/jaredec/todayinai/issues/401
