# 11 — i18n, Accessibility & Logging

## Context

The plugin must work for users in any language and for users relying on
assistive technology. It also needs a small in-plugin logger for
operator diagnostics, separate from the WP debug log. Grouping these
together because they share a guiding principle: *every string that
reaches a human MUST be both translatable and accessible*.

## Decisions

### Internationalization

All user-facing strings use WP's translation APIs (`__()`, `_e()`,
`esc_html__`, `_n()`, etc.) with the textdomain `wp-mermaid-data`. The
plugin generates and ships a `.pot` file at `languages/wp-mermaid-data.pot`.
The textdomain is loaded **on `init`** (per WP 6.7+ guidance — earlier
loading is now a `_doing_it_wrong` notice).

JS strings use `@wordpress/i18n` (`__`, `_n`, `sprintf`); the build
toolchain produces the JSON translation files via
`wp i18n make-json languages/` in CI.

The plugin name in the header MUST NOT be translated via the textdomain
(WordPress core uses the file header literally for some operations).

### Accessibility

Mermaid renders SVGs but does not by default expose them to assistive
tech well. Per chart, the plugin wraps the SVG output with:

- `role="img"` on the `<figure>`.
- `aria-label` derived from the chart's `post_title`, overridable per
  block instance via `captionOverride` attribute.
- A visually-hidden `aria-describedby` reference pointing to the
  chart's `post_excerpt` (the "accessibility description" field).
- A `<noscript>` fallback that renders the `post_excerpt` and the
  chart title in case JS is disabled.

All admin UI controls are reachable and operable via keyboard. The
Settings page passes an automated axe-core check in CI. The block
editor's chart picker is keyboard-accessible (uses
`@wordpress/components`' built-in primitives, not bespoke widgets).

### RTL

`@wordpress/scripts` generates `*-rtl.css` companions automatically
from authored stylesheets. The build script copies them into `build/`
and the asset enqueuer registers them with the `'rtl_css'` flag.
No manual RTL stylesheet authoring is required for v1.

### Color contrast and themes

The four default Mermaid themes (`default`, `dark`, `forest`, `neutral`)
have been audited at the Mermaid project level; we trust them for v1.
When custom CSS variables are set in the Settings page, the Settings
page presents a soft warning if a likely-low-contrast pair is detected
(text vs background). This is advisory, not enforced.

### Logging

A small in-plugin logger writes structured entries to a custom log
file (`wp-content/uploads/wp-mermaid-data/logs/wpmd.log`, created on
first use with `0640` perms and an `.htaccess` `Deny from all`). The
log is rotated daily; entries older than the configured retention
(`diagnostics.log_retention_days`, default 14) are purged by a daily
cron event.

The logger has standard levels (`debug`, `info`, `notice`, `warning`,
`error`, `critical`). `debug` is suppressed unless `WP_DEBUG === true`.

The logger is **separate** from `error_log()` so operators can find
plugin-specific issues without scanning the whole PHP error log. The
Diagnostics panel reads the last 50 entries.

## Contract

### Textdomain loading

```php
// In Plugin::bootstrap(), hooked to 'init':
add_action( 'init', function (): void {
    load_plugin_textdomain(
        'wp-mermaid-data',
        false,
        dirname( plugin_basename( $this->plugin_file ) ) . '/languages'
    );
}, 0 ); // Priority 0 to ensure other init handlers see translations.
```

### Accessibility wrapper

```html
<figure
    role="img"
    aria-label="Order pipeline — 7-day overview"
    aria-describedby="wpmd-chart-123-desc"
    class="wp-block-wp-mermaid-data-chart wpmd-chart"
    data-wpmd-chart-id="123"
    data-wpmd-status="ok"
>
    <pre class="mermaid" data-wpmd>…</pre>
    <span id="wpmd-chart-123-desc" class="screen-reader-text">
      A flowchart showing the seven stages of order fulfillment with edge
      counts representing average daily throughput.
    </span>
    <noscript>
      <p>Order pipeline — 7-day overview</p>
      <p>A flowchart showing the seven stages of order fulfillment…</p>
    </noscript>
    <figcaption class="wpmd-chart__caption">Order pipeline</figcaption>
</figure>
```

### `Support\Logger`

```php
final class Logger {
    public function debug(    string $message, array $context = [] ): void;
    public function info(     string $message, array $context = [] ): void;
    public function notice(   string $message, array $context = [] ): void;
    public function warning(  string $message, array $context = [] ): void;
    public function error(    string $message, array $context = [] ): void;
    public function critical( string $message, array $context = [] ): void;

    /** @return array<int,array{ts:int,level:string,message:string,context:array}> */
    public function tail( int $count = 50 ): array;

    /** Daily cron callback. */
    public function prune(): void;
}
```

Log line format (JSON Lines):

```
{"ts":1747879200,"level":"error","message":"Source 'foo' threw","context":{"chart_id":42,"exception_class":"…","blog_id":1}}
```

### Acceptance criteria

- `wp i18n make-pot . languages/wp-mermaid-data.pot` produces a complete
  `.pot` containing every translatable string in PHP and JS.
- Textdomain is loaded on `init`, not earlier (verified by absence of
  `_doing_it_wrong` notices in WP_DEBUG mode).
- Every block, shortcode, and admin output passes an automated axe-core
  scan with zero critical or serious violations.
- The Settings page is fully usable with keyboard-only navigation; the
  block editor's chart picker is fully usable with screen readers
  (NVDA/VoiceOver smoke-tested manually before v1 release).
- The log file is created with `0640` permissions and a
  `.htaccess` deny-all in the same directory.
- Daily log pruning removes entries older than the configured retention.
