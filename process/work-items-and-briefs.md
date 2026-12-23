# Work items and task briefs

How work is broken down, described for agents, claimed and handed off.

## 1. Hierarchy

| Level | ID | Size | Written by | Lite | Full |
|---|---|---|---|---|---|
| Requirement | `R-01` (Lite), `FR-<AREA>-nnn` (Full) | One testable behaviour or quality | Product owner | Yes | Yes |
| Workstream | `WS<n>` | One component or capability | Engineering lead | No | Yes |
| Task | `T-nnn` (Lite), `WS<n>-<nnn>` (Full) | 0.5 to 1 agent-day; up to 3 with the reason in the brief | Engineering lead or owner | Yes | Yes |
| Spike | `SP-<n>` | 10 working days or fewer, throwaway | Anyone, owner approves | Yes | Yes |
| Defect | Issue number | — | Anyone | Yes | Yes |

A task covers one role. "Implement and test X" is two tasks: test author and implementer.

## 2. The brief

The brief is the only instruction a session needs besides `AGENTS.md`. Templates: [Lite](../templates/lite/task-brief.md), [Full](../templates/full/09-task-brief.md).

A good brief:

- States the **goal** as an observable result.
- Names the **inputs** by ID: requirements, decisions, contracts, standards sections. Not whole documents.
- Lists **allowed paths**. Everything else is read-only.
- Grants **commit authority**: none, commit to the branch, open a PR, or open a PR and let the merge agent merge it after human approval ([source-control-and-release.md](source-control-and-release.md) §2.3).
- Lists **documents to update**.
- Says what is **out of scope**.
- Ends with a **done checklist** a verifier can tick.
- Fits in 400 words, excluding the header table.

A bad brief says "improve", "clean up" or "make it work"; names no requirement; or lets a session change anything.

An agent session may draft briefs from requirement IDs. The human named as brief author owns each one, and the brief check (§2.1) applies unchanged. All briefs of one increment or release may go to Ready in one PR.

### 2.1 Brief check (before Ready)

The brief is the agent's only input, so most rework starts in a bad brief. Every brief is checked before it moves to Ready:

| # | Check |
|---|---|
| B1 | The goal is observable and testable |
| B2 | Every input is named by ID or section, not as a whole document |
| B3 | The load budget is met ([../specification/document-size-limits.md](../specification/document-size-limits.md) §2.3) |
| B4 | Allowed paths are listed and do not overlap a running task |
| B5 | Every requirement named has acceptance criteria |
| B6 | The done checklist can be ticked by a verifier without asking the author |
| B7 | Critical areas touched are marked with CA-IDs |
| B8 | Time box and token budget are set |
| B9 | Documents to update are listed, or "none" with a reason |
| B10 | Out of scope is stated |

| Tier | Who checks |
|---|---|
| Lite | The owner, using the checklist in the template |
| Full | A fresh agent session runs the checklist and reports gaps; the engineering lead approves. A human other than the author approves briefs for critical changes |

## 3. Task states

```
Draft ──► Ready ──► Claimed ──► In review ──► Verified ──► Merged
                       │             │
                       └──► Blocked ◄┘          Withdrawn (any time, with reason)
```

| State | Means | Recorded as |
|---|---|---|
| Draft | Brief being written | Brief file on a branch |
| Ready | Definition of Ready met ([testing-and-quality-gates.md](testing-and-quality-gates.md) §5), dependencies merged | Brief merged to `main` |
| Claimed | A session is working on it | Task branch exists |
| In review | PR open | PR |
| Verified | Verifier passed | Verifier report on the PR |
| Merged | A human merged, or the merge agent after human approval ([source-control-and-release.md](source-control-and-release.md) §2.3) | PR merged |
| Blocked | Waiting on the owner | Escalation note on the PR or issue |

Derive status from branches and PRs with a script where possible. Do not keep a separate hand-edited status board: it drifts.

## 4. Claiming

- One task, one claim. A claim is the creation of the task branch; if the branch exists, the task is taken.
- A claimed task with no commit for 2 working days returns to Ready, and the branch is closed with a note.

## 5. Parallel sessions

- Tasks running at the same time must have non-overlapping allowed paths, or one depends on the other.
- Shared files (indexes, registers, lockfiles) are generated, or have a merge driver, or are changed only by a dedicated task.
- Limit parallel implementer sessions to what reviewers can review: **at most 3 open implementer PRs per human reviewer** at any time (Full; Lite: 2 per owner). New claims wait until review catches up.

## 6. Rework limit

- An implementer gets **at most 3 rounds** of verifier findings on one task (configured in `agent-config.yaml`).
- After the third failed verification, the task stops. It goes back to the brief author, who rewrites the brief, splits the task, or fixes the specification. The PR is closed or parked with a note naming the cause: brief, specification, configuration or task size.
- An implementer and verifier who disagree on the same point twice escalate at once ([agent-operating-rules.md](agent-operating-rules.md) §8), whatever the round count.
- Rework rounds and causes feed the metrics ([metrics-and-improvement.md](metrics-and-improvement.md) §2).

## 7. Time and token budgets

- Every brief sets a time box and a token (or cost) budget. Defaults come from `agent-config.yaml`; the brief overrides them when needed.
- A session that reaches either budget stops and hands off what it has ([agent-operating-rules.md](agent-operating-rules.md) §8).
- Actual time, tokens and rework rounds are recorded per task (in the provenance ledger or the task-status tool). Compare them with the budget monthly, and use the ratio to set future time boxes.

## 8. Hand-off

Every session ends with a hand-off note (Lite: the PR description) of 200 words or fewer:

1. What changed, with requirement IDs.
2. What was not done, and why.
3. Tests run and their results (observed, not expected).
4. Documents updated, or "none" and why.
5. Follow-up tasks needed.
