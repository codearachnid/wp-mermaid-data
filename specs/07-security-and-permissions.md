# 07 — Security & Permissions

## Context

This is the single most important spec in the folder. WordPress plugins
account for a large share of WordPress security incidents; the goal here
is to make insecure code visibly wrong by giving every concern a named
helper, a hook checkpoint, and a test.

The threat model assumes:

- The plugin is installed on a multi-author site with editors and
  contributors of varying trust.
- The frontend is reachable by anonymous attackers.
- Some WP installs run on shared hosts with no external object cache.
- Data sources may be extended by third-party developers whose code
  quality we cannot vouch for.

## Decisions

### Capability model

| Capability                | Granted to (default WP roles)      | Used for                                                   |
| ------------------------- | ---------------------------------- | ---------------------------------------------------------- |
| `edit_wpmd_chart`         | Editor, Author (own)               | Edit a single chart (mapped to `edit_post` for the chart). |
| `read_wpmd_chart`         | Everyone (via `read`)              | View a chart's data.                                       |
| `delete_wpmd_chart`       | Editor, Author (own)               | Delete a chart.                                            |
| `edit_wpmd_charts`        | Editor, Author                     | Access the CPT admin screens.                              |
| `edit_others_wpmd_charts` | Editor                             | Edit other users' charts.                                  |
| `publish_wpmd_charts`     | Editor, Author                     | Set chart to `publish`.                                    |
| `read_private_wpmd_charts`| Editor                             | View `private`-status charts.                              |
| `delete_others_wpmd_charts` | Editor                           | Delete other users' charts.                                |
| `delete_published_wpmd_charts` | Editor, Author (own)          | Trash published charts.                                    |
| `manage_options`          | Administrator                      | Access plugin Settings page; flush cache.                  |

Mapping is implemented in `Support\Capabilities::map( $caps, $cap, $user_id, $args )`
hooked on `map_meta_cap`, **not** by inserting caps into the database
on activation. This lets uninstall be clean and lets capability
inheritance work via `map_meta_cap`.

### Nonces — every state-changing surface

| Surface                  | Nonce action                     | Verification helper                  |
| ------------------------ | -------------------------------- | ------------------------------------ |
| REST API                 | `wp_rest`                        | Built-in (`rest_cookie_check_errors`)|
| Settings page form       | `wpmd_settings`                  | `check_admin_referer`                |
| Cache-flush button       | `wpmd_flush_cache`               | `check_admin_referer`                |
| Uninstall-data toggle    | `wpmd_settings` (same form)      | `check_admin_referer`                |

Block editor uses the standard `X-WP-Nonce` flow handled by `apiFetch`.

### Sanitization & escaping rules

**Inputs:**

- All REST inputs are first checked against a JSON Schema declared in
  the route registration. WP's REST controller rejects on mismatch.
- All settings inputs go through `Settings\SettingsRepository::sanitize()`
  which calls per-key sanitizers (`sanitize_text_field`, `absint`,
  `rest_sanitize_boolean`, custom validators).
- Shortcode attributes pass through `shortcode_atts` with defaults +
  per-attribute sanitizers (`absint( $atts['id'] )`, `sanitize_title( $atts['slug'] )`).

**Database queries:**

- All custom `$wpdb` queries MUST use `$wpdb->prepare()` with
  placeholders. **No** string-concatenated SQL.
- Prefer `WP_Query`, `get_terms()`, `wp_get_nav_menu_items()`, and
  other WP-native APIs over direct SQL. Direct SQL is allowed only
  where a WP API is missing.
- `WP_Query` instances MUST set `no_found_rows => true`,
  `update_post_meta_cache => false`, `update_post_term_cache => false`
  unless the query genuinely needs those.

**Outputs:**

- All chart HTML passes through `wp_kses_post()` with a custom
  allowed-tags array that includes `<pre class="mermaid">` and the
  ARIA attributes Mermaid relies on.
- Mermaid label text inside builders MUST go through
  `Mermaid\MermaidEscape::label( string )`, which escapes Mermaid
  control characters (`"`, `'`, `(`, `)`, `[`, `]`, `{`, `}`, `|`,
  `;`, newline) and limits length to 200 chars.
- Mermaid identifier (node ID) text MUST go through
  `Mermaid\MermaidEscape::identifier( string )`, which strips to
  `[A-Za-z0-9_]` and prefixes with `n_` if empty.
- All attribute values in rendered HTML use `esc_attr()`.
- All URL outputs use `esc_url()`.

### View-time capability checks

The render path re-checks capabilities on **every** render — never
trusts cache contents to be safe to show, never trusts save-time caps.

```php
// In Render\ChartRenderer::render():
if ( ! current_user_can( 'read_post', $chart_post->ID ) ) {
    return $this->errorSurface->forbidden( $viewer );
}
// Source's query() ALSO receives $viewer and applies its own filtering.
```

The cache key embeds the viewer-role bucket
([06-rendering-and-caching.md](06-rendering-and-caching.md#viewer-role-bucket-privacy--cache-cardinality-balance))
so a cache hit cannot return data the viewer wasn't entitled to.

### Failure UX

```yaml
on_render_failure:
  anonymous_viewer:
    - "Return an empty <figure> with data-wpmd-status='error'."
    - "Do NOT print the error message."
    - "Do NOT print stack traces, file paths, or query details."
  logged_in_without_edit_posts:
    - "Same as anonymous (silent fail)."
  logged_in_with_edit_posts:
    - "Render a visible notice with the error category (e.g. 'Chart source not found', 'Mermaid render failed', 'Results truncated')."
    - "Do NOT print stack traces. Provide a 'See diagnostics' link to the Settings page."
  always:
    - "Log to plugin logger (see Support\\Logger and 11-i18n-and-accessibility.md only for UI strings)."
    - "Increment diagnostics counters."
```

### Disallowed code patterns (caught by static analysis)

The phpcs ruleset enforces:

- No `eval()`, `create_function()`, `assert()` with string args.
- No `extract()` on untrusted arrays.
- No `unserialize()` (use JSON).
- No `$_GET`/`$_POST`/`$_REQUEST`/`$_COOKIE` reads outside the REST
  controllers and form-handling helpers (which sanitize).
- No `printf( $user_input )` (format-string injection).
- No `echo` of unescaped variables (`WordPress.Security.EscapeOutput`).
- No direct file includes from user-controllable paths.

### Defensive constants

```php
// In wp-mermaid-data.php, top of file:
defined( 'ABSPATH' ) || exit;
```

…in every PHP file under `src/` to prevent direct web access if a
misconfigured server serves them as plain text.

## Contract

### `Support\Capabilities`

```php
final class Capabilities {
    public const EDIT_CHART          = 'edit_wpmd_chart';
    public const READ_CHART          = 'read_wpmd_chart';
    public const DELETE_CHART        = 'delete_wpmd_chart';
    public const EDIT_CHARTS         = 'edit_wpmd_charts';
    public const EDIT_OTHERS         = 'edit_others_wpmd_charts';
    public const PUBLISH             = 'publish_wpmd_charts';
    public const READ_PRIVATE        = 'read_private_wpmd_charts';
    public const DELETE_OTHERS       = 'delete_others_wpmd_charts';
    public const DELETE_PUBLISHED    = 'delete_published_wpmd_charts';

    /** @return array<string,string[]> primitive cap → derived caps */
    public static function map( array $caps, string $cap, int $user_id, array $args ): array;

    /** Convenience: viewer-role bucket per 06-rendering-and-caching.md. */
    public static function role_bucket( \WP_User $user ): string;
}
```

### Render error surface

```php
namespace CodeArachnid\WPMermaidData\Render;

final class ErrorSurface {
    public function forbidden(  \WP_User $viewer ): string;
    public function not_found(  \WP_User $viewer ): string;
    public function source_error( \WP_User $viewer, string $sanitized_message ): string;
    public function truncated(  \WP_User $viewer, int $node_count, int $cap ): string;
}
```

### Acceptance criteria

- Every PHP file in `src/` starts with `defined('ABSPATH') || exit;`
  (CI grep check).
- Zero phpcs warnings/errors at the configured ruleset (CI blocks on
  any).
- A REST endpoint hit without a valid nonce **AND** without a valid
  application-password auth fails with 401/403 (verified by PHPUnit
  integration test).
- A logged-out user GET-ing a page with a chart embedded against a
  `private`-status `wpmd_chart` receives the empty error surface and
  **no** information leakage in the HTML, headers, or HTTP status.
- Static analysis test: no production code references `$_GET`,
  `$_POST`, `$_REQUEST`, or `$_COOKIE` directly (allowlisted file list
  if a future need arises).
- All built-in sources have a PHPUnit test that runs them as an
  anonymous user and asserts no private content appears in the
  resulting graph.
