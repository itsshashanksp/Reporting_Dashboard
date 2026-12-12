# Security architecture

## Trust boundary

Dashboard is an untrusted browser client. Framework authenticates the user,
authorizes every action, validates request grammar and access scope, owns SQL
Resource text and database connections, and constrains returned data. Hiding a
route, widget, database, or button in Dashboard is not authorization.

```mermaid
flowchart LR
  U[Authenticated user] --> B[Dashboard in browser]
  C[Bundled JSON configuration] --> B
  B -->|credentialed JSON POST| F[Framework]
  F -->|authorize and validate| D[(Registered database)]
  F -->|validated response| B
```

## Authentication and authorization

Startup checks `setup.status`, restores `auth.session`, and exposes protected
routes only when the session reports `authenticated: true` and
`frontendAccess: true`. The frontend role
`application-administrator` controls access to frontend user management, while
Framework remains authoritative. `data-operator` is not assignable because
`frontendCapabilities.write` is `false` and Dashboard has no write workflow.

All requests include credentials. Protected actions obtain an anti-CSRF token,
accept token rotation, and retry one CSRF validation failure. A backend
`401 AUTHENTICATION_REQUIRED` response ends the local session and notifies other
tabs. Details are in [Authentication](AUTHENTICATION.md).

## Data and configuration handling

- The browser sends constrained JSON Query requests or SQL Resource identifiers;
  it never sends SQL text or database credentials.
- Logical database choices come from authorized Framework metadata. Stored
  preferences are revalidated before use.
- Runtime JSON and `VITE_*` values are public client inputs, not secret stores.
- Response payloads and exports may contain sensitive business data; browser,
  download, endpoint, and retention controls remain deployment responsibilities.
- CSV exporters neutralize spreadsheet-formula prefixes. Complete exports are
  bounded and reject inconsistent pagination.

## Browser storage and cache

`localStorage` holds convenience state such as per-user saved report views,
database preferences, sidebar state, and reporting-group state. It is not a
security boundary. The request cache is memory-only, keys requests by relevant
context, and is cleared on identity change. Session credentials remain in the
backend cookie rather than application storage.

## Error and logging behavior

The frontend retains safe backend status, code, message, and validation details
for user feedback. Programming errors receive a generic message. Operators
must not add secrets, credentials, raw protected payloads, or private paths to
documentation, screenshots, browser logs, or incident records.

## Build and supply-chain controls

The lockfile is authoritative for dependency installation. CI runs tests,
lint, type checking, and a production build with read-only repository
permissions. Production builds reject invalid, loopback, or non-HTTP(S) API
URLs. Dependency vulnerability response is governed by
[SOP-007](sop/SOP-007-Dependency-and-Security-Maintenance.md).

## Residual risks and qualification

This repository does not provide a content-security-policy template, browser
certification matrix, penetration-test report, infrastructure monitoring,
WAF, centralized audit service, or data-loss-prevention controls. Hosting and
Framework owners must qualify those controls for the target environment. See
[Limitations](Limitations.md) and the [capability matrix](Capability-Matrix.md).
