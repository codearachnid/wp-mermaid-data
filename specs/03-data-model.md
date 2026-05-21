# 03 — Data Model

## Context

Charts are stored as a custom post type (`wpmd_chart`) so they get
WP-native CRUD, REST, revisions, capability checks, and trash behavior
for free. Plugin settings are stored as a single serialized option
(via the Settings API). The plugin **does not create custom DB tables**
in v1.

## Decisions

### CPT, not options or a custom table

A CPT is the right primitive because:

- Charts are versioned, named, ownable content — exactly what posts are.
- WordPress already provides REST endpoints, capability mapping,
  trash/restore, search, and list-table UI for posts.
- A future "embed chart by reference" feature (e.g. shortcodes,
  cross-post embeds) needs stable IDs and slugs — CPT gives both.

Options are wrong for this: they don't paginate, can't be revised,
and a `wp_options` lookup of a serialized blob doesn't scale.

A custom table is overkill: there's no high-write workload, no
relational query that `wp_posts` + post-meta can't service.

### Post meta over a JSON column

Chart configuration is stored as individual post-meta keys, not a
single serialized JSON blob. This keeps the data queryable, indexable,
and inspectable in tools like the WP Admin custom-fields panel
(though all our meta keys are hidden by the leading underscore).

The exception is the source-specific configuration payload, which is
stored as a single JSON-encoded meta value (`_wpmd_source_config`)
because its shape is owned by the data source, not the plugin core.

### Revisions on, autosave off

Charts get revisions (so authors can roll back). Autosave is off —
unlike posts, an in-progress chart config is rarely worth recovering,
and autosaves would inflate the revisions table.

## Contract

### Custom post type registration

```php
register_post_type( 'wpmd_chart', [
    'label'               => __( 'Mermaid Charts', 'wp-mermaid-data' ),
    'labels'              => /* full labels array, translated */,
    'public'              => false,
    'show_ui'             => true,
    'show_in_menu'        => true,                 // top-level "Mermaid Charts"
    'show_in_rest'        => true,                 // REST enabled (see 04-rest-api.md)
    'rest_base'           => 'charts',
    'rest_namespace'      => 'wp-mermaid-data/v1',
    'menu_icon'           => 'dashicons-chart-area',
    'menu_position'       => 26,
    'capability_type'     => [ 'wpmd_chart', 'wpmd_charts' ],
    'map_meta_cap'        => true,                 // delegate to Capabilities::map (07-…)
    'supports'            => [ 'title', 'excerpt', 'author', 'revisions' ],
    'has_archive'         => false,
    'rewrite'             => false,
    'delete_with_user'    => false,
    'can_export'          => true,
    'show_in_nav_menus'   => false,
    'exclude_from_search' => true,
] );
```

### Post fields used

| Field         | Use                                                                          |
| ------------- | ---------------------------------------------------------------------------- |
| `post_title`  | Chart title (translated, user-supplied).                                     |
| `post_excerpt`| Accessibility description (becomes `aria-label` and fallback text).          |
| `post_status` | Standard. `publish` = embeddable. `private`/`draft` = author-only preview.   |
| `post_author` | The user who created the chart. Used in cap checks via `map_meta_cap`.       |
| `post_name`   | Chart slug. Used as the secondary lookup key after numeric ID.               |

### Post meta keys

All keys are hidden (leading `_`) and registered via `register_post_meta()`
so they participate in REST and capability checks.

| Meta key                    | Type    | Single | Default     | Description                                                                  |
| --------------------------- | ------- | ------ | ----------- | ---------------------------------------------------------------------------- |
| `_wpmd_source_id`           | string  | true   | `''`        | Data source ID (must match a registered DataSource::id()).                   |
| `_wpmd_source_config`       | object  | true   | `{}`        | JSON object, validated against the source's `config_schema()` on save.       |
| `_wpmd_diagram_type`        | string  | true   | `''`        | One of: `flowchart`, `erDiagram`, `mindmap`, `sequenceDiagram`, `gantt`, `sankey`, `xychart`. MUST be in the source's `supported_diagrams()`. |
| `_wpmd_diagram_options`     | object  | true   | `{}`        | Builder-specific render options (theme override, orientation, etc.).         |
| `_wpmd_cache_version`       | integer | true   | `1`         | Bumped on save to invalidate stored render caches for this chart.            |
| `_wpmd_last_render_status`  | string  | true   | `''`        | `'ok' \| 'truncated' \| 'error'`. Updated on each render. Diagnostics only.  |
| `_wpmd_last_render_error`   | string  | true   | `''`        | Last error message (logged, not displayed to anonymous viewers).             |
| `_wpmd_last_rendered_at`    | integer | true   | `0`         | Unix timestamp.                                                              |

`register_post_meta()` calls all set `'show_in_rest' => true`,
appropriate `'type'`, a `'sanitize_callback'`, and an `'auth_callback'`
that returns `current_user_can( 'edit_post', $post_id )`.

### Options (single aggregated option)

All settings live under one option (per Settings API best practice) to
minimize `wp_options` row count and let the Settings API handle
sanitization in one place.

```yaml
option_name: wpmd_settings        # autoloaded: yes (small payload)
default_value:
  schema_version: 1
  rendering:
    enabled_on_frontend: true
    allowed_post_types: []                 # empty = all public post types
  theme:
    default_theme: "default"               # default|dark|forest|neutral
    custom_css_vars: {}                    # { var_name: value }
  cache:
    ttl_seconds: 3600
    object_cache_enabled: true             # respects wp_using_ext_object_cache()
  uninstall:
    remove_all_data_on_uninstall: false    # see 16-uninstall.md
  diagnostics:
    log_errors: true
    log_retention_days: 14
```

The schema is owned by `Settings\SettingsRegistry` and migrated forward
on plugin upgrade (compare `schema_version` to current).

### Custom tables

**None in v1.**

If v2 introduces high-frequency render logging (per-view stats), a
custom table will be created via `dbDelta` in `Activator::activate()`.
That decision is deferred to [18-open-questions-and-v2-roadmap.md](18-open-questions-and-v2-roadmap.md).

### Acceptance criteria

- Creating a `wpmd_chart` via the REST API persists exactly the meta
  keys listed above and no others.
- Saving a chart with `_wpmd_source_config` that fails the source's
  JSON Schema returns a 400 and persists nothing.
- Saving a chart with `_wpmd_diagram_type` that the source doesn't
  support returns a 400.
- `_wpmd_cache_version` is incremented on every successful save
  (transition_post_status / save_post hook).
- Trashing or deleting a chart **does not** orphan rendered output in
  posts that embed it — the renderer revalidates on every render and
  produces an error surface instead.
