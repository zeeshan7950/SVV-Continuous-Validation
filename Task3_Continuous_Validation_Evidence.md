# Task 3: Generate Continuous Validation Evidence

Every CI execution should generate and preserve the following evidence. Evidence must be linked to the exact source commit and pipeline run so that results can be reproduced and audited.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total tests executed, number passed, number failed, number skipped/not run, test names, duration, and test framework report (for example, JUnit XML). |
| Quality check outcomes | Each quality attribute/check name, its acceptance threshold, measured value, status (satisfied/not satisfied), and timestamp. |
| Failed validation conditions | Failed test/check name, expected result, actual result, error message, relevant log excerpt, severity, and a link or identifier for the detailed report. Avoid including interviewee private data or credentials in logs. |
| Software version | Git commit SHA, branch name, pull request number (if applicable), and build/version identifier. |
| Pipeline execution status | Pipeline run ID, trigger type (push or pull request), start/end time, duration, and final status (successful, failed, or cancelled). |
| Validation report | Overall summary of quality criteria, pass/fail counts, failed quality gates, performance measurements, coverage/static-analysis summary, and final recommendation (pipeline accepted or blocked). |

## Evidence storage and traceability
- Store reports as CI pipeline artifacts and retain them according to the organization's retention policy.
- Use a unique artifact bundle for every pipeline run.
- Include the commit SHA and pipeline run ID in the report metadata and artifact names.
- Preserve raw test reports (such as JUnit XML), application/test logs, performance output, static-analysis output, and a concise Markdown or HTML summary.
- Ensure logs do not expose private interview content, personal data, access tokens, or other secrets.
- Keep failed-run evidence as well as successful-run evidence so developers can investigate regressions.

## Example validation summary (illustrative format)

| Field | Example value |
|---|---|
| Repository | `SVV-Continuous-Validation-Oral-History` |
| Git commit identifier | `a1b2c3d4...` *(placeholder; replace with actual SHA)* |
| Pipeline run ID | `CI-2026-001` *(example only)* |
| Tests passed | 7 |
| Tests failed | 0 |
| Tests skipped | 0 |
| Quality gates | 7 satisfied, 0 not satisfied |
| Pipeline status | Successful *(illustrative only)* |
| Report | `validation-report.html` |

The example values above are placeholders for demonstrating the evidence format. A real pipeline must populate them from the actual execution rather than using fixed values.
