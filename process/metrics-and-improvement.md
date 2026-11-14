# Metrics and process improvement

Measure the process so it gets lighter where it can and stricter where it must.

## 1. Delivery metrics (DORA)

| Metric | Measured from |
|---|---|
| Deployment frequency | Release tags or deploy log |
| Lead time for change | First commit on a task branch to production |
| Task flow time, by stage | Brief Ready to merged, split into waiting for claim, implementing, CI, verifying, rework, waiting for review and review; from branch, PR and CI events, by the task-status tool |
| Change failure rate | Releases followed by a hotfix, rollback or S1/S2 incident |
| Time to restore | Incident start to service restored |

## 2. AI-development metrics

| Metric | Why it matters | Healthy signal |
|---|---|---|
| Verifier find rate (findings per PR) | Too low may mean a weak verifier; too high means weak briefs or specs | Stable, not zero |
| Rework rate (implementer rounds per task) | Spec and brief quality | 2 or fewer on average |
| Escaped defects per release, by test level that should have caught them | Test strategy gaps | Falling |
| Holdout failure rate | Code fitted to visible tests | Low and falling |
| Human review time per PR | Review capacity, the real bottleneck | Within plan |
| PR age at merge | Flow | Under 3 working days |
| Documentation to code commit ratio after G2 | Process overhead | Under 1 to 1 |
| Brief to task effort ratio | Brief overhead | Brief writing well under task time |
| Requirements changed after their code merged | Spec stability | Low, and each with a change request |
| Tokens or cost per merged task, by role | Spend predictability | Stable; within the brief budget |
| Actual time over time box | Estimation quality | Between 0.8 and 1.2 |
| Tasks stopped by the rework limit, by cause | Brief, spec or configuration quality | Falling |
| Golden-task pass rate per configuration version | Configuration quality ([agent-configuration.md](agent-configuration.md) §3) | Not falling |

## 3. Lite metrics

Track five: lead time, task flow time by stage, change failure rate, verifier findings per PR, and rework rounds per task. The retrospective works first on the slowest stage.

## 4. Turning findings into rules

Defects that recur are a process failure, not bad luck. Every verifier finding, human review comment that requires a change, and escaped defect is tagged:

| Tag | Values |
|---|---|
| Category | correctness, missing test, spec mismatch, security, performance, concurrency, error handling, observability, documentation, style, scope (outside allowed paths) |
| Rule ID | the coding-guidelines or process rule it breaks (`GO-PRE-3`, `PRC-12`), or `none` |
| Cause | brief, specification, configuration, implementation |

**The rule of three.** When the same category and cause appear 3 times in a project within 30 days (or the same rule ID 3 times anywhere), the engineering lead opens a task, done within one increment, to prevent it at the earliest possible point, in this order of preference:

1. A lint rule, CI check or hook that fails automatically.
2. A rule in the coding guidelines, by PR to that repository.
3. A line in the repository's `AGENTS.md` or the brief template.
4. A golden task that reproduces it ([agent-configuration.md](agent-configuration.md) §3).

The task names the findings that triggered it. The next retrospective checks that the category has stopped recurring.

## 5. Retrospectives

| Tier | When | Length |
|---|---|---|
| Lite | Monthly, or every 20 merged PRs | 30 minutes, owner and reviewer |
| Full | End of each increment, and at G5 | 60 minutes, all human roles |

Agenda: what the metrics say; rule-of-three tasks opened and whether they worked; one thing to stop, one to start, one to keep; actions with owners and dates.

## 6. Changing the process

- A project changes its own process by tailoring ([../01-choosing-a-tier.md](../01-choosing-a-tier.md) §4).
- A change for the whole organisation is a PR to this folder, approved by the process owner, with the evidence (metric, incident, retrospective) behind it.
- Review these guidelines every 6 months.
