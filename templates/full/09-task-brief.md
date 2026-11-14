# WS<n>-<nnn>: <short title>

> Full task brief. Fill every field. Body 400 words or fewer. Rules: [work-items-and-briefs.md](../../process/work-items-and-briefs.md), [agent-operating-rules.md](../../process/agent-operating-rules.md).

| Field | Value |
|---|---|
| Task ID | `WS<n>-<nnn>` |
| Role | analyst / architect / test author / implementer / verifier / security / performance / docs / release |
| Branch | `<branch prefix>/WS<n>-<nnn>-<slug>` (prefixes: [roles-and-raci.md](../../process/roles-and-raci.md) §2) |
| Repository and allowed paths | <repository: paths> |
| Commit authority | none / commit to branch / commit and open PR / open PR, merge agent merges after human approval |
| Critical change | yes (CA-…) / no (if yes: controls of [review-and-verification.md](../../process/review-and-verification.md) §2.2) |
| Model family constraint | <e.g. verifier must not be the author's family> |
| Time box | <agent-days> |
| Token budget | <tokens or cost; default from agent-config.yaml> |
| Agent configuration | `agent-config.yaml` version <x> |
| Depends on | <task IDs, or None> |
| Owner first | <decision or action needed before start, or None> |

## Goal

<The observable result when done, in one or two sentences.>

## Inputs (read only these)

- Requirements: FR-…, NFR-… (look up by ID)
- Decisions and ADRs: DEC-…, ADR-…
- Contracts: <name and version>
- Standards: <RFC / ISO sections to implement from>
- Existing code to read: <paths>

## Documents to update

<Requirements, ADRs, runbooks, user docs this task makes untrue; or "none" and why.>

## Out of scope

<What not to do. Discovered work goes in the hand-off as a follow-up.>

## Done checklist

- [ ] Acceptance tests from the test-author task <ID> pass, including holdouts if critical
- [ ] Repository checks pass: <command>
- [ ] No regression of performance budget <ID>, if any
- [ ] Threat-model delta recorded, or "none"
- [ ] Documents listed above updated; generated files regenerated
- [ ] Provenance recorded
- [ ] Hand-off note written ([template](14-hand-off-note.md))

## Brief check (before Ready; [work-items-and-briefs.md](../../process/work-items-and-briefs.md) §2.1)

- [ ] B1 to B10 checked by: <session or name>, YYYY-MM-DD
- [ ] Critical change: brief approved by a human other than the author
