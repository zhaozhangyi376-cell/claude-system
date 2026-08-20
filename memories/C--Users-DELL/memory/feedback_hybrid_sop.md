---
name: hybrid-sop-order01-cst-standard
description: 复现 paper 时 order01(工作流/红线/skill 沉淀)与 cst_standard(skill 知识库/example 查询/runner)联用的标准做法
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d80852df-9d92-4166-b846-11ee74d6638f
---

**触发场景:** order01 内复现一篇 paper,且 cst_standard 库已建立的情况下。

**核心规则:** order01 提供**工作流骨架** + 红线 + skill 沉淀机制;
cst_standard 提供**知识体系** + 可查询 example + 通用 runner 模式。
两者职责分明,**不互相套用对方的范式**。

**Why:**
- 单 order01 复现:工作流强但主题陌生时缺乏 "应该这么建" 的正面参考(skill 都是踩坑型)
- 单 cst_standard 复现:知识广但没有"和论文对比 + 迭代"的工作流载体
- 两个独立项目联用 → 互补不重叠,效率最高

**How to apply:**

| 阶段 | 用 order01 | 用 cst_standard | 反哺 |
|---|---|---|---|
| 立项 | papers/<id>/ 目录 + spec.yaml + 红线 ③ 预检 | grep example 找相邻参考 | — |
| Phase build | build.py 写法 + cst-* 踩坑 skill | standard skill 正面套路 + example VBA 模仿 | — |
| Phase debug | .progress.md 持续记录 | examples_vba 5 件套查 metadata | — |
| 复现完成 | report.md + 加 1-2 条 project skill(踩坑型) | 加 1 条 standard skill(正面套路型) | **双向都写** |

**边界(2026-05-21 用户明确要求):**
- ❌ standard_skills **不**引用 order01 红线 / paper / 工作流 / spec.yaml 格式
- ❌ order01 的 paper spec.yaml **不**强求 cst_standard 也有(cst_standard 不是复现项目)
- ✅ order01 paper .progress.md 可以**引用** cst_standard 资源(指针,不依赖)
- ✅ 反哺动作是**独立的两份产物**(一份进 order01/skills,一份进 cst_standard/standard_skills)

**反哺机制(踩坑后):**

1. **order01 内** 写 `skills/cst-<痛点>-<现象>/SKILL.md`(负面避坑指南,含项目踩过的具体坑)
2. **cst_standard 内** 写 `standard_skills/<theme>/<topic>/SKILL.md`(正面套路,纯从 example 抽,不引项目)

两份**同步**写,内容不重复(一面镜子的两面)。

**经验数据(2026-05-21 09_lyu_sfn_2022 立项时形成):**
- 单 order01 IEEE TAP 复现:预估 30-40% 成功率,2-4 周
- 单 cst_standard 复现:走通流程 70-80%,对论文 ~20%(没工作流持续推进),1-3 天
- **Hybrid**:Phase 1 70% / Phase 3 40-50%,1-2 周到 S11 对得上

**首个测试案例:** [[project_lyu_sfn_2022]](order01\papers\09_lyu_sfn_2022\)
