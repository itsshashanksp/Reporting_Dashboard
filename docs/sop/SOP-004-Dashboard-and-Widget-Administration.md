# SOP-004: Dashboard and Widget Administration

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Dashboard configuration administrator |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after dashboard/widget schema changes; interval set by the organization |

## 1. Purpose

Create or change dashboard, report, widget, and menu JSON through the supported
configuration contract while preserving data and authorization boundaries.

## 2. Scope

Layout, filters, widget references/definitions, charts, tables, Reporting Grid,
presentation switching, exports, database context, refresh, and navigation.

## 3. Responsibilities

The administrator authors definitions; business owners approve meaning/totals;
Framework owners approve resources/access; frontend reviewers confirm schema,
UX, accessibility, and regression coverage.

## 4. Prerequisites

Approved requirement, current definitions, matching example/schema, field and
data-type inventory, Framework resource/database confirmation, and test data.

## 5. Required permissions

Write access to the controlled configuration workspace and read access to
authorized metadata/test results. Browser chart saving additionally requires
the existing Framework configuration-write authorization.

## 6. Safety considerations

Do not add SQL, credentials, physical connection data, fictional properties,
unsupported chart/report export formats, or IDs that bypass access review.

## 7. Execution procedure

1. Identify the correct report/dashboard/widget schema and closest validated example.
2. Preserve stable IDs unless an approved migration covers every reference.
3. Define one supported data source per data component; keep presentation fields at their documented level.
4. Configure columns, filters, database behavior, pagination, exports, layout, and responsive widths explicitly only when needed.
5. For presentation switching, provide compatible complete/aggregated sources and presentation-specific export rules.
6. Update menu references only after target definitions exist.
7. Run `npm run config:audit` and affected tests; then validate in a non-production browser with representative data.
8. Peer-review and release through SOP-002/SOP-001.

## 8. Validation

Check loading/empty/error states, filters, totals, group expand/collapse,
pagination, sorting, database resolution, customization, exports, refresh,
permissions, long labels, and desktop/tablet/mobile layout.

## 9. Expected results

Definitions validate and resolve; values match the approved data meaning;
existing explicit database/runtime selector behavior and authorization remain intact.

## 10. Failure handling

Stop deployment. Use the named configuration path and component ID from the
error. Compare with its actual validator; do not weaken validation or relabel a
chart as a report to make it load.

## 11. Rollback or recovery

Restore the previous approved definition set, rebuild, deploy, clear only
documented local preferences if necessary, and revalidate routes.

## 12. Escalation criteria

Escalate ambiguous business logic, incorrect totals, resource/access mismatch,
unsupported schema needs, data exposure, or a change requiring React/Framework code.

## 13. Related documentation

[Dashboards](../DASHBOARDS.md), [Configuration](../CONFIGURATION.md),
[Features](../FEATURES.md), [Examples](../EXAMPLES.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
