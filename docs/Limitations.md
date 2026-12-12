# Limitations

This register separates current product boundaries from roadmap work. It must
not be used to infer Framework capabilities or production qualification.

## Configuration and hosting

- Configuration and `VITE_API_URL` are build-time inputs; changes require a
  rebuild and redeployment.
- Runtime JSON under `src/config/` is local/deployment-owned and ignored by Git.
- Hosting under a URL sub-path is unsupported without source changes.
- The production JavaScript currently builds as one large chunk and triggers
  Vite’s size warning.
- Nginx and IIS examples are unverified templates, not deployable infrastructure.

## Reporting and administration

- Dashboard has no report/dashboard designer, nested runtime filter builder,
  interactive grouping designer, global multi-field search, synchronized saved
  reports, saved dashboard views, or persistent column personalization.
- Data mutation workflows are absent. `frontendCapabilities.write` is `false`;
  report insert/update/delete/upsert remains blocked roadmap work.
- Email, scheduling, audit UI, favorites, drill-down, PDF, and print are not
  implemented.
- SQL Resource registration, SQL authoring/parsing, credentials, routines,
  transactions, metadata browsing, and bulk writes remain Framework or database
  responsibilities and are not frontend features.

## State, cache, and export

- Saved report views and database preferences are browser-local and per user;
  they are not server-synchronized or organizational backups.
- The response cache is memory-only and is lost on reload.
- Complete exports are bounded to 100,000 rows and depend on stable server
  pagination. Exported files are not encrypted or retained by Dashboard.
- Reporting Grid complete-result grouping requires the matching result to fit
  its bounded all-row loading contract.

## Qualification boundaries

- Automated tests use mocked API responses and do not prove live Framework,
  SQL Server, access-scope, hosting, browser, or network compatibility.
- The runtime database selector and large complete exports retain documented
  live-environment checks.
- No formal browser certification, accessibility certification, penetration
  test, load test, disaster-recovery exercise, or production-readiness approval
  is included in this repository.
- Monitoring infrastructure, backup tooling, retention, RTO/RPO, service
  levels, incident ownership, and escalation contacts are deployment decisions.

See the [capability matrix](Capability-Matrix.md) for implemented behavior and
the [roadmap](Roadmap.md) for planned, blocked, on-hold, and deferred work.
