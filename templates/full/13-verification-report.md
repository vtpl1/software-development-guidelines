# Verification report: <task ID>, PR #<n>

> Posted as a PR comment by the verifier session. 250 words or fewer; line-level detail goes in PR review comments. Document names here refer to software-development-guidelines at the tag `agent-config.yaml` pins.

**Verdict:** Pass / Pass with minor findings / Fail

| Item | Value |
|---|---|
| Brief | |
| Head commit verified | <full 40-character SHA> |
| Verification round | 1 / 2 / 3 (limit: work-items-and-briefs.md §6) |
| Different-family verification (critical change) | yes / no / not required (families recorded in the ledger only) |
| Requirements checked | FR-…, NFR-… |

## Review packet

| Requirement | Acceptance tests | Critical areas touched | Suggested sample |
|---|---|---|---|
| <ID> | <test names> | <path: CA-ID, or none> | <path> |

## Checks run

| Check | Command | Result (observed) |
|---|---|---|
| All tests | | |
| Holdouts | Build machine run | |
| Lint and static analysis (pinned coding-guidelines configs) | | |
| Scans | | |

## Findings, most severe first

| # | Severity | `path:line` | Defect | Required fix | Category | Rule ID | Cause |
|---|---|---|---|---|---|---|---|
| 1 | High | | | | | | |

Category, rule ID and cause tags: metrics-and-improvement.md §4.

## Coverage of the brief

- [ ] Every done-checklist item verified
- [ ] Every acceptance criterion has a test that actually asserts it
- [ ] No test weakened, skipped or deleted without reason
- [ ] Documents made untrue are updated
- [ ] No change outside allowed paths
