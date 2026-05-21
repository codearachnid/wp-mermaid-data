# 09 — Integrations

## Context

Two third-party plugins are explicit v1 integration targets: ACF
(Advanced Custom Fields) and WooCommerce. Both integrations are
**optional and auto-detected** — the plugin must function fully
without either, and must not fatal if either is deactivated mid-flight.

WPML/Polylang and other integrations are explicitly v2+ candidates
(see [18-open-questions-and-v2-roadmap.md](18-open-questions-and-v2-roadmap.md)).

## Decisions

### Detection at boot, opt-in on hook

Each integration is a class under `src/Integration/<Vendor>/`. The
class is instantiated unconditionally; its `register()` method does the
detection (e.g. `function_exists('get_field')`) and only hooks itself
into WP if the host plugin is active. This keeps detection logic
co-located with each integration and lets tests verify "active" and
"inactive" code paths.

If the host plugin is activated *after* `init`, the integration does
not retroactively hook itself in. A page reload is required. This is
acceptable because integrations contribute data sources that the editor
selects at chart-creation time.

### ACF integration

Contributes:

1. **Field-aware ER edges** — the `post_type_schema` source emits
   ER attributes for ACF field groups attached to a post type (in
   addition to native post-meta).
2. **`acf_relationship` edges** — the `post_relationships` source
   honors the `acf_relationship` value in its `relationship_types`
   config, traversing ACF Relationship + Post Object + Page Link fields.

ACF Pro features (Repeater, Flexible Content, Group) are flattened to
their leaf scalar/post-reference fields for v1; nested repeater
structures are out of scope.

### WooCommerce integration

Contributes:

1. A new data source: `woo_catalog` (registered via
   `wpmd_data_sources` filter from the integration class).
2. Honors `woo_related` in the `post_relationships` source's
   `relationship_types` config.

The `woo_catalog` source's config selects between:

- Product category hierarchy.
- Product → categories → tags graph.
- Product attributes graph.

## Contract

### Integration class shape

```php
namespace CodeArachnid\WPMermaidData\Integration\Acf;

final class AcfIntegration {
    public function register(): void {
        if ( ! function_exists( 'get_field' ) || ! class_exists( 'ACF' ) ) {
            return;
        }
        add_filter( 'wpmd_data_sources', [ $this, 'contribute_sources' ] );
        add_filter( 'wpmd_post_type_schema_extra_attrs', [ $this, 'inject_acf_attrs' ], 10, 2 );
        add_filter( 'wpmd_post_relationship_resolvers', [ $this, 'add_acf_resolver' ] );
    }
    // …
}
```

The Plugin bootstrap calls `(new AcfIntegration())->register()` and
`(new WooCommerceIntegration())->register()` unconditionally. The
guard inside `register()` is the only detection point.

### ACF — surfaces touched

```yaml
post_type_schema_source:
  filter: wpmd_post_type_schema_extra_attrs
  contract:
    args:
      - "array<string,array> $extra_attrs (keyed by post type slug)"
      - "string $post_type"
    behavior:
      - "Look up ACF field groups attached to $post_type via acf_get_field_groups( ['post_type' => $post_type ] )."
      - "For each visible field, append a node attribute: { name: field_name, type: field_type, group: group_title }."
      - "Skip fields with hidden/admin-only conditional logic."

post_relationships_source:
  filter: wpmd_post_relationship_resolvers
  contract:
    args:
      - "callable[] $resolvers"
    behavior:
      - "Append a resolver keyed 'acf_relationship'."
      - "The resolver, given a $post_id, returns an array of [linked_post_id, field_name] pairs."
      - "Uses acf_get_fields( $post_id ) + recursive scan; depth limit 3."
```

### WooCommerce — `woo_catalog` source

```yaml
id: woo_catalog
config_schema:
  type: object
  required: [view]
  properties:
    view:
      type: string
      enum: [category_tree, product_to_taxonomies, attribute_graph]
    parent_term_id:
      type: ["integer","null"]
      default: null
      description: "For view=category_tree, optional root."
    product_limit:
      type: integer
      minimum: 1
      maximum: 1000
      default: 100
      description: "For view=product_to_taxonomies."
supported_diagrams: [flowchart, mindmap, erDiagram]
viewer_filter: "Standard Woo product visibility (current_user_can('read_product') for individual products; private categories hidden unless manage_woocommerce)."
```

### Acceptance criteria

- With ACF and WooCommerce deactivated, the plugin loads, runs, and
  passes its full test suite with zero `function_exists` failures.
- Activating ACF makes ACF-specific edges and attributes appear on the
  next page load.
- Deactivating ACF mid-session removes those contributions on next
  load (cache is invalidated because `_wpmd_cache_version` doesn't
  change but the source-resolved data does — the integration MUST
  also bump the cache for affected sources via `wpmd_purge_source`
  action on `(de)activate_plugin`).
- All integration code paths are covered by PHPUnit tests running
  in both "host plugin active" and "host plugin inactive" configurations.
