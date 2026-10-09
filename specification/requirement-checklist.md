# Requirement and specification checklist

Used by the product owner to review each requirement, by the verifier and test author to reject unclear ones, and at gate G1. Rules behind each item: [spec-writing-guide.md](spec-writing-guide.md).

## 1. Each requirement

| # | Check | Fail example |
|---|---|---|
| 1 | Has a unique, never-reused ID | Two rows `FR-ALRM-003` |
| 2 | States one behaviour or quality | "must record and notify" |
| 3 | Uses an EARS pattern and *must*, *should* or *may* | "The system will be able to …" |
| 4 | Names the actor and trigger | "Alarms are sent" (by what, when?) |
| 5 | Says what, not how, unless a sourced constraint | "uses Redis to cache" |
| 6 | Every quantity has a number, a unit and, if it varies, a percentile and condition | "fast", "within 2 s" with no load |
| 7 | No word from the vague-word list (guide §4.2) | "appropriate", "etc." |
| 8 | Failure behaviour is covered, here or by a linked requirement | No answer for "what if the camera is offline?" |
| 9 | Self-contained; references by ID, not position | "as above" |
| 10 | 60 words or fewer | 400-word cell |
| 11 | Has a source | No persona, customer, regulation or decision |
| 12 | Has a priority and a phase | Unmarked; built too early |
| 13 | Has acceptance criteria, or a pending OQ with a date | "Acceptance: tested manually" |
| 14 | Feasible within known constraints, or flagged with a spike | Needs a capability nobody has checked |
| 15 | Does not contradict another requirement or decision | Two retention periods for the same data |
| 16 | Every estimated number is marked `(proposed, OQ-nnn)` | Invented "200 sessions per node" with no source |

## 2. The whole specification (G1)

- [ ] Vision states measurable success criteria.
- [ ] Scope and out-of-scope are explicit.
- [ ] Every persona's key scenarios are covered by requirements.
- [ ] Every NFR category in guide §5.1 is either covered or marked "not applicable" with a reason.
- [ ] Security and privacy requirements trace to the threat model and data classification.
- [ ] Every MVP requirement has acceptance criteria or a dated plan for them.
- [ ] No open question blocks an MVP requirement without an owner and due date.
- [ ] Glossary covers every domain term; no term has two meanings.
- [ ] Index is generated and current; every ID resolves.
- [ ] An adversarial review (guide §10 step 4) was run and its findings closed.
- [ ] The spec is tagged `spec-vX.Y`.

## 3. Acceptance criteria

- [ ] At least one scenario for the happy path and one per failure behaviour.
- [ ] Concrete values, not "some" or "valid".
- [ ] One `When` per scenario.
- [ ] Tagged with the requirement ID.
- [ ] Observable outcomes only.
- [ ] NFR tables state condition, expected result and measurement method.
