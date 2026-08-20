---
name: reference_institutional_lit_fetch
description: 从本机校园IP抓取IEEE等非开放文献的方法+已封装skill
metadata: 
  node_type: memory
  type: reference
  originSessionId: f84169cd-6889-4db3-a140-598708dc0a31
---

**突破（2026-07-01 验证）**：付费/机构订阅文献（IEEE Xplore 等），用户本机在订阅网络内（SUSTech 校园 IP / 学校 VPN）**有权限**，但出版商反爬 JS 墙（Incapsula/Radware）挡脚本。三层事实：
- 云端 `WebFetch`/`parallel-cli` 用**错的 IP**（无机构权限）+ 也被墙 → 拿不到。
- 本机 `curl`/PowerShell **有校园 IP** 但过不了 JS 挑战 → IEEE 返回 **HTTP 202 空** 或 `<APM_DO_NOT_TOUCH>` 包裹的摘要页。
- **只有本机的真浏览器**同时满足"对的 IP + 过 JS 墙"。用 Playwright 驱动已装 Chrome 即可。Google 登录无关（IEEE 认 IP/Shibboleth）。

**已封装为用户级 skill**：`C:\Users\DELL\.claude\skills\institutional-lit-fetch\`（每 session 可见）。
- 触发：下载文献/获取非开放文献/校园网下载/IEEE download。
- 用法：`py -3.13 <skill>\scripts\fetch_pdf.py --out <sources\pdfs> --ieee <ARN>=<file>.pdf ...`
- 机制：真 Chrome(headed) 访 doc 页过 Incapsula → `ctx.request.get(stampPDF/getPDF.jsp?arnumber=ARN)` 直取 %PDF；**跳过 stamp 页 iframe**（时序坑）。Chrome profile 固定 `%LOCALAPPDATA%\claude_inst_lit_fetch` 跨 session 保温。
- 环境坑：本机 PATH 的 `python` 是无 pip 的 hermes venv，**装包/跑脚本一律 `py -3.13`**（有 pip 25.2 + playwright）。ARN = `ieeexplore.ieee.org/document/<ARN>` 里的数字。
- 合规：只抓确需的个位数篇，带 --gap 间隔，禁批量爬库。

首战战果：为 ECBA 隔离↔有源匹配文献调研抓了 5 篇正版（Pozar1994/Xia2015/Hannan1965/Hannan1964/Andersen-Rasmussen1976），存 `C:\HFSS_auto\ECBA_3m3\sources\pdfs\`，调研结论见同目录 research_isolation_vs_active_match_litreview.md（关联 [[reference_ecba_two_theorems]]：你的"恒等式"=Pozar Eq.(6)逐字；"反相路径破对立"=Cook-Pecina 1963 已知；对立作为普适命题被 Xia2015 证伪，仅窄带 3.3% 买通）。非 IEEE 出版商走 --url 通用捕获，较少验证。
