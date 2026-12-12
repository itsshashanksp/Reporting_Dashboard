# Product overview

Dashboard is a configuration-driven reporting and analytics frontend. It turns
validated JSON definitions into authenticated reports, responsive dashboards,
data grids, statistics, and charts. The companion
[Framework](https://github.com/sigmasoftwaresolutions/Framework) product owns
the SQL REST API, authentication, authorization, database access, and SQL
Resources.

## Intended users

- **Report consumers** filter, sort, page, export, and switch supported widget
  presentations within the access granted by Framework.
- **Configuration authors** define navigation, reports, dashboards, widgets,
  filters, and presentation using the documented JSON contracts.
- **Application administrators** manage frontend users when Framework grants
  the `application-administrator` role.
- **Operators** build and host the static bundle, coordinate compatible
  Framework configuration, and follow the procedures in [`sop/`](sop/).
- **Developers and reviewers** maintain validators, loaders, examples, tests,
  and documentation as one versioned contract.

## Product boundary

Dashboard owns browser presentation, configuration validation, runtime UI
state, request construction, response validation, browser exports, and local
convenience preferences. It does not store database credentials, parse or
execute SQL, authorize data, register database connections, or replace
Framework administration.

Configuration is compiled into the frontend bundle. Framework metadata and
responses are loaded at runtime. Changing reports, dashboards, widgets,
navigation, branding, version, capability flags, or the API URL therefore
requires a rebuild and deployment.

## Implemented surfaces

- Protected report and dashboard routes, Settings, and frontend user
  management.
- JSON Query and backend-owned SQL Resource data sources.
- Standard Grid and Reporting Grid, filters, sorting, pagination, grouping,
  totals, responsive cards, and exports.
- Report, stat, table, and chart widgets, including compatible Table/Chart
  presentation switching and widget customization.
- Explicit, session, global, and backend-default logical database resolution
  using Framework-authorized metadata.
- Per-user saved report views, database preferences, and an in-memory request
  cache with in-flight deduplication.

The [capability matrix](Capability-Matrix.md) is the authoritative implemented
inventory. The [roadmap](Roadmap.md) separates completed, active, planned,
blocked, on-hold, and deferred work.

## Technology and repository

The application uses React, TypeScript, Vite, React Router, AG Grid Community,
Recharts, Vitest, React Testing Library, and ESLint. Production output is a
static `dist/` directory. See [System requirements](System-Requirements.md),
[Architecture](ARCHITECTURE.md), and [Development](DEVELOPMENT.md).

## Documentation paths

- Start and configure: [Getting started](GETTING-STARTED.md),
  [Configuration reference](CONFIGURATION.md), and [Examples](EXAMPLES.md).
- Understand behavior: [Dashboards and widgets](DASHBOARDS.md),
  [Feature behavior](FEATURES.md), and [Backend integration](Backend-Integration.md).
- Operate securely: [Security architecture](Security-Architecture.md),
  [Deployment and operations](Deployment-and-Operations.md), and [SOP index](sop/README.md).
- Assess status: [Capability matrix](Capability-Matrix.md),
  [Limitations](Limitations.md), [Roadmap](Roadmap.md), and
  [Changelog](../CHANGELOG.md).
