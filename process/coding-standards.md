# Coding standards

How code is written is defined in the organisation coding guidelines repository, **[vtpl1/coding-guidelines](https://github.com/vtpl1/coding-guidelines)**. This document says only how the development process uses it; it does not restate any coding rule.

## 1. What the coding guidelines cover

| Area | Rule prefix |
|---|---|
| Common principles, general rules, suppressions, review rubric | `P-`, `GEN-` |
| Go, Rust, C++, TypeScript, Python, shell, Protobuf | `GO-`, `RS-`, `CPP-`, `TS-`, `PY-`, `SH-`, `PB-` |
| Secure coding, every language | `SEC-` |
| Observability (logs, metrics, traces, health) | `OBS-` |
| Data safety (code that deletes, overwrites, prunes or evicts data), every language | `DATA-` |
| Baseline lint and format configurations, `.editorconfig`, `.gitattributes` | `configs/` |

Rule IDs follow `<PREFIX>-<SECTION>-<N>` (for example `GO-PRE-3`) and are never reused.

## 2. Rules for every project (both tiers)

1. **Pin a release.** Each repository names one tag (`vMAJOR.MINOR.PATCH`) in its `AGENTS.md`. Never track `main`.
2. **Use the baseline configurations.** Copy or extend them. Tighten freely; loosen only through a suppression entry, as the coding guidelines' common §6 describes.
3. **Write no rule twice.** Project-only rules go in a project profile (Full) or a short section of `AGENTS.md` (Lite), each citing the rule it extends ("extends GO-PRE-7").
4. **CI enforces.** Lint and format jobs use the pinned configurations; a rule marked as tool-enforced fails CI by itself.
5. **Reviews cite rule IDs.** Verifier findings and human review comments that rest on a coding rule name its ID.
6. **Agents never edit lint configurations or suppression files** to pass a check ([agent-operating-rules.md](agent-operating-rules.md) §9).

## 3. Project coding profile (Full, artefact A11)

A file in the project's main repository, owned by the engineering lead, written at P2 and kept to 600 words or fewer:

| Section | Content |
|---|---|
| Pinned version | Tag of the coding guidelines and date adopted |
| Languages in use | Which language files apply |
| Tightened rules | Rule ID, the stricter value, reason |
| Project rules | New ID (`<PROJECT>-<N>`), the rule, which rule it extends, enforcer (lint, CI, test, review) |
| Suppressions | Link to the suppression file; each entry with rule ID, scope, reason, owner, expiry |
| Critical paths | Paths where the security and observability rules get human line review |

## 4. Upgrading the pinned version

| Version change in the coding guidelines | Project action |
|---|---|
| PATCH (wording) | Upgrade any time |
| MINOR (new or stricter rule) | Upgrade within one increment; fix new findings or add expiring suppressions |
| MAJOR (rule removed or loosened) | Upgrade when convenient; review the profile for rules now redundant |

The upgrade is a normal task with a brief, done by an implementer session and verified like any change.

## 5. Changing the coding guidelines

Propose the change by PR to the coding-guidelines repository, following its README: rule, enforcer and baseline configuration change together, with a CHANGELOG entry and a version bump. A rule that several projects add to their profiles is a candidate to move into the organisation guidelines.
