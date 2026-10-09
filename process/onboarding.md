# Onboarding for people

What a person joining a project must learn to work in this process. In agentic development, people mostly write briefs and review evidence, not code. Both are skills, and both are taught here.

## 1. First week

| Day | Do | Read |
|---|---|---|
| 1 | Get access; clone with hooks installed; open the dev container | [../00-principles.md](../00-principles.md), the project `README.md` and `AGENTS.md` |
| 2 | Read the specification index and one module end to end | [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §1 to §6 |
| 3 | Shadow a brief being written and checked | [work-items-and-briefs.md](work-items-and-briefs.md) |
| 4 | Shadow a human review of a verified PR | [review-and-verification.md](review-and-verification.md) |
| 5 | Write one brief and review one PR, with a mentor checking both | The project's last 3 verifier reports |

## 2. Writing a brief

- Start from the goal a verifier can check. If you cannot write the done checklist, the task is not ready.
- Name inputs by ID. Opening the spec and pasting paragraphs into the brief is the most common mistake.
- Keep allowed paths tight. A session given `src/**` will change things you did not intend.
- Say what is out of scope, especially the tempting neighbour task.
- Run the brief check ([work-items-and-briefs.md](work-items-and-briefs.md) §2.1) yourself before asking for review.

## 3. Reviewing evidence

Read in the order of [review-and-verification.md](review-and-verification.md) §2. What to look for:

| In | Warning signs |
|---|---|
| Acceptance tests | Assertions that only check "no error"; values copied from the implementation; missing failure cases from the requirement |
| Verifier report | Zero findings on a large diff; findings without `path:line`; checks claimed but no command output |
| Diff | Changes outside the brief; new dependencies; deleted or loosened tests; configuration edits; broad error swallowing |
| Hand-off | "Documents updated: none" on a behaviour change; vague "not done" items |

When in doubt, read more of the diff. Approving is a statement that you are accountable for the change ([ai-usage-policy.md](ai-usage-policy.md) §5).

## 4. Before signing anything

A person may sign a gate or approve critical changes after:

- Reviewing at least 5 PRs with a mentor, and
- Writing at least 3 briefs that passed the brief check without major gaps.

The engineering lead records who has completed this.
