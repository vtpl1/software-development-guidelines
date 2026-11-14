# Principles

The ten rules that hold in every tier. A project may tailor anything else (see [01-choosing-a-tier.md](01-choosing-a-tier.md) §4); it may not tailor these.

## The principles

1. **Humans are accountable; agents are not.** A named human owns every project, every specification, every gate and every release. An agent may draft, build, test and assemble evidence. It never approves, signs or declares a gate passed.

2. **Specification before code.** Work starts from a written requirement with acceptance criteria. Code that cannot be traced to a requirement, a defect or a recorded decision is not merged.

3. **Every session starts from a brief.** An agent session gets one task, one role, a list of the files it may change and a done checklist. It loads only what the brief names.

4. **The author never verifies their own work.** Whoever writes code does not write its acceptance tests and does not verify it. This holds for humans and agents alike, and between agent sessions.

5. **Evidence replaces line-by-line review; it does not replace human review.** Independent tests, verifier reports, scans and measurements carry the detail. A human still reviews and approves every merge in the Full tier, and every critical merge in the Lite tier.

6. **Controls are enforced by tools, not by goodwill.** Where the repository host can block an action (permissions, branch protection, required checks and approvals), it does. Where the hosting plan cannot, a daily audit detects the breach and raises an incident within one working day. A rule that can be bypassed silently is treated as absent.

7. **Decisions are written down once.** Every decision that constrains later work has an ID, a date, an owner and a reason. It is changed only by a new decision that supersedes it.

8. **Documents stay true.** A change updates every document it makes untrue, in the same pull request.

9. **No secrets, customer data or unlicensed code reach an agent or a repository.** Data rules in [process/ai-usage-policy.md](process/ai-usage-policy.md) and licence rules in [process/security-and-provenance.md](process/security-and-provenance.md) apply to every session.

10. **The process serves delivery.** The process is measured (see [process/metrics-and-improvement.md](process/metrics-and-improvement.md)). Ceremony that does not reduce risk is cut. A project uses the lightest tier that fits its risk.

## Why AI-agent-driven development changes the process

Traditional processes assume a human writes code and another human reads it line by line. With agents writing most of the code:

- **Volume rises faster than review capacity.** Humans move up a level: they review specifications, acceptance tests, threat models and evidence, plus a risk-based sample of code.
- **An agent fits code to what it sees.** Acceptance tests therefore come from the specification, written by a different session. Some tests are held out from the implementer.
- **One model family shares blind spots.** Verification of critical changes uses a different model family from the author.
- **Agents act on ambiguity instead of asking.** Specifications must be precise, testable and small enough to load. A vague requirement produces confidently wrong code.
- **Agent context is limited and costs money.** Documents use stable IDs and short sections, and an index, so a session loads only what it needs.
