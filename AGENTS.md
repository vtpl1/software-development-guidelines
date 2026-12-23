# AGENTS.md: software-development-guidelines

The organisation's process for AI-agent-driven development: principles, tiers, process documents, specification guides and templates. Markdown only; no code. Owner: process owner.

Rules for every agent session: [process/agent-operating-rules.md](process/agent-operating-rules.md). This file adds only what is specific to this repository.

## Commands

Checks come from [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools) at tag `v0.5.1`, cloned next to this repository. No hosted CI runs: paste the `ci --merge` output into the PR's "How it was tested".

```sh
gh repo clone vtpl1/dev-process-tools ../dev-process-tools -- --branch <tag>   # once
export PYTHONPATH=../dev-process-tools/src
python -m dev_process_tools links .
python -m dev_process_tools size . --tier lite
python -m dev_process_tools attribution --range origin/main..HEAD
# every PR check at once, on the merge of the branch into main (as CI runs it):
python -m dev_process_tools ci --merge --base origin/main --head HEAD --head-ref <branch> --tier lite
```

## Repository rules

- Briefs live in `docs/briefs/<task-id>.md` (the `ci` check reads them from there). Branch `docs/<task-id>-<slug>`.
- Writing follows [specification/writing-rules.md](specification/writing-rules.md) and [specification/document-size-limits.md](specification/document-size-limits.md).
- Say each rule once. Link to it by document and section (a relative link followed by §n) instead of restating it; the links check fails a reference to a missing section. Exception: `templates/` and `process/agent-operating-rules.md` are copied into projects, so they name the document and section as plain text; check those sections by hand.
- Never reuse or renumber a `PRC-` or `CA-` ID. A withdrawn rule keeps its row with "Withdrawn in vX.Y.Z: <reason>".
- A change records its version effect (MINOR for a new or stricter rule, PATCH for wording, MAJOR for removal or loosening) and a CHANGELOG line, in the same PR.
- Templates under `templates/` hold placeholders in `<angle brackets>`; never fill them with real project data here.
- Critical paths (second human approval): `process/security-and-provenance.md`, `process/ai-usage-policy.md`, `process/enforcement-map.md`, `.github/`.
- Never put host names, IP addresses, credentials or customer data in any file.
