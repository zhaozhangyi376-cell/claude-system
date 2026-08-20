---
name: cst-2025-vba-syntax
description: "CST Studio Suite 2025 实测发现的若干 VBA API 改动,与旧版/历史 example 不兼容,所有 standard skill 与 build script 需对照"
metadata: 
  node_type: memory
  type: reference
  originSessionId: d80852df-9d92-4166-b846-11ee74d6638f
---

**来源:** 2026-05-20/21 实测 verified(`cst_standard/test_runs/` 多次跑),
从 [[project_cst_standard]] generic_run.py 与 Lyu 2022 复现 build_v1.py 中抓到。

---

## 1. DiscretePort 端点坐标:`Point1` / `Point2`,**不是** `SetP1` / `SetP2`

旧 example VBA(及多个网络教程)写法 `SetP1` / `SetP2` 在 CST 2025 报错:

```
(&H8000ffff) No points picked for location of discrete port (.Create)
```

**正确 CST 2025 syntax**(从 `cst_standard/examples_vba/01_antennas/MWS_Dipole Antenna.vba` line 150 验证):

```vba
With DiscretePort
    .Reset
    .PortNumber "1"
    .Type "SParameter"
    .Impedance "50"
    .Voltage "1.0"
    .Current "1.0"
    .Point1 "x1", "y1", "z1"
    .Point2 "x2", "y2", "z2"
    .UsePickedPoints "False"           ' 用显式坐标,不依赖 Pick 历史
    .LocalCoordinates "False"
    .Monitor "True"
    .Create
End With
```

- `UsePickedPoints "True"` = 用前面 `Pick.PickPointFromId` 等存的点
- `UsePickedPoints "False"` = 用上面 Point1/Point2 显式坐标(headless 推荐)

---

## 2. Material 创建:`.Create`,**不是** `.CreateConditional`

旧 example 用 `.CreateConditional "PEC"`(意为"如果同名已存在则保留旧的"),
CST 2025 报错:

```
(10091) ActiveX Automation: no such property or method. (.CreateConditional "PEC")
```

**正确**:直接 `.Create`,或用 `On Error Resume Next` 包装防重复:

```vba
With Material
    .Reset
    .Name "RT6010" / .Type "Normal" / .Epsilon "10.2" / .TanD "0.0023"
    .Create
End With
```

---

## 3. `xp(n)` / `yp(n)` / `zp(n)` pick-point lookup:headless 重放有坑

CST history 中 `Pick.PickPointFromId` 会把点存到 stack,后续 VBA 用 `xp(1)` / `yp(1)` 读取
最近 pick 的点坐标。**但 headless add_to_history 重放时,某些 pick 步骤会跳过**,导致
`xp(1)` undefined → 弹"New Parameter"模态对话框 → 卡死整个 batch 5+ 分钟。

**症状:** add_to_history 跑超时 / CST 弹"Height / xp(1) 等参数需要值"对话框。

**workaround:** generic_run.py 已加 `scan_missing_params + On Error Resume Next`,
对扫出的 missing identifier 预定义 = 1。但**真正修复**需要重写 VBA 用显式坐标
(不用 xp/yp lookup),或在 GUI 中 import history。

影响的 example(在 cst_standard batch verify 测出 ~5 个):
WG junctions / microstrip / branch-coupler / circulator / EMC box。

---

## 4. `sinD(theta)*cosD(phi)` 在 PlaneWave.Store 不支持

RCS example 用 `.Store` 设 plane wave 方向时,**不接受 expression 只接受 numeric**:

```vba
With PlaneWave
    .Normal "-sinD(theta)*cosD(phi)", "...", "..."      ' ❌ 失败
    .Store                                                ' 报 Unable to evaluate expression
End With
```

**workaround:** 在 Python 算好数值,write-死 VBA:

```python
import math
nx = -math.sin(math.radians(theta)) * math.cos(math.radians(phi))
# 然后在 build_vba 里 f-string 嵌入数值
```

---

## 6. 同轴 (coax) 端口 headless 全死 — 改用 direct DiscretePort

**来源:** 2026-05-27 tianxian-paper4-fullwave-me-dipole 实测（CST 2025 + Python 3.11 + headless）

复现 paper 4 时构造同轴-SIW 过渡端口，**所有同轴端口方案在 headless 模式下全失败** S11≈0 dB（全反射）：

| 方案 | 结果 |
|---|---|
| Waveguide `Port` + `Coordinates "Free"` 矩形 box at coax 截面 | S11 = -0.28 dB |
| Waveguide `Port` + `Coordinates "Picks"` + PickFaceFromPoint | 同上 |
| DiscretePort 跨同轴 pin 与 outer conductor 之间 | S11 = -0.54 dB |
| 调 coax 阻抗（91→50Ω, SMA 2.4mm 标准尺寸） | 无改善 |
| 调 port box 大小、单/双 mode | 无改善 |
| coax outer 半径扩展使之与 Layer 3 GND 物理 bond | 反而短到 T-stub head |

8 个 sub-iteration 全部失败。

**workaround**（v3 起验证 working）：**砍掉同轴段，直接在 T-stub end 与周围 Layer 3 GND clearance 之间打 DiscretePort**。代价：失去 50Ω 同轴标定参考；价值：端口可工作，能拿到 -33 dB 量级深匹配。

**适用:** 任何 SIW / 微带 / 缝隙馈电的同轴-SIW 过渡复现，headless 模式下默认用 direct DiscretePort 起步，需要 paper 原汁原味的 SMA 标定时再补 GUI WaveguidePort。

---

## 7. PTH-via 阵列默认会 short 掉 coupling slot

**来源:** 同上

复现 SIW + slot-coupled 结构时，inner PTH 行按 d=pitch 步进生成时，**y=0 位置恰好有一个 via 坐在 slot (y=±a3/2) 内**，物理短路 slot。诊断特征：slot 尺寸 sweep（length / width / 大方形）**对 S11 完全零效应**。

**修正:**

```python
slot_y_half = P["a3"] / 2 + 0.15   # extra 0.15 mm clearance
for i in range(n+1):
    y = -b1/2 + i * b1 / n
    if abs(y) < slot_y_half:
        continue   # skip vias inside slot
    create_pth(x, y)
```

修后 min S11 可从 -26 dB 提到 -31 dB。

**适用:** 任何「PTH 阵列 + slot」结构（SIW 腔背缝 / ME dipole 馈源 / aperture-coupled patch），生成 via 阵时显式排除 slot footprint。

---

## 5. CST 内置 reserved name 不能作 user parameter

CST `StoreDoubleParameter "name", value` 会拒绝以下名字:

| 类别 | 例子 |
|---|---|
| 数学常数 | `lambda`, `pi`, `e`, `i`, `j` |
| 内置函数 | `abs`, `sin`, `cos`, `tan`, `exp`, `log`, `sqrt`, `min`, `max` |
| 系统对象 | `Global`, `Local`, `Anchor`, `Cartesian`, `Order`, `Pin`, `Housing` |
| Enum 值 | `ConstTanD`, `Dielectric`, `Geometry`, `Temperature`, `Unused` |

**workaround:** 用 `On Error Resume Next` 包装所有 `StoreDoubleParameter` 注入,
CST 会自动跳过 reserved name 而非 abort。`cst_standard/test_runs/generic_run.py`
已实现此模式。

---

## How to apply

- 写新 build script / SKILL.md 时,默认用 **`Point1/Point2 + UsePickedPoints`** 而非 SetP1/SetP2
- 默认用 **`.Create`** 而非 `.CreateConditional`
- 引用 cst_standard 的 example VBA 时,如发现这些旧 syntax,**改写后**再用
- generic_run.py 自动处理 reserved name 和 missing identifier(已 inject `On Error Resume Next`),
  其他 runner 自行加
