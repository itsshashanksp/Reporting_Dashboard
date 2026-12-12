# Backend integration

Dashboard integrates with the independently released **Framework — SQL REST
API Framework** through one action-based JSON endpoint configured by
`VITE_API_URL`. The complete server contract belongs to Framework; this
document describes the client lifecycle and ownership boundary.

## Request lifecycle

1. Vite bundles the API URL and local definitions at build time.
2. Startup checks Framework setup state, then restores the cookie session.
3. A route loader discovers and validates the requested report/dashboard and
   resolves referenced reports or reusable widgets.
4. Draft filters become applied filters only after Search. The relevant report
   or widget builds its own request with database, filter, sort, and page state.
5. The shared API client sends a credentialed JSON `POST` and attaches CSRF only
   to protected state-changing actions.
6. The response envelope and rows are validated before caching and rendering.
7. Errors preserve safe Framework status/code/details and expose retry behavior
   appropriate to the surface.

## Data modes

| Mode | Dashboard owns | Framework owns |
| --- | --- | --- |
| JSON Query | A validated `select` request with source, fields, and supported clauses | Final grammar validation, authorization, database access, and execution |
| SQL Resource | A slash-separated resource ID plus presentation configuration | Resource discovery, SQL text, execution metadata, parameters, authorization, and execution |

Dashboard must never locate, read, generate, transform, or execute SQL. Detailed
merge rules and grammar are in [Query modes](QUERY-MODES.md); the exact actions
and envelopes are in the [frontend API reference](API-REFERENCE.md).

## Database context

Available databases are loaded from Framework metadata and filtered by backend
authorization. Effective database resolution preserves explicit report/widget
configuration, page/session runtime choice, the optional global preference,
and Framework default behavior in the order documented in
[Feature behavior](FEATURES.md#database-selector). Cache keys include database
context, and identity changes clear metadata and report data caches.

## Configuration writes

Chart customization may use the authorized, revision-checked dashboard
configuration-writing contract already exposed by Framework. This does not
enable report data mutation. `frontendCapabilities.write` remains `false`, and
Dashboard has no insert, update, delete, or upsert UI.

## Integration qualification

Unit and configuration tests mock Framework and reject unmocked requests. A
deployment must separately verify session/cookie behavior, CSRF, access scopes,
logical databases, SQL Resources, result shapes, exports, and representative
data volumes in an approved non-production environment. Follow
[SOP-003](sop/SOP-003-Backend-API-Integration.md).
