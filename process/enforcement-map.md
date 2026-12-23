# Enforcement map

Every process rule that matters, with its ID and the thing that enforces it. Principle 6 ([../00-principles.md](../00-principles.md)): a rule that can be bypassed silently is treated as absent. This file is the ID register for process rules: findings cite `PRC-nn`; IDs are never reused.

## 1. Enforcer types, strongest first

| Type | Meaning |
|---|---|
| **Host** | A repository-host permission or setting. Cannot be skipped. The organisation's plan has no branch protection, rulesets, required reviews or environment protection on private repositories, so Host here means account and token permissions only. |
| **CI** | The required `process` status fails the PR. The `ci` command sets it from an attested run on the author's machine; the build machine repeats it on `main` ([source-control-and-release.md](source-control-and-release.md) §3.1). |
| **Hook** | A local git or agent-tool hook blocks the action; CI repeats the check, because hooks can be skipped. |
| **Audit** | The build machine's daily audit ([source-control-and-release.md](source-control-and-release.md) §3.2) finds the breach after the fact and opens an incident. Used where the host cannot block. |
| **Tool** | A script or tool produces the record (status, ledger) the rule depends on. |
| **Review** | A verifier or human checks it. Weakest; used only where nothing else can. |

## 2. Rules

Status: **ready** = a check in [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools) v0.5.1; **extract** = exists in VRTCX tooling, to move to shared tooling (§4); **build** = to write; **setting** = configure the host.

| ID | Rule | Source | Enforcer | How | Status |
|---|---|---|---|---|---|
| PRC-01 | Every task starts from a brief | [work-items-and-briefs.md](work-items-and-briefs.md) §2 | CI | Branch name carries a task ID with a merged brief | build |
| PRC-02 | One role per session; branch prefix by role | [roles-and-raci.md](roles-and-raci.md) §2 | CI | Branch name matches `<prefix>/<task-id>-<slug>` | build |
| PRC-03 | Change only the brief's allowed paths | [agent-operating-rules.md](agent-operating-rules.md) §1 | CI | `dev-process-tools brief-paths` | ready |
| PRC-04 | Agents merge only through the merge agent, after human approval | [source-control-and-release.md](source-control-and-release.md) §2.3 | Host, Tool, Audit | Only the merge-agent identity has write access; other agent identities work from forks; `dev-process-tools merge-gate` runs the checks of §2.3 before merging; audit flags a merge without them | build |
| PRC-05 | No direct push or force-push to `main` | [source-control-and-release.md](source-control-and-release.md) §2 | Audit | Every first-parent commit on `main` came from a merged PR; the last audited head is still an ancestor | build |
| PRC-06 | CI green before merge, by an attested run the merger verifies | [source-control-and-release.md](source-control-and-release.md) §3.1 | CI, Audit | `dev-process-tools attest-verify` before merge; audit flags a merge without a valid attestation; build machine reruns `main` and opens a revert on failure | build |
| PRC-07 | Human approval: every PR (Full), critical changes (Lite) | [review-and-verification.md](review-and-verification.md) §3 | Audit | Audit checks each merged PR for the approvals its `CODEOWNERS` paths require, from a human who is not the author | build |
| PRC-08 | Critical areas mapped to paths | [review-and-verification.md](review-and-verification.md) §2.1 | CI | Every path in the project's CA list is covered by `CODEOWNERS` | build |
| PRC-09 | Author never verifies; different family on critical changes | [roles-and-raci.md](roles-and-raci.md) §4 | Tool, Review | Ledger shows verifier session and family differ from author | build |
| PRC-10 | Acceptance tests from a separate test author | [testing-and-quality-gates.md](testing-and-quality-gates.md) §2 | CI | `test/` branch may touch tests only; `impl/` branch may not touch acceptance tests (PRC-03 with role path rules) | build |
| PRC-11 | Never weaken, skip or delete tests to pass | [agent-operating-rules.md](agent-operating-rules.md) §5 | CI | `dev-process-tools test-weakening`; override by human label | ready |
| PRC-12 | Holdout source unreadable by implementer and verifier | [roles-and-raci.md](roles-and-raci.md) §4 | Host | Private repository; CI token reads it | setting |
| PRC-13 | Agents never edit CI, lint, scanner, licence or agent configuration | [agent-operating-rules.md](agent-operating-rules.md) §9 | Hook, CI, Audit | Agent tool settings deny the paths; `brief-paths` fails them; audit checks approvals on `CODEOWNERS` paths (PRC-07) | setting |
| PRC-14 | Code follows the pinned coding guidelines | [coding-standards.md](coding-standards.md) §2 | CI | Lint with pinned baseline configurations | setting |
| PRC-15 | No secrets in repositories | [security-and-provenance.md](security-and-provenance.md) §3 | Hook, CI, Audit | Secret scan in the pre-commit hook and in `ci`; audit scans new commits on every branch ([source-control-and-release.md](source-control-and-release.md) §3.2) | build |
| PRC-16 | Licences on the allowlist only | [security-and-provenance.md](security-and-provenance.md) §4 | CI | Licence scan | setting |
| PRC-17 | Dependencies pinned with hashes | [security-and-provenance.md](security-and-provenance.md) §4 | CI | Lockfile present and verified | setting |
| PRC-18 | Documents kept true; hand-off lists them | [agent-operating-rules.md](agent-operating-rules.md) §7 | CI, Review | PR body has a non-empty "Documents updated" section | build |
| PRC-19 | IDs claimed, never invented or reused | [../specification/spec-writing-guide.md](../specification/spec-writing-guide.md) §3.1 | CI | ID register check | extract |
| PRC-20 | No AI attribution | [ai-usage-policy.md](ai-usage-policy.md) §6 | Hook, CI | `dev-process-tools attribution` on commits, PR text and as a commit-msg hook | ready |
| PRC-21 | Document size limits | [../specification/document-size-limits.md](../specification/document-size-limits.md) | CI | `dev-process-tools size` and `links` | ready |
| PRC-22 | Shortening loses no ID, number or normative line | [../specification/document-size-limits.md](../specification/document-size-limits.md) §6 | CI | No-loss diff check | extract |
| PRC-23 | Generated files never hand-edited | [agent-operating-rules.md](agent-operating-rules.md) §7 | CI | Regenerate and diff | extract |
| PRC-24 | Agent configuration pinned; no "latest" | [agent-configuration.md](agent-configuration.md) §1 | CI | Validate `agent-config.yaml`: exact versions, digest-pinned container | build |
| PRC-25 | Provenance recorded per agent change | [security-and-provenance.md](security-and-provenance.md) §5 | Tool | Nightly: every merged PR has a ledger entry | build |
| PRC-26 | Rework limit of 3 rounds | [work-items-and-briefs.md](work-items-and-briefs.md) §6 | Tool | Task-status tool counts verifier Fail reports per task | build |
| PRC-27 | Gates signed by two humans | [full-process.md](full-process.md) §2 | Audit | Release issue holds two named sign-offs before the release tag; audit flags a tag without them | build |
| PRC-28 | Agents have no production or deploy access | [ai-usage-policy.md](ai-usage-policy.md) §3 | Host | Agent identities hold no deploy or production credentials | setting |
| PRC-29 | Brief within load budget | [../specification/document-size-limits.md](../specification/document-size-limits.md) §2.3 | Tool | Sum index token counts of the brief's inputs | build |
| PRC-30 | Hand-off note present | [work-items-and-briefs.md](work-items-and-briefs.md) §8 | CI | PR body sections non-empty | build |
| PRC-31 | Briefs checked before Ready | [work-items-and-briefs.md](work-items-and-briefs.md) §2.1 | Review | Brief-check report on the brief's PR | — |
| PRC-32 | Configuration changes evaluated on golden tasks | [agent-configuration.md](agent-configuration.md) §2 | Review | Evaluation result attached to the PR changing `agent-config.yaml` | — |
| PRC-33 | Lint exceptions registered, complete and unexpired | [coding-standards.md](coding-standards.md) §2 | CI | `dev-process-tools suppressions` | ready |
| PRC-34 | Repository conforms to its tier baseline | [source-control-and-release.md](source-control-and-release.md) §2.1 | CI, Audit | `dev-process-tools conformance` in `ci` and in the daily audit | build |

Rules enforced only by review (PRC-31, PRC-32, and the judgement parts of PRC-09 and PRC-18) are known gaps. Rules enforced by Audit instead of Host (PRC-05, PRC-06, PRC-07, PRC-27) are detected within a working day, not prevented; a human with write access can still breach them. Each review is checked at the next retrospective.

## 3. Wiring in a repository

No hosted CI runner is used ([source-control-and-release.md](source-control-and-release.md) §3.1). Whoever merges checks the `process` status first; the `ci` command of [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools), at the tag `agent-config.yaml` pins, produces it. `ci` runs `attribution` (commits and PR text), `brief-paths` (brief found from the branch name), `test-weakening` (skipped with the human label `test-change-approved`), `size`, `links` and `suppressions`, and prints one PASS, FAIL or SKIP line per step. `--merge` checks the merge of the PR into its base in a temporary worktree:

```sh
export PYTHONPATH=../dev-process-tools/src
gh pr view <number> --json title,body --jq '.title + "\n\n" + .body' > pr.txt
git fetch origin
python -m dev_process_tools ci --merge --base origin/main --head origin/<branch> \
  --head-ref <branch> --pr-text pr.txt --tier <lite|full>
```

Until the repository has the `.github/allowed_signers` file that `--attest` needs, paste this output into the PR's "How it was tested" section; the person merging reruns it before merging.

Install the commit-msg hook once per clone:

```sh
# .git/hooks/commit-msg
PYTHONPATH=../dev-process-tools/src python -m dev_process_tools attribution --commit-msg "$1"
```

Set-up: its README.

**New repositories** get the hooks and the agent tool settings from the repository baseline ([source-control-and-release.md](source-control-and-release.md) §2.1). `conformance` (PRC-34) checks that:

- every baseline file is present;
- the copy of the operating rules matches the pinned tag byte for byte;
- `agent-config.yaml` validates (PRC-24);
- `CODEOWNERS` covers the critical-area and denied paths;
- each pinned organisation tag is at most one MINOR version behind the latest.

## 4. Shared tooling

The tools are organisation assets, not project code. Plan:

1. **Done:** [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools) holds the process checks, versioned and tagged like the coding guidelines; projects pin a tag in `agent-config.yaml`.
2. **Done in v0.1.0:** the `ready` checks, rebuilt as a package that meets coding-guidelines v0.3.0, plus `suppressions` (PRC-33).
3. Extract and generalise from VRTCX `tools/docs/`: `next_id.py` and `check_ids.py` (PRC-19), `check_concise.py` (PRC-22), `gen_index.py` and `install_hooks.py` (PRC-23), `lookup.py`, and `task.py` (task status from branches and PRs; extend it for PRC-26).
4. Build the `build` items, in this order of value: the daily audit (PRC-05, PRC-06, PRC-07), PRC-34 with `init` and the template repositories, PRC-24, PRC-02 and PRC-01, PRC-10, PRC-08, PRC-25, PRC-18 and PRC-30, PRC-29, PRC-09.
5. Install every check as git hooks and one `ci` command through `init`, so a project adopts all checks with one pinned version.
6. Build attested local CI ([source-control-and-release.md](source-control-and-release.md) §3.1): `ci --attest`, `attest-verify`, and the build machine's scheduled run on `main` with revert and the 10 % rerun.
7. Extend the task-status tool to report task flow time by stage ([metrics-and-improvement.md](metrics-and-improvement.md) §1), and add the automation that starts verifier and fix sessions ([review-and-verification.md](review-and-verification.md) §4).

Owner: engineering lead of the process owner's team. The repository's README roadmap tracks steps 3 to 5.
