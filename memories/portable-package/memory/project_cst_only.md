---
name: cst_ai_platform 项目专门服务 CST
description: MVP 阶段与后续,cst_ai_platform 只围绕 CST Studio Suite 展开,不做 HFSS 对标或其他仿真器集成
type: project
originSessionId: c2a9a770-ed91-42e7-b0c5-d788fa105659
---
cst_ai_platform 项目(`c:\Users\DELL\cst_ai_platform`)定位为**CST 专用**的 AI4S 平台。

**Why**: 用户 2026-04-23 对话 G 确认:"这个项目目前是专门为 CST 服务的",拒绝了用 HFSS 基线对 CST 仿真结果做 sanity check 的建议。

**How to apply**:
- 不主动建议跟 HFSS / ANSYS 做交叉验证
- 不建议把平台抽象成"多仿真器后端",除非用户明确提出
- 代理模型、逆向设计、数据管道、VBA 模板都默认以 CST 为 ground truth
- 用户 HFSS 的既有项目(项目总结_ACP天线仿真对比.md)只作为**参数范围/工程经验来源**,不作为数值对标
