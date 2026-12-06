# Evidence ledger

Prepared 2026-12-06. Dates below use Asia/Kuala_Lumpur. This is a sanitized summary of evidence inspected by the maintainer, not a public CI run or independent certification.

| Example | Evidence | Version / date | Result and scope |
| --- | --- | --- | --- |
| V001 | Archived automated coordinate test | Build 249 baseline; 2026-12-05 | Exact four-hole coordinate assertions passed. The containing PCD geometry suite recorded 7 tests, 0 failures, 0 errors, 0 skipped. Not rerun against build 250 for this documentation task. |
| V002 | Archived automated geometry test | Build 249 baseline; 2026-12-05 | Hexagon radius, side and interior-angle assertions passed. The containing polygon geometry suite recorded 6 tests, 0 failures, 0 errors, 0 skipped. Not rerun against build 250 for this documentation task. |
| V003 | Archived automated UI assertions | Build 250; 2026-12-05 | Symmetric dimensions, exact posted contour and A/B conversions passed. The containing Ball Neck ID UI suite recorded 5 tests, 0 failures, 0 errors, 0 skipped. |
| V004 | Direct installed-app observation | Build 250; 2026-12-06 | Entered values, selected Finish mode, live nominal dimensions and generated four-line contour captured on device. Not independently machine-validated. |

Each suite total describes that suite only. It is not a claim that the entire application regression suite passed. Test-source assertions were checked alongside the recorded passing results. No tests were rerun and no calculation code was modified to prepare these documents.

Original logs and screenshots stay private because they can contain hostnames, device information, notification content or internal paths. The public examples contain synthetic dimensions only. A separate private review record maps each claim to the original evidence; it is intentionally excluded from this repository.

The fixture output can be reproduced manually using [EXAMPLES.md](EXAMPLES.md). Third-party reproduction reports should state the version, exact input/mode combination and observed result. No public automation badge is provided because this repository does not run the proprietary application's tests.

A [structured evidence summary](results.json) includes all four fixtures, their inputs, expected outputs and evidence boundaries. It is derived from the same reviewed records, not a new test run. It contains no original logs, private test-source identifiers or machine/device identifiers.
