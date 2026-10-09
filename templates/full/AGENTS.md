# AGENTS.md: <repository name>

<One line: what this repository is and which product it belongs to.> Full tier. Owner: <name>. 600 words or fewer in the main repository, 300 elsewhere.

Organisation rules for every agent session: [agent-operating-rules.md](https://github.com/vtpl1/software-development-guidelines/blob/<vX.Y.Z>/process/agent-operating-rules.md). Project rules: <link to the project's own operating rules, if any>. This file adds only what is specific to this repository; do not restate shared rules.

## Commands

```sh
<ci script> checks        # everything CI runs, locally
<build>
<test>
<lint>
<lookup tool> FR-ALRM-003 # one requirement or decision by ID
<index regen>             # after any doc change
<claim tool> WS2-014      # claim a task before work
```

## Layout

| Path | Contents | Agents may edit |
|---|---|---|
| | | per brief |
| `generated/` | Generated code and indexes | never by hand |

## Repository rules

- Agent configuration: `agent-config.yaml` (pinned models, tools, permissions; never edit it).
- Dev container: run everything inside it; never install tools outside it.
- Coding guidelines: [vtpl1/coding-guidelines](https://github.com/vtpl1/coding-guidelines) at tag `<vX.Y.Z>`; project profile: `<path>`.
- Contracts consumed: <name and pinned version>. Never edit generated bindings.
- Critical-area paths: <path: CA-ID>, matching `CODEOWNERS`.
- Platforms every change must build and test on: <list>.
- Allowed dependencies on other repositories: <list>.
- <Repository-specific conventions and gotchas.>

## Reading order

1. This file.
2. The brief.
3. Only the documents and IDs the brief names, via the index or lookup tool.
