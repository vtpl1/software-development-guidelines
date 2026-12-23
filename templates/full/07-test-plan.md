# <Product>: Test strategy and plan

> Artefact A10. Owner: QA lead. Org rules: testing-and-quality-gates.md. This document records project-specific choices only. Document names here refer to software-development-guidelines at the tag `agent-config.yaml` pins.

## 1. Scope

<What is tested; what is not and why.>

## 2. Test levels

| Level | Tools | Location | Written by | Runs in |
|---|---|---|---|---|
| Unit | | | Implementer | Every PR |
| Acceptance | | | Test author | Every PR |
| Contract | | | Test author | Every PR |
| Integration | | | Test author | Every PR / nightly |
| End-to-end | | | Test author | Nightly, release |
| Property and fuzz | | | Test author | Nightly |
| Holdout | | Private repository | Test author, QA lead | CI only |
| Performance, soak | | | Performance role | Nightly, release |
| Security (SAST, DAST, pen test) | | | Security role, external | PR, release |

## 3. Critical areas

<Paths per critical area (CA-IDs from review-and-verification §2.1), project additions, and any controls beyond §2.2 there.>

## 4. Environments

| Environment | Purpose | Data | Owner |
|---|---|---|---|
| | | Synthetic / staged | |

## 5. Test data

<Sources, generation, privacy rules, storage (no large binaries in git: manifests only).>

## 6. Floors and budgets

<Coverage floors, mutation floor, performance budgets, flaky-test policy, if different from org defaults.>

## 7. Entry and exit criteria per gate

| Gate | Entry | Exit |
|---|---|---|
| G3 | | |
| G4 | | |

## 8. Reporting

<Where results live; how the traceability matrix is generated.>
