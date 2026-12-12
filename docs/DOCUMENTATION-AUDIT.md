# Documentation audit inventory

This inventory records the DOCS-0020 review of Dashboard documentation and the
DOCS-0021 operational handover. The source baseline was reconciled again on
2026-12-12 at `2faa159`. A
document marked **retained** was checked against the implementation and remains
the canonical or useful focused reference; it was not rewritten merely for
stylistic uniformity.

## Canonical ownership

| Contract | Canonical source |
| --- | --- |
| Frontend JSON schema and defaults | [Configuration reference](CONFIGURATION.md) and executable validators |
| Runtime frontend behavior | [Feature behavior](FEATURES.md) |
| Dashboard and widget behavior | [Dashboards and widgets](DASHBOARDS.md) |
| Frontend request subset | [Frontend API reference](API-REFERENCE.md) |
| Complete HTTP/API contract | Framework [`docs/API.md`](https://github.com/sigmasoftwaresolutions/Framework/blob/main/docs/API.md) |
| Implemented/planned status | [Capability matrix](Capability-Matrix.md) and [Roadmap](Roadmap.md) |
| Public example catalog | [Examples](EXAMPLES.md) and [example matrix](EXAMPLE-CAPABILITY-MATRIX.md) |
| Release history | [`CHANGELOG.md`](../CHANGELOG.md) |

## Repository and onboarding documents

| File | Purpose | Audit outcome |
| --- | --- | --- |
| `README.md` | Product overview and entry point | Modernized for Dashboard identity, architecture, security, examples, deployment, limitations, and Framework link |
| `CONTRIBUTING.md` | Engineering workflow | Modernized with review, documentation, example, security, compatibility, commit, and release expectations |
| `CHANGELOG.md` | Unreleased history | Retained; version statement aligned with `1.0.0-dev`; historical entries preserved |
| `LICENSE` | License terms | Retained unchanged |
| `docs/README.md` | Documentation navigation | Updated with canonical ownership and this inventory |
| `docs/Product-Overview.md` | Product and audience handover | Added by DOCS-0021; links implemented surfaces to canonical details |
| `docs/System-Requirements.md` | Build, runtime, backend and hosting prerequisites | Added by DOCS-0021; distinguishes automated from environment qualification |
| `docs/GETTING-STARTED.md` | Installation and first run | Repository URL and Framework terminology corrected |
| `docs/DEVELOPMENT.md` | Developer workflow | Retained; commands and schema workflow match the repository |
| `docs/TESTING.md` | Validation and CI | Retained; commands match `package.json` and workflow configuration |
| `docs/TROUBLESHOOTING.md` | Common failures | Retained; links and error guidance reviewed |

## Architecture, configuration, and features

| File | Purpose | Audit outcome |
| --- | --- | --- |
| `docs/ARCHITECTURE.md` | Startup, data flow, ownership | Product/backend terminology corrected; component map retained |
| `docs/CONFIGURATION.md` | Complete authoring contract | Retained as canonical; presentation switching and current defaults verified |
| `docs/CONFIGURATION-FEATURE-REGISTRY.md` | Registry contract | Retained; matches `src/config/featureRegistry.ts` and audit tests |
| `docs/DASHBOARDS.md` | Dashboard/widget reference | Retained; shared/local filters, database context, and presentation switching verified |
| `docs/FEATURES.md` | Runtime behavior | Retained; grid, export, database, chart, cache, and saved-view behavior reviewed |
| `docs/FEATURE-COVERAGE.md` | Ignored local runtime coverage | Retained as a deployment-fixture matrix, distinct from public examples |
| `docs/Capability-Matrix.md` | Capability boundary | Renamed from `SUPPORTED.md`; current chart, export and configurable-pagination coverage remains separated from proposed features |
| `docs/Roadmap.md` | Planned and completed work | Renamed from `ROADMAP.md`; historical phases and decisions preserved |
| `docs/design/REPORT-ACTIONS.md` | Proposed write UX | Retained explicitly as a design, not implemented behavior; write remains disabled |

## API, security, and operations

| File | Purpose | Audit outcome |
| --- | --- | --- |
| `docs/API-REFERENCE.md` | Requests Dashboard emits | Retained as the frontend subset; links to Framework for the full contract |
| `docs/QUERY-MODES.md` | JSON Query and SQL Resource modes | Framework terminology corrected; ownership and merge rules retained |
| `docs/AUTHENTICATION.md` | Session, roles, user management | Capability effects and backend authority clarified |
| `docs/DEPLOYMENT.md` | Static hosting | Product/API terminology corrected; unverified server examples remain labelled |
| `docs/Security-Architecture.md` | Trust, data, browser state and residual-risk boundaries | Added by DOCS-0021; does not claim infrastructure controls |
| `docs/Backend-Integration.md` | Client request lifecycle and Framework ownership | Added by DOCS-0021; preserves the independent product/API boundary |
| `docs/Deployment-and-Operations.md` | Operational responsibility and lifecycle entry point | Added by DOCS-0021; delegates procedures to `docs/sop/` |
| `docs/Limitations.md` | Canonical operational and qualification constraints | Added by DOCS-0021; separates current limits from roadmap work |
| `docs/sop/README.md` and `SOP-001`–`SOP-008` | Controlled operational procedures | Added by DOCS-0021; all Draft/Pending Approval with unset effective dates |
| `docs/BACKEND-CAPABILITY-MATRIX.md` | Point-in-time backend alignment | Retained as a dated audit, not the current canonical API contract |
| `docs/security/Frontend-Query-Source-Inventory.md` | Historical source audit | Retained because it records deployment-specific findings and commit context |
| `docs/validation/DATABASE-SELECTOR-LIVE-TEST.md` | Manual live test | Retained; clearly identifies uncompleted environment validation |

## Examples and auxiliary documentation

| File or directory | Purpose | Audit outcome |
| --- | --- | --- |
| `docs/EXAMPLES.md` | Public example catalog | Added presentation-switching coverage and preview/data rules |
| `docs/EXAMPLE-CAPABILITY-MATRIX.md` | Public feature-to-example map | Updated for all chart types, customization, presentation switching, and exports |
| `examples/reports/` | Report examples | JSON syntax and report validators cover every file |
| `examples/dashboards/` | Dashboard examples | JSON syntax and dashboard validators cover every file |
| `examples/widgets/` | Reusable widget examples | JSON syntax and widget resolution covered |
| `examples/menu.json` | Navigation example | Syntax, references, and navigation validation covered |
| `src/config/README.md` | Local configuration ownership | Retained; ignored runtime boundary remains accurate |
| `tests/fixtures/README.md` | Test-only data boundary | Retained; fixtures are not presented as public examples |

## Consolidation decisions

DOCS-0021 renamed `SUPPORTED.md` to `Capability-Matrix.md` and `ROADMAP.md` to
`Roadmap.md`, then updated their links. Detailed DOCS-0020 references remain
because they have distinct contracts: `FEATURES.md` describes runtime behavior,
`FEATURE-COVERAGE.md` records ignored local deployment fixtures, and
`EXAMPLE-CAPABILITY-MATRIX.md` records tracked public examples.

The added product, requirements, security, backend-integration, operations, and
limitations documents provide handover entry points and link to those detailed
contracts rather than replacing their schema-level content. Eight operational
procedures live under `docs/sop/`; all are Draft and Pending Approval, with no
fabricated approver, effective date, review interval, RTO/RPO, or service target.

## Publication and validation boundary

Public examples contain illustrative `Demo*` objects and logical database IDs,
not credentials or production data. Local `.env` and runtime JSON remain
ignored. Schema validation does not prove that an operator has installed the
matching SQL Server objects, SQL Resources, or access scopes; those require a
dedicated non-production integration environment.
