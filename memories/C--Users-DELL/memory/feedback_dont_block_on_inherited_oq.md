---
name: feedback-dont-block-on-inherited-oq
description: "接力前任 session 的 .progress.md 时，不要把\"需要外部资源 X\"当既成事实——先看手里 PDF / 文献本身是否已含答案"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d142bc5c-e600-4aa0-b6cc-823418413cdc
---

接力 paper 复现时，**不要无条件继承前任 session 的 Open Question / Blocker**。

**Why:** 09_lyu_sfn_2022 实例（2026-05-25）：上一 session .progress.md 把 OQ#1（DSPD metal pattern）标为"必须读 [26] Tefiku 2000 才能 resolve"，并写下 spec v0.2 的 topology_derived_from_ref26 推断段。我接力时把"[26] 必需"当既成事实（即使 [26] PDF 实际未落盘），花了大量 context 在"等/搜 [26]"而非看手里 Lyu PDF 本身的 Fig 8(a)。用户一句话戳破：Lyu Fig 8(a) 已经画出完整 layout（双色双面 metal pattern + 尺寸标注），[26] 对复现的实际增量信息 ≈ 0。

**How to apply:**
- 接手任何 paper 复现的中间状态时，先核对：前任记录的"必需外部资源"是 *复现充要条件* 还是 *方便/背景增量*
- 充要 vs 增量的判断标准：原始 PDF 是否含 (a) 所有尺寸 (b) 关键 layout 图 (c) 验收基准。若三者齐备，外部资源就是增量、不是阻塞
- 比起继续推断/搜索阻塞资源，先用手里 PDF 的图作 ground truth 比对当前实现 — 图比文字 inferred 信息更高保真
- 这也是 [[feedback-autonomy]] 的延伸：不要把"等用户提供外部资源"当成默认逃避路径
