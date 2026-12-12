# System requirements

## Development and build

| Requirement | Supported baseline |
| --- | --- |
| Node.js | 22, matching `.github/workflows/frontend-ci.yml` |
| Package manager | npm with the committed `package-lock.json`; use `npm ci` |
| Operating system | Any environment supported by the locked Node/Vite toolchain; CI uses Ubuntu |
| Browser for development | A current browser with cookies, `fetch`, `localStorage`, and `BroadcastChannel` |

Exact package versions are recorded in `package-lock.json`. Do not upgrade
dependencies as part of an application configuration or deployment change.

## Runtime browser

Dashboard is a static single-page application. The browser must support modern
ES modules, CSS Grid/Flexbox, cookies, `fetch`, `localStorage`, and downloads.
Responsive behavior is implemented for desktop, tablet, and mobile layouts,
but the repository does not publish a formal browser/version certification
matrix. Qualify the organization’s supported browsers before production use.

## Framework dependency

A live deployment requires a compatible Framework endpoint that provides:

- setup and cookie-session authentication actions;
- CSRF issuance for protected state-changing actions;
- authorized `select`, `sql`, and `metadata.databases` behavior;
- frontend-user administration for authorized administrators; and
- every SQL Resource and logical database referenced by deployed definitions.

Dashboard and Framework are independently versioned. Compatibility must be
validated as a deployment pair; matching version numbers are not required and
are not implied.

## Hosting

- Serve the contents of `dist/` at the URL root.
- Return `index.html` for client-side routes while excluding the API route.
- Route the production `/api` path to Framework on the same origin unless a
  separately qualified credentialed-CORS deployment is used.
- Use HTTPS so Framework can use secure session cookies.
- Do not cache `index.html` long-term; hashed assets may be cached immutably.

Sub-path hosting is not currently supported because Vite has no configured
`base` and the router has no `basename`. See [Deployment](DEPLOYMENT.md).

## Configuration and secrets

`VITE_API_URL` is embedded at build time and is public. No `VITE_*` value,
runtime JSON definition, or public example may contain credentials, API keys,
connection strings, encryption material, or private infrastructure details.
Application-owned runtime JSON under `src/config/` is intentionally ignored and
must be managed through the deployment configuration process.

## Validation prerequisites

The automated suite and example audit do not need a live backend. Browser and
integration checks do. Use the commands in [Testing](TESTING.md) and record any
unavailable environment-dependent verification rather than treating it as
passed.
