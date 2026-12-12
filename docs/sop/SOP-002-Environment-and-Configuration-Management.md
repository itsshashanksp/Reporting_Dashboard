# SOP-002: Environment and Configuration Management

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Frontend configuration owner |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after configuration-contract or environment changes; interval set by the organization |

## 1. Purpose

Control public build settings and local runtime JSON without exposing secrets or
breaking schema, authorization, or environment separation.

## 2. Scope

Covers `VITE_API_URL`, branding/version/capability references, menu, report,
dashboard and reusable-widget definitions, and public examples.

## 3. Responsibilities

The configuration owner prepares and reviews definitions. Developers maintain
types/validators/loaders. Framework owners supply logical IDs and access. The
release operator bundles only the approved set.

## 4. Prerequisites

Approved change request, target environment, schema documentation, compatible
Framework resources/databases, baseline copy, and reviewer.

## 5. Required permissions

Read source/examples and Framework metadata; write only the controlled
environment configuration location. Production database credentials are never
required.

## 6. Safety considerations

Treat all `VITE_*` and browser JSON as public. Do not commit `.env`, force-add
ignored `src/config` JSON, copy production data to examples, change capability
flags casually, or bypass validation.

## 7. Execution procedure

1. Copy the current configuration to a protected change workspace and record its revision.
2. Use `examples/` and [Configuration](../CONFIGURATION.md) as the contract.
3. Change only required definitions; preserve IDs and backward compatibility unless migration is approved.
4. Confirm referenced reports/widgets/menu routes resolve and SQL Resource/database IDs exist in the target Framework environment.
5. Set `VITE_API_URL` for the target; production normally uses `/api`.
6. Run `npm run config:audit`, relevant tests, and `npm run build`.
7. Peer-review the diff for secrets, private paths, unsupported properties, and permission assumptions.
8. Pass the approved revision to SOP-001.

## 8. Validation

Validate every definition with its runtime validator; load affected routes in a
non-production environment and check filters, sorting, paging, exports,
database context, permissions, and responsive presentation.

## 9. Expected results

The audit and build pass; only approved routes/features change; configuration
contains no secrets; Framework remains authoritative.

## 10. Failure handling

Do not deploy. Use the path/property in the validation error, confirm the
correct component schema, and restore the approved baseline if the change
cannot be corrected within scope.

## 11. Rollback or recovery

Restore the previous configuration revision, rebuild, redeploy, and verify it
against its compatible Framework state.

## 12. Escalation criteria

Escalate unresolved schema ambiguity, unavailable resources/databases, access
scope mismatch, secret exposure, capability/role changes, or compatibility that
requires application or Framework code.

## 13. Related documentation

[Configuration](../CONFIGURATION.md), [Examples](../EXAMPLES.md),
[`src/config/README.md`](../../src/config/README.md), [SOP-004](SOP-004-Dashboard-and-Widget-Administration.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
