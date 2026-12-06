# User guide

This guide describes the reviewed build 250 (version 0.8.225). Your Google Play version may differ.

## Navigation

- **Jobs** opens Quick Calc, Program Simulator and Round Calculator.
- **Engineering Tools** opens Thread Calculator, Hole PCD and Polygon Calculator.
- **Learn** separates CNC lathe and milling lessons.
- **About** contains application information.

Use All jobs, Categories, Types or All shapes to return to the relevant selector. A sample drawing shown before input is an illustration, not a calculated result for your workpiece.

## Quick Calc

1. Choose the category: outer diameter, inner diameter, outer groove or a double taper.
2. Select the end arrangement that matches the drawing. P1 is the front point; P2 is the rear point for a two-point profile. Double tapers use P1, P2 and P3.
3. Enter **X as diameter**, **Z as axial position**, and **R as corner radius**, in the displayed units.
4. Where an angle is supported, entering both point positions calculates the angle. Follow the field help when using angle entry instead of Z.
5. Inspect the live Dimensions view. With valid inputs it shows the nominal section and dimensions. The drawing's dashed ends are illustrative.
6. Enter Nose R when software nose-radius compensation is wanted. Select Rough or Finish and the traversal direction.
7. Select Generate code. Compare the numbered endpoints in Code points with the code rows, then copy the output.

Changing an input clears previously generated code. Generate it again after edits. Blank corner R means a sharp corner; blank Nose R produces nominal code. Rough and Finish affect corner treatment and allowances; they are not complete roughing or finishing programs.

The generated contour omits approach, departure, tool selection, feed and spindle setup. Do not apply another compensation offset to already compensated output without checking the intended tool reference.

## Round Calculator

1. Choose **OD · Outside** or **ID · Inside**, then a named shape.
2. Read the dimension drawing and enter the measurements it identifies. Different shapes have different reference planes.
3. Set Z-start in the main inputs. For tip-based shapes, use the tip reference described on that screen.
4. Where available, choose Auto or Enter value for Main R. Smooth front/rear and Centre on axis describe different geometric constraints; they are not interchangeable on every shape.
5. Review Dimensions, then Generate code and inspect Code points. Enlarge opens a larger drawing.

For **Ball Neck (ID)**, Symmetric links the rear bore and corner radius to the front values. Asymmetric allows separate values. Its length references are:

| Reference | Meaning |
| --- | --- |
| L1 A | Front face to the front sharp intersection |
| L1 B | Front face to the main arc's centre plane |
| L2 A | Span between the front and rear sharp intersections |
| L2 B | Front sharp intersection to the main arc's centre plane |

The sharp intersections are the theoretical joins before corner rounding. In an asymmetric shape, L2 B is not generally half of L2 A. See the [reproducible example](../validation/EXAMPLES.md#v003--ball-neck-id).

## Program Simulator

1. Open Program Simulator and set the initial X/Z position where needed.
2. Enter or import a supported lathe program. Choose the CNC keypad or phone keyboard.
3. Build the preview. Resolve any reported unsupported commands or input errors.
4. Use playback, restart and step controls to inspect movement, the active line and coordinates.
5. Distinguish rapid moves from cutting moves using the view's legend. Inspect the displayed reference and units.

Use the in-app Supported G codes list for the installed version. The milling learning section does not mean that the simulator supports milling programs. Calculated spindle RPM and feed-based playback, where available, describe ideal commanded behavior, not measured machine speed. Rapids, threading and unknown timing may use visual playback.

## Engineering Tools

**Thread Calculator:** Choose thread family, size, pitch and preparation operation. Read whether the displayed result is a published drill size or a calculated estimate; those values can differ. Details provide context. Copy result transfers the displayed result.

**Hole PCD:** Enter pitch-circle diameter, hole count and starting angle. Choose clockwise or counterclockwise order and set the X/Y origin. Zero degrees points right; 90 degrees points up. Tap holes to inspect coordinates or copy all. PCD is the circle diameter, not the drilled hole diameter.

**Polygon:** Choose side count and a size definition, such as across flats, across corners or side length. Select outer profile or inner pocket. Rotation and centre change placement. Optional end-mill offsets describe cutter-centre geometry; an inner pocket retains a cutter-radius corner and does not become a pocket-clearing program.

Check mm/in before copying engineering results.

## Learn

Choose CNC Lathe for X/Z turning and FANUC System A examples, or CNC Milling for X/Y/Z and FANUC-style basics. Use the lessons, code guide and illustrations together. M-code behavior and supported cycles can vary by machine builder and control configuration; examples are educational.

## Reporting a problem

Include the app version, screen name, units, input values, selected modes, expected result and actual result. Remove customer or personal information from screenshots. Follow [CONTRIBUTING.md](../CONTRIBUTING.md).
