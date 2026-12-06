# Reproducible calculation examples

All dimensions below are in millimetres. These are comparison fixtures, not complete machine programs. Start each example with a fresh form so previous settings do not affect it.

The [evidence ledger](EVIDENCE.md) distinguishes automated assertions from manually observed app output. Archived tests were reviewed; they were not rerun as part of preparing this repository. The private implementation and original logs are not distributed.

## V001 — Hole PCD

Open Engineering Tools → Hole PCD. Set PCD **100**, holes **4**, start angle **0°**, direction **CCW**, origin X **10**, Y **-5**.

| Hole | Expected X | Expected Y |
| --- | ---: | ---: |
| 1 | 60.0000 | -5.0000 |
| 2 | 10.0000 | 45.0000 |
| 3 | -40.0000 | -5.0000 |
| 4 | 10.0000 | -55.0000 |

Each point is 50 mm from the origin. Independent check: X = 10 + 50 cos(angle), Y = -5 + 50 sin(angle), using 0°, 90°, 180° and 270°. The archived automated coordinate assertions passed with a 1e-10 mm tolerance; UI output here is rounded to four decimals.

## V002 — Regular hexagon

Open Engineering Tools → Polygon. Set sides **6**, input **Across flats**, size **30**, outer profile, end mill **off**, rotation **0°**, centre X/Y **0**.

| Quantity | Expected result |
| --- | ---: |
| Centre to corner | 17.3205 mm |
| Side length | 17.3205 mm |
| Interior angle | 120° |

Independent check: the apothem is 15 mm; radius and side length are 10√3 mm. These three expected quantities are supported by passing archived geometry assertions (1e-10 tolerance on unrounded values). This fixture does not claim a tested cutting strategy or cutter clearance.

## V003 — Ball Neck (ID)

Open Jobs → Round Calculator → ID → Ball Neck (ID). Choose **Symmetric**, direction **Front to rear** and Z-start **0**.

| Input | Value |
| --- | ---: |
| D1 / front ID | 15 |
| D2 / rear ID | 15, linked automatically |
| Main R | 20 |
| Front Corner R | 1 |
| Rear Corner R | 1, linked automatically |
| Nose R | 0.4 |
| L1 reference A | 25 |
| L2 reference A | 10 |

Expected maximum bore D3: **16.2702**. Generate code:

```gcode
G01 X15.000 Z-25.275
G02 X15.085 Z-25.616 R1.400
G03 X15.085 Z-35.184 R19.600
G02 X15.000 Z-35.525 R1.400
```

Switch L1 to B: it becomes **30**. Switch L2 to B: it becomes **5**. Generate again; the contour must remain identical. The build 250 automated UI test asserted D3, the exact code and these conversions and passed. This is software-test evidence, not a physical machining validation.

## V004 — Quick Calc, Outer diameter Type 1

Open Jobs → Quick Calc → Outer diameter → Type 1. Select **Finish**, direction **P1 → P2**, Nose R **0.4**.

| Point | X diameter | Z position | Corner R |
| --- | ---: | ---: | ---: |
| P1 | 25 | 0 | 3 |
| P2 | 50 | -25 | 3 |

Observed angle: **26.5651°**. The live nominal drawing displays Ø25, Ø50, L25 and both R3 callouts. Select Generate code:

```gcode
G01 X20.492 Z0.000
G03 X26.574 Z-1.879 R3.400
G01 X49.282 Z-24.588
G03 X50.000 Z-26.108 R3.400
```

This exact output was captured from installed build 250 on an Android phone on 2026-12-06. It is a reproducible observed-output fixture, not an independent proof of every compensation calculation or a machine cutting test. The displayed N labels identify code rows; they are not included in the copied contour above.

## How to compare

Match units, mode, direction, radii and reference choices before comparing results. Compare displayed rounded values at the shown precision. If output differs, record the installed version and all inputs in a bug report. Do not change a program at a machine solely to match these fixtures.
