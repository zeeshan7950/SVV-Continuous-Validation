# Task 2: Develop Automated Validation Checks

The checks below map directly to the criteria in Task 1. They are intended to run automatically in the CI pipeline after each submitted code change.

| Quality attribute | Automated validation check | Expected result | Actual result (illustrative sample only) | Pass/Fail (sample only) |
|---|---|---|---|---|
| Functional correctness – publication permission | Integration test creates interviews with `Not Granted`, `Pending`, `Granted`, and `Revoked` permission states and calls the publish API for each. | Publish is rejected for Not Granted, Pending, and Revoked; publish succeeds only for currently Granted permission. Unauthorized publication count = 0. | 3 unauthorized attempts blocked; 1 authorized publication succeeded. | PASS |
| Security – private search visibility | Security/integration test creates private and public interviews, then searches the public endpoint by title, interviewee, and keyword. Assert that private IDs and restricted fields never appear. | 0 private records and 0 restricted metadata fields appear in public search responses. | Public search returned 5 public records and 0 private records in the sample dataset. | PASS |
| Functional correctness – required metadata | Parameterized API test submits a record with each required field omitted or blank, followed by one complete valid record. | Every incomplete record is rejected with a field-level validation error; the complete record is accepted. | 5 incomplete submissions rejected; 1 complete submission accepted. | PASS |
| Performance – search response time | Load test seeds 10,000 records, runs at 50 concurrent users, and records at least 100 search response times. Assert p95 <= 2 seconds. | p95 search response time is <= 2 seconds and results are correct. | Sample p95 = 1.6 seconds under the stated test load. | PASS |
| Reliability – repeated operations | Automated reliability test runs 1,000 mixed view, search, metadata-save, and authorized-publish operations. Count successful operations, unexpected errors, and data-integrity failures. | Success rate is >= 99.5%; no data corruption or unauthorized publication occurs. | 998/1,000 operations succeeded (99.8%); 2 transient failures; no data corruption or unauthorized publication observed. | PASS |
| Maintainability – static analysis and coverage | CI runs linter, static analyzer, and coverage tool for core modules. Parse reports for critical findings and line coverage. | 0 critical static-analysis errors and >= 80% line coverage for core modules. | 0 critical errors; measured core-module line coverage = 84%. | PASS |
| Usability – form validation feedback | UI automation submits an empty/invalid metadata form and checks that each invalid field has a visible, understandable error message. | Every invalid required field is identified and a corrective message is displayed. | All 5 required fields displayed validation messages in the sample run. | PASS |

## CI execution behavior
1. Run fast checks (linting, static analysis, and unit tests) first.
2. Run API/integration tests for permission enforcement, privacy filtering, and metadata validation.
3. Run UI validation and reliability tests.
4. Run the performance test against the fixed 10,000-record dataset and 50-user profile.
5. Fail the pipeline if any mandatory expected result is not met.
6. Publish the test report and preserve the evidence listed in Task 3.

## Result interpretation
- **PASS:** The measured result satisfies the criterion and its threshold.
- **FAIL:** The measured result violates the criterion or threshold. The pipeline should be marked failed for mandatory quality gates.
- **NOT RUN / PENDING:** Use this status if a test could not execute. Do not report it as PASS.

> **Important:** The Actual result and Pass/Fail values above are illustrative sample data to show the required table format. They were not produced by running this archive's code. Replace them with real automated test output before submitting a claim that validation has been performed.
