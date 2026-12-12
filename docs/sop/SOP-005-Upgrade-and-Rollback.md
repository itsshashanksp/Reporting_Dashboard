# SOP-005: Upgrade and Rollback

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Frontend release owner |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after toolchain, dependency, or release-process changes; interval set by the organization |

## 1. Purpose

Upgrade Dashboard, its dependencies, or its Framework compatibility in a
controlled, reversible change.

## 2. Scope

Application releases, lockfile/toolchain updates, configuration migrations,
and coordinated Framework contract/resource changes.

## 3. Responsibilities

The release owner defines scope and rollback. Developers implement/test;
configuration and Framework owners assess compatibility; security reviews
dependency risk; operations controls deployment.

## 4. Prerequisites

Approved scope, source and configuration baselines, changelogs/advisories,
compatibility assessment, non-production environment, rollback artifact, and
data/config backup where applicable.

## 5. Required permissions

Repository and package-registry access plus approved non-production deployment
rights. Production access is used only during the authorized release window.

## 6. Safety considerations

Do not combine unrelated upgrades, rewrite the lockfile without review, change
versions without release approval, or remove backward compatibility before all
environments and Framework dependencies are ready.

## 7. Execution procedure

1. Record current/new Dashboard versions, commits, Node/dependencies, Framework compatibility, configuration migration, and rollback trigger.
2. Review release notes, advisories, API/resource changes, and [Roadmap](../Roadmap.md) boundaries.
3. Apply the smallest reviewed change; update types, validators, loaders, registry, examples, docs, and tests together when schema changes.
4. Run the full checks in SOP-001 and compare bundle/test/configuration results with baseline.
5. Qualify authentication, representative data paths, exports, permissions, and responsive behavior in non-production.
6. Deploy through SOP-001 with heightened observation and record acceptance.

## 8. Validation

Confirm all automated checks, public examples, configuration migration,
Framework integration, browser smoke tests, and rollback rehearsal/evidence.

## 9. Expected results

The upgrade preserves documented behavior or carries an approved migration;
the prior version remains recoverable until acceptance.

## 10. Failure handling

Stop the rollout, preserve failure evidence, assess security exposure, and
separate upgrade defects from environment/configuration defects. Do not force
dependency resolution or disable tests.

## 11. Rollback or recovery

Redeploy the previous approved artifact and configuration. Coordinate Framework
or resource rollback if the compatibility pair changed. Verify restored state.

## 12. Escalation criteria

Escalate breaking contract/schema changes, security advisories without safe
resolution, irreversible migration, missing rollback, protected-data impact,
or repeated production-only failure.

## 13. Related documentation

[Changelog](../../CHANGELOG.md), [Roadmap](../Roadmap.md),
[Deployment](../DEPLOYMENT.md), [SOP-007](SOP-007-Dependency-and-Security-Maintenance.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
