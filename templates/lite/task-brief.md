# T-<nnn>: <short title>

> Lite task brief. Fill every field. 400 words or fewer. Rules: work-items-and-briefs.md. Document names here refer to software-development-guidelines at the tag `agent-config.yaml` pins.

| Field | Value |
|---|---|
| Role | implementer / verifier |
| Branch | `impl/T-<nnn>-<slug>` or `verify/T-<nnn>-<slug>` |
| Allowed paths | <the only paths that may change> |
| Commit authority | none / commit to branch / commit and open PR / open PR, merge agent merges after human approval |
| Time box | <hours or agent-days> |
| Token budget | <tokens or cost> |
| Depends on | <task IDs or None> |
| Critical change (critical areas: review-and-verification.md §2.1) | yes (CA-…) / no |

## Goal

<One or two sentences: the observable result when done.>

## Requirements covered

R-<nn>, Q-<nn> from the [one-pager](<link>).

## Notes

<Anything the session needs that is not in the one-pager: existing code to read, a library to use, a gotcha. Keep short.>

## Out of scope

<What not to do or touch.>

## Done checklist

- [ ] Code and unit tests written; CI passes locally
- [ ] Acceptance criteria of the requirements above pass (verifier writes or extends them)
- [ ] Documents made untrue are updated, or "none" stated in the PR
- [ ] No secrets, personal data or unlicensed code added
- [ ] PR description: what changed, why, how tested, what was not done

## Brief self-check (owner, before starting)

- [ ] Goal is testable; inputs named by ID; allowed paths listed; critical areas marked; time and token budget set
