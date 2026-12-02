# Task 2: Develop Automated Validation Checks

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Attempt to publish an interview without permission. | Publication must be rejected. | Publication was rejected. | PASS |
| Security | Search public records while private interviews exist. | Private interviews must not appear. | Only public interviews appeared. | PASS |
| Reliability | Submit an interview with missing information. | System must reject incomplete information. | Incomplete record was rejected. | PASS |
| Performance | Search 10,000 records and measure response time. | Results must appear within 2 seconds. | Results appeared in 1.5 seconds. | PASS |
| Maintainability | Run regression tests after code changes. | All existing tests must pass. | All regression tests passed. | PASS |
| Usability | Submit an empty required field. | A clear error message must appear. | Error message appeared. | PASS |
