# Re-engineering an existing system

How to rebuild code that already exists, works and has consumers, so that it meets these guidelines. Readers: owners planning a rewrite, and agent sessions working on one. It adds to [full-process.md](full-process.md) and [lite-process.md](lite-process.md); it does not replace them.

## 1. Summary

Specify from the old system, prove the tests on the old system, then build the new system against the proven tests.

- The old code is the **source** of the specification and the **oracle** that confirms the acceptance tests. It is never the implementer's input.
- A test that passes on the old system is **confirmed**. A test that fails on it reveals either a wrong requirement or an old defect, and the owner decides which.
- The new system is accepted when every confirmed test passes on it, and the **oracle diff** (§7.2) and **surface diff** (§7.3) are clean.

## 2. When this applies

| Situation | Use |
|---|---|
| Existing code with no specification, thin tests or no decision trail, rebuilt to meet these guidelines | This document |
| Existing code adopted as is, with specification and tests added around it | §5 and §6 only; no rebuild |
| A refactor inside one task, behaviour unchanged | A normal task |
| An experiment on whether a rewrite is worth it | A spike ([../01-choosing-a-tier.md](../01-choosing-a-tier.md) §2) |

The tier is chosen as for new work. Consumers of the existing system count towards the triggers (F5).

## 3. Decisions at inception

The owner records each as a decision (`DEC-nnn`) before P1 starts.

| # | Decision | Options | Default |
|---|---|---|---|
| RE-1 | Consumer-visible surface | Preserve; or allow a breaking change with a MAJOR version and migration note | Preserve |
| RE-2 | Scope | Which repositories and components are rebuilt; which consumers are named | — |
| RE-3 | Clean room | Implementers never read the old code; or the old code is a read-only input named in briefs | Clean room |
| RE-4 | Delivery | In place, task by task on `main`; a rewrite branch swapped at the end; or new repositories | Rewrite branch |
| RE-5 | Old code during the rewrite | Frozen except hotfixes; or still changing | Frozen except hotfixes |
| RE-6 | Baseline | The tag or commit of each old repository that acts as the oracle | The latest release |

## 4. Phase changes

| Phase | Change for a re-engineering project | Output |
|---|---|---|
| P0 | Decisions RE-1 to RE-6; list of consumers; old system's known defects | Vision, decision log |
| P1 | Reverse specification (§5) | Requirements, NFRs, surface inventory |
| P1b (new) | Oracle confirmation (§6) | Confirmed acceptance suite |
| P2 | Recovered architecture: decisions already embodied in the old system are written as ADRs and accepted or replaced | ADRs, threat model |
| P3 | Workstreams ordered by dependency, lowest layer first | Build plan |
| P4 | Clean-room build with oracle diff and surface diff (§7) | Increments |
| P5, P6 | Cut-over (§8) | Release |

## 5. Reverse specification

1. An analyst session per module reads the old code, its documentation, its check scripts and its open defects, as named in the brief.
2. Every requirement row sets **Source** to `legacy:<repository>@<baseline>:<path>:<line>`. A requirement with no such source and no other source is not written.
3. Behaviour that looks like a defect is not written as a requirement. It becomes an open question (`OQ-nnn`) for the owner.
4. Rules the old system enforces by script, CI job or comment become NFRs (`NFR-MAINT`, `NFR-PORT`, `NFR-COMP`) or ADRs, never only prose.
5. The **surface inventory** lists everything a consumer can see: public headers or modules, exported symbols and targets, element, endpoint and property names, file and wire formats, configuration keys. A script generates it from the baseline; it is never hand-edited. It is the contract baseline (layer L6 of [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §2).
6. Review follows [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §10, steps 3 to 5.

## 6. Oracle confirmation (P1b)

A test author session writes acceptance tests from the requirements and the surface inventory only, as for new work ([roles-and-raci.md](roles-and-raci.md) §4). CI then runs them against the baseline.

| Result on the baseline | Meaning | Action |
|---|---|---|
| Pass | The test and the requirement describe the old system | Mark the test `confirmed` |
| Fail, requirement right | Old defect | Owner records a decision: the new system keeps the old behaviour for compatibility, or fixes it. Mark the test `legacy-defect (DEC-nnn)` |
| Fail, requirement wrong | Specification error | Back to the analyst; the test is rewritten after the requirement |
| Cannot run on the baseline | No seam in the old code | Mark the test `unconfirmed`; owner accepts the risk by decision or adds a seam to the baseline by hotfix |

Rules:

- The tests must not be changed to pass on the baseline without a changed requirement.
- A share of confirmed tests becomes the holdout set and the seed of the golden-task set ([agent-configuration.md](agent-configuration.md) §3).
- **G1 adds:** every MVP requirement has a `confirmed` test, or a `legacy-defect` or `unconfirmed` mark with its decision.

## 7. Building

### 7.1 Clean room

Where RE-3 is clean room:

- Implementer and verifier briefs must not list old code as an input. The rewrite branch or repository starts with no old source files.
- Only analyst sessions read the old code. A gotcha an implementer needs must be in a requirement, an ADR or a design note.
- Reading is not enforced by a tool; the verifier checks that the diff does not copy old code, and the provenance ledger records the inputs each session loaded.

### 7.2 Oracle diff

A required CI job builds the baseline and the candidate, runs the confirmed suite on both, and fails when a test result differs, except where a decision lists the test as `legacy-defect`.

### 7.3 Surface diff

Where RE-1 is preserve, a required CI job regenerates the surface inventory from the candidate and fails on any difference from the baseline, including binary interface changes where the language has a binary interface. A difference is accepted only by a change request ([source-control-and-release.md](source-control-and-release.md) §7).

### 7.4 Order

Rebuild the lowest layer first. A component is rebuilt only after every component it depends on is rebuilt or its contract is frozen.

## 8. Cut-over

The candidate replaces the old system when:

- [ ] Every confirmed test passes on the candidate, and the oracle diff and surface diff are clean.
- [ ] Every named consumer builds and passes its own tests against the candidate.
- [ ] The old system's final state is tagged `legacy-final`, and the previous release stays installable as the rollback.
- [ ] Every hotfix made to the old system during the rewrite has a requirement and a confirmed test in the new specification.

The release follows [source-control-and-release.md](source-control-and-release.md) §5. Where RE-1 is preserve, the release is a MINOR or PATCH version.

## 9. Hotfixes during the rewrite

Where RE-5 is frozen:

1. The defect gets a requirement change and a test first, written by a test author.
2. The fix lands on the old system as a normal hotfix ([source-control-and-release.md](source-control-and-release.md) §6).
3. The test is confirmed on the new baseline, and the baseline (RE-6) moves to the hotfix tag by decision.

## 10. Lite form

A Lite project keeps §5 rules 2 and 3, §6 and §7.2, with requirements in the one-pager. The surface diff is a should.
