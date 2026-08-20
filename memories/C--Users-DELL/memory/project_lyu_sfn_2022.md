---
name: 09-lyu-sfn-2022-paper
description: "order01 paper 09, Lyu 2022 IEEE TAP, Series-Fed Network 串馈阵列; Phase 1 v1-v5 FAIL, [26] 已判定非必需, 2026-05-25 净化重启等 Fig 8(a) 重读 + v6"
metadata: 
  node_type: memory
  type: project
  originSessionId: d80852df-9d92-4166-b846-11ee74d6638f
---

**论文:** Lyu Y-P, Zhu L, Cheng C-H, "A Unified Synthesis Method for Series-Fed
Networks Under Equal/Unequal Distributions With Bandwidth Enhancement"
IEEE TAP, Vol. 70, No. 9, Sep 2022, pp. 7954-7966. DOI: 10.1109/TAP.2022.3184457

**项目位置:** `C:\Users\DELL\Desktop\order01\papers\09_lyu_sfn_2022\`
(用 [[feedback_hybrid_sop]] 模式,联动 [[project_cst_standard]] 资源)

**关键事实:**
- 8 元 Dolph-Chebyshev 串馈阵列 @ S/C-band (3.34-5.70 GHz 实测,52.2% FBW)
- 基板:Rogers RT6010 εr=10.2, h=0.635 mm
- 阵列单元:**DSPD (Double-Side Printed Dipole)**
- SFN:Type 4(4 种 SFN unit 之一,综合方法见论文 Sec III-A)
- 整阵尺寸:210 × 43 × 0.635 mm
- ✅ **Fig 8(a) 自身已是 ground truth**(双色双面 metal pattern + 尺寸标注),[26] 非必需

**Phase 计划(spec.yaml 含完整版):**
1. **Phase 1**:单 DSPD element 验证 — ❌ **v1-v5 全 FAIL**(谐振 5.18-5.20 GHz vs 论文 4.5 GHz)
2. **Phase 2**:单 SFN Type-4 unit(纯微带,与 Phase 1 解耦)
3. **Phase 3**:完整 8 元阵列 + Dolph-Chebyshev SFN
4. **Phase 4**:farfield + SLL + Gain + F/B(可选)

**当前状态(2026-05-25 净化重启):**
- ✅ spec.yaml v0.2 → v0.3 DRAFT 净化完毕:strip `topology_derived_from_ref26` 段
  (基于推断的 [26] 内容,从未与真 PDF 比对) + [26] key_excerpts
- ✅ OQ#1/#2 RESOLVED 撤销 → PENDING(等 Fig 8(a) 直接核对)
- ✅ 新建 `papers/09_lyu_sfn_2022/RESUME.md`(L2 入口,接力先读此文件)
- ✅ build_phase1 gating 仍 "SIGNED v0.2",当前 DRAFT v0.3 会被拒绝运行(预期行为)
- ⏳ 下一步:读 source.pdf Fig 8(a) → 填回 topology_from_fig8a → 用户签字 v0.3 → v6 only 改 `vba_geometry()`

**v1-v5 FAIL 特征**(诊断负样本,不删):
- 谐振稳定在 5.18-5.20 GHz(应 4.5 GHz)
- 3.7 GHz 反谐振 (Re~230, Im~-667)
- 4.4 GHz Re~1Ω, Im~0(短路谐振,应是匹配点但不是)
- 5.2 GHz Re~50Ω, Im~0(唯一 match,位置错)
- 说明:**拓扑解读偏差**,不是参数值问题(参数全部来自 Lyu 正文)

**红线 sanity(v0.3 净化):**
- ① 不做 BO/代理/优化 ✅
- ② 不做优化性扫参(v6 是依据 Fig 8(a) 重做拓扑) ✅
- ③ 红线 ③ 准入:"馈电结构明确" 暂 PENDING,但 Fig 8(a) 在手可补回
- ④ 不修改 cst_ai_platform / 师兄目录 ✅
- 铁律 0:v6 实际动手前必须再读 `cst-discreteport-headless-checklist` + `cst_standard/01_antennas/dipole-antenna`

**简化 v1 实验已废弃**(cst_standard test_paper 单面 dipole + 完整 PEC ground,谐振 6.5+ GHz,角色完成,不作 baseline)。

**How to apply:**
- 新 session 续作入口:读 `papers/09_lyu_sfn_2022/RESUME.md`(L2 唯一必读) → 涉及历史推理再看 `.progress.md`
- 当 user 提到「[26]」「Tefiku」「Grimes」等关键字:提醒非必需,劝阻浪费 context 在外部资源等候
- 当 .progress.md / spec.yaml 出现「RESOLVED by [外部资源]」声明:核对外部资源是否真在盘 + 真读过,否则按 [[feedback-dont-block-on-inherited-oq]] 重置
- skill 依赖:[[reference_cst_2025_syntax_traps]] DiscretePort `Point1/Point2`
