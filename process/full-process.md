# Full process

The exhaustive lifecycle for a Full project (see [../01-choosing-a-tier.md](../01-choosing-a-tier.md)). It defines phases, gates, artefacts and who signs what. Topic documents in this folder hold the detail; this document links to them and does not repeat them.

## 1. Summary

```
P0 Inception ─G0─► P1 Specification ─G1─► P2 Architecture & design ─G2─► P3 Planning
                                                                              │
     ┌────────────────────────────────────────────────────────────────────────┘
     ▼
P4 Build increments (repeat) ─G3 per increment─► P5 System verification ─G4─► P6 Release ─► P7 Operate & learn ─G5─►
     ▲                                                                                                    │
     └────────────────────────────── feedback: defects, change requests, new decisions ───────────────────┘
```

- Phases P0 to P3 happen once per product and again, in smaller form, for each major release.
- Phase P4 is iterative. Each increment is 1 to 2 weeks of agent work, and the specification for an increment can be refined just in time (§3 P4).
- A gate is a human signature on evidence. An agent may assemble the evidence pack. It may not declare a gate passed.
- Two humans sign every gate: the owner and one independent approver named in §2.

## 2. Gate signatories

| Gate | Name | Owner signs | Independent approver signs |
|---|---|---|---|
| G0 | Inception approved | Product owner | Sponsor |
| G1 | Specification baseline | Product owner | Engineering lead or QA lead |
| G2 | Architecture and design baseline | Architect (human) | Security lead |
| G3 | Increment done | Engineering lead | QA lead (or delegate) |
| G4 | Release readiness | Release manager | Product owner and security lead |
| G5 | Post-release review | Product owner | Engineering lead |

Roles are defined in [roles-and-raci.md](roles-and-raci.md). One person may hold several roles, but never both signatures of the same gate.

## 3. Phases

### P0 Inception

**Purpose:** decide whether to build, and the outline of what.

| Activity | Output |
|---|---|
| State the problem, users, market and outcome | [Vision and scope](../templates/full/01-vision-and-scope.md) |
| Identify stakeholders, constraints, regulations, budget | Same document, §Constraints |
| List the top risks and the riskiest assumptions | Risk register (in the vision, or separate) |
| Plan spikes for the riskiest assumptions | Spike briefs |
| Choose the tier and record it | Project `README.md` |

**G0 criteria:** the vision states measurable success criteria; scope and non-scope are explicit; top 10 risks have owners; budget and timeline are approved.

### P1 Specification

**Purpose:** say precisely what the product does and how well, before design.

| Activity | Output |
|---|---|
| Personas and key scenarios | Vision §Users, or a personas document |
| Functional requirements per module | [Requirements](../templates/full/02-requirements-module.md), one file per module |
| Non-functional requirements with measurements | [NFR catalogue](../templates/full/03-nfr-catalogue.md) |
| Acceptance criteria for MVP requirements | Gherkin features and acceptance tables |
| Open questions and decisions | Decision log and open-question register |
| Glossary | One file; each term defined once |

How to write all of these: [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md).

Agents may draft requirements from interviews, research and existing systems. Rebuilding an existing system follows [re-engineering.md](re-engineering.md). A human reviews each one against [../specification/requirement-checklist.md](../specification/requirement-checklist.md).

**G1 criteria:** every MVP requirement passes the checklist; every MVP requirement has acceptance criteria or a dated plan for them; no open question blocks an MVP requirement without an owner and a due date; the spec is tagged `spec-vX.Y`.

### P2 Architecture and design

**Purpose:** decide how it is built and where the boundaries are.

| Activity | Output |
|---|---|
| System context, containers, components, deployment | Architecture overview (C4 levels 1 to 3) |
| Significant decisions | [ADRs](../templates/full/04-adr.md) |
| Interfaces between components and to the outside | Machine-readable contracts (OpenAPI, Protobuf, JSON Schema), versioned |
| Data model, retention, migration | Data model document |
| Threats and controls | [Threat model](../templates/full/06-threat-model.md) |
| Test approach | [Test strategy and plan](../templates/full/07-test-plan.md) |
| Repository layout, CI, coding standards per language | ADRs, and a project coding profile pinning the organisation [coding guidelines](coding-standards.md) |
| Agent set-up | `AGENTS.md` and pinned `agent-config.yaml` per repository, dev container, golden-task set ([agent-configuration.md](agent-configuration.md)) |

Design work done by an agent architect session ends in a [design note](../templates/full/05-design-note.md) or an ADR in `Proposed` state. Only a human accepts an ADR.

**G2 criteria:** agent configuration pinned and its golden-task baseline recorded; every MVP requirement maps to a component; contracts for every cross-team interface are at version 0.x and pass lint; the threat model covers every trust boundary and each high threat has a control; the test strategy names the owner of each test level; ADRs for language, storage, deployment and security are accepted.

### P3 Planning

**Purpose:** turn the design into work agents can pick up.

| Activity | Output |
|---|---|
| Split the work into workstreams (`WS1`, `WS2`, …) by component or capability | Build plan |
| Break each workstream into tasks sized by [work-items-and-briefs.md](work-items-and-briefs.md) §1 | Task briefs, see [work-items-and-briefs.md](work-items-and-briefs.md) |
| Order the tasks by dependency; contract and test tasks first | Dependency list in the build plan |
| Plan increments and the MVP cut line | Release plan with dates and what is cut if late |
| Plan human review capacity | Reviewer hours per week per increment |

**Human review capacity is the bottleneck.** Plan the number of parallel agent sessions from it, not from compute. Rule of thumb: one reviewer hour per 1 to 2 agent-days of implementation, and at most 3 open implementer PRs per reviewer ([work-items-and-briefs.md](work-items-and-briefs.md) §5).

No gate. The engineering lead approves the build plan.

### P4 Build increments

**Purpose:** deliver working, verified slices.

Each increment:

1. **Refine just in time.** Before the increment starts, the test author writes acceptance criteria for its requirements if missing (Definition of Ready, [testing-and-quality-gates.md](testing-and-quality-gates.md) §5).
2. **Contract first.** Interface changes are merged and versioned before the code that uses them.
3. **Per task, in this order:**
   1. Architect session (only if the task needs design): design note or ADR.
   2. Test author session: acceptance, contract and property tests from the spec; holdout tests for critical changes.
   3. Implementer session: code and unit tests until the visible tests pass.
   4. Verifier session (different from the author; different model family for critical changes, [review-and-verification.md](review-and-verification.md) §2.1): runs all tests, including the holdouts, reviews the diff, checks the brief and the documents, reports.
   5. Specialist sessions where the brief says so: security, performance, docs.
   6. Human review and merge, see [review-and-verification.md](review-and-verification.md).
4. **Increment review.** A demo of the working software against the increment's requirements; update the plan.

**G3 criteria (per increment):** every task in the increment meets the Definition of Done; the increment's requirements show passing acceptance tests in the traceability matrix; no open critical or high defect; the performance budget is not regressed; the threat model delta is recorded.

### P5 System verification

**Purpose:** prove the integrated system meets the spec in a production-like environment.

| Activity | Output |
|---|---|
| End-to-end and system tests on the integrated build | Test report |
| NFR measurement: performance, capacity, reliability, soak | NFR evidence per acceptance table |
| Security testing: SAST, DAST, dependency audit; external penetration test for a major release | Security report |
| Accessibility, privacy, compliance checks where in scope | Compliance evidence |
| Upgrade, migration, backup, restore and rollback rehearsal | Rehearsal record |
| User acceptance test with real users or their proxy | UAT sign-off |

**G4 criteria:** see [source-control-and-release.md](source-control-and-release.md) §5 and the [release checklist](../templates/full/10-release-checklist.md).

### P6 Release

Follow [source-control-and-release.md](source-control-and-release.md). Staged rollout, monitored, with a tested rollback.

### P7 Operate and learn

| Activity | Output |
|---|---|
| Monitoring, alerting, on-call | [Runbooks](../templates/full/11-runbook.md) |
| Incidents | Incident record and [blameless review](../templates/full/15-incident-review.md) within 5 working days for severity 1 and 2 |
| Defects and change requests | Issues linked to requirement IDs; a change request updates the spec first |
| Process metrics | [metrics-and-improvement.md](metrics-and-improvement.md) |

**G5 criteria (30 to 60 days after release):** success criteria from the vision are measured; incidents are reviewed; lessons are turned into actions with owners; the process is adjusted if needed.

## 4. Artefact list

| # | Artefact | Phase | Owner | Template |
|---|---|---|---|---|
| A1 | Vision and scope, with risks | P0 | Product owner | [01](../templates/full/01-vision-and-scope.md) |
| A2 | Functional requirements, per module | P1 | Product owner | [02](../templates/full/02-requirements-module.md) |
| A3 | NFR catalogue | P1 | Product owner with architect | [03](../templates/full/03-nfr-catalogue.md) |
| A4 | Decision log and open questions | P1 onward | Product owner | [08](../templates/full/08-decision-log.md) |
| A5 | Glossary | P1 | Product owner | [16](../templates/full/16-glossary.md) |
| A6 | Architecture overview | P2 | Architect | [05](../templates/full/05-design-note.md) |
| A7 | ADRs | P2 onward | Architect | [04](../templates/full/04-adr.md) |
| A8 | Contracts | P2 onward | Architect | Repository with lint and breaking-change checks |
| A9 | Threat model | P2 onward | Security lead | [06](../templates/full/06-threat-model.md) |
| A10 | Test strategy and plan | P2 | QA lead | [07](../templates/full/07-test-plan.md) |
| A11 | Project coding profile | P2 | Engineering lead | [coding-standards.md](coding-standards.md) §3; rules in [coding-guidelines](https://github.com/vtpl1/coding-guidelines) |
| A12 | Build plan and task briefs | P3 onward | Engineering lead | [09](../templates/full/09-task-brief.md) |
| A13 | Traceability matrix | P4 onward, generated | QA lead | [12](../templates/full/12-traceability-matrix.md) |
| A14 | Verification reports, hand-off notes | P4 | Sessions | [13](../templates/full/13-verification-report.md), [14](../templates/full/14-hand-off-note.md) |
| A15 | Release notes, SBOM, release checklist | P6 | Release manager | [10](../templates/full/10-release-checklist.md) |
| A16 | Runbooks | P5 to P7 | Operations lead | [11](../templates/full/11-runbook.md) |
| A17 | Provenance ledger | P4 onward | Engineering lead | [security-and-provenance.md](security-and-provenance.md) §5 |
| A18 | `AGENTS.md` per repository | P2 | Engineering lead | [AGENTS.md](../templates/full/AGENTS.md) |
| A19 | Agent configuration and golden-task set | P2 onward | Engineering lead | [agent-config.yaml](../templates/full/agent-config.yaml), [agent-configuration.md](agent-configuration.md) |
| A20 | Incident reviews | P7 | Operations lead | [15](../templates/full/15-incident-review.md) |
| A21 | Spike reports, change requests | P0 onward | Owner of each | [17](../templates/full/17-spike-report.md), [18](../templates/full/18-change-request.md) |

## 5. Keeping Full from becoming heavy

The Full tier is exhaustive, not bloated. Watch for these signs and act on them:

| Sign | Action |
|---|---|
| Documentation commits outnumber code and test commits 2 to 1 for a month after G2 | Freeze new documents; review which ones anyone reads |
| A requirement row is over 60 words | Split it; move the rationale to a decision |
| Briefs take longer to write than the agent takes to finish | Merge small tasks; use a brief checklist instead of prose |
| A rule exists only as text and no tool checks it | Automate it or delete it |
| The same decision is restated in several documents | Keep it in one place; link to its ID elsewhere |
