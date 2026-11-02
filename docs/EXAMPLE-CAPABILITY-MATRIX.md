# Example capability matrix

“Validated” means the repository schema/runtime tests pass; database execution
still depends on an operator-provided schema and authorized backend.

| Capability | Supporting module | Public example | Documentation | Validation | Runtime dependency / limitation |
|---|---|---|---|---|---|
| JSON Query reports | `ReportDefinitionEngine`, `ReportViewer` | `reports/json-query-report.json` | [Configuration](CONFIGURATION.md), [API subset](API-REFERENCE.md) | Report validator and example tests | Authorized Framework JSON Query access and matching `Demo*` objects |
| SQL Resource reports | `ReportDefinitionEngine`, `sqlResource` request builder | `reports/sql-resource-report.json` | [Query modes](QUERY-MODES.md) | Report validator and example tests | The illustrative `catalog/customer-summary` resource must be installed |
| Text, number, select, multiselect, boolean, date and date-range filters | `FilterEngine`, `Filters` | `reports/filter-catalog-report.json` | [Configuration](CONFIGURATION.md) | Filter/schema and example tests | Flat configured Boolean logic; no runtime operator builder |
| Static and dynamic filter options | `useDynamicFilterOptions` | filter catalog and JSON Query report | [Features](FEATURES.md) | Request and example tests | Dynamic requests require authorized source fields |
| Sorting, paging, grouping and row selection | `GenericGrid`, `ReportingGrid`, pagination controller | report examples | [Features](FEATURES.md) | Grid, validator and example tests | Reporting groups are authored, not built interactively |
| Responsive dashboard layouts | `Dashboard`, `DashboardWidgetFrame` | `dashboards/minimal-dashboard.json` and widget catalog | [Dashboards](DASHBOARDS.md) | Dashboard validator and responsive component tests | Layout remains configuration-driven |
| Shared filters and selective widget targeting | `DashboardEngine`, `filterFields` | date-filtered and combined-filter dashboards | [Dashboards](DASHBOARDS.md) | Dashboard/filter request tests | Mapping collisions are rejected |
| Report, stat, table and chart widgets | dashboard loader and shared widget components | `dashboards/widget-catalog-dashboard.json` | [Dashboards](DASHBOARDS.md) | Widget resolution and example tests | Data sources must return the configured fields |
| Column, Bar, Line, Area, Pie, Doughnut, Treemap and Radial Bar | shared `ChartWidget` renderer | widget catalog | [Features](FEATURES.md) | Chart capability and rendering tests | Single configured category/value series; Funnel is legacy unsupported |
| Chart customization and colors | `WidgetCustomizationDialog`, chart configuration API | widget catalog | [Configuration](CONFIGURATION.md) | Validator, API and component tests | Saving requires authorized revision-checked configuration writes |
| Compatible Table/Chart presentation switching | `WidgetPresentationEngine` | `dashboards/presentation-switching-dashboard.json` | [Dashboards](DASHBOARDS.md) | Capability, loader and page tests | Table-origin charts need a complete presentation-specific data source |
| CSV/Excel table and PNG/SVG/CSV/Excel chart export | `ExportEngine`, chart export helpers | widget catalog and report examples | [Features](FEATURES.md) | Export, validator and example tests | Format sets are surface-specific; configured row/export caps apply |
| Reusable widget references | dashboard loader | `widgets/customer-summary.json` | [Dashboards](DASHBOARDS.md) | Widget resolution and example tests | Referenced definition must be installed under its stable ID |
| Independent widget runtime filters | widget query controller | `dashboards/widget-runtime-filters.json` | [Examples](EXAMPLES.md) | Runtime-filter request tests | Applying reloads only the owning widget |
| Combined page and widget filter scopes | `DashboardEngine` request merge | `dashboards/combined-dashboard-widget-filters.json` | [Examples](EXAMPLES.md) | Merge/collision tests | Conflicting authored or mapped fields are rejected |
| Dynamic widget filter options | `useDynamicFilterOptions` | `dashboards/dynamic-widget-runtime-filters.json` | [Examples](EXAMPLES.md) | Dynamic-option tests | Inherits the effective database unless explicitly pinned |
| Instance filters on `widgetId` and `reportId` | dashboard loader and widget controller | `dashboards/referenced-widget-runtime-filters.json` | [Examples](EXAMPLES.md) | Reference-resolution tests | Referenced report/widget definitions must also be installed |
| Database selection and explicit pinning | database resolver and metadata client | database-selector report/dashboard | [Features](FEATURES.md) | Resolution, cache and example tests | Options come only from the authorized Framework metadata list |
| Nested navigation and direct routes | menu loader | `menu.json` | [Configuration](CONFIGURATION.md) | Navigation and example tests | Referenced report/dashboard IDs must exist after installation |
| Procedures, metadata administration and writes | none in Dashboard | none | [Backend matrix](BACKEND-CAPABILITY-MATRIX.md) | Excluded by frontend capability tests | Framework-only; Dashboard `write` remains disabled |

Public examples use a coherent illustrative Orders/Customers schema. Historical
application fixtures used by regression tests are isolated under
`tests/fixtures/` and are not part of the example or production configuration
surface.
