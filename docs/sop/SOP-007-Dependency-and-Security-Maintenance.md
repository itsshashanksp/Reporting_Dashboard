# SOP-007: Dependency and Security Maintenance

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Frontend security maintainer |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval, after relevant advisories/incidents, and on an organization-defined schedule |

## 1. Purpose

Review frontend dependencies and security controls, remediate supported risks,
and preserve reproducible behavior.

## 2. Scope

`package.json`, `package-lock.json`, build/test tooling, browser dependencies,
session/CSRF use, exports, public configuration, and documentation security claims.

## 3. Responsibilities

The maintainer triages advisories and proposes changes. Developers test fixes;
Framework/security owners assess boundary and compensating controls; release
owners authorize deployment.

## 4. Prerequisites

Current lockfile, trusted advisory sources and package registry, asset inventory,
supported Node version, non-production environment, and rollback plan.

## 5. Required permissions

Read repository/advisories and create reviewed dependency changes. Production
or Framework administrative access is unnecessary for analysis.

## 6. Safety considerations

Do not run unreviewed package scripts with elevated rights, expose private audit
data, mass-upgrade dependencies, delete the lockfile, or claim a vulnerability
is fixed without validating the affected path.

## 7. Execution procedure

1. Record scan/advisory source, time, dependency, installed/affected versions, exploit conditions, and confidence.
2. Determine whether the vulnerable code is production, development, transitive, reachable, and mitigated by existing controls.
3. Coordinate Framework/hosting review when the issue crosses the browser boundary.
4. Prefer the smallest supported upgrade or configuration correction; preserve the lockfile and independent product versions.
5. Review dependency and license changes, run the full SOP-001 checks, and test the affected security behavior.
6. Record residual risk, exception/acceptance reference if any, deployment evidence, and follow-up date.

## 8. Validation

Confirm the resolved dependency graph, tests/lint/typecheck/build/config audit,
session/CSRF or export controls when relevant, and absence of secrets/private
paths in the change.

## 9. Expected results

The risk has a documented disposition and owner; approved remediations are
reproducible and do not weaken runtime contracts.

## 10. Failure handling

Do not force incompatible resolution. Keep the finding open, document exact
blocking dependency/behavior, assess compensating controls, and seek security
and product decisions.

## 11. Rollback or recovery

Restore the prior package and lockfile together, reinstall with `npm ci`, rerun
checks, and redeploy the previous approved artifact if runtime behavior regresses.

## 12. Escalation criteria

Escalate known exploitation, critical reachable risk, credential/session/data
impact, no supported remediation, license conflict, or missed response target
defined by organizational policy.

## 13. Related documentation

[Security architecture](../Security-Architecture.md), [Testing](../TESTING.md),
[SOP-005](SOP-005-Upgrade-and-Rollback.md), [`package.json`](../../package.json).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
