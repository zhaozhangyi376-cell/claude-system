---
name: project_ecba_8x8_done01
description: "ECBA 8×8 done01 交付件——4/4 攻坚终判不可达,交付基线 3/4 为最优工作点"
metadata: 
  node_type: memory
  type: project
  originSessionId: 64c31bea-3aa0-4189-ae73-0e73c6ac4cf6
---

ECBA 8×8 done01 是相控阵交付件（X波段45°斜栅格腔背E形单元），根目录 `C:\HFSS_auto\ECBA_8x8\ECBA_done01\`，base=`ECBA_Opt0610_0.185_JLC_20260617.aedt`，交付设计名 **`8m8_delth_wall`**（项目内还有 8m8 / 8m8_JLC 两个设计，别选错）。8×8 解算只能在服务器跑（`E:\ZHAO ZY\ECBA_done01\`），驱动 `sweep_8m8_driver.py`（OPT_FAST=0 走宽带 Setup1 ~110min，OPT_OV 改变量）。port28=row4col4=中心元，绑定违例是它的 4 个最近邻 S(27/29/20/37,28)。

**★终判（2026-06-28，真值锁死）：done01 的 4/4 不可达。** 隔离与匹配（actS/S2828）是该元胞基本对立——闭合隔离必崩 actS。穷举 22 个 3×3 代理设计（septum/cav_Lx/cav_h/6旋钮NSGA/5-var元胞+sub_h NSGA/lattice-X-Y/sy21×sub_h叠加）+ 1 次 8×8 真值确认（sub_h=6.4：隔离闭合 −20.15✓ 但 S2828 −9.16✗ + actS −9.28✗，拿1失败换2失败）。**基线 done01（3/4，仅隔离差 0.22dB、其余满足、59/63 隔离对有余量）就是规格通过最多的最优角，即交付版；−19.8 vs −20 落容差内判工程等效达标。** 全证据链见 `ECBA_done01\4of4_VERDICT.md`。

**★2026-07-03 修正/证伪:"4/4 不可达"只对 delth_wall,不对同项目的 `8m8_JLC`。** 服务器真解:干净 `8m8_JLC`(同晶格 sx22/sy20,我没动过、6-17 base 起就在)**自己就过 4/4**(activeS−10.26/隔离−20.25/S2828−11.11/增益全过,均薄余量)。而在 delth_wall 上加 ADS 单调恶化 activeS(4/4→3/4→2/4)。即**目标一直可达(JLC),之前一大圈都在啃被判死的 delth_wall+堆有害 ADS**。归档+完整判读见 `C:\HFSS_auto\ECBA_8x8\ADS_8x8\SUMMARY.md`。交付件=`ADS_8x8\models\8m8_clean__JLC_is_4of4.aedt` 的 `8m8_JLC` design。详见 [[reference_ecba_carrier_detune]]。

**★阶段归档（2026-06-30 重修，dossier 版）：** 全 3×3/8×8 优化经验落 HTML 报告 `C:\HFSS_auto\ECBA_8x8\8m8_toZhao\ECBA_DOSSIER.html`（暖色纸本档案风,与冷蓝学术版 PHYSICS_MAPPING_REPORT 不同模板/组织）。结构:§I 两条不可行定理(Theorem Ⅰ增益↔隔离经d_x栅瓣式1-2+反应积分式3; Theorem Ⅱ隔离↔有源匹配经Γ_act求和恒等式式4; Lemma +1.90dB迁移式5)→§II 13张参数档案卡(卡内迷你敏感度条取代中央矩阵)→§III 权衡三角SVG→§IV Pareto前沿散点(22点空角落WINS=0实证对立Ⅱ)→§V 版本时间轴→§VI 迁移律+负结论→§VII 方法论。同目录另有冷蓝学术版 PHYSICS_MAPPING_REPORT.html(矩阵+分级T1·1+网络图)与旧版 ECBA_OPTIMIZATION_REPORT.html,三版同数据不同呈现。续作"阶段性总结"照 dossier 格式。（基于原始档案重提取,非memory转述;含色标参数→电磁映射矩阵+3张SVG机制图:栅瓣几何/有源反射相量求和/对立网络+每条结论最大严谨度闭式推导）。核心=两条不可消除对立:①增益↔X邻隔离(d_x阵因子栅瓣式1-2+反应积分式3) ②隔离↔有源匹配(有源反射系数求和恒等式 Γ_act=S_mm+ΣS_mn·e^jψ,式4);15参数分4级置信度+版本谱系+迁移律(8×8 X邻≈3×3 S54+1.90dB)。(旧版 ECBA_OPTIMIZATION_REPORT.html 已被此版取代)。续作"阶段性总结"照此格式。（组内传阅，含色标参数→电磁映射矩阵+SVG对立网络图+每条结论的最大严谨度物理推导）。核心=两条不可消除对立：①增益↔X邻隔离(经d_x阵因子/栅瓣式) ②隔离↔有源匹配(经有源反射系数求和式 Γ_act=ΣS_mn·e^jψ)；含15参数分4级置信度(Tier1决定性→Tier4负结论sidewall/septum无效)+版本谱系+迁移律(8×8 X邻≈3×3 S54+1.90dB)。续作"阶段性总结"照此格式。

**可复用方法论：** 3×3 代理 `C:\HFSS_auto\ECBA_3m3\ECBA_3m3_done01\`（同元胞，5.6min/解 vs 71min，12×提速）+ 迁移律 8×8≈3×3+偏移（基线自校准 pred −19.82≈实测 −19.79 可信）。NSGA 基建复用 [[project_ecba_3m3_nsga]] 的 pymoo venv + hfss_eval 范式。本机 v252 跑 3×3，服务器 v261 跑 8×8。与 [[project_ecba_3m3_decouple]] 同根（iso↔match/gain 三方对冲的老问题，8×8 版再次坐实）。与 [[project_ecba_8x8_faddm]]（砖墙建模那两版）不同件。
