# Roles, RACI and separation of duties

Who does what, human and agent. Lite projects use the owner, reviewer, implementer and verifier only (see [lite-process.md](lite-process.md) §2).

## 1. Human roles

| Role | Accountable for | Must not |
|---|---|---|
| Sponsor | Funding, priority, G0 | — |
| Product owner | Vision, requirements, priorities, acceptance, G1, G5 | Accept their own requirements without an independent reviewer |
| Architect | Architecture, ADR acceptance, contracts, G2 | Approve the threat model alone |
| Engineering lead | Build plan, briefs, project coding profile, repository set-up, merges, G3 | Sign G3 alone |
| QA lead | Test strategy, holdout tests, traceability, test evidence | Write code under test |
| Security lead | Threat model, security controls, scans, exceptions | Grant their own licence or security exception |
| Release manager | Release process, signing, rollout, rollback, G4 | Edit the code being released |
| Operations lead | Runbooks, monitoring, incident response | — |
| Process owner | These guidelines, tier approvals, tailoring | — |

In a small organisation one person holds several roles. The constraint is: **no person signs both signatures of a gate, and no person approves their own work.**

## 2. Agent roles

A session holds exactly one role for its whole task. Branches are named `<branch prefix>/<task-id>-<slug>`, for example `impl/WS2-014-retry-policy`.

| Role | Branch prefix | Writes | Reads | Never |
|---|---|---|---|---|
| Analyst | `analyst` | Draft requirements, research notes, open questions | Interviews, sources, existing systems named in the brief | Invents figures; marks a requirement accepted |
| Architect | `arch` | Design notes, ADRs in `Proposed` state, contract drafts | Spec sections named in the brief | Accepts an ADR; writes production code |
| Test author | `test` | Acceptance, contract, property, fuzz, holdout tests | Spec and contracts only | Reads the implementation before writing the tests; writes production code |
| Implementer | `impl` | Production code, unit tests, docs it makes untrue | Brief, spec sections, contracts, visible tests | Writes acceptance or holdout tests; edits tests to make them pass; merges |
| Verifier | `verify` | Verification report | Brief, spec, diff, visible tests, CI output including holdout results | Fixes code; reads holdout source; verifies a critical change written by its own model family |
| Security | `sec` | Security review report, threat-model delta | Diff, threat model, scan results | Edits scanner configuration or allowlists |
| Performance | `perf` | Benchmarks, profile reports | Code, budgets | Changes the budget to pass |
| Docs | `docs` | User and operator documentation | Spec, code, release notes | Invents IDs or behaviour |
| Merge agent | — | Merge commits | PR approvals, attestation, verifier report | Writes, verifies or approves code; merges without the checks of [source-control-and-release.md](source-control-and-release.md) §2.3 |
| Release | `rel` | Release notes, changelog, release candidate build | Merged history, checklist | Signs a release; edits code |

## 3. RACI for key activities (Full)

R = does the work, A = accountable (one per row), C = consulted, I = informed.

| Activity | Product owner | Architect | Eng. lead | QA lead | Security lead | Release mgr | Agent session |
|---|---|---|---|---|---|---|---|
| Vision and scope | A | C | C | I | C | I | R (draft) |
| Requirements and NFRs | A | C | C | C | C | I | R (draft) |
| Acceptance criteria | C | I | I | A | I | — | R (test author) |
| Architecture and ADRs | C | A | C | I | C | I | R (architect draft) |
| Contracts | I | A | C | C | C | I | R |
| Threat model | I | C | C | I | A | I | R (security draft) |
| Build plan and briefs | C | C | A | C | I | I | R (draft) |
| Implementation | — | I | A | I | I | — | R (implementer) |
| Holdout tests | — | — | I | A | — | — | R (test author) |
| Verification | — | I | A | C | C | — | R (verifier) |
| Merge to `main` | I | C (contracts) | A | C | C (critical) | — | R (merge agent, after human approval) |
| Release | C | I | C | C | C | A | R (release) |
| Incident response | I | C | C | I | C | I | — |

## 4. Separation of duties

1. The author of a change never verifies it.
2. Tests come from the specification, never from the implementation. Whoever wrote a test does not write the code it tests.
3. Holdout tests live in a repository only the test author and the QA lead can read, and run only in CI. CI reports pass or fail by test ID to the PR, never the source. Neither the implementer nor the verifier reads them.
4. Critical changes ([review-and-verification.md](review-and-verification.md) §2.1) get the controls of §2.2 there: a different-family verifier, holdouts (Full) and a human approver who did not write the brief.
5. A human signs gates. An agent assembles evidence but never declares a gate passed.
6. Configuration that enforces a rule (CI, branch protection, scanner allowlists, licence policy) is changed only by a named human, in a PR approved by a second human.
