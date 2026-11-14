# Choosing a tier

Every project runs **Lite** or **Full**. The owner picks the tier at kickoff and records it in the project's `README.md`. The process owner confirms it.

## 1. Use Full if any of these is true

| # | Trigger |
|---|---|
| F1 | Failure can harm people, property or safety, or the product is sold as security or safety equipment |
| F2 | The product stores or processes personal data, customer video or audio, payment data or credentials |
| F3 | A regulation, certification or contract requires audited development (for example ISO 27001, SOC 2, IEC 62443, medical, automotive, government) |
| F4 | The product is sold to customers or supported under an SLA |
| F5 | It exposes an API, contract or SDK consumed by another team or by customers |
| F6 | More than one team, or more than three repositories, contribute |
| F7 | Expected life is over 12 months, or effort is over 6 person-months (agent effort counted in reviewer time) |
| F8 | It ships firmware, an updater, crypto, licensing or access control |

## 2. Use Lite otherwise

Typical Lite projects: internal tools, scripts, dashboards, proofs of concept, one-team services with no external consumer, documentation sites, and time-boxed spikes.

A **spike** (a time-boxed experiment of 10 working days or fewer, never shipped) needs only a question, a time box and a written result. Its code is thrown away or rebuilt under the project's tier.

## 3. Escalation

A Lite project moves to Full when a Full trigger becomes true. The owner then:

1. Records the change of tier as a decision.
2. Writes the missing Full artefacts listed in [process/full-process.md](process/full-process.md) §4, starting with the vision, the requirements and the threat model.
3. Passes gate G1 (specification baseline) before the next release.

A project never moves from Full to Lite while it has customers.

## 4. Tailoring

A project may tailor a tier. Tailoring:

- **Must** be written in the project's `README.md` under "Process tailoring", one line per change, with its reason and the approver.
- **Must** be approved by the process owner.
- **Must not** remove anything in [00-principles.md](00-principles.md).

Common tailoring:

| Tailoring | When it is reasonable |
|---|---|
| Lite project adds a threat model | Lite project with internet exposure |
| Full project skips the hardware or field gate | Pure cloud software |
| Full project merges design notes into ADRs | Fewer than 20 decisions expected |
| Full project uses attested local CI ([process/source-control-and-release.md](process/source-control-and-release.md) §3.1) for non-critical changes | The hosted CI queue is the slowest stage in task flow time ([process/metrics-and-improvement.md](process/metrics-and-improvement.md) §1) |
| Full project with one human | Allowed only with the solo-owner controls in [process/review-and-verification.md](process/review-and-verification.md) §5, and an end date for the exception |

## 5. What each tier costs

| Item | Lite | Full |
|---|---|---|
| Documents at start | One project one-pager | Vision and scope, requirements, NFRs, architecture, ADRs, threat model, test strategy, plan |
| Agent roles in each task | Implementer and verifier (the test author may be the verifier) | Architect, test author, implementer, verifier, plus security, performance, release and docs where needed |
| Human approval of a merge | Critical changes only (see Lite §6) | Every merge to `main` |
| Gates | 3 checkpoints | 6 gates, G0 to G5 |
| Traceability | Task to requirement | Requirement to test to release, as a matrix |
| Typical human time (proposed; replace with measured figures after two projects per tier, [process/metrics-and-improvement.md](process/metrics-and-improvement.md)) | 10 to 15 % of elapsed time | 25 to 40 % of elapsed time |
