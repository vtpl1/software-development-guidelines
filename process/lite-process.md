# Lite process

The whole process for a Lite project (see [../01-choosing-a-tier.md](../01-choosing-a-tier.md)) in one document. Read with [../00-principles.md](../00-principles.md) and [agent-operating-rules.md](agent-operating-rules.md).

## 1. Summary

```
Kickoff ──► One-pager approved ──► Build loop (brief → implement → verify → merge) ──► Release check ──► Run
   C1                                     repeat per task                                  C3
                                   C2 = every merge
```

- **One document** holds the specification: the [project one-pager](../templates/lite/project-one-pager.md).
- **Two agent roles** per task: an implementer and a separate verifier.
- **One human**, the owner, may run the project. A second human reviews critical changes (§6).
- **Three checkpoints**: C1 kickoff, C2 merge, C3 release.

## 2. Roles

| Role | Who | Does |
|---|---|---|
| Owner | One named human | Writes or approves the one-pager, writes briefs, approves critical merges, signs C1 and C3 |
| Reviewer | A second human, named in the one-pager | Approves critical merges (§6); may be from another team |
| Implementer | Agent session | Writes code and unit tests from a brief |
| Verifier | Agent session, not the implementer | Writes acceptance tests from the one-pager, runs them, reviews the diff, reports |

## 3. Checkpoint C1: kickoff

The owner writes the [project one-pager](../templates/lite/project-one-pager.md) with:

1. The problem, the users and the outcome, in five lines or fewer.
2. In scope and out of scope.
3. Requirements, numbered `R-01`, `R-02`, …, each with at least one acceptance criterion. See [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §8 for the Lite form.
4. At most five quality requirements with numbers (for example "page loads in under 2 s at p95").
5. Risks, open questions and decisions.
6. Repository, language and deployment target.

C1 passes when the owner and the reviewer have read the one-pager and agree it is buildable. Record the date in the one-pager.

Set up the repository before the first task:

- Agent access through forks and the daily audit ([source-control-and-release.md](source-control-and-release.md) §2.2, §3.2).
- The CI script ([source-control-and-release.md](source-control-and-release.md) §3) runs build, unit tests, lint, a secret scan and a dependency scan.
- Lint and format use the baseline configurations of the pinned [coding guidelines](coding-standards.md) release.
- The repository baseline ([source-control-and-release.md](source-control-and-release.md) §2.1), from the [Lite templates](../templates/lite/); `agent-config.yaml` may omit the evaluation section.
- The required checks of [enforcement-map.md](enforcement-map.md) §3: attribution, allowed paths, test weakening.

## 4. Build loop (one task)

1. **Brief.** The owner writes a [Lite task brief](../templates/lite/task-brief.md): goal, requirements covered, files allowed, done checklist. Task size: [work-items-and-briefs.md](work-items-and-briefs.md) §1.
2. **Implement.** An implementer session works on a branch `impl/<task-id>-<slug>`, writes code and unit tests, runs CI locally, opens a PR. It never merges.
3. **Verify.** A different session (a fresh context; another model family for critical changes) reads the brief and the requirements, not the implementer's notes. It writes or extends acceptance tests, runs everything and reviews the diff. It reports a verdict: pass, or a list of findings, most severe first.
4. **Fix.** Findings go back to an implementer session. The verifier does not fix code. After 3 failed rounds the task stops and the owner rewrites or splits the brief ([work-items-and-briefs.md](work-items-and-briefs.md) §6).
5. **Merge (C2).** The owner reads the PR summary, the verifier report, **the acceptance tests the verifier wrote** (do they test the one-pager's criteria with real assertions?) and the diff of any critical area (§6). This check of the tests is what stops the verifier from marking its own work. When CI is green and the verifier passes, the owner merges, or approves and the merge agent merges ([source-control-and-release.md](source-control-and-release.md) §2.3).

## 5. Checkpoint C2: Definition of Done for a merge

- [ ] The PR links its brief and the requirement IDs it covers.
- [ ] CI is green: build, tests, lint, secret scan, dependency scan.
- [ ] Acceptance tests written by the verifier pass, and the owner has read them against the one-pager's criteria.
- [ ] The verifier report says pass, or each finding is closed.
- [ ] Documents made untrue by the change (README, one-pager, runbook) are updated.
- [ ] No secret, personal data or unlicensed code is added.
- [ ] Critical change (§6): a second human approved.

## 6. Critical changes need a second human

A change is critical if it touches a critical area in [review-and-verification.md](review-and-verification.md) §2.1 (authentication, secrets, personal data, deletion, infrastructure, CI, public API and the others listed there). The reviewer approves the PR in the repository host after reading the diff of the critical part; the Lite controls of §2.2 there apply.

## 7. Checkpoint C3: release

- [ ] All requirements in scope for the release have passing acceptance tests.
- [ ] The version is tagged (`vMAJOR.MINOR.PATCH`) and release notes list the changes.
- [ ] A rollback step is written down and has been tried once.
- [ ] Someone is named to watch the first 24 hours of production use.
- [ ] The owner signs the release in the release notes.

## 8. Run and learn

- Log defects as issues linked to the requirement they break.
- A production incident gets a five-line note: what happened, impact, cause, fix, prevention.
- Every month, or every 20 merged PRs, the owner spends 30 minutes on [metrics-and-improvement.md](metrics-and-improvement.md) §3 (Lite metrics).

## 9. What Lite deliberately leaves out

No separate architecture document, ADR folder, traceability matrix, threat model, test plan or phase gates. Write a decision as a line in the one-pager's decision table. If you need more than 15 decisions or more than 40 requirements, the project has probably outgrown Lite: check [../01-choosing-a-tier.md](../01-choosing-a-tier.md) §1.
