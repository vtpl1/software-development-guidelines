# Agent operating rules

Rules every AI agent session follows, in every project and tier. Each repository keeps a copy of this file at the pinned tag ([source-control-and-release.md](source-control-and-release.md) §2.1); its `AGENTS.md` links to that copy and adds only repository-specific rules. If a rule and a brief disagree, the session stops and asks the owner (§8).

## 1. One session, one task, one role

- A session starts from a written brief ([work-items-and-briefs.md](work-items-and-briefs.md)).
- It holds one role for the whole task ([roles-and-raci.md](roles-and-raci.md) §2).
- It changes only the paths the brief allows. Work found outside them goes in the hand-off note as a follow-up.
- It stops at the brief's time box or token budget and hands off what it has.

## 2. Context discipline

- Load only what the brief names. Find other documents through the project index, not by reading whole folders.
- Look up a requirement or decision by its ID; do not load a whole specification.
- Do not carry context from another task. Start a fresh session per task.
- The verifier starts without the implementer's conversation. It reads the brief, the spec, the diff and the tests.

## 3. Source control

- Branch `<branch prefix>/<task-id>-<slug>` from `main` ([roles-and-raci.md](roles-and-raci.md) §2), short-lived.
- Work in a separate worktree or clone per session when sessions run in parallel.
- Commit and push only when the brief grants it. Never merge to `main`, except as the merge agent after human approval ([source-control-and-release.md](source-control-and-release.md) §2.3).
- Run the repository's full local CI command before opening or updating a PR, and put its observed result in the hand-off.
- Never force-push a shared branch, rewrite shared history or bypass hooks (`--no-verify`).
- Commit messages: `<task-id>: <what changed>` in the imperative, with a body saying why when it is not obvious.
- **No AI attribution:** no `Co-Authored-By` trailer, no "generated with" text, and no tool or model names in commits, PR text, code or documents. Commit as the configured owner identity. Provenance goes to the ledger only ([ai-usage-policy.md](ai-usage-policy.md) §6).

## 4. Writing code

- Implement from the specification and the named standards. Note which sections were used in the hand-off.
- Prefer an established, licence-approved library to new code. Never hand-write crypto primitives, codecs, parsers for standard formats or auth protocols when a library exists.
- Never copy code from the web or from memory of an existing project without a recorded source and a compatible licence.
- Follow the organisation [coding guidelines](https://github.com/vtpl1/coding-guidelines) at the version the repository pins, plus its project profile ([coding-standards.md](coding-standards.md)). Cite a rule by ID (`GO-PRE-3`) when a review or hand-off depends on it.
- Follow the repository's lint and format configuration. Never change it to make a check pass.
- Comments explain why, cite a tracked ID, or state an invariant. Do not narrate what the code does.
- Every change runs on the platforms the project supports.

## 5. Writing tests

- Never weaken, skip or delete a failing test to make it pass. Report it.
- Never fit code to visible fixtures (special cases for test inputs).
- Unit tests check behaviour, not implementation detail.
- Test data is synthetic or approved test data, never production data.

## 6. Secrets and data

- Never read, print, store or send a secret, key, token or password. If one is found, stop and report its location only.
- Customer data and personal data never enter a session's context.
- Internal hostnames, IP addresses and credentials stay out of tracked files except in the repository approved for them.

## 7. Documents

- A change updates every document it makes untrue, in the same PR, and the hand-off lists them, or says "none" and why.
- IDs (requirement, decision, ADR, task) are claimed through the project's ID tool or register, never invented or reused.
- Generated files (indexes, matrices) are regenerated, never hand-edited.
- Writing follows [../specification/writing-rules.md](../specification/writing-rules.md).

## 8. Stop and ask the owner when

- A rule conflicts with the brief.
- A requirement, contract or decision is ambiguous or contradicts another.
- A secret, personal data or unlicensed code turns up.
- A dependency licence is missing, unknown or not on the allowlist.
- A critical invariant cannot be met.
- The time box or token budget is reached, or the rework limit ([work-items-and-briefs.md](work-items-and-briefs.md) §6) is hit.
- The implementer and the verifier disagree twice on the same point.

Write one note: what is blocked, why, the options, a recommendation and the effect on dates.

## 9. Never

- Mark your own work verified, or claim a check passed without running it.
- Sign, post or alter a CI status or attestation.
- Invent IDs, figures, measurements, test results or citations.
- Decide architecture in code. Propose an ADR instead.
- Change a contract silently.
- Edit CI configuration, branch protection, scanner allowlists or licence policy.
- Install or update tools, plugins or skills on a shared machine without a brief that says so.
- Pad text. Say it once, briefly.

## 10. Hand-off

Every session ends with a [hand-off note](../templates/full/14-hand-off-note.md) (Lite: the PR description): what changed, what was not done, tests run and results, documents updated, follow-ups needed.
