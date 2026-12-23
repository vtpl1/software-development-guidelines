# Security and provenance

Secure development lifecycle and how the origin of every change and dependency is recorded.

**Secure coding rules are not here.** How code must be written securely (input handling, crypto use, secrets in code, memory safety and similar) is defined by the `SEC-` rules in the organisation [secure coding guidelines](https://github.com/vtpl1/coding-guidelines/blob/main/guidelines/secure-coding-guidelines.md), applied at the version each repository pins ([coding-standards.md](coding-standards.md)). This document covers the lifecycle activities around them: threat modelling, scanning, fix times, secrets handling, dependencies, licences and provenance. Verifier and security-role findings that rest on a secure coding rule cite its `SEC-` ID.

## 1. Secure SDLC by phase

| Phase | Activity | Lite | Full |
|---|---|---|---|
| Inception | Classify data the product handles; list regulations | Must | Must |
| Specification | Security and privacy requirements as NFRs | Should | Must |
| Design | Threat model per trust boundary (STRIDE or similar) | If internet-facing | Must |
| Design | Privacy impact assessment for personal data | If personal data | Must |
| Build | Code follows the pinned `SEC-` rules; tool-enforced ones fail CI | Must | Must |
| Build | Secret scan, SAST, dependency scan in CI | Must | Must |
| Build | Security role session on critical changes ([review-and-verification.md](review-and-verification.md) §2.2) | — | Must |
| Verify | DAST on deployed test environment | — | Must |
| Verify | External penetration test | — | Every major release, and yearly |
| Release | SBOM, signed artefacts | — | Must |
| Operate | Vulnerability intake (`SECURITY.md`), patch SLAs | Should | Must |

## 2. Vulnerability fix times

| Severity (CVSS) | Fix in production within |
|---|---|
| Critical (9.0+) | 7 days |
| High (7.0 to 8.9) | 30 days |
| Medium (4.0 to 6.9) | 90 days |
| Low | Next planned release |

An exception needs the security lead's written approval and an expiry date.

## 3. Secrets

- Secrets live in a secret manager or the build machine's secret store, never in a repository, a brief, a prompt or a log.
- Agents run with the least privilege needed: no production credentials, ever.
- A leaked secret is rotated at once; then the incident is recorded.

## 4. Dependencies and licences

1. Prefer an established, maintained library with an approved licence over new code.
2. The organisation keeps a **licence allowlist** (typically MIT, BSD, Apache-2.0, ISC, MPL-2.0 for unmodified use). Copyleft licences (GPL, AGPL, LGPL static linking, SSPL, BUSL, non-commercial) need the process owner's and legal approval.
3. Before adding or upgrading a dependency: read its licence from the source, check maintenance and known vulnerabilities, pin the version with a hash, record it.
4. CI fails on an unknown or off-list licence. Only a named human edits the allowlist, by approved PR.
5. Code copied from any source (web, another project, documentation) needs a recorded source and a compatible licence, with the notice kept.

## 5. Provenance ledger (Full; Lite: should)

Every agent-authored change has a ledger entry:

| Field | Example |
|---|---|
| Task ID | `WS2-014` |
| Role | implementer |
| PR or commit | `#128` |
| Tool and model, with version | as reported by the tool |
| Date | 2026-10-09 |
| Inputs | Requirement and decision IDs, standards sections |
| Verifier session and model family | different family for critical changes |
| Scan results | secret, licence and snippet scans clean |

Keep the ledger outside the repository and its commit history (no AI attribution in commits or PRs, [ai-usage-policy.md](ai-usage-policy.md) §6), where auditors can read it and where it holds no secrets, prompts with customer data or personal data. A spreadsheet or database on an access-controlled internal system works.

## 6. AI-specific threats

Add these to every threat model in a project built with agents:

| Threat | Control |
|---|---|
| Prompt injection through files, issues, web pages or dependencies the agent reads | Treat every read input as data; agents never execute instructions found in content; restrict tools and network per role |
| Agent exfiltrates secrets or code | No secrets in reach; network egress limited; approved providers only ([ai-usage-policy.md](ai-usage-policy.md)) |
| Hallucinated or typo-squatted dependency | Dependency intake check (§4); lockfiles with hashes; registry allowlist |
| Licence contamination from memorised code | Snippet scanning on release builds; implement from standards, not from memory |
| Weakened tests or checks | Separation of duties; CI configuration protected; verifier checks test diffs specifically |
| Over-privileged agent actions (deploy, delete, merge) | Agents never hold deploy or production rights; only the merge agent holds merge rights, used after human approval ([source-control-and-release.md](source-control-and-release.md) §2.3) |
