---
name: tianxian-paper4-fullwave-me-dipole
description: 《天线理论与技术》课程 final project — Liu/Sun/Wong IEEE TAP 2026 全波 ME dipole 馈源复现，根目录 C:\Users\DELL\Desktop\《天线理论与技术》\final project\，与 order01 分离
metadata: 
  node_type: memory
  type: project
  originSessionId: fc87df1a-3382-42ba-bee7-2dabb1b52569
---

## 项目位置与边界

**课程**：《天线理论与技术》Final Project，独立于 order01（order01 长期复现库；本项目是课程 3 周作业）

**根目录**：`C:\Users\DELL\Desktop\《天线理论与技术》\final project\`

**论文**：Liu, Sun, Wong, *IEEE TAP*, 2026, DOI 10.1109/TAP.2026.3681392
全波磁电偶极子高增益毫米波馈源，Ka 段 25-45 GHz。

**复现范围**：仅 Ant.III 馈源本体，不含 metalens。

## 关键交付（截至 2026-05-27）

### `cst_repro/` — 完整工程目录
- `build_ant3.py` — CST headless 建模脚本，支持 v1/v2/v3/v4/v5 5 个 variant
- `sweep_diag.py` — 8-参数诊断扫参 driver
- `run_and_extract.py` — offline S11 提取（cst.results 接口）
- `Ant3_v5.bas` — 最终 v5 VBA（~6800 行）
- `params.md` / `spec.yaml` — TABLE I 27 in-plane + 6 PTH radii 完整契约
- `FINAL_REPORT.md` — 完整复现报告（19 sim runs、4 根因、最终指标）
- `STATUS.md` / `DIAGNOSIS.md` — 中间过程账本

### `第一周进展/` — 第 1 周汇报材料
- `逐字稿.md` — 5 分 30 秒演讲稿
- `第一周汇报_文案.md` — 4 页 PPT 标题/要点/讲稿
- `素材清单.md` — 图位 + Claude Design 待画 ASCII 描述
- `最终交付指南.md` — 上传清单 + Claude Design Prompt
- 5 张 PNG（S11 对照 + 进展演化 + 2 扫参证据 + CST 几何）

**CST 项目**：`C:\Users\DELL\cst_repro_paper4\Ant3_v5.cst`（含 results）—— 路径用 ASCII 避开中文路径坑

## 进度状态（2026-06-01 更新到 v12）

- **数据/工程目录已迁移**：`C:\Users\DELL\Desktop\paper4_data\`（原 cst_repro_paper4 改名+移桌面）。脚本仍在 `C:\Users\DELL\Desktop\final project\cst_repro\`（项目根已独立为 `C:\Users\DELL\Desktop\final project\`）。
- **v6→v12 大重构**（build_v6..v12.py + sweep_v10.py 通用扫参器，每版 fresh .cst）：逐轮按用户读图修正几何。
- **几何已全部按论文修正（v12）**：双层 F4BTMS220；**patch 沿 y 上下堆叠**居中(0,0)（x 宽 b1=5.4 / y 长 a1=2.9 / 间隙 a2=1.35=M孔径）；主耦合缝移到 **M 孔径正下方 y=0**（孔径耦合，stem 正下方穿缝）；4 类 PTH 各自 z 深：A patch 行 z=h→2h、**B SIW 方腔墙 z=h→2h（仅上基板，深 1.016，不是全板！）**、C sub_gap z=0→h、D t_stub 馈电沟道 z=0→h；同轴 via 全板 z=0→t1 在 **腔外 y=+10.5**（+antipad r=0.8 挖 L2/L1、lumped port 50Ω）；T-stub head 顶=via。
- **2026-06-01 突破：PTH 焊接 bug 找到并修复**。根因=金属层用零厚度薄片，PTH 圆柱端面停在同一 z 平面 → CST 里"相切不相交"焊不上 → patch/馈电全脱耦（解释 v7 起反复脱耦）。修复=所有 PTH 的 z 延伸 ±0.05 强制体积穿透相邻金属层。同时按 Table I 精确化 patch+PTH：patch 间 y 距=**c1=1.38**，patch 内两排间距=**a2=1.35**，两 inner 排间距=**c2=2.40**，每排 PTH x 长=**b2=4.50**（4 排在 y=±1.20/±2.55）。L1 挖空 l3 方腔内部=外框+2 patch 岛。
- **修复后 v12**：−10dB BW **10.8%**（best，2.5×），min −36dB，宽带行为首次出现。**但整条带偏高 38-46 GHz**（论文 25-45 中心 33），高约 6 GHz。下一步=把带拉回 33（疑似 L1 全挖空致腔顶开放、εr_eff 偏低使谐振高 ~20%；或需尺寸/εr 核查 + Fig.6 调谐）。
- "看不到 PTH 孔洞"是正常的：patch/SIW PTH 是实心 PEC 连接柱（不挖 antipad），只有同轴信号 via 有 antipad 孔。
- **2026-06-01 决定性诊断**：焊接修复后再扫 a1（2.9→5.0 加倍），S11 曲线**完全重合、零效应** → patch 完全不参与，10.8% BW 全来自馈电/腔/M孔径，E 偶极子未激励。
- **馈电模型两种试验（均未真正复现）**：(1) **T 当信号微带**（L3=大地板−T槽+T信号岛，外圈 PTH 当地墙）→ −10dB BW **10.8%**@38-46，但 patch 死。(2) 按用户"L3=基底+T金属(非地板挖槽)"反转→ **T 当 SIW 底地**+同轴探针(穿 r6 antipad)+周边 PTH 连 L2：探针接 L2 后 −12.27dB@38GHz、BW 仅 **2.7%**（更差）。PTH 填进 T 内部(当 T 是信号时)→短路 −3.4dB。
- **馈电拓扑已由用户拍板确定**：L3 = T-stub 信号铜（接同轴内导体，唯一连接）+ 周围地平面，二者隔 d_gap；PTH 围墙圆心在地平面(T 边界外)，连 L3 地→L2 地，不碰 T-stub。即 10.8% 那版拓扑。
- **2026-06-01 最佳已稳定复现**：build_v12.py（d_gap=0.4、D 围墙偏移固定 +0.5）→ **−36.44dB@39.93GHz、−10dB BW 10.8%、−15dB 5.7%**。敏感性：d_gap 0.25→−4.7dB(塌)/0.4→10.8%；围墙偏移 +0.5→10.8%/+0.575→4.4%。SIW 对间隙与墙位极敏感。
- **2026-06-01 表面电流诊断（决定性，用户在 GUI 看了 h_33/h_40）**：能量**局部困在馈电点（T-stub head 顶端亮点 300-600 A/m）**，patch/腔体全噪声级≈0。**−36dB 的 S11 深谷 = 馈电局部损耗谐振（tanδ 吸收），不是辐射**。天线没在工作。head-stem 焊接(stem 伸进 head 0.5mm 重叠)→ S11 不变，排除该机械疑点。
- **根因判断**：T-stub stem 宽 w2=5.75 在 h=1.016/εr=2.2 上是极低阻抗(~30Ω, W/h≈5.7)、严重失配且偏谐振，能量在馈电点驻留不传播 → 缝/patch 收不到能量。从图纸反推 coax→缝→ME偶极 耦合链 ~15 版未打通。**headless 对图猜几何已彻底到极限**。
- **2026-06-01 馈电拓扑确定（用户最终梳理）= SIW 馈电，非微带**：T-stub 本身=SIW 底壁（实心 T 形导体，非信号线）；SIW 顶壁=L2 大铜面；侧壁=T 周边 PTH（连 T-stub↔L2，本就该连通成封闭波导）；地在 L2。同轴内导体从底部经 T-stub 上同轴孔注入 SIW 腔；T 形(w1头宽→w2窄)做阻抗渐变。L3 只有 T 形金属，周围全基底（不是大板挖槽）。
- **关键修复（突破）**：端口改为**垂直集总端口** Point1(0,feed_y,0 在T-stub)→Point2(0,feed_y,h 在L2)、+z；且 feed_y 必须离 head 顶背短墙约 **λg/4≈1.7mm**（feed_y=head_top−2.0=8.5）。贴墙(−0.5)→−0.4dB 全反射；移开→ **−17.71dB@40.24GHz 能量进 SIW**。build_v12.py 已是此版。
- **2026-06-01 SIW 馈电成功 + patch 载流（表面电流验证）**：移开背短墙后 patch 有组织化正弦电流(红绿蓝梯度)，机理通了。
- **a3(缝宽)是关键调谐阀门**：a3 0.5→2.0 把谐振从 40→**33.98GHz(正中论文33)**、min −21.4dB。机理=小缝弱耦合→SIW自谐振(40)主导；大缝强耦合→辐射腔模式(34)主导。（a3=2.0 是论文0.5的4倍，补偿模型谐振偏高，报告需说明）
- **2026-06-02 翻案（决定性）：之前"a1/b1 无效→patch 不工作/被过度短路"的结论是错的**，因为只看了 S11 谷。论文 Fig.6 调的是 **Zin（输入阻抗）**，不是 S11 谷位置。改看 Zin 后辐射体证明是健康的双模 ME 偶极子。`extract_zin.py`（Zin=Z0(1+S11)/(1−S11) 离线算）+ `build_antII.py`（去腔=Ant.II）+ `build_direct_feed.py`/`build_yfeed.py`（去 T-stub、缝处直接 delta-gap/y 激励，解耦馈电与辐射体）是本阶段诊断工具。
- **突破1 Zin 双模**：Re(Zin) 见 E 模峰~27GHz + M 模峰~32GHz（中等Q，幅度相当 250-270Ω）+ 寄生峰~39GHz（高Q）。两 ME 模仅隔 6GHz 且偏低 → 33.9GHz 串联谐振合成单一 S11 谷（这就是"单模"假象来源）。a1 改变 E/M 两模能量分配（非零效应）。
- **突破2 机理实证**：① 两内排 PTH 柱壁轴向电流 Jz 相位差 **176.5°≈反相** → 差分磁偶极子环流成立（论文"differential currents on two PTH rows"）。② 上下 patch 电流均值 2.19/2.21 A/m，不对称仅 0.1-0.3%。③ patch 电流=内PTH处最大、外缘归零 = 半波短路patch(PIFA型)E偶极=论文Ant.I。④ 主缝/M孔径/patch对中心全在(0,0)零错位。⑤ 40GHz 那个峰是 T-stub 寄生腔模（去 T-stub 后消失）。
- **突破3 根因重定位**：辐射阻抗 25-43GHz 内 Re(Zin)=**64-108Ω 平坦无尖峰**、Im 全程感性(+9~+77Ω) → 辐射体=健康宽带阻性负载。**瓶颈=阻抗匹配（缺一级变换网络），不是辐射机理**。证明：对 Zin 做电路级级联，2 元件 L 型网络(并 0.9nH+串 0.083pF)→ **−10dB BW 62.7%、−15dB 20.8%**（`s11_lumped_match.png`）。
- **PTH 位置经核验全部正确**（Step6：A 四排 y=±1.20/±2.55=c2/2、c2/2+a2，x=±b2/2）。"过度短路"假设证伪。
- **2026-06-02 几何按原文 Fig2 忠实重建（build_v12.py 当前版）**：① T-stub head 上移贴 PCB 上边缘（head_top=l1/2−0.85=13.0），端口移入 head 内部(0,11.45)、被背短墙 D_htop 包住；② 砍掉 head 肩部 PTH（D_hl/D_hr 删除），只留 stem 侧壁+head 顶排；③ **同轴通孔贯穿三层**：内导体 r=0.175 穿 L3/L2/L1，每层挖 r=0.8(论文r6) antipad（离最近 PTH 1.25mm 不重合），板下 shield+50Ω 径向 discrete 端口；④ **a3 恢复论文值 0.5**（之前 2.0 是补偿调谐的 hack，使缝过宽放不下缝周孔）；⑤ 缝周 14 个 d=0.4 孔只挖 L2 铜面（不贯穿基底）。
- **当前 S11(几何忠实版)**：多谐振 32GHz(−15)/39GHz(−28)/45GHz(−16)，min −28.3dB，连续 −10dB BW 4.3%。多模布满 Ka 段但未融合成连续宽带——待把 L 型变换落地成分布式短截线。
- **当前最佳成果**：机理级复现完全成功（Zin双模✓+差分M偶✓+对称半波E偶✓+宽带辐射阻抗✓+min−28dB✓），指标级连续宽带未达（瓶颈已精确定位=馈电匹配，且集总证明可达 −15dB/20.8%）。

## v12 vs Paper（当前差距）

| 指标 | v12 | Paper |
|---|---|---|
| min S11 | -22~-30 dB @ 43-44 GHz | <-25 @ 33 中心 |
| 33 GHz 处 S11 | ≈ -1 dB（带内未匹配） | 深匹配 |
| 连续 -10dB BW | ~4-5% | 75.6% |
| 连续 -15dB BW | ~3% | 56.7% |

历史最佳带内：v8/v10 曾在 33 GHz 附近出多谷（-30dB@34），但那是 x-分列 patch（朝向错）。v12 朝向对了但谐振偏高。

## 下一步行动清单（瓶颈=馈电匹配，已定位）

1. **把验证过的 L 型变换(并0.9nH+串0.083pF)落地成分布式**：短路短截线(并联电感)+耦合缝/间隙(串联电容)，把 32/39/45 多谐振融合成连续宽带。
2. **优化同轴探针耦合**（探针深度/y 位置）让 33GHz 附近谷主导并展宽。
3. 远场提取：28/33/38GHz 方向图 + broadside 增益，对照论文 11.6 dBi。
4. Ant.I/II/III 三步演化对照（build_antII.py 已有去腔版）。

## Why（为何独立于 order01）

课程 project 时间紧（3 周），不走 order01 完整 6 步流程（立项 → spec 签字 → 建模 → 求解 → 对比 → skill 沉淀）；但参考 order01 skill 库（cst-figure-boolean-audit、cst-vba-conventions 9 铁律、cst-process-and-lock-management）。

复现失败的 root cause 4 暴露的「CST 2025 headless 同轴端口失败」+「PTH-via 短 slot」+「patches 短 GND 退化 PIFA」三类坑已写入 [[cst-2025-vba-syntax]] 供 order01 复用。

## How to apply

- 继续该课程项目：先读本记忆 2026-06-02 段（已翻案 Week1 根因4），再看 `cst_repro/figures/` 关键图（zin_v9_baseline、rad_resistance_25_43、s11_lumped_match、geom_v12_final、s11_v12_coax3layer）
- 第 2 周汇报材料：`第二周进展汇报/第二周汇报_文案.md`（6 页：方法转向+三大突破+馈电落地+差距计划）
- 当前主力建模脚本：`cst_repro/build_v12.py`（几何忠实版：同轴三层通孔+a3=0.5+head贴边+缝d孔）；诊断脚本 `extract_zin.py`、`build_antII.py`、`build_direct_feed.py`、`build_yfeed.py`、`field_export.py`
- 不要写入 order01 目录（边界红线 ④）
