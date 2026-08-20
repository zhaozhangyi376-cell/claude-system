---
name: antenna-cae-automation
description: Entry point for ANY antenna/RF CAE automation task in HFSS (Ansys AEDT) or CST Studio Suite on this machine — reproducing a paper, scripting a parametric model, headless/batch solving, extracting S11/gain/far-field, or debugging a build/port/solver error. Routes to the proven highest-efficiency path and the matching skill hub (C:\HFSS_auto for HFSS, C:\CST_auto for CST) BEFORE writing any script. Use whenever the work involves driving HFSS or CST from a script.
---

The user (RF PhD, AI4S) drives **both HFSS and CST** for antenna reproduction. The hard-won automation experience for each tool is consolidated into two cross-project **doc hubs**. The shared loop is identical — capture geometry/spec → write a build script → run it in the tool → compare S11/gain to the paper → iterate. Only the API differs. **Before writing any automation script, open the relevant hub's `INDEX.md` and lazy-load the skills its trigger table points to.** Don't re-derive what's already a solved bug there.

## Pick the hub

| Tool | Hub | Proven path on THIS machine |
|---|---|---|
| **HFSS / Ansys AEDT** | `C:\HFSS_auto\INDEX.md` | ⚠️ **PyAEDT/gRPC is permanently broken here** (6-min hang every connect, machine-level). Use `ansysedt.exe -RunScript` + native `oDesktop` (IronPython 2.7). Iterates in seconds. |
| **CST Studio Suite** | `C:\CST_auto\INDEX.md` | `cst.interface` (Python 3 venv, not Anaconda) + VBA via `render_vba`; 17 mature skills + `cst_runner` driver + 82KB knowledge.md. |

## How to use a hub (both follow the same pattern)

1. **Read `INDEX.md`** — scan its "触发器速查表" (trigger table) for the error you hit or the decision you face.
2. **Lazy-load the one or two `SKILL.md`** it names. Each is a folder with a `SKILL.md` (frontmatter `name`/`description`/`type`).
3. **Copy the closest working template**, don't write from scratch:
   - HFSS: `C:\HFSS_auto\templates\eshape_native_template.py`
   - CST: the `*_CST_headless.bas` named by `paper-to-cst-workflow`.
4. **Build-first smoke test** before any multi-minute solve (HFSS `STAGE="build"`; CST single-point smoke test).

## Cross-tool transfer

Carrying experience between the two tools? Read **both** translation skills:
- `C:\HFSS_auto\hfss-vs-cst-modeling-habits\SKILL.md` (forward)
- `C:\CST_auto\cst-vs-hfss-modeling-habits\SKILL.md` (reverse)

The physics/geometry/debug-ladder content in a CST skill usually still applies to an HFSS job (and vice-versa) even when the API surface differs — map via the translation table, then reuse.

## Machine facts (don't re-discover)
- AEDT 2025 R2: `C:\Program Files\ANSYS Inc252-1\v252\AnsysEM\ansysedt.exe`; PyAEDT 0.23.0 only in `C:\Anaconda\python.exe` (but gRPC dead — see hub).
- CST 2025: `cst.interface` registered under `C:\Program Files (x86)\CST STUDIO SUITE 2025\AMD64\python_cst_libraries`; needs the venv Python, not Anaconda.
- Reading/plotting result CSVs with `C:\Anaconda\python.exe` (numpy/matplotlib) is fine — it never touches the broken gRPC path.
