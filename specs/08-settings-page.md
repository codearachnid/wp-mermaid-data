# 08 — Settings Page

## Context

A single Settings page lives at **Settings → Mermaid Data** in WP Admin.
It uses WordPress's Settings API (no React admin app in v1) for
consistency with WP-core admin UI, easy translatability, and minimal
JS footprint. The single aggregated option (`wpmd_settings`) keeps
`wp_options` clean.

## Decisions

### Settings API, not a SPA

WP Settings API is good enough for this surface. It:

- Renders forms with proper labels and screen-reader support.
- Handles nonce + form submit + redirect-back automatically.
- Is what every WP admin recognizes.

A SPA would add a build target, a REST surface for settings, and an
accessibility re-implementation. Not worth it in v1.

### Four sections

1. **Rendering** — frontend toggle, allowed post types.
2. **Appearance** — default Mermaid theme, custom CSS variables.
3. **Cache** — TTL, flush button.
4. **Diagnostics** — read-only panel showing version, registered
   sources, recent errors. Also: the uninstall-data toggle (so users
   see and consent to data deletion before they uninstall).

### Cache flush is a separate POST handler

A button in the Cache section POSTs to `admin-post.php` with action
`wpmd_flush_cache`, nonce-verified, capability-checked, idempotent.
This avoids weird form submissions for a button that's semantically a
"do something" action, not a "save settings" action.

### Diagnostics is read-only and bounded

The diagnostics panel reads from the plugin's internal logger
(see [11-i18n-and-accessibility.md](11-i18n-and-accessibility.md))
and limits to the last 50 error entries. It does not page or filter.
For more, users use WP-CLI ([12-wp-cli.md](12-wp-cli.md)) or check
`error_log` directly.

## Contract

### Menu registration

```php
add_options_page(
    __( 'Mermaid Data', 'wp-mermaid-data' ),
    __( 'Mermaid Data', 'wp-mermaid-data' ),
    'manage_options',
    'wp-mermaid-data',
    [ SettingsPage::class, 'render' ]
);
```

### Settings registration (via `register_setting` + `add_settings_section` + `add_settings_field`)

```yaml
option_group:  wpmd_settings
option_name:   wpmd_settings
sanitize_callback: "\\CodeArachnid\\WPMermaidData\\Settings\\SettingsRepository::sanitize"

sections:
  wpmd_rendering:
    title: "Rendering"
    description: "Control where and how charts appear on the frontend."
    fields:
      enabled_on_frontend:
        type: checkbox
        label: "Enable frontend rendering"
        default: true
      allowed_post_types:
        type: multicheck
        label: "Render charts in these post types"
        options: "<all public post types, dynamic>"
        default: []          # empty = all
        description: "Empty = all public post types."

  wpmd_appearance:
    title: "Appearance"
    fields:
      default_theme:
        type: select
        label: "Default Mermaid theme"
        options: [default, dark, forest, neutral]
        default: default
      custom_css_vars:
        type: keyvalue_textarea
        label: "Custom Mermaid theme variables"
        placeholder: "primaryColor=#3858E9\nbackgroundColor=#ffffff"
        validator: "Only Mermaid-recognized var names; per-line key=value."

  wpmd_cache:
    title: "Cache"
    fields:
      ttl_seconds:
        type: number
        label: "Cache TTL (seconds)"
        min: 60
        max: 86400
        default: 3600
      object_cache_enabled:
        type: checkbox
        label: "Use external object cache when available"
        default: true
      flush_button:
        type: action_button     # custom field renderer
        label: "Flush all chart caches"
        action: wpmd_flush_cache
        nonce_action: wpmd_flush_cache

  wpmd_diagnostics:
    title: "Diagnostics"
    fields:
      mermaid_version: { type: readonly_text }
      plugin_version:  { type: readonly_text }
      registered_sources: { type: readonly_list }     # source id + label
      recent_errors:      { type: readonly_table }    # last 50 from logger
      remove_all_data_on_uninstall:
        type: checkbox
        label: "Remove all plugin data on uninstall"
        default: false
        description: "If checked, deleting this plugin will permanently remove all charts, settings, caches, and logs."
```

### Form lifecycle

```yaml
GET /wp-admin/options-general.php?page=wp-mermaid-data:
  - "Render via SettingsPage::render(); calls settings_fields('wpmd_settings') + do_settings_sections('wp-mermaid-data')."

POST options.php (Settings API target):
  - "WP verifies the wpmd_settings nonce automatically."
  - "WP calls SettingsRepository::sanitize($input) which:"
  - "  - merges with current option, key-by-key"
  - "  - enforces per-key type and range"
  - "  - drops unknown keys (whitelist)"
  - "  - returns the cleaned array"
  - "WP writes wpmd_settings option."

POST admin-post.php?action=wpmd_flush_cache:
  - "check_admin_referer('wpmd_flush_cache')."
  - "current_user_can('manage_options') → else wp_die(403)."
  - "Cache\\CacheStore::delete_group('wpmd')."
  - "Redirect back to settings page with ?wpmd_flushed=1."
  - "Settings page reads ?wpmd_flushed and renders an admin notice."
```

### `Settings\SettingsRepository`

```php
final class SettingsRepository {
    public const OPTION_NAME = 'wpmd_settings';

    /** @return array<string,mixed> Fully-populated settings (defaults merged). */
    public function all(): array;

    /** Get one key with dot-path support (e.g. 'cache.ttl_seconds'). */
    public function get( string $path, mixed $default = null ): mixed;

    /** Atomic update of a subset (validated). */
    public function update( array $partial ): bool;

    /** Callback registered as the option's sanitize_callback. */
    public static function sanitize( array $input ): array;

    /** Schema migration on plugin upgrade. */
    public function migrate( int $from, int $to ): void;
}
```

### Acceptance criteria

- Settings page renders without JS errors and is fully usable with
  JavaScript disabled.
- All fields have associated `<label for=…>` and pass an automated
  axe-core check.
- Submitting the form persists exactly the documented keys; no extra
  keys leak into `wp_options`.
- Flush-cache button is a POST, has a nonce, and is rate-limited to
  once per second per user (by a transient).
- Diagnostics panel does not run any data-source query; it only reads
  the cache index and logger.
- Toggling `remove_all_data_on_uninstall` updates the persisted option
  and is read by `uninstall.php` (see [16-uninstall.md](16-uninstall.md)).
