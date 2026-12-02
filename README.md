# SVV — Continuous Validation: Digital Oral History Archive

Continuous Validation Evidence in CI Pipelines — Lab Task 10

## Scenario

A Digital Oral History Archive preserves recorded interviews of retired
professionals, historians, and community members. Administrators store
interview recordings, manage publication permissions, and make approved
interviews available to the public.

The system has shown recurring quality problems:

- Interviews can sometimes be published without the interviewee's permission.
- Private interviews may appear in public search results.
- The system sometimes accepts incomplete interview information.
- Searching a large number of interviews takes too much time.
- Some code changes introduce unexpected software failures.

This repository defines how software quality is validated **continuously**:
every time a developer submits a change, automated quality checks run in a
CI pipeline and the pipeline preserves evidence of the results.

## Role

**Software Quality Validation Engineer** — responsible for identifying
measurable software quality criteria, designing automated validation checks,
and defining what validation evidence is preserved on every pipeline run.

## Repository Structure

```
SVV-Continuous-Validation-Oral-History/
│
├── README.md
├── Task1_Validation_Criteria.md
├── Task2_Automated_Validation_Checks.md
└── Task3_Continuous_Validation_Evidence.md
```

| File | Contents |
|---|---|
| `Task1_Validation_Criteria.md` | Measurable software quality validation criteria (Task 1) |
| `Task2_Automated_Validation_Checks.md` | Automated validation checks for those criteria, with expected vs. actual results and Pass/Fail (Task 2) |
| `Task3_Continuous_Validation_Evidence.md` | Evidence generated and preserved on every CI pipeline execution (Task 3) |

## How Continuous Validation Works

1. A developer pushes a change / opens a pull request.
2. The CI pipeline triggers automatically.
3. Automated validation checks (Task 2) run against the criteria in Task 1:
   functional correctness, reliability, performance, security,
   maintainability, and usability.
4. A change that fails any critical check (permission, privacy, or
   regression) is blocked from merging.
5. Evidence for the run (Task 3) — test results, quality check outcomes,
   software version (Git commit ID), pipeline status, and the validation
   report — is stored as a pipeline artifact for audit and traceability.

## Summary of Validation Goals

| # | Quality Problem | Validation Goal |
|---|---|---|
| 1 | Publishing without permission | 100% of published interviews have recorded consent |
| 2 | Private interviews in public search | 0 private interviews exposed in public search results |
| 3 | Incomplete interview information accepted | 100% of incomplete submissions rejected with validation errors |
| 4 | Slow search over many interviews | Search responds in under 2 seconds over 10,000 interviews |
| 5 | Code changes break existing features | 100% of regression tests pass before a change is merged |
