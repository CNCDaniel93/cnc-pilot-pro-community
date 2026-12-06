# Evidence ledger

Prepared 2026-12-06. Dates below use Asia/Kuala_Lumpur. This is a sanitized summary of evidence inspected by the maintainer, not a public CI run or independent certification.

| Example | Evidence | Version / date | Result and scope |
| --- | --- | --- | --- |
| V001 | Archived automated coordinate test | Build 249 baseline; 2026-12-05 | Exact four-hole coordinate assertions passed. The containing PCD geometry suite recorded 7 tests, 0 failures, 0 errors, 0 skipped. Not rerun against build 250 for this documentation task. |
| V002 | Archived automated geometry test | Build 249 baseline; 2026-12-05 | Hexagon radius, side and interior-angle assertions passed. The containing polygon geometry suite recorded 6 tests, 0 failures, 0 errors, 0 skipped. Not rerun against build 250 for this documentation task. |
| V003 | Archived automated UI assertions | Build 250; 2026-12-05 | Symmetric dimensions, exact posted contour and A/B conversions passed. The containing Ball Neck ID UI suite recorded 5 tests, 0 failures, 0 errors, 0 skipped. |
| V004 | Direct installed-app observation | Build 250; 2026-12-06 | Entered values, selected Finish mode, live nominal dimensions and generated four-line contour captured on device. Not independently machine-validated. |

Each suite total describes that suite only. It is not a claim that the entire application regression suite passed. Test-source assertions were checked alongside the recorded passing results. No proprietary application tests were rerun and no application calculation code was modified to prepare these documents. Separate documentation arithmetic checks are described below.

Original logs and screenshots stay private because they can contain hostnames, device information, notification content or internal paths. The public examples contain synthetic dimensions only. A separate private review record maps each claim to the original evidence; it is intentionally excluded from this repository.

The fixture output can be reproduced manually using [EXAMPLES.md](EXAMPLES.md). Third-party reproduction reports should state the version, exact input/mode combination and observed result. No public automation badge is provided because this repository does not run the proprietary application's tests.

A [structured evidence summary](results.json) includes all four fixtures, their inputs, expected outputs and evidence boundaries. Its application-output records derive from the same reviewed evidence. Supplemental fields distinguish the new documentation arithmetic checks from those original records. It contains no original logs, private test-source identifiers or machine/device identifiers.

## Complete G-code derivations — 2026-12-06

The existing [worked examples](../docs/CALCULATION-WALKTHROUGHS.md) were revised in place to derive every X/Z endpoint, compensated radius and arc direction. The inputs and recorded V003/V004 outputs have not changed.

A separate analytic line/circle calculation, with no imports or execution of the application's implementation, reproduced **all four V003 and all four V004 G-code lines exactly at three-decimal posting precision**. Tool-reference conventions were inspected in the application, so this is a separate mathematical cross-check by the maintainer, not third-party certification.

**34 checks passed**: nominal distances/geometry and unit directions; compensated tangency/continuity; arc endpoint radii and minor-arc directions; existence of minor R arcs after rounding; and both complete four-line comparisons. Identity checks used 1e-11 in the respective expression's units. The exact strings, not an accuracy tolerance, determined the output matches. Original check scripts and internal reports remain private; the public walkthrough contains the reproducible equations and intermediate values.

This verifies these two fixtures numerically. It is not a full application regression run, a new device test, a physical machining test, or proof for every supported input. Rounding may slightly change the continuous path. The numerical check threshold is not a machine tolerance.
