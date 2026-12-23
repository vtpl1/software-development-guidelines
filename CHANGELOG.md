# Changelog

> Every change to a rule, a template or a check reference, newest first. Versioning: [README](README.md#changing-these-guidelines).

## 3.1.2 (2026-12-23)

PATCH: check references only; no rule changes.

- `AGENTS.md` and `enforcement-map.md` §2 name vtpl1/dev-process-tools v0.5.1 (was v0.2.0).
- `enforcement-map.md` §3: `--attest` exists; it needs `.github/allowed_signers` in the repository.

## 3.1.1 (2026-12-23)

PATCH: fixes only; no rule changes.

- Files that are copied into projects (`agent-operating-rules.md`, templates) name documents and sections as plain text, because relative links broke there and failed the `links` check.
- `ai-usage-policy.md` §3, `security-and-provenance.md` §6, `work-items-and-briefs.md` §3 and `roles-and-raci.md` §3 name the merge-agent exception that PRC-04 has allowed since 3.0.0.
- `enforcement-map.md` §3 and `review-and-verification.md` §3 no longer assume branch protection.
- `coding-standards.md` §1 and the README list the Rust and data-safety rules of coding-guidelines v1.0.0.

## 3.1.0 (2026-11-14)

MINOR: stricter rule.

- The verification report names the full SHA of the head commit it verified; a new commit needs a new report ([review-and-verification.md](process/review-and-verification.md) §4). `merge-gate` uses it to tie a verifier pass to the commit being merged.

## 3.0.0 (2026-11-14)

MAJOR: loosens PRC-04.

- PRC-04: agents may merge through one merge-agent identity, after a human approves the PR following its last commit, with attestation, verifier pass and every required approval checked ([source-control-and-release.md](process/source-control-and-release.md) §2.3). Lite non-critical PRs need that human approval too when the merge agent merges. The approver is accountable.
- Briefs gain the commit authority "open PR, merge agent merges after human approval"; the merge agent is added to the agent roles.

## 2.0.0 (2026-11-14)

MAJOR: loosens the solo-owner exception.

- New: [process/re-engineering.md](process/re-engineering.md), rebuilding an existing system: inception decisions RE-1 to RE-6, reverse specification with `legacy:` sources, oracle confirmation (new step P1b, added to G1), clean room, oracle diff, surface diff, cut-over. New rules: MINOR.
- Loosened: [process/review-and-verification.md](process/review-and-verification.md) §5.1 lets a solo owner run without an external reviewer or a second model family, replacing them with holdouts on every PR, the oracle diff, owner line-by-line reading and single-signature gates recorded by decision.
- §5.1 aligned with 1.0.0: control 1 is now agent access and the daily audit, and the oracle diff runs as a `ci` step.
- Linked from full-process.md P1, 01-choosing-a-tier.md §4 and the README document map.

## 1.0.0 (2026-11-14)

MAJOR: loosens PRC-06 and principle 6; no hosted CI or branch protection.

- PRC-06: CI passes by an attested run on the author's machine, verified by whoever merges ([source-control-and-release.md](process/source-control-and-release.md) §3.1). A build machine reruns `main` and opens a revert on failure. A critical change also needs the second approver's own attested run.
- No branch protection on the hosting plan: principle 6 accepts detection when the host cannot block. A daily audit ([source-control-and-release.md](process/source-control-and-release.md) §3.2) enforces PRC-05, PRC-06, PRC-07, PRC-15, PRC-27 and PRC-34; agents work from forks without write access (§2.2) for PRC-04.
- No GitHub Actions: this repository's workflow is removed; repositories get the checks as git hooks and the `ci` command.
- Agent operating rules: agents never sign, post or alter a CI status or attestation.

## 0.2.0 (2026-11-14)

MINOR: new and stricter rules.

- New PRC-34: every repository conforms to its tier baseline ([source-control-and-release.md](process/source-control-and-release.md) §2.1), created from a template repository or `init`, enforced by organisation rulesets and `conformance`.
- Each repository keeps a copy of the operating rules at the pinned tag; `AGENTS.md` templates link to it. New templates: `CLAUDE.md` and `.claude/settings.json` (attribution off, denied paths and commands).
- Speed: task flow time by stage; verifier and fix rounds started by automation; full local CI before a PR; CI time budget of 10 minutes; agent-drafted briefs approved in one PR; verification report as review packet; review starts within 4 working hours; tasks default to 0.5 to 1 agent-day; prebuilt dev container.
- Size limits: a rule enforced by a check costs one line in always-loaded files.

## 0.1.2 (2026-11-14)

PATCH: fixes only; no rule changes.

- `roles-and-raci.md`: the `arch` branch prefix moves from the human Architect row to the agent Architect row.
- `lite-process.md` §4 links to the one task-size rule ([work-items-and-briefs.md](process/work-items-and-briefs.md) §1) instead of stating a different range.
- `enforcement-map.md` §2: PRC-32 listed before PRC-33.
- `AGENTS.md`: no restated shared rules; says where briefs live and how to clone the checks.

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
