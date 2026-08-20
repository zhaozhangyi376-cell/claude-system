---
name: CST AI 平台项目（已退役 — 仅作只读借鉴源）
description: cst_ai_platform 已退役，主线 2026-05-03 拆出 order01。本目录仅作 skill 经验借鉴源，禁止读其代码/工程/写入任何文件
type: project
originSessionId: 88af9ca2-2eeb-4973-a775-7118c4737870
---
**⚠️ 状态：已退役（2026-05-03）**
当前主线已迁至 `C:\Users\DELL\order01\`（见 project_order01.md）。
本目录仅作 **只读借鉴源**：可参考 `skills/` 下 5 个旧 skill 的经验，**不读取代码、不引用工程文件、不写入任何内容**。
若新任务想动 cst_ai_platform/ 下的文件，先停下来与用户确认。

**项目根目录(关键!):** `C:\Users\DELL\cst_ai_platform\`
所有相对路径(`antennas/ridge_slot/...` / `test/...` / `skills/...`)都从这个根算起,
**不是** `C:\Users\DELL\`。换会话第一件事先确认 cwd,否则 4 个源文件全部 Read 失败。

**当前主线(导师反馈调整后,对话 M 起):**
文献复现路线 —— 论文 PDF → Claude 写 VBA → CST 跑 → 对比 → 修 → 提炼 skill。
不是端到端代理/逆向。原代理 + BoTorch 路线降级为 P2,已跑 64 点真实数据 + 4 架构对比 + BO MVP,
checkpoint 全在,以后按需续。

**进度速查(详见 `cst_ai_platform/CLAUDE.md` 第 6 节):**
- ACP 端到端管道:✓(对话 F-J,数据 + farfield + BO 全跑通)
- Ridge slot 文献复现 v1→v2 CST-native:✓(对话 K-M)
- 当前剩余差距 = DiscretePort 50Ω vs 脊波导 TE10 ~几百 Ω 的阻抗参考失配,需要 WaveguidePort
  解决,但 headless 下 `WaveguidePort.Reset` 触发 (10090) ActiveX 死锁,只能 GUI 跑

**Skill 库位置:** `cst_ai_platform/skills/`(project-local,**不是** `.claude/skills/`)
- cst-headless-driver.md / cst-vba-conventions.md / cst-vs-hfss-modeling-habits.md
- cst-farfield-extraction.md / paper-to-cst-workflow.md

**How to apply:**
- 文件路径引用一律用绝对路径,起头都是 `C:\Users\DELL\cst_ai_platform\`
- 找不到文件先怀疑 cwd 写成了 `C:\Users\DELL\`,而不是怀疑文件不存在
- 写 VBA 前先看 `skills/cst-vba-conventions.md`(9 条铁律)和 v2 参考实现
- 参考文件:`项目总结_ACP天线仿真对比.md`(在 `C:\Users\DELL\` 根目录,这个是真的在那儿)
