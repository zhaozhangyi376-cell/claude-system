---
name: order01 项目（当前主线）
description: order01 = 聚焦 CST 文献复现的项目，cst_ai_platform 的接续主线，根目录 C:\Users\DELL\Desktop\order01\
type: project
originSessionId: b0d3ac9b-fce1-4e98-841f-9183edeb1fe8
---
**项目根目录（关键!）：** `C:\Users\DELL\Desktop\order01\`（2026-05-16 从 `C:\Users\DELL\order01\` 迁入 Desktop）
所有相对路径从此根算起。换会话第一件事：确认 cwd 是 `C:\Users\DELL\Desktop\order01`，不是 `C:\Users\DELL\`、旧址 `C:\Users\DELL\order01\` 或 `cst_ai_platform`。

**立项时间：** 2026-05-03（从 cst_ai_platform 拆出来独立成项目）

**唯一目标：** 文献 PDF → 结构化 spec → Claude 写 VBA/Python → CST 跑 → 与论文对比 → 修 → 提炼 skill。
每复现一篇 = 沉淀一批 skill。**纵向打穿，不横向铺开。**

**红线（防漂移）：** 权威定义见 `CLAUDE.md`「红线」段（2026-05-16 修订）。速记：
- 不可松动：BO / 代理模型 / 端到端逆向设计 / 数据集训练；不改 cst_ai_platform 与师兄目录
- 扫参两分：诊断性扫参允许（人判读 + `.progress.md` 留痕），优化性扫参禁止
- 选题双标准：拓扑由优化生成 → 排除；几何描述不够具体 → 降级
任何把方向带去禁区、或判断不清的提议，立刻停下来与用户确认。

**目录骨架（2026-05-14 数据分离后）：**
```
order01/                            # 建模利器 (~50 MB)
├── CLAUDE.md / AGENTS.md           # 项目宪法，必读
├── STATUS.md                       # 项目状态总览（每 session 优先读）
├── papers/<paper-id>/              # 案例库；命名 <年份>_<一作>_<特征>
│   每个含：source.pdf / spec.yaml / build*.py / report*.md / .progress.md
│         / reference/ / DATA_LOCATION.md(指向数据仓)
├── skills/<name>/SKILL.md          # frontmatter 兼容师兄项目 doc/ 格式
└── templates/spec.template.yaml

order01_data/                       # 历史数据仓 (~5.2 GB；C:\Users\DELL\Desktop\order01_data\，与 order01 同层)
└── papers/<paper-id>/{model, results, __pycache__}/
└── _root_scripts/                  # 13 个 02_liu Storage.sdb 提取迭代脚本
```

**数据分离规则（2026-05-14 起；2026-05-16 一并迁入 Desktop）：**
- 重跑 build*.py / solve*.py 时,脚本仍 `MODEL_DIR = HERE / "model"` —— 新产物落在 order01 内,阶段收口时再人工迁到 order01_data
- 历史文档里的旧硬编码路径 `C:\Users\DELL\order01\papers\<id>\model\…` —— 工程数据现位于 `C:\Users\DELL\Desktop\order01_data\papers\<id>\model\…`
- 每篇 paper 下的 DATA_LOCATION.md 是单篇指针

**已沉淀 skill（4 个，全部数据 backed）：**
- `stevenson-slot-array-conventions` — 纵向并联缝阵列三件套（间距 λg/2 + 偏移交替 + λg/4 backshort）
- `cst-traveling-wave-feed-topology` — one-end-open + other-end-short 拓扑硬约束（v5 决定性命中）
- `cst-process-and-lock-management` — 多脚本流水线 CST 进程/文件锁管理
- `cst-discreteport-headless-checklist` — DiscretePort headless 模式下完整规范 + 与 WaveguidePort 量化差距

**已完成的复现案例：**
- `2013_chen_8slot_ridge_35ghz`（2026-05-04 ~ 2026-05-05）— FAIL 1.0 收口
  - 5 轮迭代（v1 → v5），sweep 谷从 -1.90 → -47.12 dB
  - 真根因：closed cavity feed 拓扑（v5 改 one-end-open 后质变出谐振）
  - 剩余差距：DiscretePort multi-mode 失真 → 论文级精确复现需 GUI WaveguidePort baseline（未做）
  - 详见 `papers/2013_chen_8slot_ridge_35ghz/report.md`

**复现 6 步流程（不跳步）：** 立项 → 抽 spec（**user 审核签字才能继续**） → 建模 → 求解 + 提结果 → 对比报告 → 沉淀 skill。

**只读借鉴源（不引用、不依赖、不修改）：**
- `C:\Users\DELL\cst_ai_platform\skills\` —— 5 个旧 skill（cst-vba-conventions 9 条铁律必读）
- `C:\Users\DELL\Desktop\research-agent-ui-share\doc\` —— 师兄 ResearchAgent Studio 的 4 个 SKILL

**与师兄项目的对接：** order01 是其 "AI-based CST workspace" 的内容供应方。
order01 产出的 skill 可直接进师兄 `doc/`；产出的 `papers/<paper-id>/` 可直接进师兄 `workspace/`。

**How to apply:**
- 文件路径引用一律绝对路径，开头 `C:\Users\DELL\Desktop\order01\`
- 找不到文件先怀疑 cwd 写成了 `C:\Users\DELL\`、旧址 `C:\Users\DELL\order01\` 或 `cst_ai_platform`
- 任何建模任务，先确认 spec.yaml 是否存在、是否经用户签字
- 任何"看似优化/搜索/训练"的提议，先停下确认
- 不要修改 cst_ai_platform/ 或师兄项目目录下的任何文件
