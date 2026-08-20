---
name: 每次任务完成后更新 CLAUDE.md 与 knowledge.md
description: cst_ai_platform 项目的硬约定 — 每完成一个关键阶段必须更新这两个文档,用于跨会话衔接与知识沉淀
type: feedback
originSessionId: 7280dc46-ee21-4818-888f-4bde60b5c171
---
在 `c:\Users\DELL\cst_ai_platform` 项目中,每次完成一个关键动作(一次"对话"/阶段)后,必须更新两个文档:

1. **CLAUDE.md**(项目根目录)
   - 性质:给新会话 Claude 看的项目手册
   - 更新位置:第 6 节"当前进展"(新增本次阶段的完成项) + 第 7 节"下一步"(刷新下一阶段规划) + 第 8 节"关键文件索引"(登记本次新增文件)
   - 开头标题版本号也要更新(如"第 1~4 步完成" → "第 1~6 步完成")

2. **knowledge.md**(项目根目录)
   - 性质:用户作为技术小白/Vibe coding 初学者的学习文档
   - 更新位置:在尾部新增对应的章节(第 N 步标题),包含目的、核心概念、踩坑、推荐阅读、下一步要学什么
   - 同步更新目录 TOC 和"更新日志"表

项目中还有 H1-H4 harness engineering 基础设施:
- H1 `scripts/status.py` —— 新会话第一条指令
- H2 `docs/decisions/` —— ADR 决策日志
- H3 `docs/runbook/` —— 踩坑解法
- H4 `requirements.lock.txt` —— 依赖锁

**Why**: 用户明确要求这是"每次当前会话任务完成后进行记录、总结,用于给新开启的会话衔接工作使用的"。用户 2026-04-22 发现 Claude 完成对话 D 后没有更新这两个文档,并要求以后每次都更新。

**How to apply**: 完成任何非平凡任务(尤其是 P1 MVP 的各个"对话"阶段)后,在最终总结之前或之后必须更新这两个文档。如果用户将此自动化需求配成 hook(SessionStart 时提示,或 Stop 时执行),那才是最稳妥的方式 —— 否则依赖我主动记得。
