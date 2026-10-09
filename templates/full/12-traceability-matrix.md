# <Product>: Traceability matrix

> Artefact A13. **Generated** by a script from requirement files, test tags and CI results; never hand-edited. This template shows the output shape.

Generated: YYYY-MM-DD from commit `<sha>`, spec `spec-vX.Y`.

## Summary

| Phase | Requirements | With acceptance criteria | With passing tests | Gaps |
|---|---|---|---|---|
| MVP | | | | |

## Matrix

| Requirement | Priority | Phase | Design (ADR / note) | Tasks | Tests | Last result | Release |
|---|---|---|---|---|---|---|---|
| FR-ALRM-003 | Must | MVP | ADR-012 | WS2-014, WS2-015 | FR-ALRM-003-AC1, -AC2 | Pass (CI run #) | v1.0.0 |

## Gaps

| Requirement | Gap | Owner |
|---|---|---|
| | No acceptance test / failing / no task | |

## How tracing works

- Requirements: rows in requirement and NFR files, by ID.
- Tasks: brief headers list requirement IDs.
- PRs: titles or descriptions list task and requirement IDs.
- Tests: tagged with the acceptance scenario ID (`@FR-ALRM-003` or test name prefix).
- Results: CI test reports, parsed by the generator.
