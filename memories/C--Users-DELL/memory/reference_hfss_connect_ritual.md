---
name: reference_hfss_connect_ritual
description: "本机碰 HFSS 前的固定连接仪式脚本——把\"每次新 session 重解握手/桥接\"变成\"跑一个脚本见 OK 再动\""
metadata: 
  node_type: memory
  type: reference
  originSessionId: 41790d9a-2941-4331-b12d-0cd0d4d24a76
---

**问题**：每个新 session 要打开 HFSS 操作时，总花很长时间重新解决握手/桥接。根因是机制性的：session 无状态冷启动，我每次得重新回忆+验证环境；且本机 gRPC/COM attach 那条路是坏的（疑似校园安全软件碰 COM/temp），能用的只有 `-RunScriptAndExit` 原生 oDesktop 注入；加上孤儿 ansysedt 进程污染。见 [[reference_hfss_scripting_traps]] [[project_hfss_auto]]。

**★根治（2026-07-01 建）**：把启动从"临场判断"下沉成固定脚本 + 本铁律。**任何 session 碰 HFSS，第一步先跑连接仪式，见 `=== HFSS OK ===` 再动。**

- 连接仪式：`C:\HFSS_auto\hfss_connect.ps1`（探针 `hfss_probe.py`）
  - `powershell -File C:\HFSS_auto\hfss_connect.ps1` —— 安全模式：**有活 ansysedt 进程则 Guard 拦下不盲杀**（退出码 2），保护别的 session 正在跑的求解/优化。
  - 加 `-Force` —— 确认清场：kill 全部 ansysedt + 清 `%LOCALAPPDATA%\Temp\hfss_*.pjt` 后建连接。
  - 退出码：0=HFSS_OK（可开工）/1=探针失败（查 license[[reference_ansys_license_lmreread]]/驱动）/2=Guard 拦下（未动任何东西）。
  - 本机 exe = `C:\Program Files\ANSYS Inc252-1\v252\AnsysEM\ansysedt.exe`（v252；8×8 的 v261 在服务器不归本脚本管）。

**铁律（碰 HFSS 前默念）**：①先跑 hfss_connect.ps1 见 OK 再动；②只走 `-RunScriptAndExit`，**永不试 gRPC / pywin32 COM attach**（本机坏）；③求解前清孤儿+清 temp（-Force 或复用 run_campaign.ps1 内置的 kill）；④`& $exe -RunScriptAndExit` 不阻塞，须 Start-Process -PassThru + 轮询 log 找 `=== END OK ===`（见 [[reference_hfss_scripting_traps]] §10）。
