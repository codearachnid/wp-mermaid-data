# 12 — WP-CLI

## Context

WP-CLI commands are operator-facing tools for the cases where the admin
UI is the wrong surface: scripted cache flushes, bulk inspection,
debugging on a server with no browser. They are a deliberate v1
feature because charts can grow expensive and operators need recourse.

## Decisions

### Command namespace

All commands live under `wp mermaid <subcommand>`. The handler class is
registered with `WP_CLI::add_command( 'mermaid', Commands::class )`
gated on `defined( 'WP_CLI' ) && WP_CLI`.

### v1 subcommands

| Command                       | Purpose                                           |
| ----------------------------- | ------------------------------------------------- |
| `wp mermaid list`             | List charts (id, slug, source, status, last render). |
| `wp mermaid info <id>`        | Show a single chart's config + last render state. |
| `wp mermaid render <id>`      | Force-render a chart (bypassing cache); print Mermaid markdown. |
| `wp mermaid flush-cache [--chart=<id>] [--source=<id>]` | Flush all caches, or scoped. |
| `wp mermaid sources`          | List registered data sources + supported diagram types. |
| `wp mermaid log [--lines=50] [--level=error]` | Tail the plugin log. |
| `wp mermaid prune-log`        | Run the daily prune now.                          |
| `wp mermaid doctor`           | Diagnostic: check versions, asset files, log writability, cache backend. |

### Output respects `--format`

All commands honor WP-CLI's standard `--format=table|csv|json|yaml`
flag via `WP_CLI\Utils\format_items()` for tabular output.

### Multisite

Commands run against the current site by default. Use WP-CLI's
built-in `--url=<site>` or `--network` flag to scope across a network
(WP-CLI handles the iteration; the command body only sees the
currently-switched site).

## Contract

### `Cli\Commands`

```php
namespace CodeArachnid\WPMermaidData\Cli;

final class Commands {
    /**
     * List charts.
     *
     * ## OPTIONS
     * [--status=<status>]
     * : Filter by post_status. Default: any.
     *
     * [--source=<source_id>]
     * : Filter by data source id.
     *
     * [--format=<format>]
     * : Output format. Default: table.
     *
     * ## EXAMPLES
     *     wp mermaid list
     *     wp mermaid list --source=post_type_schema --format=json
     */
    public function list( array $args, array $assoc ): void;

    public function info( array $args, array $assoc ): void;
    public function render( array $args, array $assoc ): void;
    public function flush_cache( array $args, array $assoc ): void;       // command alias: flush-cache
    public function sources( array $args, array $assoc ): void;
    public function log( array $args, array $assoc ): void;
    public function prune_log( array $args, array $assoc ): void;         // command alias: prune-log
    public function doctor( array $args, array $assoc ): void;
}
```

### Exit codes

| Code | Meaning                                          |
| ---- | ------------------------------------------------ |
| `0`  | Success.                                         |
| `1`  | Generic failure (e.g. chart not found).         |
| `2`  | Invalid arguments / unknown flag.               |
| `3`  | Render failure (data source threw, etc.).       |
| `4`  | Cache backend unavailable / unwritable log.     |

### Acceptance criteria

- All commands register only when `WP_CLI` is defined and truthy.
- Each command supports `--help` with usage and examples via PHPDoc.
- Tabular commands respect `--format`.
- `wp mermaid doctor` exits 0 on a healthy install and non-zero with a
  human-readable diagnosis on a broken one.
- `wp mermaid render <id>` produces byte-identical output to a
  same-chart same-viewer cache-miss render via the block.
- Commands run cleanly under `--url=<site>` on multisite.
