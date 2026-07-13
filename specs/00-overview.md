# 00 — Overview

## Context

`wp-mermaid-data` is a WordPress plugin that turns WordPress data structures
into [Mermaid](https://mermaid.js.org/) diagrams. The motivating use cases are
documentation, schema visualization, and lightweight reporting — situations
where a site admin wants to *see* the shape of their content (post types and
their relationships, taxonomy hierarchies, navigation, ACF / WooCommerce
relationships) without writing custom code or installing a heavyweight
documentation tool.

The plugin renders Mermaid charts in both the admin and the frontend,
using the WordPress block editor as the primary authoring surface and
shortcodes as a compatibility path for classic editor, page builders, and
template code.

## Decisions

### v1 scope — structural diagrams

v1 ships **structural and relationship diagrams** of WordPress data:

- Post types + their meta keys + connected taxonomies (ER-style).
- Taxonomy term hierarchies (flowchart / mindmap).
- Navigation menus and post-to-post relationships (links, parent/child,
  ACF relationship fields).

v1 supports a wider set of Mermaid diagram **renderers** than the v1 UI
flows need (XY chart, Sankey, flowchart, ER, sequence, gantt, mindmap) so
that developer extensions can already produce them via the filter API.

### v2 scope — data-aggregation charts

v2 will add **quantitative visualization** of WP data: pie charts of post
counts by taxonomy, XY charts of posts published over time, Sankey of post
status transitions, etc. The renderer is already there; v2 adds the
admin-facing query-builder UI that produces those Mermaid documents.

### Out of scope (any version, unless explicitly added)

- Editing or authoring raw Mermaid syntax directly in the editor.
  (Authors choose data sources; the plugin generates Mermaid.)
- Server-side SVG rendering via headless Chromium / Node.
- Real-time / streaming charts (no WebSocket layer).
- External data sources (third-party APIs, files, remote DBs).

### Audience

End users are WordPress administrators, editors, and developers. The
plugin is opinionated: non-technical users get a guided UI; developers
get a clean extension surface via PHP filters and a REST API.

## Contract

```yaml
plugin:
  name: WP Mermaid Data
  slug: wp-mermaid-data
  version_initial: "1.0"
  versioning_scheme: "MAJOR.MINOR (PATCH reserved for security hotfixes)"
  license_target: "GPL-2.0-or-later (see 15-release-versioning-and-distribution.md for license caveat)"

scope:
  v1_features:
    - "Structural diagrams from post-type schema (ER)"
    - "Taxonomy hierarchy diagrams (flowchart, mindmap)"
    - "Navigation menu diagrams (flowchart)"
    - "Post-to-post relationship diagrams (links, parent/child, ACF rel)"
    - "Optional ACF integration (when ACF is active)"
    - "Optional WooCommerce integration (when Woo is active)"
    - "Mermaid renderer supporting: xychart, sankey, flowchart, erDiagram, sequenceDiagram, gantt, mindmap"
    - "Export rendered chart to SVG and PNG"
    - "WP-CLI commands"
    - "Multisite (network-activatable)"
  v2_candidates:
    - "Data-aggregation chart UI flows (counts → pie / xy / sankey)"
    - "WPML / Polylang integration"
    - "Per-chart visibility rules"
    - "Rendered-SVG caching"
  permanently_out_of_scope:
    - "Raw user-authored Mermaid syntax"
    - "Server-side SVG via headless browser"

success_criteria_v1:
  - "An editor can create a chart from any built-in source in <60s with no docs."
  - "A chart renders identically in the admin preview and on the frontend."
  - "A chart fails closed: anonymous viewers see nothing on error; admins see the error."
  - "Adding a new data source requires writing one PHP class and one add_filter call."
  - "All built-in data sources respect the viewer's read capabilities."
```
