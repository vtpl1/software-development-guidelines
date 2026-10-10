# Changelog

> Every change to a rule, a template or a check reference, newest first. Versioning: [README](README.md#changing-these-guidelines).

## 0.1.1 (2026-10-10)

- CI and the enforcement map pin vtpl1/dev-process-tools v0.2.0 (links check skips code examples; new `ci` command).
- Enforcement map §3 and `AGENTS.md` describe running every PR check locally with `ci --merge`.

## 0.1.0 (2026-10-09)

First draft, for review and pilot.

- Principles, tier selection (Lite and Full) and tailoring.
- Process: Lite and Full lifecycles with gates G0 to G5, roles and RACI, agent operating rules, work items and briefs (brief check, rework limit, budgets), review and verification (critical areas CA-1 to CA-11), testing and quality gates, source control and release, security and provenance, AI usage policy (no AI attribution, model families), agent configuration and golden-task evaluation, coding standards (pins vtpl1/coding-guidelines), enforcement map (PRC-01 to PRC-33), metrics and the rule of three, onboarding.
- Specification: spec-writing guide (layers, IDs, EARS, NFR form, acceptance criteria, agent-ready specs), requirement checklist, writing rules, document size limits.
- Templates: Lite (one-pager, brief, PR, `AGENTS.md`) and Full (18 documents, PR, `AGENTS.md`, `agent-config.yaml`).
- Checks moved to vtpl1/dev-process-tools v0.1.0.
