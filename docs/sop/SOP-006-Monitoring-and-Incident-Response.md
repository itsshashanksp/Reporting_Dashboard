# SOP-006: Monitoring and Incident Response

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Operations incident lead |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after incidents or observability changes; interval set by the organization |

## 1. Purpose

Detect, triage, contain, and recover from Dashboard incidents while preserving
evidence and respecting the frontend/Framework/hosting ownership boundary.

## 2. Scope

Availability, route/asset/API failures, authentication/session problems,
authorization anomalies, malformed data, incorrect presentation, exports, and
client performance symptoms.

## 3. Responsibilities

The incident lead coordinates response. Hosting owners supply availability and
route telemetry; Framework owners supply server/security logs; Dashboard owners
diagnose bundle/config/UI behavior; security leads suspected exposure.

## 4. Prerequisites

Organization-approved monitoring and alerting, current architecture/release
record, escalation contacts, log access, rollback artifact, and evidence policy.

## 5. Required permissions

Read-only access to approved host, browser, network, Framework, and change
records; deployment authority only for approved containment/rollback.

## 6. Safety considerations

Do not collect passwords, cookies, CSRF tokens, full protected payloads, or
unredacted exports. Do not use live data to reproduce an issue unnecessarily or
change authorization to restore service.

## 7. Execution procedure

1. Record detection time, environment, affected routes/users, symptoms, release/configuration revisions, and reporter.
2. Assess severity using organizational policy and check for security/data impact first.
3. Reproduce safely; inspect static asset/status, SPA routing, `/api` routing, sanitized browser network/console, and Framework correlation evidence.
4. Classify ownership: frontend artifact/configuration, host/network, Framework/auth/access scope, SQL Resource/database, or user-local state.
5. Contain through traffic control or rollback when authorized; communicate through the approved incident channel.
6. Apply only reviewed recovery; validate representative routes, authentication, data and permissions.
7. Preserve timeline/root cause/actions and create follow-up work.

## 8. Validation

Confirm service and security checks, affected user flows, API routing, data
correctness, absence of repeated errors, and stakeholder acceptance under the
organization’s incident process.

## 9. Expected results

The incident is classified and contained, service returns to an approved state,
sensitive evidence is protected, and follow-up ownership is explicit.

## 10. Failure handling

If diagnosis or recovery fails, keep containment, avoid repeated speculative
changes, widen technical ownership, and preserve the last known-good state.

## 11. Rollback or recovery

Use SOP-001/SOP-005 to restore the prior artifact/configuration pair. Browser
cache/local-state clearing is a diagnostic step only when evidence identifies
client state; it is not a substitute for fixing server authorization or data.

## 12. Escalation criteria

Immediately follow the organization’s security escalation for suspected data
exposure, authorization bypass, credential/session compromise, or malicious
activity. Also escalate widespread outage, incorrect financial/business totals,
unknown ownership, failed rollback, or repeated incident.

## 13. Related documentation

[Troubleshooting](../TROUBLESHOOTING.md), [Security](../Security-Architecture.md),
[Backend integration](../Backend-Integration.md), [SOP-001](SOP-001-Build-and-Deployment.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
