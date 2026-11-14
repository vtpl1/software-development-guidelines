# Source control, CI and release

## 1. Branching

- **Trunk-based.** `main` is always releasable. Branches are short-lived (under 3 working days) and named `<branch prefix>/<task-id>-<slug>` with the prefixes of [roles-and-raci.md](roles-and-raci.md) §2, for example `impl/WS2-014-retry-policy`, `test/WS2-014-retry-acceptance`.
- **Release branches** only for products that support more than one version in the field: `release/<version-line>`. Fixes land on `main` first and are cherry-picked.
- Long-running feature work is hidden behind feature flags, not long branches.
- One repository per deployable unit or shared library, listed in an organisation repository catalogue with its owner and tier.

## 2. Repository settings (both tiers)

The organisation's hosting plan has no branch protection, rulesets or required reviews on private repositories. Each setting below is therefore a rule that the audit (§3.2) checks, unless the host can enforce it.

| Setting | Value |
|---|---|
| Default branch | `main` |
| Direct push or force-push to `main` | Never, by anyone; detected by the audit (§3.2) |
| CI | An attested `process` status on the PR (§3.1) |
| Required approvals | Lite: 0 by default, 1 for files matched by `CODEOWNERS` critical-area paths ([review-and-verification.md](review-and-verification.md) §2.1). Full: 1, plus code owners |
| Approval after the last commit | Required; the audit ignores approvals given before it |
| Signed commits | Full: required; the audit checks signatures |
| Secret scanning | Pre-commit hook and `ci`; the audit scans new commits |
| Write access | Named humans only, as few as can review |
| Dependency update bot | On, weekly |
| Root files | The repository baseline (§2.1), `LICENSE`, `SECURITY.md` (Full), issue templates |

### 2.1 Repository baseline

Every repository starts from the organisation template repository for its tier, or from `dev-process-tools init --tier <lite|full>` for an existing repository. Both produce these files from [templates/](../templates/):

| File | Holds |
|---|---|
| `README.md` | Tier, owner, "Process tailoring" ([../01-choosing-a-tier.md](../01-choosing-a-tier.md) §4) |
| `AGENTS.md`, and `CLAUDE.md` containing `@AGENTS.md` | Repository-specific agent rules |
| `docs/process/agent-operating-rules.md` | A copy of [agent-operating-rules.md](agent-operating-rules.md) at the pinned tag, never edited, so sessions can read it without access to this repository |
| `agent-config.yaml` | Pinned agent configuration ([agent-configuration.md](agent-configuration.md) §1) |
| Agent tool settings (for example `.claude/settings.json`) | Attribution off; denied paths from `agent-config.yaml`; merge, force-push and hook bypass denied |
| Git hooks, installed by `init` | `commit-msg` attribution check and a `pre-push` run of `ci --merge` ([enforcement-map.md](enforcement-map.md) §3) |
| `CODEOWNERS` | Critical-area paths ([review-and-verification.md](review-and-verification.md) §2.1) and denied paths |
| PR template, `docs/briefs/` | Hand-off form; briefs named `<task-id>.md` |

The daily audit (§3.2) covers a new repository from the day it is created. A dependency update bot proposes new tags of the pinned organisation repositories; projects adopt them at the next gate ([README](../README.md#changing-these-guidelines)).

## 3. Continuous integration

CI logic lives in one script per repository (for example `ci.py`, `Makefile`, `taskfile`) that runs the same way on every developer machine and on the build machine (§3.1).

| Stage | Lite | Full |
|---|---|---|
| Build on every supported platform | Must | Must |
| Unit tests | Must | Must |
| Acceptance and contract tests | Must | Must |
| Holdout tests (private) | — | Must for critical changes |
| Lint and format | Must | Must |
| Static analysis (SAST) | Should | Must |
| Secret scan | Must | Must |
| Dependency vulnerability and licence scan | Must | Must |
| Docs checks (links, IDs, generated files current) | Should | Must |
| Coverage report against floor | Should | Must |
| Performance budget check | — | Must where budgets exist |
| SBOM generation | — | Must on release builds |
| Artefact signing | — | Must on release builds |

Shared CI logic is versioned in its own repository and pinned by each consumer.

**CI time budget.** Agents iterate against CI, so its speed sets the pace of every task. The PR run of the CI script should finish within 10 minutes at the 90th percentile, using dependency and build caches. A suite that cannot meet the budget may run on a PR only for the code the change affects, when that selection is part of the CI script (CA-10) and the build machine runs the full suite on every merge to `main` (§3.1). A critical change always runs the full suite before merge.

### 2.2 Agent access

Agent identities have read access to the organisation repository and work in a fork. Their tokens can push to the fork and open a PR, and nothing else: no write access to the organisation repository, no merge, no settings, no commit status. Only the merge agent (§2.3) merges.

### 2.3 Merge by an agent

A human, or the merge agent on a human's approval, merges a PR. The merge agent is one dedicated agent identity per organisation with write access to merge and nothing else; it never writes, verifies or approves code. Before merging it checks, and stops and asks the owner if any check fails:

1. A human has approved the PR in the repository host after its last commit. This approval is required even where §3 of [review-and-verification.md](review-and-verification.md) needs none; the approver is accountable for the merge ([ai-usage-policy.md](ai-usage-policy.md) §5).
2. The approver is not the PR author's identity, and every approval that [review-and-verification.md](review-and-verification.md) §3 requires is present.
3. `dev-process-tools attest-verify` passes (§3.1), and a verifier Pass is recorded on the PR.
4. The PR is up to date with its base, and the brief grants merge after approval.

The merge commit body names the approver and the attestation. The audit (§3.2) checks every merge made by the merge agent against this list.

### 3.1 Local CI and attestation

No hosted CI runner is used. The CI script runs on the author's machine, and the repository host trusts its result only through a signed attestation.

1. The human who owns the change runs `dev-process-tools ci --merge --attest` inside the pinned dev container before opening or updating a PR. On a pass it signs an attestation with that human's own key, holding the tree hash of the merge result, the container digest, the tools version and the result of each step. It posts the attestation as the `process` status of the PR's head commit.
2. Whoever merges, human or merge agent (§2.3), first runs `dev-process-tools attest-verify`: the signer is on the human allowlist, the tree hash matches the current merge result, and the digest and tools version match the pins.
3. A scheduled job on an organisation build machine runs the full CI script on `main` after each merge, and nightly. A failure opens a revert PR at once and records a finding against the signer.
4. The build machine reruns the full script on a random 10 % of merged PRs. A result that differs from its attestation is an incident.

Limits:

- Only human keys sign. Agent identities have no signing key and no permission to set a commit status.
- A critical change ([review-and-verification.md](review-and-verification.md) §2.1) also needs an attestation from the second human approver's own run.
- A new commit or a moved base invalidates the attestation.
- Approval and verification rules are unchanged ([review-and-verification.md](review-and-verification.md) §3).

### 3.2 Daily audit

A scheduled job on the build machine audits every repository each working day, and opens an incident issue assigned to the owner for each breach:

- every first-parent commit on `main` came from a merged PR, and the last audited head is still an ancestor (no direct push or force-push);
- every merged PR had a valid attestation (§3.1), was merged by a human or by the merge agent under §2.3, and had the approvals of §2 after its last commit;
- commits are signed (Full);
- a secret scan of every commit new since the last audit;
- the repository baseline conforms (§2.1);
- every release tag has the sign-offs of its gate.

A second breach by the same person within 90 days goes to the process owner.

## 4. Versioning

- Semantic versioning (`MAJOR.MINOR.PATCH`) for libraries, APIs, SDKs and contracts.
- Applications may use calendar versioning (`YYYY.MM.N`).
- Tags: `v1.4.2`, or `<component>-v1.4.2` in a repository with several release trains. Specifications: `spec-v1.2`.
- A breaking contract change bumps MAJOR and ships a migration note.
- `CHANGELOG.md` per released repository, in [Keep a Changelog](https://keepachangelog.com) form.

## 5. Release (G4 for Full; C3 for Lite)

Lite: [lite-process.md](lite-process.md) §7. Full: the [release checklist](../templates/full/10-release-checklist.md), summarised:

1. **Freeze.** Cut the release candidate from `main` (or the release branch) with a tag `vX.Y.Z-rc.N`.
2. **Verify.** System, NFR, security and UAT evidence attached to the release issue.
3. **Package.** Reproducible build, SBOM, signed artefacts, release notes, upgrade notes.
4. **Rehearse.** Upgrade from the previous version, rollback, backup and restore, on a staging environment.
5. **Approve.** Release manager, product owner and security lead sign the release issue.
6. **Roll out in stages.** Internal, then a canary group (for example 5 %), then all, with a health check and a hold period between stages.
7. **Watch.** A named person watches dashboards for the first 24 hours (Full: 72 hours for major releases).
8. **Close.** Tag final, publish notes, update the traceability matrix to the release.

The release role (agent) prepares notes and the candidate. It never signs or deploys to production.

## 6. Hotfix

- Branch from the release tag: `hotfix/<issue>-<slug>`.
- Same verification as any change, with a shorter path: verifier pass, one human approval, critical-path tests.
- Release manager approves deployment.
- Merge back to `main` the same day.
- A hotfix that skipped any step is recorded on the release issue with the reason and a follow-up task.

## 7. Change requests

A change to agreed scope (Full: after G1) is a change request: an issue describing the change, its reason, affected requirement IDs, effect on dates and cost. The product owner approves it. The spec is updated first, then briefs.
