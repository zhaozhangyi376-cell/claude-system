---
name: feedback-3m3-local-solve-authority
description: "3×3 算量小 → 直接用本机 2025R2 求解验证下结论,不必等用户 2026R1;重要 aedt/csv 必须存档"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ae58bfc8-2052-4099-93c4-97625b27ed95
---

**用户指令(2026-07-17)**:"3*3计算量级不算大，后续你直接用本机2025R2求解验证，重要的aedt文献和csv结果做好存档"

**Why**:3×3(9 元素)单点快解仅 5~10 分钟,本机 2025R2 完全跑得动。此前我把"用户 2026R1 实解 = 唯一权威判据"当铁律,导致每有结论就停下等用户跑 —— 对 3×3 这是不必要的阻塞,违背 [[feedback_autonomy]]。**8×8 不适用**(算量大,仍走用户服务器)。

**How to apply**:
- 3×3 的赢点/结论,**我自己在本机 2025R2 求解验证后直接下结论**,不再挂起等用户。
- **每个重要结果必须存档**:代表性 `.aedt`(可直接打开复解)+ 对应 `.csv`(S参数/增益原始数据),放工作目录显眼处(根级 `FINAL_*` 或 `results\`),别埋深层。呼应 [[feedback_save_model_before_conclusion]] 和"文件要一眼找得到"的要求。
- 交付件仍用参数化做法(一次求解看 增益+activeS+S,免切 Edit Sources),见 [[reference_hfss_activeS_gain_combined]]。
- ⚠️保留的判断:本机 2025R2 与用户 2026R1 存在 0.03~0.8dB 逐盆地偏移且方向会翻转(见 [[project_ecba_3m3_decouple]])。故**结论按本机口径下,但缺口 <0.3dB 的"擦线"结论要标注环境风险**,不当成铁定。
