# Release checklist: <product> <version>

> Artefact A15, gate G4. Copy into the release issue. Process: source-control-and-release.md §5. Document names here refer to software-development-guidelines at the tag `agent-config.yaml` pins.

| Item | Value |
|---|---|
| Version | |
| Release candidate tag | `vX.Y.Z-rc.N` |
| Release manager | |
| Target date | |

## 1. Scope

- [ ] Requirements in this release listed, with the spec tag `spec-vX.Y`
- [ ] Traceability matrix: every in-scope requirement has a passing acceptance test
- [ ] No open S1 or S2 defect; open S3 listed in the release notes as known issues

## 2. Verification evidence

- [ ] System and end-to-end test report
- [ ] NFR evidence for every in-scope NFR acceptance table
- [ ] Security: SAST and dependency scan clean or excepted; DAST report; pen test (major release)
- [ ] Threat model current
- [ ] Privacy, accessibility, compliance evidence where in scope
- [ ] UAT sign-off

## 3. Build and package

- [ ] Reproducible build from the tag
- [ ] SBOM generated and stored
- [ ] Licence scan clean; notices file updated
- [ ] Artefacts signed
- [ ] Release notes, upgrade notes and known issues written
- [ ] User and operator documentation updated

## 4. Rehearsal

- [ ] Upgrade from the previous supported version
- [ ] Rollback to the previous version
- [ ] Backup and restore
- [ ] Data migration, forward and back, if any

## 5. Operations

- [ ] Runbooks updated for new components and alerts
- [ ] Dashboards and alerts in place
- [ ] Support briefed
- [ ] Watcher named for the first 24 hours (72 for a major release)

## 6. Rollout plan

| Stage | Audience | Hold period | Health check | Go / no-go by |
|---|---|---|---|---|
| 1 | Internal | | | |
| 2 | Canary (≈5 %) | | | |
| 3 | All | | | |

## 7. Approval (G4)

| Role | Name | Date |
|---|---|---|
| Release manager | | |
| Product owner | | |
| Security lead | | |
