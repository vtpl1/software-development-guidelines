# Testing and quality gates

Test levels, who writes each, and the Definitions of Ready and Done.

## 1. Test levels

| Level | Purpose | Written by | Lite | Full |
|---|---|---|---|---|
| Unit | Behaviour of one function or type | Implementer | Must | Must |
| Acceptance | Each acceptance criterion of a requirement | Test author (Lite: the verifier) | Must | Must |
| Contract | Each side of an interface matches the contract | Test author | Should, if there is an API | Must |
| Integration | Components work together with real dependencies (database, queue) | Test author | Should | Must |
| End-to-end | User journeys through the deployed system | Test author | May | Must for MVP journeys |
| Property and fuzz | Parsers, protocols, state machines, anything taking untrusted input | Test author | May | Must for untrusted input |
| Holdout | Hidden acceptance tests the implementer never sees | Test author, held by QA lead | — | Must for critical changes |
| Non-functional | Performance, load, soak, reliability, security, accessibility | Test author, performance or security role | Top 3 to 5 NFRs | Every NFR with an acceptance table |
| Mutation | Tests actually catch changed behaviour | CI | — | Should for critical changes |

## 2. Why tests come from the spec

An agent that writes code and its tests from the same understanding encodes the same misunderstanding twice. Writing acceptance tests from the requirement, in a separate session, catches the gap between what was asked and what was built. Holdout tests catch code fitted to visible tests.

## 3. Acceptance criteria formats

- **Behaviour** (user flows, functional requirements): Gherkin (`Given`, `When`, `Then`) in `.feature` files or equivalent test names, tagged with the requirement ID.
- **Quality** (NFRs): an acceptance table: condition, expected result, measurement method, environment.

Details and examples: [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §6.

## 4. Coverage and quality floors (Full defaults; tailor per project)

| Measure | Floor |
|---|---|
| Line coverage, new code | 80 % |
| Line coverage, code in critical areas | 90 %, plus mutation score 70 % |
| Requirements in scope with a passing acceptance test | 100 % at G4 |
| Flaky tests | Quarantined within 1 day; fixed or deleted within 10 days |
| Static analysis, high or critical findings | 0 open at merge |
| Performance budget | No regression beyond the stated tolerance |

Coverage is a floor, not a goal. A test that runs a line without checking its result does not count; the verifier flags it.

## 5. Definition of Ready (a task may be claimed)

- [ ] The brief is complete and merged.
- [ ] Every requirement named has acceptance criteria.
- [ ] Contracts it uses are at a tagged version.
- [ ] Dependencies are merged.
- [ ] Open questions blocking it are answered.
- [ ] Acceptance tests exist (Full: written by a test author first; Lite: may be written by the verifier during verification).

## 6. Definition of Done

### 6.1 Task and pull request

- [ ] Brief's done checklist ticked.
- [ ] CI green: build, unit, acceptance, contract, lint, static analysis, secret scan, dependency and licence scan.
- [ ] Holdout tests pass (Full, critical change).
- [ ] Verifier report: pass, or findings closed.
- [ ] Human approval per [review-and-verification.md](review-and-verification.md) §3.
- [ ] Documents made untrue are updated.
- [ ] Provenance recorded (Full).
- [ ] Hand-off note written.

### 6.2 Requirement

- [ ] All its acceptance criteria pass in CI.
- [ ] It appears in the traceability matrix with its tests (Full).
- [ ] User and operator documentation updated if behaviour is visible.
- [ ] Telemetry and logging for the feature are in place (Full).

### 6.3 Release

See [source-control-and-release.md](source-control-and-release.md) §5.

## 7. Gates mapped to evidence (Full)

| Gate | Evidence the gate reads |
|---|---|
| G1 | Requirement checklist results, acceptance-criteria coverage of MVP |
| G2 | Contract lint, threat model, test strategy, ADR list |
| G3 | Traceability matrix for the increment, defect list, performance trend |
| G4 | System, NFR, security and UAT reports; rehearsal records; release checklist |
| G5 | Success metrics, incident reviews |

## 8. Defects

| Severity | Meaning | Fix by |
|---|---|---|
| S1 critical | Data loss, security breach, safety impact, system down | Immediately; blocks release |
| S2 high | Major function broken, no workaround | Before release |
| S3 medium | Function impaired, workaround exists | Planned |
| S4 low | Cosmetic | Backlog |

Every defect fix adds a test that failed before the fix. An escaped defect (found after release) gets a one-line note on which test level should have caught it.
