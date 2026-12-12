# SOP-001: Build and Deployment

| Control | Value |
| --- | --- |
| Revision | 1.0 |
| Status | Draft |
| Responsible role | Frontend release operator |
| Approval status | Pending Approval |
| Effective date | Not assigned |
| Review requirement | Before approval and after material build/deployment changes; interval set by the organization |

## 1. Purpose

Build a reproducible Dashboard static artifact, deploy it safely, and verify the
frontend without changing Framework or database state.

## 2. Scope

Applies from an approved Dashboard commit through publication of `dist/` and
post-deployment checks. Hosting implementation and Framework deployment are
external but coordinated dependencies.

## 3. Responsibilities

The release operator executes and records results. The configuration owner
supplies approved runtime JSON. Framework and hosting owners confirm compatible
API and routing. The approver authorizes the change under local policy.

## 4. Prerequisites

Approved commit/configuration, Node.js 22, npm, clean checkout, compatible
Framework environment, target-host access, prior artifact, and change record.

## 5. Required permissions

Read repository/dependencies; write the build workspace and approved static
site; read deployment logs. Framework, database, or production-config write
access is not required by this procedure.

## 6. Safety considerations

Never build from an unreviewed dirty tree, place secrets in `VITE_*`, deploy
`src/`, overwrite the rollback artifact, or route `/api` to the SPA fallback.

## 7. Execution procedure

1. Record commit, application version, Framework version, configuration
   revision, target, operator, approval, and rollback artifact.
2. Install exactly the lockfile with `npm ci`.
3. Run `npm run config:audit`, `npm test`, `npm run typecheck`, `npm run lint`,
   and `npm run build`.
4. Review build output and scan intended publish files for secrets/private paths.
5. Capture a checksum/inventory of `dist/` using the organization’s approved tool.
6. Publish the **contents** of `dist/` to the site root through the approved host
   process. Keep `/api` excluded from SPA fallback and do not long-cache `index.html`.
7. Preserve the prior artifact until the change is accepted.

## 8. Validation

Open `/`, sign in, reload a deep link, exercise representative report/dashboard
filters, database selection and exports, verify authorized Settings access, and
confirm API calls reach Framework rather than `index.html`.

## 9. Expected results

The approved build loads over HTTPS, client routes survive reload, authorized
data renders, unauthorized actions remain unavailable, and no console/network
error indicates routing or contract failure.

## 10. Failure handling

Stop publication or traffic transition. Preserve logs and exact failing output.
Classify build, configuration, hosting, API, authorization, or data-contract
failure and engage its owner; do not weaken validators or security controls.

## 11. Rollback or recovery

Redeploy the prior approved static artifact and its compatible configuration.
If the release changed a Framework dependency, coordinate the documented
compatible backend state. Re-run the smoke checks.

## 12. Escalation criteria

Escalate on authentication/authorization anomalies, suspected data exposure,
missing rollback material, incompatible API/resource contracts, repeated build
failure, or an unowned production decision.

## 13. Related documentation

[Deployment](../DEPLOYMENT.md), [System requirements](../System-Requirements.md),
[Testing](../TESTING.md), [SOP-002](SOP-002-Environment-and-Configuration-Management.md).

## 14. Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-12-12 | Initial draft for DOCS-0021; not yet approved |
