# How the calculators work: two worked examples

[Back to the community home](../README.md) · [Validation examples](../validation/EXAMPLES.md)

Follow the numbers from input to answer. These examples explain **part geometry**: a taper angle in Quick Calc and the maximum bore diameter in Round Calculator. They do not derive a complete compensated toolpath.

All lengths are in **millimetres**. **X and D are diameters; R is a radius.** A diameter change must be divided by two before using it as a radial distance. Use degrees for the angle calculation below.

## 1. Quick Calc — find the taper angle

### Enter these values

Open **Jobs → Quick Calc → Outer diameter → Type 1**. Select **Finish**, **P1 → P2** and **Nose R 0.4**. Enter both X and Z values; leave A empty so the app calculates it.

| Point | X diameter | Z position | Corner R |
| --- | ---: | ---: | ---: |
| P1, front | 25 | 0 | 3 |
| P2, rear | 50 | -25 | 3 |

![Taper triangle: P1 is at X25 Z0, P2 is at X50 Z-25; axial length is 25 and radial change is 12.5.](quick-taper-formula.svg)

The diagram shows the **theoretical sharp-point triangle** used to find the angle. The R3 blends round its ends in the actual profile; they are deliberately omitted from this construction diagram.

### What the symbols mean

| Symbol | Meaning | This example |
| --- | --- | ---: |
| L | Axial distance, absolute difference between Z values | 25 mm |
| Δr | Radial difference, half the absolute diameter difference | 12.5 mm |
| A | Acute taper angle measured from the spindle/Z axis | To calculate |

### Formula and substitution

$$L = |Z_2-Z_1| = |-25-0| = 25\text{ mm}$$

$$\Delta r = \frac{|X_2-X_1|}{2} = \frac{|50-25|}{2} = 12.5\text{ mm}$$

A right triangle gives tan(A) = opposite ÷ adjacent:

$$A = \tan^{-1}\left(\frac{\Delta r}{L}\right)
= \tan^{-1}\left(\frac{12.5}{25}\right)
= 26.565051\ldots^\circ$$

**Expected displayed angle: 26.5651°.** This is the angle of one taper side to Z, not the full included angle. Corner R and Nose R affect the curved joins and generated coordinates, not this straight taper's nominal angle.

If the angle is known instead, rearrange the same formula: **L = Δr ÷ tan(A)**. Using the unrounded angle above gives L = 25 mm and, for this front-to-rear example, Z2 = Z1 − L = −25 mm. Entering a rounded angle can produce a slightly different calculated Z.

### Compare with the app

The angle **26.5651°** was observed in installed build 250. [V004](../validation/EXAMPLES.md#v004--quick-calc-outer-diameter-type-1) records the same inputs and the separately observed four-line compensated contour. Do not expect the P coordinates to equal every generated code endpoint: the corner blends and tool nose compensation introduce tangent points.

## 2. Round Calculator — find the maximum bore diameter

This example uses **Ball Neck (ID), Symmetric**, an internal circular enlargement between two equal bores. We calculate the automatic **D3 / maximum ID**, while Main R is supplied by the user.

### Enter these values

Open **Jobs → Round Calculator → ID → Ball Neck (ID)**. Select **Symmetric**, **Front to rear**, Z-start **0**, and **A** for both length references.

| Input | Value | Meaning |
| --- | ---: | --- |
| D1 / front ID | 15 | Front bore diameter |
| D2 / rear ID | 15, linked | Same diameter in Symmetric mode |
| Main R | 20 | Radius of the main circular enlargement |
| Front Corner R | 1 | Blend into the front bore |
| Rear Corner R | 1, linked | Matching rear blend |
| Nose R | 0.4 | Tool nose radius for generated code |
| L1 A | 25 | Front face to theoretical front join |
| L2 A | 10 | Axial span between theoretical sharp joins |

![Circular segment construction: equal bore joins span 10 mm, half-span a is 5 mm, circle radius R is 20 mm, and radial enlargement h is R minus the centre-to-chord distance b.](ball-neck-id-formula.svg)

The sharp joins are where the unblended circle would meet the straight bores. L2 A is **not** the distance between the final corner-blend tangent points. The diagram isolates the main-circle construction; the R1 blends and tool are omitted.

### What the symbols mean

| Symbol | Meaning | This example |
| --- | --- | ---: |
| D | Common bore diameter, D1 = D2 | 15 mm |
| R | Main-circle radius | 20 mm |
| a | Half the sharp-join span, L2 A ÷ 2 | 5 mm |
| b | Distance from circle centre to the chord joining the sharp joins | To calculate |
| h | Radial enlargement above the original bore wall (the sagitta) | To calculate |
| D3 | Largest diameter inside the enlargement | To calculate |

### Formula and substitution

The right triangle in the diagram has hypotenuse R and sides a and b. From **a² + b² = R²**:

$$a = \frac{L2_A}{2} = \frac{10}{2} = 5\text{ mm}$$

$$b = \sqrt{R^2-a^2} = \sqrt{20^2-5^2}
= \sqrt{375} = 19.3649167\ldots\text{ mm}$$

$$h = R-b = 20-19.3649167\ldots = 0.6350833\ldots\text{ mm}$$

The wall moves outward by h on each side of the axis, so the **diameter** increases by 2h:

$$D3 = D+2h = 15+2(0.6350833\ldots)
= 16.2701665\ldots\text{ mm}$$

**Expected displayed maximum ID: 16.2702 mm.** Keep full precision until the final rounding.

The combined formula for this symmetric construction is:

$$D3 = D+2\left(R-\sqrt{R^2-\left(\frac{L2_A}{2}\right)^2}\right)$$

For this supported example, the R1 end blends leave the main arc's centre-plane maximum intact. Nose R changes the generated tool-reference path, not this nominal part diameter. L1 and Z-start position the shape axially; they do not change D3.

### Why A and B give the same shape

In this **symmetric** example, the main arc's centre plane is halfway between the sharp joins:

- **L2 B = L2 A ÷ 2 = 5 mm** (front sharp join to centre plane).
- **L1 B = L1 A + L2 B = 25 + 5 = 30 mm** (front face to centre plane).
- With Z-start 0, the sharp joins are at Z−25 and Z−35; the centre plane is Z−30.

Changing A/B changes the measurement reference, not the part. Do not use the simple half-span rule for unequal front/rear diameters in Asymmetric mode.

### Compare with the app

[V003](../validation/EXAMPLES.md#v003--ball-neck-id) records these exact inputs. Archived build 250 automated UI assertions passed for **D3 = 16.2702**, the A/B conversions **30 and 5**, and unchanged generated code after conversion. That is software-test evidence, not a physical machining test.

## Evidence and boundaries

On **6 December 2026**, independent arithmetic checks of the formulas above reproduced both displayed answers, the right-triangle identity and the A/B values. The current calculator implementation was also inspected for these input conventions. No proprietary code or internal logs are published here.

No app regression suite or new machine test was run for this documentation update. App-output evidence comes from the existing [evidence ledger](../validation/EVIDENCE.md): direct observation for the Quick Calc fixture and archived automated assertions for the Ball Neck ID fixture.

These formulas apply to the named measurements and modes above. They do not claim that all Quick Calc or Round Calculator shapes use the same formula. The circular-segment example requires R > L2 A ÷ 2, equal bore diameters and valid corner blends; that inequality alone does not establish that every proposed profile or tool will fit. See [known limitations](LIMITATIONS.md) for the difference between geometry, toolpaths and machine verification.
