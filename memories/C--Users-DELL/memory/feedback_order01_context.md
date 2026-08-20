---
name: feedback_order01_context
description: order01 的 context 分层机制 —— 新 session 只读最少 context，靠 RESUME.md 续作
metadata: 
  node_type: memory
  type: project
  originSessionId: c788016f-7c30-4e89-a9ca-66361aae2e96
---

2026-05-18 对 order01 做了 context 改造，解决「开新 session 没上下文 / 通读全项目烧光 context / compact 失真」。

机制：启动**任务定向读取**，不通读全项目。
- L1 自动：CLAUDE.md/AGENTS.md（宪法瘦身后只剩红线+路径+约定）
- L1.5 必读：STATUS.md（瘦身为仪表盘，只放当前任务+下一步）
- L2：`papers/XX/RESUME.md` —— 单篇**续作简报，覆盖式**（每 session 结束整文件重写），继续该篇时唯一必读
- L3 懒加载：PLAYBOOK.md（流程细则）/ PROJECT_MAP.md（队列/完成案例/编号映射）/ skills/INDEX.md / .session-protocol.md / .progress.md

**Why**: 单 session context 有限、compact 会失真；用户靠开新 session 规避，但新 session 通读全部文件就没余量推进任务。

**How to apply**: 新 session 启动按 STATUS.md 顶「🚀 启动清单」走 —— 自动 CLAUDE.md → 读 STATUS.md → 按用户首句只读对应文件（继续某篇→只读该篇 RESUME.md，不读 .progress.md 全文）。session 结束**必须覆盖重写** RESUME.md（命门，不写就退回老问题）。.progress.md 仍 append-only 做审计但不再是启动必读。详见 [[project_order01]]。
