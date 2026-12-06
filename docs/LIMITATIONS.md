# Known limitations

- Calculators generate geometric results and finite contours, not a complete machining setup. Toolholder, stock, chuck and fixture clearance are not established by the drawing.
- Simulator support is limited to implemented commands and cycle variants. It is not a controller emulator, collision detector or certification that a program is safe to run.
- RPM and feed-time estimates do not include every machine's acceleration, overrides, spindle response or control behavior. Visual playback speed is not actual machining time.
- Lathe X is diameter where stated. Radius, diameter, signed spans and Z references must not be interchanged.
- Nominal part dimensions and compensated tool-reference coordinates represent different geometry. Do not expect every code X/Z to equal an entered sharp corner.
- Tiny, collapsed or infeasible blends may be rejected or handled as described by the screen's messages. Read warnings about unfinished concave corners.
- Generated decimal output is rounded. The examples specify display precision; numerical test tolerances do not promise machining accuracy.
- Thread preparation data is not a substitute for the tool manufacturer's recommendation for material, tap type, engagement and process.
- Polygon cutter offsets are boundary geometry. They do not include a complete pocket-clearing strategy, entry or clearance moves.
- Learn includes milling education; Program Simulator is a lathe toolpath tool.
- Dense forms, landscape and large system text can require scrolling. Supported layouts are not guaranteed to fit all controls on one screen.
- Validation covers specific fixtures and tested conditions. It does not establish correctness for every possible input, Android device or machine.

Report a reproducible discrepancy through the bug report template. Avoid posting confidential machining data.
