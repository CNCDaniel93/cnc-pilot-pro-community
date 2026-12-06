# From inputs to exact G-code: two worked examples

[Community home](../README.md) · [Recorded app outputs](../validation/EXAMPLES.md) · [Evidence](../validation/EVIDENCE.md)

**For the two examples below, calculations from standard line-and-circle geometry reproduce all eight recorded CNC Pilot Pro G-code lines exactly at the posted three-decimal precision.** This includes X, Z, arc radius and G01/G02/G03 selection—not just the taper angle or bore diameter.

The calculations were checked separately from the application, without running or importing its calculation code. They were compared with the existing build 250 outputs. This demonstrates numerical agreement for these specific inputs and modes, not a guarantee for every possible profile or a claim of physical machining accuracy.

## Read this first

- Work in **(Z, r)** coordinates, where r is distance from the spindle axis. Values are in millimetres. The posted diameter is **X = 2r**; an arc's R remains a radius.
- **C** denotes a nominal part-circle centre. **K** denotes the centre of the corresponding circle in the posted tool-reference path. They are not necessarily points on the machined surface.
- **n = 0.4** is Nose R. The app's fixed tool-reference convention for these examples translates the nose-centre path by **(−n, −n) for OD** and **(−n, +n) for ID**, in (Z, r). These signs belong to these examples; they are not universal settings for every insert orientation or machining direction.
- The nose-centre path first offsets the part surface by the physical nose radius. The translation then converts that centre position to the theoretical tool tip used by the posted coordinates. Both operations are necessary.
- Use full precision throughout. Numbers printed with nine decimals below are explanatory approximations; round X, Z and R to three decimals **only at the end**.
- These are already nose-compensated **contour excerpts**. Do not apply the same full nose correction again using controller compensation. They do not define the preceding position, safe approach, tool/offset selection, feed, spindle or retract.

In the drawings and derivations, +Z is right and +r is up. Arc sweeps below use this view: clockwise is G02 and counterclockwise is G03. G01 is a straight move, and G18 selects the XZ plane; see the [official Haas lathe G-code reference](https://haascnc.com/service/online-operator-s-manuals/lathe-operator-s-manual/lathe---g-codes.html) for those command definitions. This reference does not certify this app or these contours for a particular controller.

## 1. Quick Calc — find the taper angle

This example continues all the way from the angle to the four posted contour endpoints.

### 1.1 Enter the example

Open **Jobs → Quick Calc → Outer diameter → Type 1**. Select **Finish**, **P1 → P2**, Nose R **0.4**. Leave A empty for automatic calculation. Type 1 has a **front face** and a **rear straight land**.

| Point | X diameter | Z | Corner R |
| --- | ---: | ---: | ---: |
| P1, front | 25 | 0 | 3 |
| P2, rear | 50 | −25 | 3 |

![Taper triangle: axial run 25, radial rise 12.5 and angle 26.5651 degrees.](quick-taper-formula.svg)

This construction shows the theoretical sharp points; the actual R3 blends replace their corners.

### 1.2 Calculate the angle and taper line

$$L=|{-25}-0|=25,\qquad \Delta r=\frac{50-25}{2}=12.5$$

$$A=\tan^{-1}(12.5/25)=26.565051177\ldots^\circ$$

The app displays **26.5651°**, the angle to Z, not the full included angle.

In radius coordinates, P1 = (0, 12.5) and P2 = (−25, 25). Their straight line is:

$$r=12.5-0.5Z\quad\Longleftrightarrow\quad Z+2r-25=0$$

A unit vector normal to that line, pointing away from the OD material, is:

$$u=(1/\sqrt5,\ 2/\sqrt5)=(0.4472135955\ldots,\ 0.8944271910\ldots)$$

### 1.3 Find both nominal R3 circle centres

A point (Zc, rc) is 3 mm below the taper when:

$$Z_c+2r_c-25=-3\sqrt5$$

For the **front** R3 blend, tangency to the face Z = 0 puts its centre at Zc = −3. Substitute:

$$-3+2r_c-25=-3\sqrt5\quad\Rightarrow\quad r_c=(28-3\sqrt5)/2$$

$$C_F=(-3,\ 10.645898034\ldots)$$

For the **rear** R3 blend, tangency to the land r = 25 puts its centre at rc = 25 − 3 = 22:

$$Z_c+44-25=-3\sqrt5\quad\Rightarrow\quad Z_c=-19-3\sqrt5$$

$$C_R=(-25.708203932\ldots,\ 22)$$

The four nominal surface tangent points are **CF + (3, 0)**, **CF + 3u**, **CR + 3u**, and **CR + (0, 3)**. The middle two lie on the taper; the others meet the front face and rear land. These are surface points, before nose compensation.

### 1.4 Apply the nose radius and tool-reference shift

The nose centre travels outside these convex OD blends, so both path radii increase:

$$R_{path}=3+0.4=3.4$$

The OD reference shift is t = (−0.4, −0.4). Translate the two circle centres:

$$K_F=C_F+t=(-3.4,\ 10.245898034\ldots)$$

$$K_R=C_R+t=(-26.108203932\ldots,\ 21.6)$$

Now calculate the posted-reference endpoints Q1 to Q4:

| Endpoint | Formula in (Z, r) | Meaning |
| --- | --- | --- |
| Q1 | KF + (3.4, 0) | Front face / first arc start |
| Q2 | KF + 3.4u | Front blend / taper join |
| Q3 | KR + 3.4u | Taper / rear blend join |
| Q4 | KR + (0, 3.4) | Rear blend / straight land join |

For example, Q2 is:

$$Z_2=-3.4+\frac{3.4}{\sqrt5}=-1.879473775\ldots$$

$$X_2=2\left(10.245898033750315+\frac{6.8}{\sqrt5}\right)=26.573900966\ldots$$

Use the full expression for KF above when reproducing the calculation; its displayed decimal is abbreviated.

### 1.5 Convert r to X and choose each motion

| Row | Motion | Calculated X diameter | Calculated Z | Posted R |
| --- | --- | ---: | ---: | ---: |
| 1 | G01 | 20.491796068 | 0.000000000 | — |
| 2 | G03 | 26.573900966 | -1.879473775 | 3.400 |
| 3 | G01 | 49.282104899 | -24.587677708 | — |
| 4 | G03 | 50.000000000 | -26.108203932 | 3.400 |

The front circle's radial vector turns from 0° to 63.434948823°: **G03**. The taper between Q2 and Q3 is straight: **G01**. The rear radial vector turns from 63.434948823° to 90°: **G03**. Both arcs are smaller than 180° and use positive R3.400.

The first G01 specifies the contour's starting endpoint Q1. It does not validate the move from whatever position the machine occupied beforehand.

### 1.6 Exact three-decimal result

```gcode
G01 X20.492 Z0.000
G03 X26.574 Z-1.879 R3.400
G01 X49.282 Z-24.588
G03 X50.000 Z-26.108 R3.400
```

**Match: 4 of 4 lines**, including command, X, Z and R, against [V004's recorded app output](../validation/EXAMPLES.md#v004--quick-calc-outer-diameter-type-1).

The last Z is −26.108 rather than the entered −25 because P2 is a theoretical sharp corner. Its R3 blend extends to the rear land, and the tool-reference translation shifts the posted endpoint again. Likewise, the first code X is not the input X25.

## 2. Round Calculator — find the maximum bore diameter

This example continues from the bore diameter to all three compensated arcs of **Ball Neck (ID), Symmetric**.

### 2.1 Enter the example

Open **Jobs → Round Calculator → ID → Ball Neck (ID)**. Select **Symmetric**, **Front to rear**, Z-start **0**, and **A** for both length references.

| Input | Value | Meaning |
| --- | ---: | --- |
| D1 / front ID | 15 | Front bore diameter |
| D2 / rear ID | 15, linked | Same diameter in Symmetric mode |
| Main R | 20 | Main enlargement radius |
| Front Corner R | 1 | Front bore blend |
| Rear Corner R | 1, linked | Rear bore blend |
| Nose R | 0.4 | Physical tool nose radius |
| L1 A | 25 | Front face to theoretical front join |
| L2 A | 10 | Span between theoretical sharp joins |

![Main-circle triangle with R20, half-span 5 and radial enlargement h.](ball-neck-id-formula.svg)

The diagram omits the R1 end blends. L2 A measures the unblended sharp intersections, not the final blend tangent points.

### 2.2 Find the main circle and maximum bore

The common bore radius is r0 = 15 ÷ 2 = 7.5. The half-span is a = 10 ÷ 2 = 5. By Pythagoras:

$$b=\sqrt{20^2-5^2}=\sqrt{375}=19.364916731\ldots$$

The main centre lies halfway between Z−25 and Z−35:

$$C=(-30,\ 7.5-b)=(-30,\ -11.864916731\ldots)$$

Its negative radial coordinate is the mathematical centre of the supporting circle, not a cutting point below the spindle axis. Only the upper arc forms this bore profile.

$$h=20-b=0.635083269\ldots$$

$$D3=15+2h=16.270166538\ldots\ \Rightarrow\ \mathbf{16.2702\ mm}$$

### 2.3 Find the R1 blend centres

Each blend centre is 1 mm above the straight bore: **rc = 7.5 + 1 = 8.5**. External tangency between the R20 circle and an R1 blend requires centre separation **20 + 1 = 21**.

Their vertical centre difference is:

$$H=8.5-C_r=20.364916731\ldots$$

Their axial separation q follows from q² + H² = 21²:

$$q=\sqrt{21^2-H^2}=5.125443058\ldots$$

So the front and rear blend centres are:

$$C_F=(-30+q,\ 8.5)=(-24.874556942\ldots,\ 8.5)$$

$$C_R=(-30-q,\ 8.5)=(-35.125443058\ldots,\ 8.5)$$

Unit vectors from the main centre toward those blend centres are:

$$u_F=(q/21,\ H/21)=(0.2440687170\ldots,\ 0.9697579396\ldots)$$

$$u_R=(-q/21,\ H/21)=(-0.2440687170\ldots,\ 0.9697579396\ldots)$$

The nominal main/blend tangent points are **C + 20uF** and **C + 20uR**. The bore/blend points are **CF − (0, 1)** and **CR − (0, 1)**. No angle approximation is needed to find these points.

### 2.4 Apply nose compensation and the ID tool reference

The nose centre follows a smaller radius inside the main enlargement, while the two bore blends require larger path radii:

$$R_{main,path}=20-0.4=19.6,\qquad R_{blend,path}=1+0.4=1.4$$

Apply the ID reference shift **t = (−0.4, +0.4)**:

$$K=C+t=(-30.4,\ -11.464916731\ldots)$$

$$K_F=C_F+t=(-25.274556942\ldots,\ 8.9)$$

$$K_R=C_R+t=(-35.525443058\ldots,\ 8.9)$$

The posted-reference endpoints are:

| Endpoint | Formula in (Z, r) | Meaning |
| --- | --- | --- |
| Q1 | KF − (0, 1.4) | Front bore / front blend start |
| Q2 | K + 19.6uF | Front blend / main arc join |
| Q3 | K + 19.6uR | Main arc / rear blend join |
| Q4 | KR − (0, 1.4) | Rear blend / rear bore join |

For example, Q2 is:

$$Z_2=-30.4+19.6(q/21)=-25.616253146\ldots$$

$$X_2=2\left(7.9-b+19.6(H/21)\right)=15.084677769\ldots$$

The front join can also be found from its small circle: **Q2 = KF − 1.4uF**. Both constructions give the same point because the centre separation is 21 and **19.6 + 1.4 = 21**. The same check works for the rear join. This is the tangency and continuity check between the compensated arcs.

### 2.5 Convert r to X and choose each motion

| Row | Motion | Calculated X diameter | Calculated Z | Posted R |
| --- | --- | ---: | ---: | ---: |
| 1 | G01 | 15.000000000 | -25.274556942 | — |
| 2 | G02 | 15.084677769 | -25.616253146 | 1.400 |
| 3 | G03 | 15.084677769 | -35.183746854 | 19.600 |
| 4 | G02 | 15.000000000 | -35.525443058 | 1.400 |

The signed sweeps about the corresponding circle centres are:

| Segment | Sweep in the stated Z/r view | Posted command |
| --- | ---: | --- |
| Front R1.4 blend, Q1 → Q2 | −14.126804490° | G02 |
| Main R19.6 arc, Q2 → Q3 | +28.253608979° | G03 |
| Rear R1.4 blend, Q3 → Q4 | −14.126804490° | G02 |

Negative is clockwise; positive is counterclockwise. All three are minor arcs, so the posted R values are positive. The first G01 records Q1; a safe preceding approach still needs to be defined separately.

### 2.6 Exact three-decimal result

```gcode
G01 X15.000 Z-25.275
G02 X15.085 Z-25.616 R1.400
G03 X15.085 Z-35.184 R19.600
G02 X15.000 Z-35.525 R1.400
```

**Match: 4 of 4 lines**, including command, X, Z and R, against [V003's archived app assertions](../validation/EXAMPLES.md#v003--ball-neck-id).

For example, the calculated last Z is **−35.525443058…**, which rounds to **−35.525**, not −35.526. Keep precision until the final conversion.

### 2.7 A/B references preserve this contour

For this symmetric case, **L2 B = 10 ÷ 2 = 5** and **L1 B = 25 + 5 = 30**. The sharp joins remain at Z−25 and Z−35, with centre plane Z−30. Changing the reference labels does not move the part or change the code. The simple half-span relationship does not apply generally to unequal bores in Asymmetric mode.

## What was verified

On **6 December 2026**, a separate arithmetic check reconstructed both examples from the equations above. It did not import or execute proprietary application code. Input conventions and the tool-reference translations were checked against the implementation; the independent check then used line distances, circle intersections and unit vectors to derive the numbers.

**34 checks passed**, covering circle/line distances, unit directions, nominal circle geometry, compensated tangency/continuity, endpoint radii, minor-arc directions, existence of the rounded minor arcs, and the two exact four-line output comparisons. Numeric identity checks used a tolerance of 1e−11 in the units of the respective expressions; this is a floating-point arithmetic threshold, not a machining tolerance.

| Example | Recorded app evidence | Independent calculation comparison |
| --- | --- | --- |
| Quick Calc Type 1 | Build 250 output observed on device | All 4 G-code lines match exactly at three decimals |
| Ball Neck (ID), Symmetric | Build 250 archived automated assertions | All 4 G-code lines match exactly at three decimals |

This supports the statement **“The formulas and compensation calculations are numerically verified for these two documented examples.”** It does not support “every function is proven accurate” or a guaranteed machining tolerance. The reviewer is the maintainer; this is not third-party certification.

No application regression suite or new device/machine run was performed for this documentation revision. Rounded endpoints can cause small geometric deviations from an ideal continuous contour; matching the posted text does not imply an error-free physical cut. See the [evidence ledger](../validation/EVIDENCE.md) and [known limitations](LIMITATIONS.md).
