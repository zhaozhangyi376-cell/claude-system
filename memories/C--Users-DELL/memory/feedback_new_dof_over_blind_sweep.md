---
name: feedback_new_dof_over_blind_sweep
description: "多指标只在彼此间对冲=缺一个自由度(不是缺参数值);停止盲扫,回文献找已知技法;先验文献再动手"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e6c74b69-469d-4671-9e38-cfa43cbc7003
---

优化/复现卡住时的工作模式(2026-07-04,ECBA 可加工 7/7 复盘得出,跨项目适用):

**信号**:当你转任何一个旋钮,目标只是在**彼此之间重新分配亏空**(A 好了 B 就坏,总和几乎不变),而不是整体逼近——这不是"参数没调够",是**缺一个新的自由度(degree of freedom)**。

**Why**:ECBA 3×3 上我为最后 0.22dB 的 S95,用 a_ads/inner_L/inner_delh/f_delh/notch_p 盲扫了 5 轮≈40 次求解,每次都只是在 S95/S55/avg 三者间搬钱,从未突破。真正的破局是把"实心贴片"换成"碎片贴片"(broken patch)——一个新自由度,一步到 7/7。那 0.22dB 是**换结构**换出来的,不是**调参数**调出来的。

**How to apply**:
1. **识别对冲**:若 N 个指标两两互斥、加权总 cost 不降,立刻停扫,别再加密网格。
2. **先验文献**:缺的自由度**往往是已知技法**(broken-patch ADS 是 2017 年的成熟结果)。用 [[reference_institutional_lit_fetch]] 抓原文核实,而不是继续在旧结构上硬扛。⚠️对 AI 记忆里的"某某方法/某某引用"保持怀疑,抓到原文才算数。
3. **区分治标/治本**:能减弱症状的旋钮(如"减薄载板")≠消除病因的结构(如"碎片化避谐振)。治标能到 6/7,治本才到 7/7。
4. 与 [[project_ecba_3m3_decouple]] 的 multigoal skill "宣布物理墙前先扫未动维度"互补:那条防"参数没扫全",这条防"参数扫全了但结构不对"。

**附带硬坑(HFSS,跨项目)**:`build` 阶段不校验几何重叠,**只有 Analyze 才暴露 intersect**——"build 干净"是虚假信心,必须真求解 smoke-test。详见 skill `C:\HFSS_auto\skills\array-decoupling-surface` 与 [[reference_ecba_carrier_detune]] [[reference_hfss_scripting_traps]]。
