# 06 — Rendering & Caching

## Context

The render pipeline turns a stored chart definition into HTML that the
browser renders as an SVG. Mermaid is a client-side JavaScript library;
the plugin generates Mermaid markdown server-side and the bundled
`mermaid.js` renders it on `DOMContentLoaded`. To avoid re-running data
queries on every pageview, the generated Mermaid markdown is cached
per chart, per viewer-role bucket.

## Decisions

### Pipeline overview

```
chart (CPT)
  → DataSource::query( config, viewer )      ← respects caps
      → Graph
          → DiagramBuilder::build( graph, options )
              → Mermaid markdown (string)
                  → CacheStore::set( key, markdown, ttl )
                      → wrap in <pre class="mermaid">…</pre>
                          → enqueue mermaid.js + frontend init
                              → browser renders SVG
```

### Cache key derivation

A cache entry is uniquely identified by the tuple:

```
(chart_id, cache_version, viewer_role_bucket, mermaid_lib_version, plugin_version)
```

- `chart_id` — `wpmd_chart` post ID.
- `cache_version` — `_wpmd_cache_version` meta, bumped on save.
- `viewer_role_bucket` — see below.
- `mermaid_lib_version` — pinned constant in code.
- `plugin_version` — pinned constant in code.

Bumping the plugin or Mermaid version implicitly invalidates all
cached output without manual flushing.

### Viewer role bucket (privacy / cache cardinality balance)

Per-user caching would shred the cache; per-anonymous caching would
leak data. The compromise: bucket users by capability profile.

| Bucket          | Membership                                     |
| --------------- | ---------------------------------------------- |
| `anon`          | Not logged in.                                 |
| `subscriber`    | Logged in, lacks `edit_posts`.                 |
| `contributor`   | Has `edit_posts`, lacks `publish_posts`.       |
| `author`        | Has `publish_posts`, lacks `edit_others_posts`.|
| `editor`        | Has `edit_others_posts`, lacks `manage_options`. |
| `admin`         | Has `manage_options`.                          |

This is a coarse approximation. Sources that need finer granularity
(e.g. private CPT visibility per user) MUST opt out of caching by
returning `false` from `cacheable()` on the source (default `true`).
The renderer then skips the cache for that source entirely.

### Cache store: object cache + transient fallback

`Cache\CacheStore` writes to `wp_cache_set( $key, $value, 'wpmd', $ttl )`
when an external object cache is detected (`wp_using_ext_object_cache()`),
otherwise falls back to `set_transient( "wpmd_t_{$key}", $value, $ttl )`.

Default TTL: 3600s (1h). Admin-configurable via Settings ([08-settings-page.md](08-settings-page.md)).

### Cache invalidation

```yaml
event_invalidation:
  save_post_wpmd_chart:   "bump _wpmd_cache_version for the chart"
  delete_post:            "purge chart's cache key family"
  registered_post_type:   "purge all caches for source 'post_type_schema'"
  registered_taxonomy:    "purge all caches for source 'post_type_schema' AND 'taxonomy_hierarchy'"
  created_term:           "purge taxonomy_hierarchy caches for that taxonomy"
  edited_term:            "purge taxonomy_hierarchy caches for that taxonomy"
  deleted_term:           "purge taxonomy_hierarchy caches for that taxonomy"
  wp_update_nav_menu:     "purge nav_menu caches for that menu"
  save_post:              "purge post_relationships caches that contain this post ID"
ttl_fallback: "All caches honor TTL even if no event fires."
manual_flush: "Settings page button + WP-CLI command (see 12-wp-cli.md)."
```

### Asset enqueueing

Lazy. Mermaid is only loaded on pages that actually rendered a chart.
This is implemented by having both the block render callback and the
shortcode handler call `Render\AssetEnqueuer::ensureEnqueued()`,
which:

1. Records the need in a request-scoped flag.
2. Hooks into `wp_enqueue_scripts` (frontend) or `admin_enqueue_scripts`
   (admin previews) on a late priority (`PHP_INT_MAX - 1`) to call
   `wp_enqueue_script('wpmd-mermaid')` and `wp_enqueue_script('wpmd-frontend')`.
3. If the hook has already fired (rendering during `wp_footer`,
   for example), it falls back to printing the script tags inline.

### Frontend init script

The init script is small (<2KB minified) and:

1. Imports the bundled Mermaid (registered as a separate handle so it
   can be `defer`red).
2. Configures Mermaid with the resolved theme (resolution order:
   block attribute → chart meta → plugin setting → `default`).
3. Calls `mermaid.run({ querySelector: 'pre.mermaid[data-wpmd]' })`.
4. Sets ARIA attributes on the resulting `<svg>` from the chart's
   `excerpt` (see [11-i18n-and-accessibility.md](11-i18n-and-accessibility.md)).

### Server-rendered output shape

```html
<figure
    class="wp-block-wp-mermaid-data-chart wpmd-chart"
    data-wpmd-chart-id="123"
    data-wpmd-status="ok"
>
    <pre class="mermaid" data-wpmd>
flowchart LR
  A[Post] --> B[(Meta)]
    </pre>
    <figcaption class="wpmd-chart__caption">Chart title</figcaption>
</figure>
```

If `status` is `truncated`, an additional `<small class="wpmd-chart__notice">`
is rendered for users with `edit_posts` (per [07-security-and-permissions.md](07-security-and-permissions.md)).

## Contract

### `Render\ChartRenderer::render`

```php
namespace CodeArachnid\WPMermaidData\Render;

final class ChartRenderer {
    /**
     * @param \WP_Post $chart_post  A wpmd_chart post.
     * @param array    $attrs       Block attributes / shortcode-derived attrs (theme override, etc.).
     * @param \WP_User|null $viewer Defaults to current user.
     * @return string               Sanitized HTML to inject into post content.
     */
    public function render( \WP_Post $chart_post, array $attrs = [], ?\WP_User $viewer = null ): string;
}
```

Render flow:

1. `current_user_can( 'read_post', $chart_post->ID )` — fail → error surface.
2. Resolve source from `_wpmd_source_id` → registry lookup. Unknown → error surface + log.
3. Resolve diagram builder from `_wpmd_diagram_type` → registry lookup.
4. Compute cache key.
5. `CacheStore::get` → on miss, run source query + builder + `CacheStore::set`.
6. Update `_wpmd_last_render_status`, `_wpmd_last_render_error`, `_wpmd_last_rendered_at`.
7. Wrap in HTML envelope; ensure assets enqueued; return.

### `Cache\CacheStore`

```php
interface CacheStoreInterface {
    public function get( string $key ): mixed;
    public function set( string $key, mixed $value, int $ttl ): bool;
    public function delete( string $key ): bool;
    public function delete_group( string $group ): bool;    // best-effort; transient fallback iterates by prefix
}
```

Implementations: `ObjectCacheStore` (preferred), `TransientCacheStore` (fallback).

### Mermaid bundling

```yaml
mermaid:
  version_pinned: "11.x.y"                    # exact pin set during scaffolding
  bundle_path: "assets/mermaid/mermaid.min.js"
  source_attribution: "node_modules/mermaid/dist/mermaid.min.js, copied by `npm run build` via wp-scripts post-build script"
  handle: wpmd-mermaid
  loading: defer
  loaded_only_when_chart_present_on_page: true
```

### Acceptance criteria

- A page with zero charts MUST NOT enqueue `wpmd-mermaid` or `wpmd-frontend`.
- The cache hit ratio for an unchanging chart on an unchanging WP DB,
  viewed by users in the same role bucket, MUST be 1.0 after warm-up.
- Bumping `_wpmd_cache_version` on save invalidates that chart's entries
  across all role buckets without affecting other charts.
- Mermaid renders the chart with no console errors on the latest two
  stable Chrome, Firefox, and Safari major versions.
- Diagram theme resolves in the documented order; no theme means the
  Mermaid default (no `init` directive emitted).
