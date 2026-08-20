---
name: reference_hfss_faddm_savefields_trap
description: HFSS FADDM 单胞扫描求解必须 SaveFields=False，否则体场快照爆盘且污染解状态
metadata: 
  node_type: memory
  type: reference
  originSessionId: ea855aac-223c-4b9e-a868-dd30ec5a74a3
---

HFSS FADDM/Floquet 单胞做相控阵扫描分析（Optimetrics 扫 scan_phi×scan_theta）时，频率扫描的 `SaveFields=True` 是灾难：

- 每个频点保存整个三维空间体场 `fields.evtrs_*_D0x`，**每个 ~240 MB**。Interpolating 101 点 × 4 个扫描变体 → 60 GB+，瞬间写爆 C 盘（这台机器 C 盘本就紧张）。
- 一旦磁盘写满，求解中途报 `process hf3d error: Unable to write to file ... Low disk space`，**且 Optimetrics parametric 失败后会把整个 Setup 的解在工程层面标记为失效** —— 即使部分变体磁盘上有完整解文件，所有报告（CreateReport / ExportToFile）都返回 "has no data" / "Report not found"，救不回来，只能重算。

**正确做法**：
- `SaveFields=False`（体场 evtrs 对 S11/有源驻波/增益曲线全都不需要）
- 要算增益（远场）就 `SaveRadFields=True` —— 远场 `fields.sf_fld_*` 每个仅 ~5 MB，安全。
- 逐个 `set_var(scan_phi/scan_theta)` + `oDesign.Analyze("Setup1")`，**不要用 Optimetrics parametric**（它失败时会连带污染解状态）；每个 case 解完立即导出，前面结果不受后面影响。

清理已产生的体场：只删 `fields.evtrs_*`，保留 `fields.sf_fld_*`（远场）、矩阵、网格、.asol 索引。

关联 [[reference_hfss_scripting_traps]] [[project_hfss_auto]]。当前实例见 ECBA_8x8 增益/有源驻波任务（C:\HFSS_auto\ECBA_8x8\，单胞工程 C:\HFSS_auto\ECBA_unit\ECBA_unit_work.aedt）。
