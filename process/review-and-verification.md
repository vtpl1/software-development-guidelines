# Review and verification

How a change gets from a branch to `main`. Agents verify in depth; humans review and approve.

## 1. The two layers

| Layer | Who | Checks | Output |
|---|---|---|---|
| Verification | Verifier agent session, independent of the author | Every line of the diff against the brief, the spec and the pinned [coding guidelines](coding-standards.md) (cites rule IDs); runs all tests, including holdouts; looks for missing tests, edge cases, security issues, untrue documents | Verification report: pass, or findings with `path:line`, defect, required fix, most severe first |
| Review | Human | That the right problem was solved; the verifier report; the tests prove the acceptance criteria; critical areas line by line; design fit | Approval in the repository host |

The verifier never fixes what it finds. Findings go to a new implementer session.

## 2. What the human reviewer reads

The verification report is the review packet: the verdict, each requirement ID with its acceptance tests, the critical-area paths touched and the files suggested for the sample ([template](../templates/full/13-verification-report.md)). Read in this order, stopping when satisfied:

1. The PR description and the brief: is this the task that was asked?
2. The verifier report: are findings closed?
3. The acceptance tests: do they actually test the acceptance criteria? Tests are cheaper to read than code and catch the wrong-problem failure.
4. The diff of critical areas (§2.1), line by line.
5. A sample of the remaining diff. Full tier: at least one file per PR; read more when the verifier found anything high or critical.

### 2.1 Critical areas

This is the **only** list of critical areas; every other document links here. A change is **critical** if it touches one.

| ID | Critical area |
|---|---|
| CA-1 | Authentication, authorisation, sessions, permissions |
| CA-2 | Cryptography, key handling, signing |
| CA-3 | Secrets handling |
| CA-4 | Payment, billing, licensing |
| CA-5 | Personal data, privacy, retention |
| CA-6 | Data deletion and migration |
| CA-7 | Update, rollback, firmware, installer |
| CA-8 | Safety functions |
| CA-9 | Concurrency primitives, `unsafe`, cgo or native code |
| CA-10 | Infrastructure, deployment, CI configuration, branch protection, scanner and licence policy, agent configuration |
| CA-11 | Public API, SDK and contract changes |

Each repository maps its paths to these IDs in `CODEOWNERS`, so the repository host requests the right approver and the audit ([source-control-and-release.md](source-control-and-release.md) §3.2) checks the approval. A project may add areas in its `README.md`; it may not remove one.

### 2.2 Controls on critical changes

| Control | Lite | Full |
|---|---|---|
| Second human approves (not the brief author) | Must | Must |
| Human reads the diff of the critical part line by line | Must | Must |
| Verifier from a different model family ([ai-usage-policy.md](ai-usage-policy.md) §4) | Should | Must |
| Holdout tests | — | Must |
| Mutation score floor ([testing-and-quality-gates.md](testing-and-quality-gates.md) §4) | — | Should |
| Security role session | — | Must for CA-1 to CA-7 and CA-10 |

## 3. Merge rules

| Rule | Lite | Full |
|---|---|---|
| PR required, no direct push to `main` | Must | Must |
| CI green: a valid attested `process` status ([source-control-and-release.md](source-control-and-release.md) §3.1) | Must | Must |
| Verifier pass recorded on the PR | Must | Must |
| Human approval | Critical changes (§2.1) | Every PR |
| Approver is not the brief author | Must for critical changes | Must for critical changes |
| Critical change: controls of §2.2 | Must | Must |
| Contract change: architect approval | — | Must |
| Merge by the merge agent: a human approval after the last commit, and the checks of [source-control-and-release.md](source-control-and-release.md) §2.3 | Must | Must |
| Anyone with write access bypasses these rules | Must not | Must not |

## 4. Verifier configuration

- Started by automation on the build machine, not by a person, when a PR opens or changes and its `process` status passes. A Fail verdict starts the next implementer round the same way, up to the rework limit ([work-items-and-briefs.md](work-items-and-briefs.md) §6).
- Fresh session, no access to the implementer's conversation.
- Different model family from the author for critical changes (§2.2).
- Sees holdout **results** from CI (which tests passed or failed, by ID), never their source. Only the test author and the QA lead read holdout source.
- Its report names the full SHA of the head commit it verified; a new commit needs a new report. It fits 250 words; detail goes in PR comments at the line.
- Its verdict is one of: **Pass**, **Pass with minor findings** (no fix needed to merge), **Fail**.
- A verifier that finds nothing on a large diff is itself checked: the reviewer reads more of the diff.

## 5. Solo-owner exception

A project with one human may run only with these controls:

1. Agent access and the daily audit run as in [source-control-and-release.md](source-control-and-release.md) §2.2 and §3.2, and the owner closes each audit incident within 2 working days.
2. Every PR has a verifier report from a session of a different model family from the implementer.
3. Critical changes wait 24 hours between the verifier pass and the owner's merge, and the owner reads the diff of the critical part.
4. An external human (another team, a contractor, an advisor) reviews a sample of 10 % of merged PRs every month, and all critical ones, and records findings.
5. Every gate still has a second signature, from the external reviewer.
6. The exception has an end date in the project `README.md`, at most 6 months away, renewable once by the process owner.

### 5.1 Solo owner with no external reviewer or second model family

When no external human is available (controls 4 and 5), or only one model family is approved (control 2), the owner may run the project only with all of these:

1. The owner records a decision naming which of controls 2, 4 and 5 cannot be met, why, and the risk accepted. The end date of control 6 applies to it.
2. Holdout tests run in CI on **every** PR, not only critical ones, and their source is unreadable by implementer and verifier sessions ([roles-and-raci.md](roles-and-raci.md) §4).
3. For a re-engineering project, the oracle diff ([re-engineering.md](re-engineering.md) §7.2) runs as a step of `ci` on every PR.
4. Without a second family, the owner reads the whole critical diff line by line, as in [ai-usage-policy.md](ai-usage-policy.md) §4, and records it on the PR.
5. Without an external reviewer, each gate's second signature is replaced by the gate's evidence pack, produced by tools only, and the owner's signature carries the line "single-signature gate, DEC-nnn". Every month a fresh verifier session re-verifies a 10 % sample of merged PRs, and the owner records its findings.
6. Control 1 still holds: agent access and the daily audit ([source-control-and-release.md](source-control-and-release.md) §2.2, §3.2).

## 6. Review turnaround

- Human review starts within 4 working hours of the verifier pass. Each reviewer keeps two fixed review windows a day.
- A PR open more than 5 working days is either merged, sent back with findings, or closed.
- Review time is part of planning (see [full-process.md](full-process.md) P3).
