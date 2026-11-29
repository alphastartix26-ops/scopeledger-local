# Reading Trivy evidence: fixed versions and missing results

A small review exercise for authorized defensive work. These are upstream integration-test fixtures, not fresh scans, live vulnerability intelligence, customer results or a security assessment.

## What was checked on November 29, 2026

The original Local Review 0.9.2 **evaluation candidate dated November 27** was tested without modification using three public Trivy integration-test fixtures. Each local fixture's Git blob hash matched the upstream value below.

| Upstream fixture | Git blob SHA | What the review did |
| --- | --- | --- |
| [CocoaPods JSON](https://github.com/aquasecurity/trivy/blob/main/integration/testdata/cocoapods.json.golden) | `7a570cbac1fa5872db414a18261c6e6a9bca9dbf` | One MEDIUM dependency observation; CVSS 5.3 from ghsa, installed/fixed versions and package identifier retained; still awaiting human review |
| [Dockerfile JSON](https://github.com/aquasecurity/trivy/blob/main/integration/testdata/dockerfile.json.golden) | `6cfd9d95a47935afbc68408dea588e67f587680a` | One HIGH configuration observation; 26 successful checks were not counted as findings |
| [Skipped Alpine JSON](https://github.com/aquasecurity/trivy/blob/main/integration/testdata/alpine-39-skip.json.golden) | `c110e4318dd9823dba7dccdf019ef2870ba85254` | Missing Results array rejected; previously imported evidence unchanged |

A fixed version listed by a vulnerability database is not evidence that a particular deployment has been patched. Likewise an omitted results field is not a completed scan with zero findings. Scope and coverage remain separate from the number of reported observations.

## Exercise

1. Obtain the reports from the upstream project. Verify the exact revision or compare its Git blob hash with the table; a later upstream revision can differ.
2. Keep test evidence separate from real assets. Record source identity, tool/version if established, observation date and authorized scope. These fixtures use a development-version label; do not infer a particular installed Trivy release.
3. Review the dependency and configuration observations separately. Do not close an observation solely because a fixed version is named. Reject incomplete evidence rather than rewriting it as an empty successful scan.
4. Report aggregates and limitations to decision-makers. Keep raw reports controlled. A hash is a byte fingerprint, not source authentication or a coverage guarantee.

## Validation boundary

Eight local Node checks (including three exact fixture hashes) and six nonsecure Chromium UI checks passed on the November 27 evaluation candidate: actual file selection, source digest display, rejection without evidence mutation, two active cases, aggregate report download and no observed network request or page error. The candidate's HTML SHA-256 was `634db74b53c88c4c45b8cd6984592fe966b2cbf96ab431ee6c1bf266d3cc7865`.

These checks did **not** run Trivy, validate its current database or all report formats, exercise the separately distributed commercial ZIP, verify Windows browser backup/recovery or establish security certification. No upstream report bytes or commercial software are redistributed here.

See [evidence-led risk review checklist](RISK_REVIEW_CHECKLIST.md) and [project overview](../README.md) for the currently advertised product scope and its separate validation limits.
