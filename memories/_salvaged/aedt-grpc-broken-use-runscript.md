---
name: aedt-grpc-broken-use-runscript
description: On this machine PyAEDT/gRPC cannot connect to AEDT 2025 R2; automate HFSS via ansysedt.exe -RunScript with native oDesktop (IronPython 2.7).
metadata: 
  node_type: memory
  type: project
  originSessionId: c0063511-3a7e-4cfc-a30a-b785ee77052f
---

This Windows machine cannot run PyAEDT against **AEDT 2025 R2 (v252, `C:\Program Files\ANSYS Inc252-1\v252\AnsysEM\ansysedt.exe`)**: every PyAEDT gRPC connect (`from ansys.aedt.core import Hfss`, pyaedt 0.23.0 in `C:\Anaconda\python.exe`) hangs ~6 min then `GrpcApiError: Failed to connect to Desktop Session`. Verified across launch-new/attach-existing, headless/GUI, WNUA & INSECURE transports, sandbox on/off, and even connecting to a confirmed-listening licensed server — and it also hangs in the user's *own* terminal, so it's machine-level (likely campus security/endpoint software blocking the loopback gRPC handshake), not the execution context. COM mode is dead code in pyaedt 0.23.0 (`check_starting_mode` is never called). The manual AEDT GUI works because it doesn't use gRPC.

**Working automation path (use this, don't retry gRPC):** run a native-`oDesktop` script through AEDT itself:
```
ansysedt.exe -features=SF159726_SCRIPTOBJECT -RunScript <script.py>      # keeps GUI open
#                                              -RunScriptAndExit          # closes AEDT after
```
The script engine is **IronPython 2.7**, so: ASCII only (Chinese in `open(...,"a").write()` throws EncoderFallbackException; Chinese in source needs care), no f-strings, native AEDT script API only (`oDesktop`/`oProject`/`oDesign`/`oEditor`/`GetModule(...)`), NOT PyAEDT (Python-3 only). `oDesktop` is injected into `__main__`; each run is seconds (no gRPC wait), so iterate fast. On native call failure, dump `oDesktop.GetMessages("","",0)` to get the real error.

Gotcha learned: `oEditor.CreateRectangle` `WhichAxis="Y"` maps **Width→Z, Height→X** (cyclic X→Y→Z). Lumped-port integration-line points must be numeric (`"35mm"`), not variable expressions, and must lie on the port sheet.

Working reproduction lives in `C:\Users\DELL\Desktop\final project\hfss_repro\eshape_native.py` (E-shaped patch, Yang 2001). See [[cst-skills-hub-before-automation]] for the CST-side equivalent.
