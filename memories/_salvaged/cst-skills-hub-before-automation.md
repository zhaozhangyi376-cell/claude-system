---
name: cst-skills-hub-before-automation
description: "Before any CST Studio automation work, consult C:\\CST skills (consolidated hub) — do not re-derive solved patterns."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: fd0fb40c-931f-40bb-87cb-88bfeef5d7bc
---

Before writing or debugging **any** CST Studio Suite automation (headless driving, VBA, far-field/gain extraction, ports, meshing, boundaries), FIRST consult **`C:\CST skills\INDEX.md`** — a consolidated hub (17 skills + trigger table) copied 2026-06-08 from `C:\Users\DELL\cst_ai_platform\skills` (5) and `C:\Users\DELL\Desktop\order01\skills` (12). Companion knowledge: `cst_ai_platform\knowledge.md` (82 KB pitfall log) and the reusable `cst_ai_platform\cst_runner\` driver lib (session/vba/farfield modules).

**Why:** In the 2026-06 final-project (ME-dipole reproduction) I burned ~12 CST solver sessions re-deriving far-field extraction — the in-session-only constraint, the −200 sentinel, the `FarfieldPlot.Plot()+GetMax()` sequence — all of which `cst-farfield-extraction.md` had already documented in April. The user flagged the duplication ("很多工作都是在重复解决之前已经解决的问题").

**How to apply:** match the symptom to the INDEX trigger table → lazy-load that one `SKILL.md` → reuse its exact recipe instead of probing from scratch. Two hits that unblocked this project: (1) far-field empty / Huygens box collapses onto the model bbox → `cst-vs-hfss-modeling-habits` = add an explicit **rad_box Vacuum brick** (created first so later solids overwrite it); (2) gain extraction → `cst-farfield-extraction` = drive the **Python-COM `m3d.FarfieldPlot`** object (not VBA strings) with the full `Plottype/Vary/Step/SetPlotMode/Plot` setup, in the **live post-solve session**. The final-project CST code is standalone at `C:\Users\DELL\Desktop\final project\cst_repro` (build_v12.py re-implements the driver rather than importing cst_runner — that disconnect is the root of the duplication).
