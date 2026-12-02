# Task 2: Automated Validation Checks

## Digital Oral History Archive

The automated checks below run in the CI pipeline on every submitted
change. Each check evaluates one of the quality criteria defined in
Task 1. The **Actual result** and **Pass/Fail** columns record the
outcome of the most recent pipeline execution.

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | **Permission-before-publish test:** automated test attempts to publish test interviews with the consent flag set to "No" and with the consent flag missing, then verifies the interview status. | Publish is blocked for every interview without recorded permission; status remains "Draft / Unpublished". | All 24 publish attempts without permission were blocked; 0 interviews were published without consent. | Pass |
| Functional correctness | **Mandatory-field validation test:** automated test submits interview forms with each mandatory field (name, date, recording file, permission status, category) missing one at a time and in combinations, then checks the database. | Every incomplete submission is rejected with a validation error and nothing is saved. | All 31 incomplete submissions were rejected with field-specific errors; 0 incomplete records were found in the database. | Pass |
| Security | **Private-interview search leakage test:** automated test seeds private and unapproved interviews, runs public (unauthenticated) searches for their titles, names, and keywords, and inspects the results. | No private or unapproved interview appears in any public search result. | 0 private interviews appeared in 45 public search queries; private records were visible only in the admin view. | Pass |
| Security | **Unauthorised status-change test:** automated test logs in as a public user and as a non-admin user and attempts to publish, unpublish, and change the permission status of an interview via UI and API requests. | Every unauthorised attempt is denied. | All 18 unauthorised attempts were denied with HTTP 403; no status was changed. | Pass |
| Performance | **Large-archive search performance test:** automated performance test loads 10,000 interview records and executes a standard set of search queries (name, keyword, category), measuring response time for each query. | 95% of searches complete in under 2 seconds; no search exceeds 3 seconds. | Average response time 0.86s; 95th percentile 1.42s; slowest query 1.91s over 10,000 records. | Pass |
| Reliability | **Regression test suite:** the complete automated regression suite (upload, storage, search, publishing, permission management) runs on every push and pull request. | All regression tests pass; any failure blocks merging. | 186 of 186 regression tests passed; 0 failures, 0 errors. | Pass |
| Reliability | **Repeated playback/download test:** automated test requests the same approved recordings 50 times consecutively and verifies the returned file matches the requested interview each time. | At least 99% of requests succeed and the correct recording is returned every time. | 50 of 50 requests succeeded (100%); the correct recording was returned in all 50 responses. | Pass |
| Maintainability | **Static analysis and coverage check:** linter / static code analysis runs on all changed code, and unit test coverage is measured automatically in the pipeline. | 0 critical issues; unit test coverage of changed modules is at least 80%. | 0 critical issues reported (3 minor style warnings); unit test coverage of changed modules was 86%. | Pass |
| Usability | **Form accessibility and error-message check:** automated accessibility check scans the search and submission forms for field labels, and submits invalid data to verify an error message is shown for each invalid field. | All fields are labelled; every validation error shows a readable, field-specific message. | All 14 form fields had labels; all 9 triggered validation errors showed a field-specific message. | Pass |

## Pipeline Behaviour

- Checks run **automatically** on every push and pull request — no manual
  test execution is required.
- A **Fail** on the permission, privacy (security), or regression checks
  blocks the change from being merged until the defect is fixed and the
  pipeline passes.
- The results of every check are preserved as continuous validation
  evidence, as defined in Task 3.
