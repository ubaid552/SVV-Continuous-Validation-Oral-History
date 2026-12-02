# Task 1: Software Quality Validation Criteria

## Digital Oral History Archive

At least five measurable software quality criteria are defined below.
Each criterion is measurable (it has a concrete threshold that can be
checked automatically), is linked to a known quality problem of the
archive, and states the expected result when the software works correctly.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | Every interview can only be published when a recorded permission (consent) flag is present for that interviewee. The check is run on 100% of publish attempts in the test suite. | 100% of publish attempts without recorded permission are blocked; 0 interviews are published without consent. |
| Functional correctness | Submitting an interview with any mandatory field missing (interviewee name, interview date, recording file, permission status, or category) is validated before saving. All incomplete combinations are tested. | 100% of incomplete submissions are rejected with a clear validation error, and no incomplete record is stored. |
| Security | Public search and public listing queries are checked against private / unapproved interviews. A test data set containing private interviews is searched using public access (no login). | 0 private or unapproved interviews appear in public search results or public listings; private records are returned only to authorised administrators. |
| Security | Role-based access is verified: only administrators can change an interview's permission / publication status. Automated tests attempt the action as a public user and as a non-admin user. | 100% of unauthorised attempts to publish, unpublish, or change permission status are denied (HTTP 403 / access-denied). |
| Performance | Public search is executed over a data set of 10,000 interviews using typical search terms (name, keyword, category). Response time is measured in the CI performance test. | 95% of search requests complete in under 2 seconds, and no single search request takes longer than 3 seconds. |
| Reliability | The full regression test suite for existing features (upload, store, search, publish, permission management) is run on every change submitted to the repository. | 100% of regression tests pass; a change that breaks any existing feature fails the pipeline and cannot be merged. |
| Reliability | Interview playback and download are tested repeatedly (50 consecutive requests for the same approved recordings) to check the system behaves consistently under repeated use. | At least 99% of requests succeed (HTTP 200) with no corrupted or wrong recording returned (0 wrong-file responses). |
| Maintainability | Every code change is analysed with a static code quality check (linting / code analysis) in the CI pipeline, and unit test code coverage is measured. | 0 critical code-quality issues are reported, and unit test code coverage is at least 80% for the modules changed. |
| Usability | The public search and interview submission forms are checked with automated accessibility / usability checks (labels on all form fields, error messages shown next to the field that failed). | 100% of form fields have visible labels, and 100% of validation errors display a readable message identifying the missing or invalid field. |

## Notes

- The **functional correctness** criteria directly address publishing
  without permission and accepting incomplete interview information.
- The **security** criteria directly address private interviews leaking
  into public search results.
- The **performance** criterion directly addresses slow search over a
  large archive.
- The **reliability** criteria directly address code changes introducing
  unexpected failures.
- Every criterion above is checked automatically in Task 2, and the
  evidence for each check is preserved as defined in Task 3.
