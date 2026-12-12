# SOP-003: Backend API Integration

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Integration owner |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after either product changes its integration contract; interval set by the organization |

## 1. Purpose

Qualify a Dashboard build against a specific Framework environment without
weakening either product’s validation or authorization.

## 2. Scope

Setup/session, CSRF, JSON Query, SQL Resources, metadata databases, frontend
user administration, response envelopes, errors, paging, and exports.

## 3. Responsibilities

The integration owner coordinates evidence. Dashboard owners identify emitted
actions; Framework owners confirm contract/resources/scopes; database owners
provide approved test data; security owners review access behavior.

## 4. Prerequisites

Approved non-production environment, compatible builds, HTTPS/same-site route,
test identities for applicable roles, registered resources/databases, known
test data, and cleanup plan.

## 5. Required permissions

Ordinary read-only and administrator test identities as applicable. Do not use
live SQL Server, production credentials, or broader rights than the scenario.

## 6. Safety considerations

Use synthetic/non-sensitive data. Never send SQL text from Dashboard, bypass
access scopes, expose tokens/cookies in evidence, or treat UI hiding as proof
of authorization.

## 7. Execution procedure

1. Record frontend/backend commits or versions, endpoint, configuration revision, identities, and expected resources.
2. Verify `setup.status`, login/session/logout, cookie handling, CSRF rotation, and expiry behavior.
3. Run representative JSON Query and SQL Resource reports and dashboards.
4. Test filters, sorting, pagination, refresh, caching-sensitive changes, and all-row export.
5. Verify authorized database discovery, explicit/inherited database resolution, switching, and denied access.
6. As an authorized admin, verify frontend-user listing and one approved non-destructive administration scenario.
7. Confirm malformed/unauthorized requests fail safely with the expected status/code and no protected data.
8. Record results without credentials or protected payloads.

## 8. Validation

Compare observed actions/envelopes with [API reference](../API-REFERENCE.md),
verify representative totals with the data owner, and execute the database
selector procedure where its prerequisites are available.

## 9. Expected results

Compatible requests succeed, denied requests remain denied, database choices
match metadata authorization, exports are complete within limits, and errors do
not leak secrets.

## 10. Failure handling

Stop qualification, preserve sanitized request IDs/status/code/details, isolate
frontend configuration versus Framework/resource/scope/data ownership, and do
not modify production behavior merely to satisfy a test.

## 11. Rollback or recovery

Revert to the last qualified frontend/backend/configuration combination. Remove
only approved test users/data through the owning system’s procedure.

## 12. Escalation criteria

Escalate authorization bypass, cross-database leakage, session/CSRF failure,
contract incompatibility, incorrect business totals, missing resource ownership,
or any need for production data.

## 13. Related documentation

[Backend integration](../Backend-Integration.md), [Authentication](../AUTHENTICATION.md),
[Query modes](../QUERY-MODES.md), [live database test](../validation/DATABASE-SELECTOR-LIVE-TEST.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
