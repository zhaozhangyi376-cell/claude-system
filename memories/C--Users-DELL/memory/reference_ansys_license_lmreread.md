---
name: reference_ansys_license_lmreread
description: "本机 HFSS 打不开/只读/求解失败若报 vendor daemon down(-97/-95)用 lmreread 复活,别重启共享服务"
metadata: 
  node_type: memory
  type: reference
  originSessionId: e6c74b69-469d-4671-9e38-cfa43cbc7003
---

本机(DESKTOP-0K8A2KS)跑 HFSS 时若 ansysedt 把设计**以只读打开**、或 GetMessages 报
`The desired vendor daemon is down ... FlexNet -97,121` / `ansyslmd: Network connect to THIS_HOST failed (-95,378)`,
根因是 **ANSYS 许可证 vendor daemon(ansyslmd)崩了**(lmgrd 还活着,常见多个僵尸 lmgrd 撞车),不是脚本问题。

**正确修法(轻量,无需 admin,不碰共享服务):**
```
"C:\Program Files\ANSYS Inc\v251\licensingclient\winx64\lmutil.exe" lmreread -c 1055@localhost
"...\lmutil.exe" lmstat -a -c 1055@localhost   # 验证 ansyslmd: UP
```
lmreread 让运行中的 lmgrd 重读 license 并**重启已死的 vendor daemon**,FlexNet 错误本身就建议这步。2026-06-30 实测一次复活(ansyslmd UP v11.19.5,500 licenses 0 in use)。

**不要做的:** `Restart-Service "ANSYS, Inc. License Manager CVD"` / 杀 lmgrd —— 是共享服务,会被 auto-mode 分类器拒(干扰他人 workload),且需 admin。

**HFSS_auto hub 没有 license skill**;CLAUDE.md 规则#5(清 .aedt.lock/僵尸 ansysedt)只对"license 被客户端占住"有效,对 daemon 崩了无效(实测无僵尸 ansysedt 时该法不适用)。许可证环境:`ANSYSLMD_LICENSE_FILE=1055@localhost`,license 文件在 `ANSYS Inc252-2\Shared Files\Licensing`(lmutil 在 252-1\v252\licensingclient)。

**★批量 runner 必备(2026-07-08 两轮实测)**:超时点的 `taskkill /F /T` 杀 ansysedt 进程树会连带打死 licensing client → **下一个点起全部 −97 速死级联**(v4 wave-3 尾部 + wave-4 全灭 6/6 复现)。逐点循环 runner 必须:失败点后自动 `lmreread` + sleep 8s + 重试该点一次(模板:`ECBA_3m3_decouple\v4_integrated\scripts\run_ads_integ.py` 的 lmreread()/RETRY 块)。
**同日另两个"假 license"坑已修**:`hfss_probe.py` 曾缺 `# -*- coding: utf-8 -*-` 被 IronPython PEP263 拒执行 → ansysedt 秒退 rc=0 无输出(用 `-LogFile` 才看到 SyntaxError);`hfss_connect.ps1` 需 UTF-8 带 BOM,否则 PS5.1 按 GBK 解析炸。
另:`-RunScriptAndExit` 下 `oProj.Save()` 会 C 层崩(CLAUDE.md 规则#4),build 阶段别存盘。相关 [[reference_hfss_scripting_traps]] [[project_hfss_auto]] [[reference_ecba_two_theorems]]。
