---
name: feedback_hfss_csv_param_import
description: 在 HFSS 设计间转移整套参数(Design Properties 组合)时,直接用原生 CSV 导入工具,别文本硬改 .aedt
metadata:
  node_type: memory
  type: feedback
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

2026-06-17 用户纠正。**把一套参数(Design Properties 组合)从一个 HFSS 设计转移到同源另一个设计时,直接调用原生「Design Properties → Import from CSV」工具,不要文本正则改 .aedt 的 VariableProp。**

**Why:** 文本 baked .aedt 这次踩了一串坑——文件 **read-only 属性**导致 WriteAllText 拒绝写,失败的写还把 .aedt **删没了**(靠 git 恢复);且只改 primitive 值、**不会同步派生变量公式**(我改后 8×8 的 `inner_h` 还是 `f_base_h+f_delh-f_base_cut`,而 V6 是 `f_base_h+f_delh`)。原生 CSV 导入干净、原子、**连派生公式一起同步**(实测把 inner_h 公式也改成了 V6 的),用户一步到位且 26 个变量 0 误差。

**How to apply:**
- CSV 格式 = HFSS Design Properties 导出格式:表头 `"Variable Name","Variable Type","Value:Associated Array"`,每行 `"<name>","Variable","<value/expr>"`。导出:HFSS 里 Design Properties → Export(或从 .aedt 正则抓 VariableProp 生成,见本 session 给 V6 生成 CSV 的做法)。
- 导入:目标设计 Design Properties → Import,选该 CSV → 全部变量(含派生)被覆盖。
- 脚本侧已有现成工具:`tozhao_driver.py` 的 **`OPT_CSV`** 环境变量就读这个格式,逐行 `ChangeProperty` 应用(只取 Type=="Variable" 行)。要 headless 转参直接走它。
- 验证:写个小 py 把 CSV 期望值 vs 目标 .aedt 的 VariableProp 逐变量比对(见 `ECBA_8x8\8m8_toZhao_from_csv\verify_csv.py`)。

**红线提醒**:文本改 .aedt 前若非走原生工具,至少先 `attrib -r` / `IsReadOnly=$false` 清只读、确认无 ansysedt 持有句柄、且改前已 git commit(可恢复)。PowerShell `"$f.lock"` 会被解析成 `$f`.lock 属性访问(空)→ 用 `($f + '.lock')`。见 [[project_ecba_3m3_decouple]] 的基础设施。
