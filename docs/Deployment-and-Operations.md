# Deployment and operations

This is the operational entry point for Dashboard. The detailed static-hosting
contract and server examples remain in [Deployment](DEPLOYMENT.md); repeatable
procedures are maintained separately in [`docs/sop/`](sop/).

## Responsibility model

| Responsibility | Dashboard owner | Framework owner | Hosting/operations owner |
| --- | --- | --- | --- |
| Frontend source, validators, examples, and build | Accountable | Consulted for contract compatibility | Uses approved artifact |
| Authentication, authorization, SQL Resources, database access | Consumer | Accountable | Protects network route |
| Runtime JSON selection and release pairing | Validates/bundles | Supplies compatible resources | Controls environment copy and release |
| Static files, HTTPS, SPA fallback, API routing, caching | Defines requirements | Defines API endpoint requirements | Accountable |
| Browser and live integration qualification | Supports | Supports | Accountable for target environment |
| Monitoring, incident command, backup retention, RTO/RPO | Supplies observable client symptoms | Supplies backend telemetry/procedures | Defines and operates controls |

## Lifecycle

1. **Prepare:** identify the approved commit, environment, Framework endpoint,
   runtime JSON set, compatibility dependencies, rollback artifact, and change
   owner.
2. **Validate:** install with `npm ci`; run the configuration audit, tests,
   typecheck, lint, and production build; review secrets and private paths.
3. **Deploy:** publish the contents of `dist/` to the site root using the
   hosting platform’s controlled process. Do not merge stale files blindly.
4. **Qualify:** verify route fallback, authentication, representative reports
   and dashboards, filters, database selection, exports, permissions, and
   browser behavior against the intended Framework environment.
5. **Operate:** monitor host and Framework signals, preserve release evidence,
   and use the incident and dependency SOPs.
6. **Rollback/recover:** redeploy the prior approved static artifact and the
   compatible configuration set; coordinate Framework rollback when contracts
   changed.

## SOP map

| Procedure | Use |
| --- | --- |
| [SOP-001](sop/SOP-001-Build-and-Deployment.md) | Build, release, deploy, validate, and rollback |
| [SOP-002](sop/SOP-002-Environment-and-Configuration-Management.md) | Manage API URL and bundled runtime definitions |
| [SOP-003](sop/SOP-003-Backend-API-Integration.md) | Qualify Framework compatibility |
| [SOP-004](sop/SOP-004-Dashboard-and-Widget-Administration.md) | Safely administer JSON definitions |
| [SOP-005](sop/SOP-005-Upgrade-and-Rollback.md) | Upgrade dependencies/product versions and roll back |
| [SOP-006](sop/SOP-006-Monitoring-and-Incident-Response.md) | Monitor and respond without inventing unavailable telemetry |
| [SOP-007](sop/SOP-007-Dependency-and-Security-Maintenance.md) | Review dependency and security maintenance |
| [SOP-008](sop/SOP-008-Configuration-Backup-and-Recovery.md) | Back up and recover source-controlled and private configuration |

## Release evidence

Record the frontend commit/version, independently selected Framework version,
configuration revision, validation output, artifact checksum, deployment time,
operator, approval reference, target environment, post-deployment results, and
rollback location. This repository does not define organizational approval,
retention, RTO/RPO, escalation, or service-level commitments; those fields must
come from the deploying organization.
