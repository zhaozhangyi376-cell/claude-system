---
name: project_ecba_8x8_faddm
description: ECBA 8×8 阵列;★已有5版求解结果+验收分析:8×8最优≈3×3最差(反相关),done01(带侧壁)最佳3/4;含晶格几何/参数 + WavePort 死结教训
metadata: 
  node_type: memory
  type: project
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

## ★8×8 求解结果 + 验收分析（2026-06-23）—— 这是当前主线，先读这段
WavePort 死结已绕过：用户在服务器求解了 5 个 `8m8_toZhao_from_*` 版本（8 端口参考=port 28 近中心），CSV 已迁回本机各版本 `csv_results_from_X\`。
**验收 4 项(带内最差7.9-12.1)**：H/D/E 扫描增益>20 | 所有 S(i,28)<−20(隔离) | S(28,28)<−10 | ActiveS(28:1)<−10。
工具：`ECBA_8x8\analyze_8m8_specs.py`(传父级目录出多版本对照) + `export_8m8_reports.py`(服务器导5报告→`csv_results_from_<工程名后缀>\`)。完整分析存 `ECBA_8x8\ANALYSIS_8x8.md`。

**★核心规律：8×8 最优 ≈ 3×3 最差（排名近乎倒置）**——3×3 不是 8×8 的代理，是误导：
| 设计 | 3×3 | 8×8(4项) | 8×8隔离S(27,28) | 8×8 actS最差 |
|---|---|---|---|---|
| V5(sy24) | **7/7** | 2/4 | −19.92 | **−7.41崩** |
| K4(sy21) | 6/7 | 2/4 | −19.46 | −8.05 |
| optE | 5/7 | 3/4 | −18.58 | −11.43✅ |
| **done01** | **2/7** | **★3/4最优** | −19.78(4违例) | −10.13✅ |

- **隔离瓶颈 = S(27,28)/S(29,28) = 28 的 X 向最近邻**（同 3×3 的 S54/S65）。**8×8 X邻耦合 ≈ 3×3 S54 + 1.90 dB**（optE/V5/K4 三点 delta 全 +1.9，干净可外推）→ 要 8×8<−20 需 3×3 S54≤−21.9（连 V5 都差 0.08）。
- **有源反射被 3×3 优化“反向”坑**：V5/K4 为压 3×3 隔离把 notch_p→−0.8/f_delh→0/inner_delh 推负，8×8 宽扫(θ±45°,φ−45°)有源失配崩；optE 系“温和”馈电(notch_p−1.4/f_delh−1/cav_rt1.09)反而 actS 最好。
- **★当前最优 = `ECBA_8x8\ECBA_done01\ECBA_Opt0610_0.185_JLC_20260617.aedt`**（外部/optiSLang 优化）：optE 系馈电 + **新增侧壁 sidewall_h=8mm 结构去耦** + 腔形细调(notch_h3.18/cav_TH0.95/cav_Lx15.55/edge_move0.58/sy20)。**3/4，唯隔离差 0.22**（−19.78 vs −20，4 个最近邻边缘违例）。侧壁比裸参数 +1.9 外推买回 ~0.5dB 且不伤 actS——走对了“结构去耦+保actS”路线。
- **done01 参数套 3×3（无侧壁，已解 `ECBA_3m3\ECBA_3m3_done01\`）= 仅 2/7**（S54−21.20/S95−20.98/S55−10.93/g10 3.11/g12 1.58 全欠，只 S65/avg 过）——证实 8×8 最优在 3×3 垮掉（无侧壁+optE馈电+小sy）。
- **后续**：优化必须放 8×8（带侧壁），3×3 只当“快筛+1.9dB修正”；在 done01 上微调侧壁高/腔形把隔离 0.22dB+4违例压过 −20 → 4/4。WAIM 救宽扫 actS 是另一备选。

## ECBA 8×8 阵列（2026-06-15）

### 成品文件（2026-06-17 归档为两版，按 ECBA_3m3_ToZhao 格式 docs/logs/results/scripts）
- **自建版** `C:\HFSS_auto\ECBA_8x8\ECBA_8x8_brickwall\ECBA_8x8_brickwall.aedt`（+ 同目录 .aedtresults；scripts/ 18 脚本、logs/ 18 日志+result、results/ port_map.csv）
- **老师版** `C:\HFSS_auto\ECBA_8x8\8m8_toZhao\8m8_toZhao.aedt`（标准参考，暂无脚本/结果，子目录占位）
- 设计名：`8x8_brickwall`；**实际 Solution Type = HFSS Hybrid Modal Network**（建档时 SetSolutionType("DrivenModal") 仅警告未生效，留在 Hybrid——这是 2026-06-17 WavePort 死结的根因，见下）
- Wave Port 未复制（DuplicateBoundaries=False），64 端口需后续指定
- ⚠️ 归档后 .aedt 移入子文件夹，旧脚本里硬编码路径 `...\ECBA_8x8\ECBA_8x8_brickwall.aedt` 已失效，续作需更新

### optE 参数（最优解，来自 3×3 ToZhao 隔离优化）

| 变量 | 值 |
|---|---|
| `space_x` | 21.5 mm |
| `space_y` | 21 mm |
| `abc_h` | 26 mm |
| `cav_Lx` | 15.35 mm |
| `cav_rt` | 1.09 |
| 其余 | 见 ECBA_unit_work.aedt 设计变量 |

### 砖墙几何

- 奇数行 (1,3,5,7): Y=0,2sy,4sy,6sy; X=0,sx,...,7sx
- 偶数行 (2,4,6,8): Y=sy,3sy,5sy,7sy; X=sx/2,3sx/2,...,15sx/2
- ABC_8x8 封装: XSize=space_x×8.5+20mm, YSize=space_y×8.5+20mm, ZSize=abc_h

### 构建脚本（两段式，绕开 HFSS 异步崩溃）

```
run_8x8_brickwall.bat  →  ecba_8x8_brickwall.py + ecba_8x8_row8_finish.py
```

- **Why two scripts**: HFSS -RunScriptAndExit 在单次 session 做 60+ DuplicateAlongLine 后异步崩溃
  （第 1 段建 row1-7 + 每行 Save；崩溃在 row8 save；row7 的 checkpoint 保留在 ECBA_unit_work_copy.aedt）
  （第 2 段开新 session，只做 8 次 dup + FADDM 清理 + SaveAs，10 秒内完成）
- NumClones=2 only（每次 3 个新对象），避免 >15 对象/次的崩溃阈值
- DuplicateBoundaries=False（ports/LatticePair 不复制，避免 HybridModalNetwork 验证崩溃）
- SetSolutionType("DrivenModal") 调用方式：只传一个字符串，不加 "HFSS" 前缀
- 第 1 段 SetSolutionType 警告 ('unknown', '\x00', ...) 但不影响建模

### WavePort 批量装配死结（2026-06-17 实测，未解决）
脚本批量装 64 WavePort 全失败，根因双重：
1. **Hybrid Modal Network 不兼容脚本 AssignWavePort**：端口创建即"残缺"（名字注册占用，但 GetBoundariesOfType/GetExcitations 看不到、DeleteBoundaries 删不掉），每轮 Save 累积污染 .aedt（实测 66+ 残缺端口）→ 装任何 P_xx 即 "Duplicate port name"（起点 P_22→P_12→P_01 随污染前移就是铁证）
2. 几何/API 已摸清可复用：co_sub1 底面=环形面 FID 19685（**GetFaceCenter 对环形/曲面报 "not planar"，须用 GetFaceByPosition 偏移中心 1.5mm 命中**）；同轴端口须 **UseIntLine=False**（自由 XYZ 积分线落不到环面上报 "endpoints must lie on the port"，单胞 '1' 用 OnEdge 难脚本复现）；AssignWavePort 的 Modes 用嵌套数组 ["NAME:Modes",["NAME:Mode1",...]] 不是 "ModesList:="
解法方向（用户选定）：文本清洗 .aedt 删残缺端口 + 真正切 DrivenModal（注意 .aedt 含 unit_cell + 8x8_brickwall **两 design**，Wave Port 块分散：8584=unit_cell 的端口'1'+LatticePair，37767+=8x8 的 P_xx，清洗只动后者）

### 其他踩坑（本机，2026-06-17）
- OpenProject 崩溃根因：被 kill 的求解残留**损坏的 .aedtresults**，删掉它 OpenProject 即恢复（ping 证明 ansysedt 本体健康）
- 单胞 ECBA_unit_work.aedt 求解 MPI hang（MultiFreq 并行频点），且工程被历史实验污染——8×8 才是正路。详见 [[reference_hfss_faddm_savefields_trap]] [[project_ecba_3m3_decouple]]
- FADDM: LatticePair2/3/4 已删，纯有限阵列

**⚠️2026-07-10 路径过期**：`ECBA_8x8_brickwall\` 已随三目录重整移到 `C:\HFSS_auto\ECBA_8x8\archive\02_brickwall_earliest\ECBA_8x8_brickwall\`（早期建模阶段已被后续 done01/ADS_8x8 全部取代）。当前主战场路径与两条并存最优见 [[reference_ecba_carrier_detune]] 文末重整段。

## ★3×3 Q7/Q7dmn 迁移 8×8 两档交付(2026-07-22)

用户嫌 ADS+DMN 全栈加工太复杂，要 3×3 无 ADS 战役的两档结果（Q7 裸阵 6/7、Q7dmn 中心 L-C 匹配节
7/7）迁到 8×8 去服务器验证。目录 `ECBA_8x8\ADS_8x8\v4_w5_8x8\`，基座仍是 `8m8_delth_wall`。
- **档1** `ads_8m8_v4_Q7bare_TIER1.aedt`：Q7 全部 12 元件参数（与 8×8 default 全不同，逐项覆盖，
  不可假设继承）迁移 + 剥离 ADS（256 片确认 0 残留）。
- **档2** `ads_8m8_v4_Q7dmn_TIER2_UNVERIFIED.aedt`：档1 基础上插 3×3 重综合的中心 L-C 匹配节
  （串C0.665pF+并L4.04nH）。**关键发现**：这个 8×8 base 模型（`ECBA_Opt0610_..._JLC...aedt`）
  只有**一个**元件（`co_sub1`/`inner1`）被完整建出馈电结构，其余 63 个是简化几何、无 `co_sub`
  命名对象——和 3×3 的"单一测试端口"语义同构，天然只能单点插入。`co_sub1` 实测半径 2.050mm 与
  3×3 沿用的 RB=2.05mm 精确吻合，证明同轴截面共享、插入维度可直接沿用不算瞎猜。值未重综合对
  8×8 实际阻抗，预期失调，服务器解出来看失调多少而非指望直接达标。
- **★重要背景**：8×8 项目自己 2026-07-07 已经跑过一次"非ADS"（`NONADS_5of5_PUSH.md`，用
  8m8_JLC+edge_move，结论2/5~3/5，隔离↔activeS/S2828/D互斥，已放弃归档 `NA_nonads_failed/`）。
  这与 3×3 刚发现的 g10 razor 是同一类故事，Q7 只是换了配方，不改变这条兑换线大概率仍在。
- 判读见 `v4_w5_8x8\Q7_MIGRATION_README.md`。踩坑记录：`-RunScript` 跑完不自动退出 ansysedt，
  必须轮询日志到 END OK/ERROR 后手动 taskkill，否则叠加实例互相锁文件（教训，浪费~30min）。
