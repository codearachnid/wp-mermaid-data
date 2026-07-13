# 02 — Data Sources

## Context

A **data source** is the unit the plugin queries to produce a Mermaid
diagram. Every chart points at exactly one data source plus its
configuration. Built-in sources cover the v1 use cases; developers can
register additional sources via a filter without touching plugin code.

The plugin separates **querying** (this spec) from **diagram building**
(the `Mermaid\…Builder` classes). A data source produces a neutral
`Graph` of nodes and edges; a diagram builder turns that `Graph` into
Mermaid markdown of a chosen type.

## Decisions

### `DataSource` is a strict, narrow interface

Each source is a class implementing `DataSourceInterface`. The interface
has four responsibilities: identify itself, declare a JSON Schema for
its configuration, run a query with that configuration, and declare
which Mermaid diagram types it supports as output.

Sources **MUST NOT** generate Mermaid markdown themselves. They return
a typed `Graph`. This keeps sources reusable across diagram types
and lets a single `Graph` be rendered as ER, flowchart, or mindmap
without re-querying.

### Built-in v1 sources

| ID                    | Source class                  | Purpose                                                                 |
| --------------------- | ----------------------------- | ----------------------------------------------------------------------- |
| `post_type_schema`    | `PostTypeSchemaSource`        | One or more registered post types → ER of post types + meta + taxonomies |
| `taxonomy_hierarchy`  | `TaxonomyHierarchySource`     | One taxonomy → flowchart/mindmap of its term hierarchy                  |
| `nav_menu`            | `NavMenuSource`               | One nav menu → flowchart of items + URLs                                |
| `post_relationships`  | `PostRelationshipSource`      | One root post + relationship types → graph of connected posts           |

### Capability checks at query time

Every source's `query()` MUST receive a `viewer` (the WP_User who will
see the chart, often `wp_get_current_user()`). The source MUST filter
its results to only what `viewer` is allowed to read. The exact rules
per source are in the contract below.

### Depth and size limits

Relationship queries (`post_relationships`) and hierarchy queries
(`taxonomy_hierarchy`) MUST enforce hard caps to keep diagrams
renderable:

| Limit            | Default | Filter to override                     |
| ---------------- | ------- | -------------------------------------- |
| Max nodes        | 500     | `wpmd_max_nodes`                       |
| Max edges        | 1500    | `wpmd_max_edges`                       |
| Max depth        | 5       | `wpmd_max_depth`                       |
| Query timeout    | 5s      | `wpmd_query_timeout` (soft, advisory)  |

When a cap is hit, the source MUST set a `truncated` flag on the
`Graph` and the renderer MUST surface a "results truncated" notice to
admin viewers (per [07-security-and-permissions.md](07-security-and-permissions.md#failure-ux)).

### Extension via filter

```php
add_filter( 'wpmd_data_sources', function ( array $sources ): array {
    $sources[] = new \Acme\MyPlugin\Sources\GithubIssuesSource();
    return $sources;
} );
```

Sources added via this filter are first-class: they appear in the
editor source dropdown, work with the same Mermaid builders, and
participate in caching.

A second filter allows replacing the resolved data for any source
without writing a new class — the developer-facing "raw query"
escape hatch:

```php
add_filter( 'wpmd_resolve_data', function ( ?Graph $graph, string $source_id, array $config, \WP_User $viewer ): ?Graph {
    if ( $source_id === 'post_type_schema' ) {
        // Replace with a fully custom graph; return null to defer to the source.
    }
    return $graph;
}, 10, 4 );
```

## Contract

### `DataSourceInterface`

```php
namespace CodeArachnid\WPMermaidData\DataSource;

use CodeArachnid\WPMermaidData\DataSource\Result\Graph;

interface DataSourceInterface {
    /** Stable identifier used in stored chart config. SHOULD match /^[a-z][a-z0-9_]*$/ */
    public function id(): string;

    /** Human-readable label (translated, with text domain 'wp-mermaid-data'). */
    public function label(): string;

    /** One-paragraph description (translated). */
    public function description(): string;

    /** JSON Schema draft 2020-12 describing config shape. Used in REST + editor UI. */
    public function config_schema(): array;

    /** Supported Mermaid diagram type IDs (see Mermaid\\DiagramBuilderInterface::id()). */
    public function supported_diagrams(): array;

    /** Execute the query as `$viewer`. Returns a Graph or throws DataSourceException. */
    public function query( array $config, \WP_User $viewer ): Graph;
}
```

### `Graph`, `Node`, `Edge`

```php
final class Node {
    public function __construct(
        public readonly string $id,         // unique within the Graph, /^[a-zA-Z0-9_]+$/
        public readonly string $label,      // human-readable, will be escaped by builder
        public readonly string $type = '',  // 'post_type'|'term'|'post'|'menu_item'|'meta'|...
        public readonly array $attrs = [],  // arbitrary metadata
    ) {}
}

final class Edge {
    public function __construct(
        public readonly string $from,
        public readonly string $to,
        public readonly string $label = '',
        public readonly string $type = '', // 'has_meta'|'in_taxonomy'|'parent_of'|'links_to'|'acf_rel'|...
        public readonly array $attrs = [],
    ) {}
}

final class Graph {
    public function __construct(
        public readonly array $nodes,       // Node[]
        public readonly array $edges,       // Edge[]
        public readonly bool $truncated = false,
        public readonly array $meta = [],   // free-form; e.g. ['source_id' => ..., 'config_hash' => ...]
    ) {}
}
```

### Built-in source configs

#### `post_type_schema`

```yaml
config_schema:
  type: object
  required: [post_types]
  properties:
    post_types:
      type: array
      items: { type: string }            # registered post type slugs; empty array = all
      default: []
    include_meta:
      type: boolean
      default: true
    include_taxonomies:
      type: boolean
      default: true
    exclude_internal:
      type: boolean
      default: true                       # excludes post types where 'public' is false
supported_diagrams: [erDiagram, flowchart, mindmap]
viewer_filter: "Post types with `public=false` are excluded for users lacking `manage_options` (override via filter `wpmd_include_internal_post_types`)."
```

#### `taxonomy_hierarchy`

```yaml
config_schema:
  type: object
  required: [taxonomy]
  properties:
    taxonomy: { type: string }            # registered taxonomy slug
    root_term_id: { type: ["integer","null"], default: null }
    max_depth: { type: integer, minimum: 1, maximum: 10, default: 5 }
    include_counts: { type: boolean, default: false }
supported_diagrams: [mindmap, flowchart]
viewer_filter: "Terms in non-public taxonomies hidden unless viewer has `manage_categories`."
```

#### `nav_menu`

```yaml
config_schema:
  type: object
  required: [menu]
  properties:
    menu:
      oneOf:
        - { type: integer, description: "menu term_id" }
        - { type: string, description: "menu slug" }
    show_urls: { type: boolean, default: true }
supported_diagrams: [flowchart, mindmap]
viewer_filter: "All menu items are visible (menus are public site structure)."
```

#### `post_relationships`

```yaml
config_schema:
  type: object
  required: [root_post_id, relationship_types]
  properties:
    root_post_id: { type: integer, minimum: 1 }
    relationship_types:
      type: array
      items:
        type: string
        enum: [parent_of, links_to, acf_relationship, woo_related]
      minItems: 1
    max_depth: { type: integer, minimum: 1, maximum: 5, default: 2 }
    max_nodes: { type: integer, minimum: 1, maximum: 500, default: 100 }
supported_diagrams: [flowchart, erDiagram, mindmap]
viewer_filter: "Posts the viewer cannot read (per current_user_can('read_post', $id)) are dropped before edges are emitted."
notes:
  - "`acf_relationship` only contributes edges when ACF is active (see 09-integrations.md)."
  - "`woo_related` only contributes edges when WooCommerce is active."
```

### Registry behavior

```yaml
registry:
  bootstrap:
    - "Instantiate built-in sources in this order: post_type_schema, taxonomy_hierarchy, nav_menu, post_relationships."
    - "Apply filter 'wpmd_data_sources' (array<DataSourceInterface>)."
    - "Deduplicate by id() — last-wins, with a debug log entry on collision."
  exposure:
    - "Registry::all(): DataSourceInterface[]"
    - "Registry::get(string $id): ?DataSourceInterface"
  errors:
    - "Throw \\CodeArachnid\\WPMermaidData\\DataSource\\InvalidConfigException when a source receives config that fails its JSON Schema."
    - "Throw \\CodeArachnid\\WPMermaidData\\DataSource\\DataSourceException for any internal query failure. Caller logs and degrades per 07-security-…."
```

### Acceptance criteria

- Each built-in source has at least one PHPUnit integration test that
  asserts the resulting `Graph` shape against a fixture WP DB.
- Adding a source via `wpmd_data_sources` causes it to appear in
  `GET /wp-mermaid-data/v1/sources` and in the editor source picker
  without any other code changes.
- A query that would exceed `max_nodes` returns `truncated=true` and a
  partial graph rather than throwing.
- A query run as an anonymous `WP_User` never returns posts/terms the
  user wouldn't see via standard WP capability checks.
