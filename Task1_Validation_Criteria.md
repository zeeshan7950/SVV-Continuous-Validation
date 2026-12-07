# Task 1: Define Software Quality Validation Criteria

The following criteria convert the scenario's quality problems into measurable checks. Each criterion has a clear measurement and expected result.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | **Publication permission enforcement:** Attempt to publish interviews with permission status `Not Granted`, `Pending`, and `Revoked`. Measure the number of unauthorized publication attempts that are blocked. | 100% of interviews without currently granted permission are blocked from publication. Only an interview with valid, current permission can be published. |
| Security | **Private interview confidentiality:** Search the public archive using the title, interviewee name, and keywords of private interviews. Measure whether any private interview record or restricted metadata is returned. | 0 private interviews or restricted metadata are visible in public search results. Public search returns only records marked public and approved. |
| Functional correctness | **Required interview information:** Submit interview records with each required field missing or blank (for example, title, interviewee, recording reference, interview date, and permission status). Measure rejected incomplete submissions. | 100% of records missing one or more required fields are rejected with a clear field-level error. Complete valid records are accepted. |
| Performance | **Public search response time:** Search a test archive containing 10,000 interview records with 50 concurrent users. Measure p95 response time over at least 100 search requests. | The 95th-percentile search response time is no more than 2 seconds, and search results remain correct. |
| Reliability | **Repeated archive operations:** Execute 1,000 mixed operations (view, search, save metadata, and publish an authorized interview) in the test environment. Measure successful operations and unexpected errors. | At least 99.5% of operations complete successfully, with no data corruption and no unauthorized publication. |
| Maintainability | **Automated code quality gate:** Run the project's linter, static analysis, and automated test coverage tool. Measure critical/high-severity static-analysis findings and line/branch coverage. | Zero critical static-analysis errors and at least 80% line coverage for the archive's core permission, search, and metadata modules. |
| Usability | **Interview metadata form feedback:** Submit an empty or invalid form and measure whether each invalid field is identified with an understandable message. | Every invalid required field is clearly identified; error messages explain how to correct the issue; valid data can be submitted without unnecessary steps. |

## Assumptions
- The archive has a defined set of required metadata fields. The examples above should be confirmed against the actual data model.
- Permission status is stored and checked by the server, not trusted solely from the browser.
- The performance dataset and concurrency level are fixed for repeatable CI performance tests.
- Thresholds are proposed targets for this assignment, not measured characteristics of an existing deployment.
