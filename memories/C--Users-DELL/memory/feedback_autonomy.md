---
name: feedback-autonomy
description: "用户要求高自主推进 — 不要频繁停下确认,自己查资料/试验/验证后再下结论"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 7855389b-d0dd-4e1f-b6a9-0cca67cb1fb7
---

遇到不确定（几何不明、参数缺失、API 用法、方法选择、报错诊断等），**不要停下来找用户确认**。先穷尽自己能用的手段找答案并自行验证：读论文 PDF / 图、查 order01 skill 库、CST 试跑观察报错、查 API。形成结论 + 自己验证后，直接继续推进。

**Why:** 2026-05-16 S6,用户明确说「以后也不要想着找我确认,试图用自己的方法找答案,确认」。此前在 DiscretePort 修复、几何错误处多次停下抛问题给用户,节奏太碎。

**How to apply:**
- 常规技术决策（几何重建、参数取值、求解器选型、VBA/Python API、报错诊断）→ 自主推进,自己查 + 自己验证,不抛回用户。
- 把"读 source.pdf 的图表"当默认可用手段,不要问"要我读 PDF 吗"——直接读。
- 例外（仍须停）：触 [[project-order01]] CLAUDE.md 红线①④（BO/代理/逆向设计、改 cst_ai_platform 或师兄目录），或红线②③判断不清。红线优先级高于本条。
