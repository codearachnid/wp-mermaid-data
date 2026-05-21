# 10 — Multisite

## Context

The plugin is fully multisite-aware. It can be **network-activated**
(install once, available to every site) or **per-site activated**.
Every site keeps its own charts, settings, and caches; the network
admin sees an aggregated view in the diagnostics tab.

## Decisions

### Per-site data, no network-level storage in v1

Charts (CPT), settings (option), and caches all live at the site level
(`wp_options` per blog, `wp_{blog_id}_posts` per blog, object-cache
keys salted with `get_current_blog_id()`).

No network options or sitemeta are introduced in v1. A v2 candidate is
a network-level "default chart library" that propagates to all sites.

### Network activation

Network activation runs `Activator::activate()` for each existing site
via `switch_to_blog()` / `restore_current_blog()`, and registers a
`wpmd_new_site_setup` handler on `wp_initialize_site` so newly created
sites get bootstrapped automatically.

### Cache keys salted by blog ID

`Cache\CacheStore` prepends `b{blog_id}_` to every key. This is
defensive even on single-site (where it's always `b1_`) and prevents
cross-site cache leakage on misconfigured object caches.

### Per-site uninstall semantics

When the plugin is deleted network-wide, `uninstall.php` iterates
sites and applies each site's `remove_all_data_on_uninstall` setting
independently. (Per-site discretion wins.)

## Contract

### Multisite hooks used

```yaml
on_network_activate:
  callback: "\\CodeArachnid\\WPMermaidData\\Activator::network_activate"
  body:
    - "Iterate get_sites() (paginated, 100 at a time)."
    - "For each: switch_to_blog($blog_id), Activator::activate(), restore_current_blog()."

on_new_site_created:
  hook: "wp_initialize_site"
  priority: 20
  callback: "\\CodeArachnid\\WPMermaidData\\Activator::handle_new_site"
  body:
    - "If plugin is network-active, switch_to_blog and run Activator::activate()."

on_site_deleted:
  hook: "wp_uninitialize_site"
  callback: "\\CodeArachnid\\WPMermaidData\\Deactivator::handle_site_deleted"
  body:
    - "Purge plugin caches for the deleted site (best-effort)."
```

### Capability nuance

`manage_options` is per-site. Network admins always pass
`manage_options` via `is_super_admin()`. The Settings page checks
`current_user_can( 'manage_options' )` — no need for a separate
`manage_network_options` check in v1 because there are no network
settings.

### Cache key with blog ID

```
key = "b{blog_id}_v{plugin_version}_m{mermaid_version}_chart_{chart_id}_cv{cache_version}_role_{bucket}"
```

The leading `b{blog_id}_` is the literal first segment. Object cache
groups stay constant (`wpmd`); the blog scoping happens in the key.

### Acceptance criteria

- Activating the plugin on a single site does not affect any other
  site's options, post types, or caches.
- Network activation results in the CPT being registered on every site
  in the network after a page reload on that site.
- Creating a new site (via network admin) with the plugin
  network-active results in `wpmd_settings` being seeded on the new
  site without manual intervention.
- A cache entry created on site A under blog_id=2 is invisible to a
  read on site B under blog_id=3 (verified by an integration test that
  uses `switch_to_blog`).
- The diagnostics panel on a single site never shows another site's
  errors.
