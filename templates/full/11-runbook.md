# Runbook: <service or alert>

> Artefact A16. One runbook per service, plus one section per alert. Write for an on-call engineer at 3 a.m. who has never seen the service.

| Item | Value |
|---|---|
| Service | |
| Owner team | |
| Dashboards | <links> |
| Logs | <where and how to query> |
| Escalation | <who, how> |

## Overview

<What the service does, what depends on it, what it depends on.>

## Alerts

### <ALERT_NAME>

- **Means:** <what condition fired>
- **Impact:** <what users see>
- **Check:** <commands or queries, in order>
- **Fix:** <steps, in order, with expected output>
- **Escalate if:** <condition, time>

## Routine operations

<Deploy, restart, scale, rotate secrets, backup, restore: steps each.>

## Recovery

<Disaster recovery steps, RPO and RTO targets, last rehearsal date.>
