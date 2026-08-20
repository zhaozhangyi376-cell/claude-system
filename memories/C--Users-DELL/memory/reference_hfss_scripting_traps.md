---
name: reference_hfss_scripting_traps
description: HFSS IronPython -RunScriptAndExit 脚本踩坑记录（DuplicateAlongLine 崩溃/命名/API）
metadata: 
  node_type: memory
  type: reference
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

## HFSS IronPython -RunScriptAndExit 踩坑（2026-06-15 ECBA 8×8 构建实测）

### 0. WCS=Global 必须显式设置（最重要！）
- 从 unit_cell 复制的设计，WCS 可能继承为 actP（扫描角 CS，Theta=45°,Phi=45°）
- 在该 CS 下 DuplicateAlongLine/Move 的 X/Y/Z 分量沿 actP 轴解读，导致元素散落三维空间（Z 偏-15mm、XY 位移错误）
- **必须在任何 dup/move 调用前，先显式设置 WCS=Global：**
  ```python
  oEditor.SetWCS(["NAME:SetWCS Parameter",
                  "Working Coordinate System:=", "Global",
                  "RegionDepCSOk:=", False])
  ```
- 诊断：Element1 z=[-15, -5] 而非 [0, 10]；ABC_8x8 dZ=161mm 而非 26mm → WCS 错误

### 1. DuplicateAlongLine 单次对象数阈值 ~15
- NumClones=N → N个总对象（含原始），N-1 个新克隆
- 单次产生 **>~15 个新对象 → 异步崩溃**（session 内随机 timing，不抛 Python 异常）
- **安全做法：始终 NumClones=2**（每次产生 3 个新对象），循环多次构建

### 2. 累积操作导致崩溃（60+ calls）
- 单 session 60+ 次 DuplicateAlongLine 积累后会崩溃（无论 NumClones 多小）
- **解法：两段脚本**，每段 <35 次 dup，中间通过 SaveAs checkpoint 文件衔接
- 每建完一行就 `oProj.Save()` 有助于延缓崩溃，但不能完全防止

### 3. DuplicateBoundaries=False 必须用
- HybridModalNetwork 设计中，若先删 FADDM boundary（LatticePair 等）再 dup → 崩溃
- **正确顺序：先 dup 建几何（DuplicateBoundaries=False），后清理 FADDM**

### 4. SetSolutionType 正确调用方式
- 错误：`oDesign.SetSolutionType("HFSS", "DrivenModal")` → TypeError
- **正确：`oDesign.SetSolutionType("DrivenModal")`**（只传一个字符串，无 "HFSS" 前缀）
- 如果仍报警告（'unknown', '\x00', ...）可忽略，不影响后续建模

### 5. FADDM 清理顺序
必须：先删 boundary → 再删几何
1. `oBnd.DeleteBoundaries(["LatticePair2"])` 等
2. `oEditor.Delete(ABC1, Rectangle5/6/55/66/67/68, PML_ABC1 ...)`
若在 HybridModalNetwork session 中直接删 boundary，HFSS 重验证 FADDM 崩溃。
解法：用**独立脚本 session**（ops 积累少，稳定）做清理。

### 6. DeleteArray API
- `oDesign.GetModule("ModelSetup").DeleteArray("A1")` → "expects no more than 0 arguments"
- 正确：`DeleteArray()` 无参数，或直接 try/except 忽略

### 7. 对象命名规律（element-by-element dup）
```
dup(Ellipse1)        → Ellipse1_1
dup(Ellipse1_1)      → Ellipse1_1_1
dup(Ellipse1 再次)   → Ellipse1_2（已有 _1，递增 → _2）
dup(Ellipse1 第三次) → Ellipse1_3
```
- 链式 dup（每次 dup 上一个）：Ellipse1, Ellipse1_1, Ellipse1_1_1, ...
- 同一对象多次 dup：Ellipse1_1, Ellipse1_2, Ellipse1_3, ...（后缀递增）
- 混合：Ellipse1_1_8 = 对 Ellipse1_1 做的第 8 次 dup

### 8. ECBA 8×8 两段式构建流程
**Script 1** (`ecba_8x8_brickwall.py`):
- 建 row1-7，每行 Save；row8 触发崩溃（checkpoint 保留在 ECBA_unit_work_copy.aedt）

**Script 2** (`ecba_8x8_row8_finish.py`):
- 开新 session，打开 checkpoint，只做 8 次 dup（row8），FADDM 清理，SaveAs
- 全程 ~15 秒，无崩溃

**BAT**: `C:\HFSS_auto\run_8x8_brickwall.bat`（自动刷新 copy + 运行两段）

### 9. ansysedt.exe 路径（此机器）
`C:\Program Files\ANSYS Inc252-1\v252\AnsysEM\ansysedt.exe`
启动参数：`-features=SF159726_SCRIPTOBJECT -RunScriptAndExit script.py`

### 10. `& $exe -RunScriptAndExit` 不阻塞（2026-06-24 sweep 实测）
- PowerShell 里 `& $exe -RunScriptAndExit script.py` **不阻塞**：ansysedt 把求解引擎 detach 后自身立即返回 → 批处理循环每 tag 只花 `Start-Sleep 3` 秒就"完成"，实际没求解。
- **正解**：`Start-Process $exe -ArgumentList "..." -PassThru`（不 -Wait）+ **轮询 log** 找 `=== END OK ===` / `ERROR:` 标记，配超时 + stall 检测（CPU/resultsize 双判）。参考 `run_8m8_sweep.ps1`。
- 诊断信号：solve_*.log 全空 + 每 tag 间隔正好 = Start-Sleep 值 = 假完成。

### 11. 离线烤入版 .aedt 不可靠（2026-06-24 sweep 实测）
- 离线文本改 VariableProp 烤参数生成多个 .aedt → **会混源 design + 复制丢材料 Solve Inside**：
  7 个烤入版里 4 个源 design = `8m8 (Modal Network)`，烤入丢 Solve Inside → `At least one material assignment should have solve inside set` → Setup1 无介质可算立即失败。
- **正解**：单 base .aedt + 运行时 `set_var`（`ChangeProperty` LocalVariableTab）注入参数，design 不变不复制。参考 `sweep_8m8_driver.py`。
- 另：跑 .aedt 原有宽带 Setup1（7.9–12.1GHz×64端口）太慢，30min 超时不够；用 FAST 单频屏蔽（EditSetup 改 SingleFrequency @7.9GHz + MaxPasses 6）。

### 12. `$MyInvocation.MyCommand.Path` 交互粘贴为空
- 把 .ps1 内容**粘贴**到 PowerShell 终端运行时，`$MyInvocation.MyCommand.Path` 为空 → `Split-Path` 报错。
- 正解：用 `powershell -File xxx.ps1` 跑文件，或 `$dir` 写死绝对路径，不依赖 `$MyInvocation`。

### 13. 几何构造 / 加载覆盖层 / 可加工化坑（2026-07-04 ECBA ADS 可加工化实测）
- **`build` 阶段不校验几何重叠——只有 Analyze 才暴露 `Parts X and Y intersect`。** "build 干净"是虚假信心，加了新实体必须真求解 smoke-test。
- **定位曲面体（圆柱腔/探针）的高度必须用 `GetObjectBoundingBox`，不能用顶点枚举**：曲面体在真实最高点没有顶点 → 顶点 bbox 少算高度（10.1 vs 真实 10.7）→ 上方覆盖层/泡沫切穿器件。
- 覆盖层/泡沫的**底面 = 扫所有非 vacuum/非 PML 实体的真高 + 0.3mm 气隙**（探针高于口径沿；且该高度随参数变，须运行时算不能硬编码）；覆盖层/泡沫用 `Subtract KeepOriginals=True` **从最大 vacuum 实体（空气域）挖出**，否则 intersect。
- **manuf 块里 `new_var` 新建的变量（sup_h/z_foam0）必须排除在通用 OV `set_var` 循环外**（set_var 改的是已存在变量）→ 否则 `Property 'sup_h' does not exist`。
- 完整可加工化 + ADS 去耦设计法见 skill `C:\HFSS_auto\skills\array-decoupling-surface`（实心贴片谐振破匹配→用 broken patch）。
