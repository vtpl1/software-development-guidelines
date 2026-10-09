# AGENTS.md: <repository name>

<One line: what this repository is.> Lite tier. Owner: <name>.

Organisation rules for every agent session: [agent-operating-rules.md](https://github.com/vtpl1/software-development-guidelines/blob/<vX.Y.Z>/process/agent-operating-rules.md). This file adds only what is specific to this repository. 300 words or fewer.

## Commands

```sh
<build command>
<test command>
<lint command>
<run locally>
```

## Layout

| Path | Contents |
|---|---|
| `src/` | |
| `tests/` | |
| `docs/one-pager.md` | Specification |

## Repository rules

- Start from a brief in `docs/briefs/`. Change only its allowed paths.
- Branch `impl/T-<nnn>-<slug>` or `verify/T-<nnn>-<slug>`; open a PR; never merge.
- Agent configuration: `agent-config.yaml`; never edit it.
- Coding guidelines: [vtpl1/coding-guidelines](https://github.com/vtpl1/coding-guidelines) at tag `<vX.Y.Z>`.
- Run `<test command>` and `<lint command>` before opening a PR.
- Critical-area paths (need a second human): <path: CA-ID, matching CODEOWNERS>.
- <Repository-specific conventions, gotchas, platform notes.>
