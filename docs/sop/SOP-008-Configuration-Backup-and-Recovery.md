# SOP-008: Configuration Backup and Recovery

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Configuration custodian |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after configuration storage/release changes; interval set by the organization |

## 1. Purpose

Preserve and restore the exact Dashboard configuration needed to reproduce an
approved deployment without treating browser state or public examples as backup.

## 2. Scope

Tracked source/configuration metadata, ignored deployment-owned report,
dashboard, widget and menu JSON, environment-specific public build settings,
release manifests, and artifact linkage.

## 3. Responsibilities

The custodian controls backup/restore evidence. Configuration owners verify
content; release operators link it to artifacts; security/hosting owners define
protected storage, encryption, access, retention, RTO and RPO.

## 4. Prerequisites

Approved backup location/process, access controls, retention and recovery
objectives, current release/configuration inventory, and validation environment.

## 5. Required permissions

Read approved configuration sources and write protected backup storage; restore
to an isolated workspace. Database credentials and live database access are not required.

## 6. Safety considerations

Do not commit ignored private configuration, include `.env` secrets, copy
browser exports/localStorage as authoritative backup, or restore directly over
production before validation.

## 7. Execution procedure

1. Inventory the release commit/version, `VITE_API_URL` classification (not secrets), branding/version/capability files, and every deployed menu/report/dashboard/widget file.
2. Copy deployment-owned files through the organization’s approved protected backup mechanism.
3. Record immutable checksums, timestamp, environment, owner, Framework compatibility, and linked frontend artifact.
4. Apply organization-defined encryption, access, retention, replication, and disposal controls.
5. Periodically restore to an isolated workspace, verify checksums, place definitions under `src/config/`, and run `npm run config:audit` and `npm run build`.
6. Record exercise results and exceptions without publishing private configuration.

## 8. Validation

Confirm inventory completeness, checksum integrity, readability, schema audit,
build success, reference resolution, and representative non-production routes
against the compatible Framework environment.

## 9. Expected results

An authorized operator can reproduce the approved bundle/configuration pair
within organization-defined recovery objectives, with no secrets exposed.

## 10. Failure handling

Quarantine corrupt/incomplete material, retain prior valid backups, identify the
missing source or access issue, and do not overwrite the last known-good copy.

## 11. Rollback or recovery

Select the approved recovery point, restore into isolation, verify checksum and
configuration audit, rebuild, then deploy through SOP-001. Coordinate Framework
compatibility; Dashboard does not restore database or Framework state.

## 12. Escalation criteria

Escalate checksum mismatch, missing configuration, unauthorized access,
possible secret exposure, inability to meet assigned RTO/RPO, no compatible
Framework state, or failed recovery exercise.

## 13. Related documentation

[`src/config/README.md`](../../src/config/README.md), [Configuration](../CONFIGURATION.md),
[SOP-001](SOP-001-Build-and-Deployment.md), [SOP-002](SOP-002-Environment-and-Configuration-Management.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
