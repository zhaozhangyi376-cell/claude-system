---
name: feedback_keep_cwd_hub
description: 决定保持 cwd=C:\Users\DELL 作跨项目 hub，不把 VS Code 切到单项目文件夹
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

2026-06-15 决定：**继续从 `cwd=C:\Users\DELL` 启动 CC（跨项目 hub），不把 VS Code workspace 切到 `C:\HFSS_auto` 之类单项目文件夹。**

**Why:** CC 的 memory 与 session 历史按 cwd 分区，存在 `~/.claude/projects/<sanitized-cwd>/`（如 `C--Users-DELL`）。切 cwd → 生成空的新 project key → 丢失自动加载的 `MEMORY.md` 与全部 session 连续性（旧数据物理还在，但不再注入、resume 不到）。`C:\Users\DELL` 这一个 key 下挂着所有项目（order01/CST 在 Desktop、HFSS_auto、课程、飞书桥接），共享一份 memory + 一池 session，是有意搭建的枢纽。`~/.claude/` 顶层无用户级 MEMORY.md/CLAUDE.md——跨 cwd 通用的只有 settings/skills/凭证/MCP。

**How to apply:** 想要"项目级聚焦"的 ergonomics 时，用**子树 CLAUDE.md**（CC 工具读到该子树文件时按需加载，不是 prompt 提一句就加载）或 `/add-dir`，而不是切 cwd。除非某项目变成长期唯一焦点且愿意为所有项目都改成一项目一实例，否则不切。

**附带（2026-06-15 同批完成）:**
- `C:\HFSS_auto` 已 `git init`（首提交 04d507a，中文 message）。`.gitignore` 排除 `*.aedtresults/`（~3.3GB 求解输出）、`HFSS_help.pdf`（135MB）、锁/信号量；.git 仅 ~9MB。见 [[project_hfss_auto]]。
- `~/.claude/projects/` 下 3 个递归脏 key（在 `.claude` 内误启动 CC 所致）已 **archive 到 `~/.claude/projects_archive/`**（非删除，内含真实 session 与抢救出的 `_salvaged_memory/`）。脏 key 含真实数据时一律先归档再说。
