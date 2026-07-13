# 16 — Uninstall

## Context

When the user clicks "Delete" in the WP Admin Plugins screen, WordPress
runs the plugin's `uninstall.php`. This is the only chance the plugin
has to clean up after itself. The decision is what counts as "after
itself" — most plugins err one of two wrong ways: deleting user data
without consent (destructive) or leaving piles of orphaned data forever
(messy).

## Decisions

### Default: keep data; opt in to full deletion

`uninstall.php` reads the `wpmd_settings` option's
`uninstall.remove_all_data_on_uninstall` flag. Default is `false`.

- `false` → uninstall is a **no-op** for data. Charts (CPT), settings,
  caches, and logs all remain. Re-installing the plugin restores full
  functionality with all prior content intact.
- `true` → uninstall removes **everything** the plugin created:
  CPT posts (and their revisions, postmeta), the `wpmd_settings`
  option, all transients with the `wpmd_t_` prefix, the object-cache
  group, the log directory.

The Settings page surfaces this flag prominently in the Diagnostics
section so users see and consent to it before they uninstall.

### Multisite uninstall is per-site

Per [10-multisite.md](10-multisite.md), the plugin's data lives at the
site level. `uninstall.php` iterates sites (when network-uninstalling)
and applies each site's own flag value. This respects per-site admin
discretion.

### Capability scoping is irrelevant in `uninstall.php`

By the time `uninstall.php` runs, WP has already verified that the
user clicking Delete has `delete_plugins`. No further cap check is
needed inside `uninstall.php`. The `WP_UNINSTALL_PLUGIN` constant check
remains as defense-in-depth.

### No prompts, no UI

`uninstall.php` runs without a UI. We do not attempt to prompt the
user mid-uninstall. The "consent" UI is the Settings page checkbox
that the user toggled (or didn't) before clicking Delete.

## Contract

### `uninstall.php` skeleton

```php
<?php
/**
 * Uninstall handler for WP Mermaid Data.
 *
 * Behavior is determined by wpmd_settings['uninstall']['remove_all_data_on_uninstall'].
 */
defined( 'WP_UNINSTALL_PLUGIN' ) || exit;

require_once __DIR__ . '/vendor/autoload.php';

use CodeArachnid\WPMermaidData\Uninstaller;

if ( is_multisite() ) {
    $site_ids = get_sites( [ 'fields' => 'ids', 'number' => 0 ] );
    foreach ( $site_ids as $site_id ) {
        switch_to_blog( $site_id );
        ( new Uninstaller() )->run_for_current_site();
        restore_current_blog();
    }
} else {
    ( new Uninstaller() )->run_for_current_site();
}
```

### `\CodeArachnid\WPMermaidData\Uninstaller`

```php
final class Uninstaller {
    public function run_for_current_site(): void {
        $opts = get_option( 'wpmd_settings', [] );
        $remove = (bool) ( $opts['uninstall']['remove_all_data_on_uninstall'] ?? false );
        if ( ! $remove ) {
            return;
        }
        $this->delete_charts();
        $this->delete_settings();
        $this->delete_transients();
        $this->flush_object_cache();
        $this->delete_logs();
    }

    private function delete_charts(): void { /* WP_Query on wpmd_chart, wp_delete_post( $id, true ) on each */ }
    private function delete_settings(): void { /* delete_option( 'wpmd_settings' ); */ }
    private function delete_transients(): void { /* DELETE FROM wp_options WHERE option_name LIKE 'wpmd_t_%' OR '_transient_wpmd_t_%' */ }
    private function flush_object_cache(): void { /* wp_cache_flush_group( 'wpmd' ) when available, else best-effort */ }
    private function delete_logs(): void { /* rm -r wp-content/uploads/wp-mermaid-data/ */ }
}
```

### What is *not* deleted, even with the flag on

- Posts authored by users that contain `[wp_mermaid_chart]` shortcodes
  or `wp-mermaid-data/chart` block markers. The shortcode/block
  references become inert (the chart no longer resolves), but the
  surrounding post content is not modified.
- Capabilities added to roles. (None are added persistently — see
  [07-security-and-permissions.md](07-security-and-permissions.md);
  capabilities are granted via `map_meta_cap`, not stored in the DB.)
- WP rewrite rules. (Flushed on deactivation; nothing to clean up.)

### Acceptance criteria

- Uninstalling the plugin with the flag `false` leaves the
  `wpmd_chart` CPT posts intact in the DB.
- Uninstalling with the flag `true` removes every row created by the
  plugin (verified by a `wp_options` LIKE query and a `wp_posts`
  count for `post_type = 'wpmd_chart'`).
- On multisite, uninstalling reads each site's own flag and does not
  cross-contaminate.
- `uninstall.php` itself does not produce any PHP notices/errors and
  completes in under 30s on a site with 1,000 charts.
