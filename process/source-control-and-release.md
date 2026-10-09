# Source control, CI and release

## 1. Branching

- **Trunk-based.** `main` is always releasable. Branches are short-lived (under 3 working days) and named `<branch prefix>/<task-id>-<slug>` with the prefixes of [roles-and-raci.md](roles-and-raci.md) §2, for example `impl/WS2-014-retry-policy`, `test/WS2-014-retry-acceptance`.
- **Release branches** only for products that support more than one version in the field: `release/<version-line>`. Fixes land on `main` first and are cherry-picked.
- Long-running feature work is hidden behind feature flags, not long branches.
- One repository per deployable unit or shared library, listed in an organisation repository catalogue with its owner and tier.

## 2. Repository settings (both tiers)

| Setting | Value |
|---|---|
| Default branch | `main`, protected |
| Direct push to `main` | Disabled for everyone, including admins |
| Required status checks | All CI jobs in §3 |
| Required approvals | Lite: 0 by default, 1 for files matched by `CODEOWNERS` critical-area paths ([review-and-verification.md](review-and-verification.md) §2.1). Full: 1, plus code owners |
| Dismiss approvals on new commits | On |
| Force-push and deletion of `main` | Disabled |
| Signed commits | Full: required |
| Secret scanning and push protection | On |
| Dependency update bot | On, weekly |
| Root files | `README.md`, `AGENTS.md`, `CODEOWNERS`, `LICENSE`, `SECURITY.md` (Full), PR template, issue templates |

## 3. Continuous integration

CI logic lives in one script per repository (for example `ci.py`, `Makefile`, `taskfile`) that runs the same way locally and on the CI host. Workflow files only call it.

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
