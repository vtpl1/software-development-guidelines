# Software Development Guidelines

How this organisation builds software when AI agent sessions write most of the code and humans own the decisions, the specifications and the gates.

| Item | Value |
|---|---|
| Version | 3.1.1 (2026-12-23), draft for review. Changes: [CHANGELOG.md](CHANGELOG.md) |
| Owner | Head of Engineering (process owner) |
| Applies to | Every software project, product and internal tool |
| Companion repositories | [vtpl1/coding-guidelines](https://github.com/vtpl1/coding-guidelines) (how code is written), [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools) (checks that enforce these rules) |

## Start here

1. Read [00-principles.md](00-principles.md): the ten rules every tier keeps.
2. Pick a tier with [01-choosing-a-tier.md](01-choosing-a-tier.md): **Lite** or **Full**.
3. Follow that tier's process:
   - Lite: [process/lite-process.md](process/lite-process.md), one document.
   - Full: [process/full-process.md](process/full-process.md) and the topic documents it links.
4. Write the specification with [specification/spec-writing-guide.md](specification/spec-writing-guide.md).
5. Pin the agent configuration with [process/agent-configuration.md](process/agent-configuration.md) and wire the checks in [process/enforcement-map.md](process/enforcement-map.md) §3.
6. Copy templates from [templates/lite/](templates/lite/) or [templates/full/](templates/full/).

## Document map

| Path | Purpose | Tier |
|---|---|---|
| [00-principles.md](00-principles.md) | Non-negotiable principles | Both |
| [01-choosing-a-tier.md](01-choosing-a-tier.md) | Tier selection, escalation and tailoring | Both |
| [process/lite-process.md](process/lite-process.md) | The whole Lite process | Lite |
| [process/full-process.md](process/full-process.md) | Lifecycle phases, gates, artefacts | Full |
| [process/agent-configuration.md](process/agent-configuration.md) | Pinned agent configuration, golden-task evaluation, reproducible environments | Both |
| [process/enforcement-map.md](process/enforcement-map.md) | Process rule IDs (`PRC-`) and what enforces each; shared tooling plan | Both |
| [process/onboarding.md](process/onboarding.md) | First week; writing briefs; reviewing evidence; who may sign | Both |
| [process/re-engineering.md](process/re-engineering.md) | Rebuilding an existing system: reverse specification, oracle confirmation, clean room, cut-over | Both |
| [process/roles-and-raci.md](process/roles-and-raci.md) | Human and agent roles, RACI, separation of duties | Both (Lite uses a subset) |
| [process/agent-operating-rules.md](process/agent-operating-rules.md) | Rules every AI agent session follows | Both |
| [process/work-items-and-briefs.md](process/work-items-and-briefs.md) | Work breakdown, task briefs, claim, hand-off | Both |
| [process/review-and-verification.md](process/review-and-verification.md) | Human review, agent verification, merge rules | Both |
| [process/testing-and-quality-gates.md](process/testing-and-quality-gates.md) | Test levels, ownership, gates, Definition of Ready and Done | Both |
| [process/source-control-and-release.md](process/source-control-and-release.md) | Branching, CI, versioning, release, hotfix | Both |
| [process/coding-standards.md](process/coding-standards.md) | How projects adopt the organisation coding guidelines | Both |
| [process/security-and-provenance.md](process/security-and-provenance.md) | Secure SDLC, secrets, dependencies, licences, AI provenance | Both |
| [process/ai-usage-policy.md](process/ai-usage-policy.md) | Approved tools, data rules, model diversity, attribution | Both |
| [process/metrics-and-improvement.md](process/metrics-and-improvement.md) | Process metrics, retrospectives, process change | Both |
| [specification/spec-writing-guide.md](specification/spec-writing-guide.md) | How to draft specifications and requirements | Both |
| [specification/requirement-checklist.md](specification/requirement-checklist.md) | Review checklist for a requirement and a spec | Both |
| [specification/writing-rules.md](specification/writing-rules.md) | How every document, brief and report is written | Both |
| [specification/document-size-limits.md](specification/document-size-limits.md) | Item, file and per-task load limits; counting; enforcement | Both |
| [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools) | Checks that enforce these rules in CI: attribution, allowed paths, test weakening, size, links, suppressions ([enforcement-map.md](process/enforcement-map.md) §3) | Both |
| [templates/lite/](templates/lite/) | Project one-pager, task brief, PR, `AGENTS.md` (plus `agent-config.yaml`, `CLAUDE.md` and `.claude/settings.json` from full/) | Lite |
| [templates/full/](templates/full/) | Vision, requirements, NFR, ADR, design note, threat model, test plan, decision log, brief, release checklist, runbook, traceability, verification report, hand-off, incident review, glossary, spike report, change request, PR, `AGENTS.md`, `CLAUDE.md`, `.claude/settings.json`, `agent-config.yaml` | Full |

## Related organisation standards

| Standard | Where | How projects use it |
|---|---|---|
| Coding guidelines and baseline lint configurations (Go, Rust, C++, TypeScript, Python, shell, Protobuf, secure coding, observability, data safety) | [vtpl1/coding-guidelines](https://github.com/vtpl1/coding-guidelines) | Pin a release tag; copy or extend the baseline configurations, tightening and never loosening; project-only rules go in a project profile citing the rule ID they extend. See [process/coding-standards.md](process/coding-standards.md) |

These guidelines define the process; the coding guidelines define how code is written. Neither repeats the other.

## Words used here

- **Must**, **should**, **may**: required, recommended, optional. No other word of obligation is used.
- **Owner**: the named human accountable for a project. Agents never hold this role.
- **Session**: one AI agent run, with one role and one task.
- **Gate**: a point where a human signs that evidence meets stated criteria before work moves on.
- **Brief**: the written instruction that starts every agent session.

## Changing these guidelines

- Propose a change by pull request to this repository. The process owner approves it; a second human approves changes to `process/security-and-provenance.md`, `process/ai-usage-policy.md` and `process/enforcement-map.md`. Record the reason in the PR description.
- Versioning: a new or stricter rule is a MINOR version; a wording fix is a PATCH; removing or loosening a rule is a MAJOR version. Every change goes in [CHANGELOG.md](CHANGELOG.md), and the version lives only in this README and the CHANGELOG.
- Process rule IDs (`PRC-nn`) and critical-area IDs (`CA-n`) are never reused or renumbered.
- Projects pin a tag (`operating-rules` in `agent-config.yaml`) and adopt a new version at their next phase gate, not mid-phase.
