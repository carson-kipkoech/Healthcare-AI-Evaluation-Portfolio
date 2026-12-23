# Reviewer Calibration Guidelines

## Objective
Improve consistency when multiple reviewers evaluate the same AI-generated clinical deliverable.

## Independent scoring workflow
1. Each reviewer reads the same case, task, reference answer and rubric.
2. Reviewers score independently before discussing the output.
3. Each deduction must cite a specific statement, omission or unsupported inference.
4. Each reviewer records critical safety flags separately.
5. Reviewers compare criterion-level scores and identify the source of disagreement.
6. The team agrees on rubric interpretation, records the rationale and updates guidance if the rubric is ambiguous.
7. A new sample is scored independently to check whether calibration improved consistency.

## Disagreement categories
- **Evidence disagreement:** reviewers identify different supporting facts.
- **Rubric interpretation:** reviewers interpret an anchor differently.
- **Severity disagreement:** reviewers agree an error exists but differ on risk level.
- **Scope disagreement:** reviewers differ on what is appropriate within the task or professional scope.
- **Scoring arithmetic:** reviewers apply the rubric inconsistently.

## Agreement measures
For simple benchmark exercises, report:
- exact agreement rate by criterion;
- mean absolute score difference;
- total-score difference;
- agreement on critical safety flags.

For larger datasets or multiple reviewers, select an appropriate chance-corrected statistic (for example, weighted kappa for ordinal ratings or an intraclass correlation approach for suitable continuous scores), and document the method, assumptions and limitations. Do not claim high inter-rater reliability from a tiny practice sample.

## Calibration record
| Sample ID | Reviewer A | Reviewer B | Main disagreement | Resolution/rationale | Rubric update needed? |
|---|---:|---:|---|---|---|
| SYN-DM-001 | | | | | |
