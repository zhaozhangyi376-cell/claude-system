---
name: project_ecba_3m3_nsga
description: "ECBA_3m3 box-7/7 NSGA-II 自主搜索(sx≤22,sy≤21)；与另一会话共用单HFSS；watchdog守护，那边停了会自动继续"
metadata: 
  node_type: memory
  type: project
  originSessionId: 49adcba2-6953-44b4-925d-0ef8d6d99c38
---

2026-06-20 起。在 `C:\HFSS_auto\ECBA_3m3\ECBA_3m3_nsga\` 用 **pymoo NSGA-II** 在盒约束 **sx≤22 & sy≤21** 内搜 7/7（独立于另一会话的手动网格 run_box.ps1）。配套 [[project_ecba_3m3_decouple]]（V5/V6 背景、7 目标定义、求解极不稳对策）。

**基础设施（venv=py3.11+pymoo0.6.1.6+psutil）：**
- `hfss_eval.py` — 共存安全评估器：自有 work/results/logs，**绝不 kill-all**（只杀自己 PID），复用 IronPython `tozhao_driver.py`；两段式 eval（@12 出 S+g12，近可行才补 @10 出准 g10）；JSON cache + evals.csv，确定性种子→重跑靠 cache 秒进续算。
- `nsga_run.py` — 6 连续变量(space_x/space_y/cav_rt/inner_delh/notch_p/f_delh，sub_h5.5/cav_h9.8 固定)，7 目标=约束(feasibility-first)，2 目标=worst S侧 vs worst gain。ask-tell，POP12 MAXGEN60。种子已用 harvest 的真前沿。
- `harvest.py` — 把另一会话 frontier results（同盒：subh5.5/cavh9.8）按 box_batch.log 的 OV 反解→合并 @12/@10→准确 7 指标打分。
- `watchdog.py` — 守护：nsga_run 意外死就重启（cache 续算），见 `FOUND_7of7.json`/`DONE`/`STOP` 才停。**手动停：在 nsga 目录建 STOP 文件。**

**共存铁律（实测）**：一台机一个 HFSS。另一会话 run_box.ps1 每 tag `Stop-Process ansysedt` 杀全部，且 campaign 背靠背、空隙仅 ~2min < 单解 ~4min → **scavenge 模式下我方完不成解**。用户选 scavenge：我方 `QUIET_S=240`（须连续 4min 空闲＝那边真停了）才启动，故**那边一停即自动接管**。

**★最终结论（2026-06-21，32点全解+3代收敛，见 ECBA_3m3_nsga\SUMMARY.md）**：盒内最优 = **5/7**：`space_x=22 space_y=20.5 cav_rt=1.2 inner_delh=-0.7 notch_p=-0.6 f_delh=-0.5`（sub_h5.5/cav_h9.8）。过 S65/S95/S55/avg/g12(=2.14)，差两项：**S54=-21.34(欠0.261) + g10=3.12(欠0.079)**。比 V6 在更松 sy≤22 的 4/7 还好。**两堵墙(全32点)**：①**g10 准确值 2.908~3.144，从不到 3.2**(最好3.144仍欠0.056,且在np-0.8处匹配塌)；②S54 最好-21.493(欠0.107,也在np-0.8)。**死结=notch_p**：np-0.6 拿 S55+avg+g12(5项) 但 S54/g10 欠；np-0.8 推 S54/g10 但毁匹配/g12 → 6旋钮无法同时满足两边 → **盒内(sy≤21) 7/7 物理不可行,5/7 是实际天花板**。唯一没试的攻 g10 杠杆=放开 sub_h/cav_h(8变量)，但前提是基板/腔高是可改设计量而非固定工艺。

**How to apply（续作/恢复）**：查 `state/progress.json`、`evals.csv`、`FOUND_7of7.json`。要让它真正推进须 HFSS 空出来（让另一会话停，或本就停了）。重启只需 `venv\Scripts\python.exe nsga_run.py`（或 watchdog）。

**⚠️2026-07-10 已过期/已被突破**：本条"盒内5/7天花板"结论已被后续 ADS 去耦覆盖层路线突破至7/7（不加结构才有此墙，加ADS后可破），见 [[project_ecba_3m3_decouple]]。目录也已重整：本文件夹整个移到 `C:\HFSS_auto\ECBA_3m3\archive\03_box_constraint_search\ECBA_3m3_nsga\`，`hfss_eval.py` 里硬编码引用的 `optE_iso`/`ToZhao` 路径未随归档同步更新，若真要恢复先查。
