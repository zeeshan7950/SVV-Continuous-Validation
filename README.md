# SVV – Continuous Validation: Digital Oral History Archive

## Project overview
This assignment defines measurable software quality criteria, automated validation checks, and validation evidence for a Digital Oral History Archive.

The archive stores recorded interviews, manages interviewee publication permissions, and makes approved interviews available to the public. The CI pipeline should run automated checks whenever a developer submits a change (for example, on a pull request or push).

## Repository contents
- `Task1_Validation_Criteria.md` – measurable quality criteria and expected results.
- `Task2_Automated_Validation_Checks.md` – automated checks, sample actual results, and pass/fail status.
- `Task3_Continuous_Validation_Evidence.md` – evidence to retain for every pipeline execution.

## Proposed CI validation sequence
1. Check out the submitted commit and record its Git commit SHA.
2. Install dependencies and run static code checks (linting and type checks).
3. Run unit and integration tests for permissions, privacy, and interview metadata.
4. Run reliability/regression tests.
5. Run performance tests against a defined test dataset and load profile.
6. Generate machine-readable test reports and a human-readable validation summary.
7. Archive reports, logs, performance results, and commit/pipeline metadata.
8. Mark the pipeline successful only when all mandatory quality gates pass.

## Important note about Task 2 results
No application source code, test environment, or executable CI pipeline was supplied with the scenario. Therefore, the **Actual result** and **Pass/Fail** columns in Task 2 contain clearly labelled illustrative sample results. They are not claims that the archive was actually executed or tested. Replace them with real CI output when the application and pipeline are available.

## Quality gate policy
- A failed permission or privacy test blocks the build.
- A failed required-field validation test blocks the build.
- Performance must meet the stated response-time threshold under the stated test load.
- Reliability/regression tests must meet their pass threshold.
- Static analysis must report zero critical errors; maintainability coverage must meet the defined minimum.
- All reports must be retained against the exact commit and pipeline run.

## Scope
The criteria below are proposed acceptance thresholds for this assignment. They should be reviewed with the archive's product owner and technical team before being treated as production service-level objectives.
