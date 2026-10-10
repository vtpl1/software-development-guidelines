# Changelog

> Every change to a rule, a template or a check reference, newest first. Versioning: [README](README.md#changing-these-guidelines).

## 0.2.0 (2026-10-10)

- New: [process/re-engineering.md](process/re-engineering.md), rebuilding an existing system: inception decisions RE-1 to RE-6, reverse specification with `legacy:` sources, oracle confirmation (new step P1b, added to G1), clean room, oracle diff, surface diff, cut-over. New rules: MINOR.
- Loosened: [process/review-and-verification.md](process/review-and-verification.md) §5.1 lets a solo owner run without an external reviewer or a second model family, replacing them with holdouts on every PR, the oracle diff, owner line-by-line reading and single-signature gates recorded by decision. Loosening is MAJOR under the README; while the version is below 1.0.0 the MINOR number carries it.
- Linked from full-process.md P1, 01-choosing-a-tier.md §4 and the README document map.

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
