# Dashboard documentation

This hierarchy describes the current Dashboard implementation and its
operational boundary. Start with [Product overview](Product-Overview.md), then
[Architecture](ARCHITECTURE.md), [Configuration](CONFIGURATION.md), and the
validated [`examples/`](../examples/).

## Product and status

| Document | Purpose |
| --- | --- |
| [Product overview](Product-Overview.md) | Product purpose, users, boundaries, surfaces, and technology |
| [System requirements](System-Requirements.md) | Development, browser, Framework, hosting, and validation prerequisites |
| [Capability matrix](Capability-Matrix.md) | Implemented and unsupported behavior |
| [Limitations](Limitations.md) | Configuration, hosting, state, export, and qualification constraints |
| [Roadmap](Roadmap.md) | Completed phases and current, planned, blocked, on-hold, and deferred work |
| [Changelog](../CHANGELOG.md) | Canonical unreleased and historical change record |

## Architecture, security, and integration

| Document | Purpose |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | Initialization, routing, components, state, data flow, errors, and ownership |
| [Security architecture](Security-Architecture.md) | Trust boundary, sessions, authorization, data, storage, cache, and residual risk |
| [Authentication](AUTHENTICATION.md) | Setup gate, session/CSRF contract, roles, and user management |
| [Backend integration](Backend-Integration.md) | Framework request lifecycle, modes, database context, and qualification |
| [Frontend API reference](API-REFERENCE.md) | Actions and response contract emitted/consumed by Dashboard |
| [Query modes](QUERY-MODES.md) | JSON Query versus SQL Resource and runtime merge rules |

## Configuration and user behavior

| Document | Purpose |
| --- | --- |
| [Getting started](GETTING-STARTED.md) | Install, `.env`, first run, and checks |
| [Configuration reference](CONFIGURATION.md) | Build settings and report/dashboard/widget/menu contracts |
| [Configuration feature registry](CONFIGURATION-FEATURE-REGISTRY.md) | Feature defaults, compatibility, examples, and coverage rules |
| [Dashboards and widgets](DASHBOARDS.md) | Layout, widget types, filters, customization, database context, and refresh |
| [Feature behavior](FEATURES.md) | Filtering, sorting, paging, grids, export, saved views, cache, and notifications |
| [Examples](EXAMPLES.md) | Public validated definitions and installation boundary |
| [Example capability matrix](EXAMPLE-CAPABILITY-MATRIX.md) | Feature-to-example and test coverage |

## Development and operations

| Document | Purpose |
| --- | --- |
| [Development](DEVELOPMENT.md) | Project structure and engineering workflow |
| [Testing](TESTING.md) | Automated coverage, commands, browser checks, and CI |
| [Deployment](DEPLOYMENT.md) | Static hosting requirements, examples, checks, and rollback |
| [Deployment and operations](Deployment-and-Operations.md) | Responsibility model, lifecycle, evidence, and SOP map |
| [SOP index](sop/README.md) | Eight controlled operational procedures, all pending approval |
| [Troubleshooting](TROUBLESHOOTING.md) | Common symptoms and corrective direction |

## Assurance and historical references

| Document | Status |
| --- | --- |
| [Documentation audit](DOCUMENTATION-AUDIT.md) | DOCS-0020 baseline and DOCS-0021 handover changes |
| [Backend capability matrix](BACKEND-CAPABILITY-MATRIX.md) | Point-in-time roadmap 36A alignment; not the current API authority |
| [Runtime feature coverage](FEATURE-COVERAGE.md) | Deployment-fixture coverage; local runtime JSON remains ignored |
| [Query source inventory](security/Frontend-Query-Source-Inventory.md) | Dated source/dependency audit with unresolved environment findings |
| [Database selector live test](validation/DATABASE-SELECTOR-LIVE-TEST.md) | Outstanding manual two-database qualification procedure |
| [Report actions design](design/REPORT-ACTIONS.md) | Proposed write UX; not implemented and write remains disabled |

## Canonical ownership

Where documents touch the same topic, executable validators and loaders govern
runtime behavior. `CONFIGURATION.md` owns the authoring contract,
`FEATURES.md` owns runtime behavior, `Capability-Matrix.md` owns the implemented
boundary, `Roadmap.md` owns status, `CHANGELOG.md` owns history, and Framework
owns the complete backend HTTP/security contract.
