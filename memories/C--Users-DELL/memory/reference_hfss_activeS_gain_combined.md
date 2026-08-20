---
name: reference-hfss-actives-gain-combined
description: "HFSS 一次求解同时看元件增益+activeS+S参数的参数化做法(activeS写成S参数输出变量,免切Edit Sources);ECBA 3m3 已验证"
metadata: 
  node_type: memory
  type: reference
  originSessionId: ae58bfc8-2052-4099-93c4-97625b27ed95
---

**问题**:ECBA 3m3/8m8 里 activeS(需 9 端口 1W + 扫描相位 Edit Sources)与元件增益(需 port5=1W 其余 0W)是两个互斥的全局激励态,老交付件要来回切 Edit Sources 才能分别看到。

**解法(2026-07-15 用户提出并已验证)**:activeS 是**网络量,可纯从 S 矩阵算**,写成 HFSS **输出变量**(OutputVariable 模块),不依赖 Edit Sources:
```
ActiveS5c = Σ_{n=1..9} S(5,n)*(cos(Pn)+cmplx(0,1)*sin(Pn))
ActiveS5dB = dB(ActiveS5c)
Pn = 相对 port5 的扫描相位 = -freq/1GHz*space_x/1mm*1.2deg*sin(the_)*cos(phi_)*(ix_n-1.5)
                            -freq/1GHz*space_y/1mm*1.2deg*sin(the_)*sin(phi_)*(iy_n-1)
```
IXY(砖墙3×3)= {1:(0,0),2:(1,0),3:(2,0),4:(.5,1),5:(1.5,1),6:(2.5,1),7:(0,2),8:(1,2),9:(2,2)};port5=(1.5,1)故 P5=0→该项=S(5,5)。1.2deg = 每 GHz·mm 的相移(β=2πf/c 换算)。报表 Y=ActiveS5dB,families the_∈{0,45}×phi_∈{-45,0,45}。**关键**:cmplx(0,1) 是虚数单位,cos/sin 天然吃 deg 单位(比 exp(cmplx(0,1)*deg) 稳);相位公式 token 与 Edit Sources 同款(该 lineage 本就能解析)。
然后 Edit Sources 设 **port5=1W 其余=0W**→原生 Realized Gain 报表给元件增益(g10/g12 判定口径)。**一次求解,增益+activeS+S 三者都对、免切**。

**脚本**:`v10_fine\scripts\combined_report_gen.py`(建输出变量+设port5单激励+建报表)。以后所有 3m3/8m8 交付件都用这个,不再用需切源的老 actS_report_gen。**验证做法**:`verify_combined.py` 快解后导出 ActiveS5dB 报表 vs Srow5c 复数S的Python独立算,(0,0)精确0.000匹配、θ45差≤0.09dB(带内取最差采样噪声)=证明正确。见 [[project_ecba_3m3_decouple]]。
