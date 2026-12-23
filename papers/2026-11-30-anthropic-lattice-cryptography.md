# 格密码四篇论文（Anthropic）

- **日期**：2026-11-30
- **作者/机构**：Anthropic
- **状态**：已发布；独立评估称无实质威胁

## 宣称内容

四篇格密码论文，描述针对 ML-KEM 与 ML-DSA 背后模格问题的量子算法。

## 证明路线 / 形式

与 2026-12-05 Anthropic/OpenAI 联合声明（发现互联网密码学数学层面弱点、不影响 NIST 后量子标准）为同一波次事件；Anthropic 12-08 更新 Usage Policy，禁止用 Claude 开发破解广泛使用密码学的方法。

## 验证状态与进展

独立评审组 CIRG（21 人）同日评估攻击规模为 “galactic”（远超可达成本），标准未受实质损害。

## 争议与限定

联合声明所指弱点细节仍未公布；密码学研究者公开信（12-11，至 12-15 共 298 人签署）呼吁放宽对防御性密码分析的限制，两家截至 12-15 无公开回应；Axios 12-14 引匿名知情者称 NSA 主导的政府协调使两家对行业的通报延迟约六周，NSA 回应称其工作旨在保护美国进展。

## 来源

- 公开信：https://cryptography-letter.ai/

## 2026-12-21 更新

Anthropic 发布 Claude Opus 5.6 / Sonnet 5.6，新增分类器将「大多数密码学、数论、复杂度理论、量子算法研究」及部分代数几何、组合数学请求重定向到 5.5 模型（数学课程与常规密码工程不受影响）；Anthropic 称在起草分阶段披露框架、之后收窄过滤，无日期。OpenAI 同日宣布筹备 Daybreak for Cryptography 受信访问试点（面向独立密码学研究者），但开放时间、资格、模型与访问方式均未定。密码学公开信 12-22 计数 338 人（学术 207、业界 71、学生/博后 60）；两家 12-21 帖文均未提及公开信。

来源：https://papex.org/blog/claude-opus-5-6-switched-to-opus-5-5-research-safeguards 、https://aifrontierpost.com/articles/openai-daybreak-for-cryptography-pilot-dec21/ 、https://www.justaparrot.com/e/cryptographers-letter-model-access/

2026-12-21（12-23 检查补记）：IACR 董事会发表《Statement on AI and the Future of Open Cryptographic Research》七项立场——反对政府安全审查/强制发表前审查/特权访问/国籍与机构限制，反对 AI 提供方单方面或与政府闭门安排的一揽子限制，要求保障措施透明、窄口径、可申诉，接受针对具体即时威胁的窄范围限时协调披露，呼吁公平访问与公共投入开放研究基础设施。声明未点名公司；为密码学界机构层面对 12 月限制的回应，不改变弱点细节未公布的状态。来源：https://iacr.org/policy/ai_statement.html 。
