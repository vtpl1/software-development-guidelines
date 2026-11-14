# Document size limits

Why documents have size limits, what the limits are, and how they are enforced. Applies to every document, brief, report and PR text, written by humans or agents. [writing-rules.md](writing-rules.md) covers style; this document covers size.

## 1. Why limit size

| Reason | Effect of no limit |
|---|---|
| **Agent context is finite and paid for.** Every word a session loads costs tokens and dilutes its attention. | Sessions load 30k-token documents to use one rule; instructions late in a long file get ignored. |
| **Always-loaded files are paid on every session.** `AGENTS.md` and core rules are read by every task. | 1,000 extra words × hundreds of sessions. |
| **Human review time is the bottleneck.** | Reviewers skim; defects pass. |
| **Size exposes mixing.** A requirement over 60 words almost always carries design, rationale or phasing. | Requirements become design documents nobody can test. |
| **Agents pad.** Without a budget, agent-written text grows with every revision. | Documentation outpaces code; the same fact appears in five places and drifts. |

A limit is a prompt to split, move or cut, never a reason to drop meaning (§6).

## 2. Three kinds of limit

| Kind | Controls | Unit |
|---|---|---|
| **Item limit** | One requirement, decision, brief, report, PR description | Words of prose |
| **File limit** | One document file | Words, and tokens in the index |
| **Load budget** | Everything a session must read for one task | Tokens |

### 2.1 Item limits

| Item | Limit (words) | Lite | Full |
|---|---|---|---|
| Requirement row (FR, NFR, `R-`) | 60 | Must | Must |
| Acceptance scenario | 80 | Should | Must |
| Decision (DEC) row | 120 | Should | Must |
| PR description | 150 | Must | Must |
| Hand-off note | 200 | Should | Must |
| Verification report | 250 | Must | Must |
| Task brief, body | 400 | Must | Must |
| ADR | 600 | — | Must |
| Architect brief | 1,200 | — | Must |
| Design note | 2,500, summary ≤ 150 | — | Must |
| Research note, spike report | 3,000, conclusion ≤ 200 | Should | Must |
| Lite project one-pager | 1,200 | Must | — |

### 2.2 File limits

| File | Soft limit | Hard limit | Why |
|---|---|---|---|
| `AGENTS.md`, main repository | 600 words | 800 | Loaded by every session |
| `AGENTS.md`, other repositories | 300 words | 450 | Loaded by every session; links shared rules instead of repeating them |
| Core operating rules (always loaded) | 1,500 words | 2,000 | Loaded by every session; detail moves to a looked-up companion file (§5) |
| Requirement file (one module) | 5,000 words | 8,000 | One module per load |
| Any other document | 5,000 words | 10,000 | Fits one focused load |
| Generated index | 15,000 tokens | 20,000 | Searched, not read; if over, split by area |

### 2.3 Load budget per task (Full: must; Lite: should)

- The inputs a brief names, plus `AGENTS.md` and the core rules, should total **15,000 tokens or fewer**, excluding source code.
- The brief author checks this using the token counts in the index. Over budget: name sections or IDs instead of whole files, or split the task.
- A verifier session gets the same budget plus the diff.

## 3. How to count

- **Prose words** count. Headings count. Text inside table cells counts when the cell is prose (a requirement row is prose even though it sits in a table).
- **Not counted:** code blocks, data tables of numbers or short values, quoted command output, the header table of a brief or template, generated files (they have their own limit).
- **Tokens**, for the index and load budgets: use the tokenizer of the main model in use, or estimate English prose at 1.4 tokens per word and tables or code at 2.
- The index lists each file with its token count, so authors and agents see the cost before opening it.

## 4. Enforcement

| Level | Applies to | Lite | Full |
|---|---|---|---|
| CI **fails** | Over a hard limit; `AGENTS.md` or core rules over soft limit; a requirement row over 60 words without an explanation | `AGENTS.md`, requirement rows | All hard limits |
| CI **warns** | Over a soft or item limit | Item limits | Item limits |
| Reviewer checks | Load budget of a brief; whether a split made sense | Optional | Must |
| Monthly report | Largest files, files that grew most, explained exceptions | — | Must |

Check: `dev-process-tools size` in [vtpl1/dev-process-tools](https://github.com/vtpl1/dev-process-tools). Run it in CI and before hand-off.

### 4.1 Explained exceptions

Text may exceed its soft or item limit with one line directly under its title, or inside the row:

```
Over 600 words: covers the full migration sequence, which cannot be split without losing ordering.
```

The checker counts explained text as passing and lists it with `--explained`. The process owner reviews the list monthly; a reason that recurs means the limit or the document structure is wrong. Hard limits have no explanation route: split the file.

## 5. How to get under a limit

In this order:

1. **Cut.** Delete preamble, recap, hedging, repetition and closing summaries ([writing-rules.md](writing-rules.md) §1).
2. **Move.** Rationale to a decision, design to an ADR, examples to acceptance criteria, history to the ADR's History section. Link by ID.
3. **Point.** If the text restates a rule held elsewhere, replace it with the ID or section link.
4. **Split by topic.** One module, component or concern per file, never "part 1" and "part 2".
5. **Enforce, then point.** A rule that a hook or CI check enforces needs one line in an always-loaded file, naming the check; its detail stays in the source document.
6. **Core and detail.** For always-loaded rules, keep a short core file with one paragraph per rule, and a detail file with the same section numbers that sessions look up only when needed.

## 6. Guardrails: limits must not cost meaning

- **Nothing normative is lost.** A shortening PR keeps every ID, number, *must*/*should*/*may* statement and acceptance criterion. CI compares old and new text and fails if one disappears without a superseding decision.
- **No cramming.** Dropping articles, inventing abbreviations or packing several claims into one sentence to fit a limit is a writing-rules failure, not a fix.
- **No fragmenting.** Splitting into many small files that a task must all load anyway does not reduce the load budget. Split along the lines tasks actually use.
- **Prose hidden in tables still counts** (§3).
- **Limits are reviewed** every 6 months with the rest of these guidelines, using the monthly reports.

## 7. Tier summary

| | Lite | Full |
|---|---|---|
| Item limits | Requirement row, PR, brief, verification report: must. Others: should | All: must |
| File limits | `AGENTS.md` only | All |
| Load budget | Should | Must |
| CI | Fail on `AGENTS.md` and requirement rows; warn on the rest | Fail on hard limits; warn on item and soft limits |
| No-loss check | Should | Must |
| Monthly report | — | Must |
