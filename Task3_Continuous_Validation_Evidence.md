# Task 3: Continuous Validation Evidence

## Digital Oral History Archive

The evidence below is generated and preserved on **every** CI pipeline
execution, so that any software version can later be audited: what was
checked, what passed or failed, and which exact code was validated.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total number of tests executed; number of tests passed; number of tests failed; number of tests skipped; name of each failed test; execution time of the test run. |
| Quality check outcomes | Quality criteria satisfied or not satisfied (per criterion from Task 1); list of failed validation conditions; details of unsuccessful validation checks — check name, expected result, actual result, and error / failure message; performance measurements (average and maximum search response time); static analysis result and code coverage percentage. |
| Software version | Git commit identifier (full commit SHA) of the code that was validated; branch name; commit author; commit timestamp; repository tag / release version where applicable. |
| Pipeline execution status | Pipeline run / build number; overall status — successful or failed; date and start/end time of execution; duration of the run; pipeline stage where a failure occurred (if failed); trigger of the run (push, pull request, or manual). |
| Validation report | Overall validation summary — total checks run, checks passed, checks failed, and final verdict (pass / fail); summary per quality attribute (functional correctness, reliability, performance, security, maintainability, usability); link or reference to the full test results and quality check outcomes for that run; name of the pipeline and the environment in which validation was executed. |
| Test execution logs | Console / log output of the pipeline run, including the output of each automated validation check, preserved as a downloadable pipeline artifact. |
| Failed-test evidence | For each failed check: the failing test name, the input / test data used, the expected vs. actual result, and any screenshot, log extract, or stack trace captured at the failure, so the defect can be reproduced. |
| Evidence retention record | Location where the evidence is stored (pipeline artifacts / evidence archive); retention period for the run's evidence; unique run identifier linking the validation report, test results, logs, and the Git commit that was validated. |

## Why This Evidence Matters

- **Traceability:** the Git commit identifier links every validation
  result to the exact software version that produced it.
- **Accountability:** the validation report shows, for every change,
  whether the permission, privacy, completeness, performance, and
  regression criteria were satisfied before the change was accepted.
- **Auditability:** preserved test results, quality check outcomes, and
  logs allow the organisation to prove later that no version was released
  without passing continuous validation — in particular, that no version
  was released with a failing permission or private-interview check.
- **Improvement:** comparing validation reports across runs shows trends
  (for example, search response time or recurring failures) so quality
  problems are caught before they reach the public archive.
