---
name: reference_ecba_two_theorems
description: 两份 ECBA 优化报告的共同结论（两条不可行定理+迁移律+负结论），及2026-06-30放开结构约束的新一轮 mandate
metadata: 
  node_type: memory
  type: reference
  originSessionId: e6c74b69-469d-4671-9e38-cfa43cbc7003
---

C:\HFSS_auto\ECBA_8x8\8m8_toZhao\ 下两份报告(ECBA_OPTIMIZATION_REPORT.html / _GLM5.2.html)的**共同结论**——ECBA 腔背E形相控阵单元(45°斜砖墙栅格)的优化物理：

> ⚠️⚠️ **可信度分级警告（2026-07-01 审稿人级文献核查后加）**：本文件里"定理/恒等式/迁移律"是 **AI 从 HFSS 数据推断的物理解释，不是实测事实**。经真实文献核查(Pozar/Hannan/Andersen-Rasmussen/Xia)后判级如下——**"实测数值"高可信可作前提；"物理解释/定理"默认为待验证假设，不得当泛化定理写进下一步行动标准**。误差累积防线：memory 结论须分"实测 vs AI推断"，AI推断类只解释不决策，除非经文献或 HFSS 受控消融验证。

**定理Ⅰ 增益↔X邻隔离对立(经 space_x=d_x)**：扫描增益随 d_x↓改善(消栅瓣,d_x,crit≈14.6mm@12G/45°),X邻隔离|S54|随 d_x↑改善(元间距↑降互耦);同一 d_x 不可兼顾。 —— **判级：定性方向实测支持（单调、多工作点复现），可信；但"不可兼顾"是该单元族经验，非普适界**。

**定理Ⅱ 隔离↔有源匹配对立(经有源反射求和式 Γ^act=S_mm+Σ S_mn·e^{-jψΔ})**：结构手段压 |S_mn|→0 必丧失用耦合项相干抵消 S_mm 的自由度→宽角失配;sub_h 实测斜率 iso +0.37dB/mm vs actS −1.23dB/mm(3.3×惩罚,窗口不重叠)。 —— **⚠️已部分证伪(2026-07-01)**：①求和式 Γ^act 是**有源反射系数的定义本身**(Pozar 1994 TAP 42(8):1176)，非"发现"，零增量。②"隔离↔匹配对立"**不是普适定理，有直接反例**：Xia et al. 2015 TAP 63(11):5161 用去耦网络(DMN)实测做到低耦合+宽角(0–70°)好匹配<−15dB 共存。定理Ⅱ**仅在"结构去谐抽掉 S_mn 却不加随扫描补偿网络"这一类内成立**(=conditional bound，非 theorem)。逃逸路径=馈电域加反相耦合路径(Andersen-Rasmussen 1976 TAP 24:841 / Hannan-Lerner-Knittel 1965 connecting circuits)。③3.3× 是 Pareto 前沿沿 sub_h 局部梯度比(经验标度律)，不对接任何普适极限。**sub_h 数值本身实测可信；"必然对立"的因果解释不可信**。

**迁移律**：8×8 中心对X邻隔离 ≈ 3×3 S54 **+1.90dB**(线性,三工作点恒定)。⇒8×8≤−20 需 3×3 S54≤−21.9;盒内(dx≤22,dy≤21)S54天花板 −21.49 → 盒内不可达。有源反射**不可迁移**(3×3太小扫不出宽角失配),actS必在8×8真值评估。

**关键经验**：①3×3非可靠代理(V5 3×3真7/7→8×8仅2/4;done01 3×3 2/7→8×8最优3/4,排名倒置)。②考核面↔晶格轴:g12@φ0切面仅含d_x,g10@φ45。③参数分级见报告(枢纽=f_delh三方/notch_p符号随d_y翻转;干净正交杠杆=inner_delh改匹配+g10不破S54)。

**负结论(勿重复)**：sidewall_h周界墙对内部X邻隔离零效;septum内部PEC墙detune崩actS;lattice grow-X崩栅瓣;放宽单项无法达7/7。

**绑定违例**=中心元port28的4最近邻(X邻缺口~0.2dB为真正绑定项)。done01交付基线3/4仅隔离 −19.78差0.2,gains 21.47/20.09/20.64(D/E薄),S2828 −10.89,actS −10.51。

**★2026-06-30 新一轮 mandate**：放开结构约束,**唯一约束 space_x<22 & space_y<21**,可对模型做颠覆性改动,目标真4/4(H/D/E>20dBi & 全S*28<−20 & S2828<−10 & actS<−10)。这正好解锁 done01 verdict 当年明确点名但因"不值0.22dB/4端口"而搁置的唯一剩余杠杆:**X邻专用去耦谐振网络/mushroom EBG/超表面**(加反相耦合路径抵消 S_mn 而不动 S_mm,破定理Ⅱ对立)。详见 [[project_ecba_8x8_done01]] [[project_ecba_8x8_faddm]]。元件几何24变量见 C:\HFSS_auto\ECBA_3m3\ECBA_recon\docs\ECBA_model_extract.md。

**★2026-07-01 校正**：上条"加反相耦合路径破定理Ⅱ"的 mandate **物理方向是对的，但它不是原创突破——就是已知的 Andersen-Rasmussen 1976 DMN / Hannan connecting-circuit**。故这一轮若做，定位应是"复用已知 DMN 构造 + 用本单元族全波数据把 conditional bound 定量化"，而非"发明破定理的新招"。**前提**：先读 Xia2015/Andersen-Rasmussen1976 全文核对"减耦+匹配共存"的带宽/扫描窗，决定界的前提怎么写才不被证伪。
