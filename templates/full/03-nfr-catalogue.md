# <Product>: Non-functional requirements

> Artefact A3. Every NFR has statement, metric, target, condition and measurement (spec-writing-guide.md §5). Categories follow ISO/IEC 25010. Mark an unknown target `(proposed, OQ-nnn)`. Document names here refer to software-development-guidelines at the tag `agent-config.yaml` pins.

## Reference conditions

| ID | Condition | Definition |
|---|---|---|
| ENV-01 | Reference hardware | <CPU, RAM, GPU, disk> |
| ENV-02 | Reference network | <bandwidth, latency, loss> |
| LOAD-01 | Nominal load | <users, devices, requests per second> |

## Category coverage

| Category | Covered | Or not applicable because |
|---|---|---|
| PERF | yes | |
| REL | | |
| SEC | | |
| PRIV | | |
| USE | | |
| COMP | | |
| MAINT | | |
| PORT | | |
| REG | | |
| OPS | | |

## PERF: Performance and capacity

| ID | Statement | Metric | Target | Condition | Measurement | Phase |
|---|---|---|---|---|---|---|
| NFR-PERF-001 | | | p50 …, p95 … | ENV-01, LOAD-01 | Test <id>, <samples>, <frequency> | MVP |

## REL: Reliability and availability

| ID | Statement | Metric | Target | Condition | Measurement | Phase |
|---|---|---|---|---|---|---|
| NFR-REL-001 | Monthly availability | Successful health checks / total | ≥ 99.9 % | Production, excluding announced maintenance | Synthetic probe every 60 s | MVP |

## SEC: Security

| ID | Statement | Metric | Target | Condition | Measurement | Phase |
|---|---|---|---|---|---|---|
| NFR-SEC-001 | | | | | | |

## PRIV, USE, COMP, MAINT, PORT, REG, OPS

<One table per category, same columns.>

## Acceptance tables

| ID | Condition | Expected | Measurement |
|---|---|---|---|
| NFR-PERF-001-AC1 | | | |
