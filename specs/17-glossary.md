# 17 — Glossary

Canonical terminology. When a term appears in any other spec, it means
exactly what this file says. Code and docs MUST use these terms with
this casing.

| Term                       | Definition                                                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Chart**                  | A single `wpmd_chart` CPT post that combines a data source, a configuration, and a diagram type to produce one rendered diagram. |
| **Data source** (or **source**) | A class implementing `DataSourceInterface` that knows how to query some part of WordPress and return a `Graph`.              |
| **Source ID**              | The stable string identifier returned by `DataSourceInterface::id()`. Matches `/^[a-z][a-z0-9_]*$/`.                              |
| **Graph**                  | The typed result of a source query: a set of `Node`s and `Edge`s plus a `truncated` flag and metadata.                            |
| **Diagram builder**        | A class implementing `DiagramBuilderInterface` that turns a `Graph` into Mermaid markdown of a specific diagram type.             |
| **Diagram type**           | One of: `flowchart`, `erDiagram`, `mindmap`, `sequenceDiagram`, `gantt`, `sankey`, `xychart`. Matches a Mermaid syntax mode.      |
| **Renderer**               | `Render\ChartRenderer` — the orchestrator that runs source → builder → cache → HTML envelope on every chart render.               |
| **Viewer**                 | The `WP_User` (possibly anonymous, `WP_User` with ID 0) for whom the current render is being produced.                            |
| **Viewer role bucket**     | One of `anon`, `subscriber`, `contributor`, `author`, `editor`, `admin`. Used as a cache key segment.                             |
| **Mermaid markdown**       | The plain-text Mermaid source the browser library parses (e.g. `flowchart LR\n  A --> B`). Distinct from CommonMark Markdown.    |
| **Error surface**          | The HTML fragment returned by `Render\ErrorSurface` when something goes wrong. Always returns *something*; never throws.          |
| **Cache version**          | The `_wpmd_cache_version` post meta, bumped on every save to invalidate stored render output for that chart.                     |
| **Settings**               | The single aggregated option `wpmd_settings`, owned by `Settings\SettingsRepository`.                                             |
| **Capabilities**           | The set of cap strings defined in `Support\Capabilities` (e.g. `edit_wpmd_chart`). Mapped to primitives via `map_meta_cap`.       |
| **Integration**            | A class under `src/Integration/<Vendor>/` that conditionally contributes data sources or filter callbacks when a host plugin is active. |
| **Lazy enqueue**           | The asset-loading rule that Mermaid + frontend init scripts are only enqueued on pages where at least one chart actually rendered. |
| **Network-active**         | A plugin activated via the multisite Network Admin → Plugins screen. Affects all sites in the network.                            |
| **wp-env**                 | The official `@wordpress/env` Docker-based local environment used for both development and CI integration tests.                  |
| **JSON Schema**            | Draft 2020-12 JSON Schema, used for data-source config validation and REST request validation.                                    |
| **Hook constant**          | A class constant on `Support\Hooks` holding a hook name. Production code MUST use the constant, not the literal string.           |
| **Open question**          | An explicit unresolved decision recorded in [18-open-questions-and-v2-roadmap.md](18-open-questions-and-v2-roadmap.md).           |
