---
name: cst-standard
description: "CST 标准建模能力库,根目录 C:\\Users\\DELL\\Desktop\\cst_standard\\,独立于 order01,提供 22 个 standard skill + 341 个 example VBA"
metadata: 
  node_type: memory
  type: project
  originSessionId: d80852df-9d92-4166-b846-11ee74d6638f
---

**项目根目录:** `C:\Users\DELL\Desktop\cst_standard\`(2026-05-21 从 cst_component 改名)

**性质:** CST 标准建模**能力库**(library),**不是**复现项目。与 [[project_order01]] 互补:
- order01 = 文献复现业务项目(以复现成功为终极目标)
- cst_standard = CST 建模知识体系(以套路抽象 + 库扩展为终极目标)

**核心来源:** CST Studio Suite 2025 自带 `Examples\*.db` SQLite 数据库
(MWS/DS/PS/MPS/EMS/EMSc/PCBS/Filter Designer 3D 共 8 个),通过破解 CST 混淆 ZIP 容器
解出 341 个 example 工程的完整 VBA + metadata。

**目录骨架:**
```
cst_standard/
├── README.md                      项目总览
├── examples_vba/                  341 个 example × 5 件套 = 1558 文件 / 32 MB
│   └── 18 个主题子目录(01_antennas / 02_filters / ...)
├── standard_skills/               22 条主题型 standard skill
│   ├── INDEX.md                   主索引 + verified 状态表
│   └── <theme>/<topic>/SKILL.md
├── test_runs/                     end-to-end runner
│   ├── generic_run.py             通用 runner(传 example name 即跑)
│   ├── batch_verify.py            批量 spot-check
│   └── *_工程目录/                每个 verified runner 的产物
├── vba/                           41 个 Macros VBA 教学样板(轨 B)
├── _tools/                        Python 工具(extract_examples / update_verified)
└── test_paper/                    paper 测试目录(可丢入 PDF 测库能力)
```

**22 个 standard skill 列表**(verified=8 / pending=14,2026-05-20):
- 01_antennas(6):horn ✅ / patch ✅ / dipole ✅ / DRA ✅ / phased-array ✅ / reflector ⏳
- 02_filters(4):iris ⏳ / combline ⏳ / hairpin ⏳ / FD3D-output ⏳
- 03_waveguides(1):waveguide-junctions ⏳
- 04_microstrip(1):microstrip-discontinuities ⏳
- 05_resonators_cavity(1):eigenmode-resonator ✅
- 06_rcs_scattering(2):rcs-basic-targets ⏳ / rcs-large-ship-asymptotic ⏳
- 07_couplers_splitters(1):branch-coupler ⏳
- 08_circulators(1):ferrite-circulator ⏳
- 09_emc_si(1):emc-radiated-emission ⏳
- 12_circuit_schematic(1):schematic-cosimulation ⏳
- 14_particle_pic(1):pic-particle-source ⏳
- 15_thermal_multiphys(1):thermal-coupled ✅
- 16_static_lf(1):static-em-extraction ✅

**Pending 的 14 条不是"文本错",而是 generic_run.py 自动重放有 6 类 blocker**
(IE solver 无 excitation / FD3D 参数依赖 / 频率范围未设 / xp(n)/yp(n) pick-point /
sinD/cosD in special-context / PS license 缺)。skill 文本本身仍可读、可作 retrieval。

**与 order01 的边界:**
- ❌ 不混存(order01 在 `Desktop\order01\`,cst_standard 在 `Desktop\cst_standard\`)
- ✅ order01 paper 可**只读引用** cst_standard skill + example + tool 作 retrieval
- ✅ order01 复现踩坑后可**反哺**:写 standard skill(正面套路)进 cst_standard,
  同时写 project skill(踩坑指南)进 order01
- ❌ standard skill **不**引用 order01 任何论文 / 红线 / 工作流

**How to apply:**
- 任何需要 "CST 怎么建 X" 的问题,先查 `cst_standard/standard_skills/INDEX.md`
- 任何需要现成 example VBA 参考,grep `cst_standard/examples_vba/<theme>/`
- 跑通 generic_run.py 模式:`py -3.11 test_runs/generic_run.py "<example title>"`
- 修改 cst_standard 不需经过 order01 红线;但**不**借此渠道绕过 order01 红线
