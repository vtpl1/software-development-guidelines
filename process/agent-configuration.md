# Agent configuration, evaluation and environments

Same brief, same configuration, same environment: the result should be the same quality every time. This document makes the three inputs that are not code (the agent configuration, its evaluation and the environment) as controlled as code.

## 1. The agent configuration is pinned

Every repository has one file, `agent-config.yaml` at its root ([template](../templates/full/agent-config.yaml)), that pins everything which changes agent behaviour:

| Item | Example |
|---|---|
| Configuration version | `2026.10.1` |
| Model per role, with exact version ID | implementer: provider A, model X, version id; verifier: provider B, model Y |
| Agent tool and version | the coding-agent CLI and its version |
| Instruction files | `AGENTS.md`, `CLAUDE.md` or equivalent, and the shared operating rules version |
| Skills, plugins, MCP servers | name and pinned version; nothing unpinned |
| Permission settings | allowed tools, allowed commands, network allowlist, denied paths |
| Hooks | commit-message check, path guard, pre-push checks |
| Coding guidelines version | the pinned tag ([coding-standards.md](coding-standards.md)) |
| Environment | dev container image digest (§4) |
| Golden-task score at adoption | pass rate and rework rounds (§3) |

Rules:

1. **Pinned, not "latest".** Every model, tool, skill and server has an exact version. Automatic updates of agent tools on machines that run sessions are off.
2. **Changed only by PR.** `agent-config.yaml`, instruction files, skills, hooks and permission settings are critical area CA-10 ([review-and-verification.md](review-and-verification.md) §2.1). Agents never change them.
3. **Recorded per change.** The provenance ledger records the configuration version each session used, so a defect can be traced to the configuration that produced it.
4. **Organisation defaults.** The process owner publishes a default configuration; projects tighten it and record differences as tailoring.

## 2. Changing the configuration

Treat a configuration change like a dependency upgrade:

| Change | Required before merge |
|---|---|
| New model or model version for any role | Golden-task evaluation (§3) shows no regression; release notes of the model read for behaviour changes |
| New or changed instruction file, skill, plugin, MCP server | Golden-task evaluation for the roles it affects |
| Agent tool version | Golden-task evaluation; changelog read |
| Permission or hook change | Security lead approval |
| Rollback | Allowed any time to the previous pinned version; record why |

A provider that retires a model forces a change: plan it as a task as soon as the retirement date is announced.

## 3. Golden-task evaluation

A small, fixed benchmark of real work, used to decide whether a configuration change is an improvement.

**The set.** 10 to 20 past tasks per project (Lite: 5), chosen to cover each role and each critical area the project has. Each golden task holds:

- The original brief and the repository state (commit) it started from.
- Holdout acceptance tests that define success, kept where sessions cannot read them.
- The known-good result's metrics: tests passed, verifier findings, rework rounds, time, tokens.

**The run.** Run every golden task with the current and the proposed configuration, with the same environment, at least twice each (agents vary run to run).

**The comparison.**

| Measure | Pass condition for the new configuration |
|---|---|
| Holdout pass rate | Not lower |
| Critical verifier findings | Not higher |
| Mean rework rounds | Not higher by more than 0.5 |
| Tokens or cost per task | Within 25 % unless the quality gain is recorded as worth it |
| Run-to-run variance (pass rate across repeated runs) | Not higher |

The engineering lead approves the result. Results are stored with the configuration version.

**Keeping the set honest.** Replace a golden task when it leaks into public training data, the codebase moves on so far that it no longer represents real work, or it passes on every configuration and so measures nothing. Add a task for every escaped defect class.

## 4. Reproducible environments

- Every repository has a dev container (or an equivalent pinned toolchain definition) with an image pinned by digest. Agents run inside it; CI uses the same image.
- Toolchains (compilers, runtimes, linters) are pinned to exact versions, read from one file per repository.
- Dependencies are locked with hashes.
- The CI script runs identically in the container on developer machines and on the build machine ([source-control-and-release.md](source-control-and-release.md) §3).
- The image is prebuilt with dependencies and build caches, so a session never waits for a container build.
- An agent never installs tools outside the container. If a tool is missing, the container definition is changed by a separate task.
- Network access from the container is limited to package registries and approved hosts ([ai-usage-policy.md](ai-usage-policy.md) §3).

## 5. Tier summary

| | Lite | Full |
|---|---|---|
| `agent-config.yaml` pinned and changed by PR | Must | Must |
| Golden tasks | 5, should | 10 to 20, must |
| Evaluation before a model or tool change | Should | Must |
| Dev container | Should | Must |
| Configuration version in the ledger | Should | Must |
