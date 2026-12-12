# Dashboard

**Configuration-Driven Reporting & Analytics Platform**

Dashboard is a React and TypeScript single-page application for building
interactive reports, dashboards, data grids, statistics, and visualizations
from validated JSON configuration. It connects to the companion
[Framework](https://github.com/sigmasoftwaresolutions/Framework) API and never
reads, generates, or executes SQL in the browser.

## Scope and responsibilities

Dashboard owns presentation configuration, runtime filter state, request
construction, response validation, rendering, browser-side exports, and local
presentation preferences. Framework remains authoritative for authentication,
authorization, SQL validation, SQL Resource execution, database access, and
server-side pagination.

The frontend sends either a constrained JSON Query (`action: "select"`) or the
identifier of a backend-owned SQL Resource (`action: "sql"`). Hiding a route or
control is not an authorization boundary.

## Main capabilities

- JSON-configured reports, dashboards, reusable widgets, filters, navigation,
  layout, exports, and presentation settings.
- Standard Grid and Reporting Grid with sorting, server paging, responsive
  cards, grouping, subtotals, grand totals, and grouped export.
- Report, stat, table, and chart widgets with shared dashboard filters and
  widget-local runtime filters.
- Selective page-filter targeting, per-widget field mapping, and explicit or
  inherited logical database selection.
- Column, Bar, Line, Area, Pie, Doughnut, Treemap, and Radial Bar charts with
  responsive labels, tooltips, color customization, and image/data exports.
- Compatible Table/Chart presentation switching through one Customize Widget
  workflow, with independent table and chart state.
- CSV and Excel table/report export and PNG, SVG, CSV, and Excel chart export.
- Authenticated routes, session handling, CSRF support, and administrator-only
  frontend user management.
- Per-user saved report views and database preferences, plus an in-memory
  response cache with request deduplication.

Writes are intentionally disabled by default. `frontendCapabilities.write` is
`false`; Dashboard currently issues read, authentication, configuration, and
frontend-user-management actions only.

## Architecture overview

```mermaid
flowchart LR
  C[JSON configuration] --> V[Validators and loaders]
  V --> N[Normalized report or dashboard]
  U[Filters, sort, page, presentation] --> R[Request builder]
  N --> R
  R --> A[Framework API]
  A --> E[Response validation and cache]
  E --> P[Grid, stat, table, or chart]
```

Startup checks `setup.status`, restores the authenticated session, loads the
bundled configuration, and renders protected routes. See
[Architecture](docs/ARCHITECTURE.md) and
[Framework integration](docs/API-REFERENCE.md).

## Technology stack

- React 19, TypeScript 6, Vite 8, and React Router 7
- AG Grid Community 32 and Recharts 3
- `write-excel-file` and `lucide-react`
- Vitest 4, React Testing Library, jsdom, and ESLint

Exact dependency versions are locked in `package-lock.json`.

## Prerequisites

- Node.js 22 and npm
- A running Framework endpoint for live data
- A Framework user with frontend access after backend setup is complete
- Compatible SQL Server objects or installed SQL Resources for the selected
  examples

Tests and configuration validation do not require a live backend.

## Quick start

```bash
git clone https://github.com/sigmasoftwaresolutions/Dashboard.git
cd Dashboard
npm ci
cp .env.example .env
npm run dev
```

Set `VITE_API_URL` in `.env` to the Framework API endpoint. Copy and adapt only
the public examples required by the deployment; runtime configuration under
`src/config/` is intentionally ignored. See
[Getting started](docs/GETTING-STARTED.md).

## Configuration overview

| Configuration | Location | Purpose |
| --- | --- | --- |
| API URL | `.env`, `.env.production` | Build-time Framework endpoint |
| Reports | `src/config/reports/*.json` | Report request and presentation definitions |
| Dashboards | `src/config/dashboards/*.json` | Dashboard layout, filters, and widgets |
| Reusable widgets | `src/config/widgets/*.json` | Optional shared widget definitions |
| Navigation | `src/config/menu.json` | Routes and hierarchy |
| Branding | `src/config/branding.ts` | Typed application identity and favicon behavior |
| Version | `src/config/version.ts` | Display version (`1.0.0-dev`) |
| Frontend capabilities | `src/config/frontendCapabilities.ts` | Assignable frontend roles; write remains disabled |

Unknown JSON properties are rejected. A configuration contract change must
update types, validators, loaders, the feature registry, examples,
documentation, and tests together. The canonical schema reference is
[Configuration](docs/CONFIGURATION.md).

## Security overview

- Framework authentication and authorization remain authoritative.
- Browser requests use credentials and obtain CSRF tokens for protected
  state-changing actions.
- Database credentials, encryption keys, SQL text, and physical connection
  details never belong in frontend configuration.
- `VITE_*` values are public build-time values and must not contain secrets.
- Metadata database choices are backend-authorized logical identifiers.
- Browser storage is used for convenience state, not as a security boundary.

See [Authentication](docs/AUTHENTICATION.md),
[Architecture ownership boundary](docs/ARCHITECTURE.md#ownership-boundary), and
the Framework [security model](https://github.com/sigmasoftwaresolutions/Framework/blob/main/docs/security/Security-Model.md).

## Testing and validation

```bash
npm run config:audit
npm test
npm run typecheck
npm run lint
npm run build
git diff --check
```

The configuration audit validates tracked examples and test runtime fixtures
with the production validators. A successful build creates static output in
`dist/`. See [Testing](docs/TESTING.md).

## Documentation index

- [Documentation map](docs/README.md)
- [Getting started](docs/GETTING-STARTED.md)
- [Product overview](docs/Product-Overview.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security architecture](docs/Security-Architecture.md)
- [Configuration reference](docs/CONFIGURATION.md)
- [Dashboards and widgets](docs/DASHBOARDS.md)
- [Feature behavior](docs/FEATURES.md)
- [Query modes](docs/QUERY-MODES.md)
- [Authentication and user management](docs/AUTHENTICATION.md)
- [Deployment and operations](docs/Deployment-and-Operations.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Documentation audit inventory](docs/DOCUMENTATION-AUDIT.md)

## Example library

Tracked examples under `examples/` demonstrate JSON Query and SQL Resource
reports, dashboards, all supported widget families, static and dynamic filters,
database selection, Reporting Grid, exports, and compatible presentation
switching. They use illustrative `Demo*` objects and are not loaded until an
operator copies them into `src/config/`.

See [Example catalog](docs/EXAMPLES.md) and the
[example capability matrix](docs/EXAMPLE-CAPABILITY-MATRIX.md). Examples prove
schema compatibility, not live database compatibility.

## Deployment overview

`npm run build` produces a static bundle. Serve it from the site root with an
`index.html` fallback for client routes. Production builds normally use a
same-origin `/api` route to Framework so session and CSRF behavior remain
predictable. See [Deployment and hosting](docs/DEPLOYMENT.md).

## Limitations

- Configuration is bundled at build time and requires a rebuild to change.
- Root-path hosting is required; no Vite base path or router basename is set.
- The production JavaScript bundle is currently a single large chunk.
- The frontend does not provide CRUD workflows, scheduling, a nested filter
  builder, or a runtime grouping designer.
- Live database, authorization, and deployment compatibility require validation
  in an approved non-production environment.

The complete boundary is maintained in the [capability matrix](docs/Capability-Matrix.md)
and [limitations register](docs/Limitations.md).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes. Pull requests
must include relevant tests, documentation, example updates, backward-
compatibility notes, and exact validation results.

## License

Dashboard is licensed under the [MIT License](LICENSE).

## Related repository

[Framework](https://github.com/sigmasoftwaresolutions/Framework) provides the
SQL Server API, authentication and authorization, SQL Resource execution,
metadata, writes, routines, and administrative capabilities used by Dashboard.
