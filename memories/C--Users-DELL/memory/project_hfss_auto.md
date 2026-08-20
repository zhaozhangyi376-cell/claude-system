---
name: project_hfss_auto
description: HFSS 自动化能力枢纽 C:\HFSS_auto + 用户级入口 skill antenna-cae-automation，与 C:\CST_auto 并列
metadata: 
  node_type: memory
  type: project
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

2026-06-09 建。**HFSS 自动化经验枢纽 `C:\HFSS_auto`**，对标姐妹库 `C:\CST_auto`（17 skill）。

**2026-06-15 重构（结构已变，以此为准）：**
- 起手必读改为 `C:\HFSS_auto\CLAUDE.md`（**CC 进该子树自动加载**的项目宪法：红线环境 + 「任务→skill+tool」双列路由表 + 脚本铁律 + 目录地图）。原根 `INDEX.md` 已被吸收删除；`skills\INDEX.md` 留作详细目录。
- skill 已 **9 个**（2026-06-17 加 `multigoal-pareto-optimization` 多目标战役方法论），`skills\<name>.md` 扁平化。**文件名 2026-06-17 起去掉开头 `hfss-` 前缀**（项目级 skill 在 HFSS 根目录下冗余；`paper-to-hfss-workflow` 保留，hfss 在中间表"复现到HFSS"有义）。`name:` 字段/`[[交叉引用]]`/INDEX.md/CLAUDE.md 路由表已同步。它们是只读参考，非 CC 自动调用的 skill。
- 已 `git init`（见 [[feedback_keep_cwd_hub]]）。`tools\` 集中所有可双击脚本，ECBA 拆为 `ECBA_unit\` / `ECBA_8x8\` / `ECBA_3m3\` 三目录。

**跨 session 入口 = 用户级 skill `C:\Users\DELL\.claude\skills\antenna-cae-automation\SKILL.md`**（这是关键修复：之前 `.claude\skills\` 全空，所以没有任何东西跨项目可用）。它在每个 session 的 skill 列表出现，碰 HFSS/CST 自动化时路由到对应枢纽。

**Why:** 用户 HFSS+CST 都用，想每次都直接走已走通的最高效路径。底层逻辑相通（提需求→写脚本→软件跑→对原文→迭代），只 API 不同。
**How to apply:** 碰任何 HFSS 脚本化建模/复现/优化，进 `C:\HFSS_auto\` 子树时读 `CLAUDE.md` 的路由表 → 先 Read 表里点到的 `skills\<name>.md` → 用对应 tool/template，build-first smoke test。（CST 侧仍走 antenna-cae-automation / `C:\CST_auto`。）

这台机器 HFSS 必须走 `ansysedt.exe -RunScript` + 原生 oDesktop（PyAEDT/gRPC 废了），详见 [[aedt-grpc-broken-use-runscript]]。源实例：`C:\Users\DELL\Desktop\final project\hfss_repro\`（课程 Paper4 项目下顺带练通的 HFSS 链路；该项目主线仍是 CST 的 ME dipole，见 [[project_tianxian_paper4]]）。
