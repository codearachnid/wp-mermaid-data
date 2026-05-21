# 14 — Build Tooling & Dev Environment

## Context

The plugin uses the standard modern WP plugin toolchain:
`@wordpress/scripts` for JS/CSS builds, Composer for PHP autoloading
and dev tools, `wp-env` for the local WP environment. CI uses the
same `wp-env` to keep dev and CI behaviorally identical.

## Decisions

### `@wordpress/scripts` for all JS/CSS

Block sources live under `block/src/`, build output goes to
`block/build/` (gitignored). The `block.json` `editorScript` /
`editorStyle` / `style` / `render` fields use the `file:./…` syntax
relative to `block.json` and are resolved by WP core's
`register_block_type_from_metadata`.

### Composer for autoloading + dev tools only

`composer.json` declares the PSR-4 namespace
(`CodeArachnid\\WPMermaidData\\` → `src/`) and dev dependencies. No
production runtime PHP dependencies in v1. If any are added later,
they MUST be scoped via [php-scoper](https://github.com/humbug/php-scoper).

### `wp-env` for local dev

`.wp-env.json` defines a single environment with:

- Core: latest stable WP (currently 6.8).
- The plugin mapped from the repo root.
- ACF and WooCommerce installable on-demand for integration testing
  (defined in `wp-env`'s `plugins` slot but commented; CI installs
  them programmatically).

A single `npm run start` boots the env, watches block sources, and
opens the editor. `npm run wp-env stop` tears it down.

### Linting & static analysis

| Tool      | Config file          | Purpose                                                  |
| --------- | -------------------- | -------------------------------------------------------- |
| PHPCS     | `phpcs.xml.dist`     | WordPress-Extra + WordPress-Docs + PSR-12 (compatible).  |
| PHPStan   | `phpstan.neon.dist`  | Level 8.                                                 |
| Psalm     | (not in v1)          | PHPStan covers the same ground; Psalm deferred.          |
| ESLint    | (from wp-scripts)    | Default WP rules.                                        |
| Stylelint | (from wp-scripts)    | Default WP rules.                                        |
| Prettier  | (from wp-scripts)    | Default WP formatting.                                   |

CI runs each on every PR. PHPCS and PHPStan block merge; the JS tools
also block merge (no warnings).

### Build artifacts in releases, not the repo

`block/build/`, `vendor/` (prod), `node_modules/`, `languages/*.json`
are all gitignored. The release zip (built by `bin/build-zip.sh`)
includes `block/build/`, scoped `vendor/`, and `.json` translations.

## Contract

### `composer.json` (essentials)

```json
{
  "name": "codearachnid/wp-mermaid-data",
  "type": "wordpress-plugin",
  "license": "GPL-3.0-or-later",
  "require": {
    "php": ">=8.2",
    "composer/installers": "^2.0"
  },
  "require-dev": {
    "phpunit/phpunit": "^10",
    "yoast/phpunit-polyfills": "^2",
    "wp-phpunit/wp-phpunit": "*",
    "wp-coding-standards/wpcs": "^3",
    "phpcompatibility/phpcompatibility-wp": "*",
    "phpstan/phpstan": "^1.11",
    "szepeviktor/phpstan-wordpress": "^1.3",
    "humbug/php-scoper": "^0.18"
  },
  "autoload": {
    "psr-4": { "CodeArachnid\\WPMermaidData\\": "src/" }
  },
  "autoload-dev": {
    "psr-4": { "CodeArachnid\\WPMermaidData\\Tests\\": "tests/" }
  },
  "scripts": {
    "lint": "phpcs",
    "lint:fix": "phpcbf",
    "analyse": "phpstan analyse",
    "test:unit": "phpunit --testsuite=unit",
    "test:integration": "phpunit --testsuite=integration",
    "test": ["@test:unit", "@test:integration"]
  },
  "config": {
    "allow-plugins": {
      "composer/installers": true,
      "dealerdirect/phpcodesniffer-composer-installer": true
    }
  }
}
```

> Note: `license` here will be reconciled with the open question in
> [15-release-versioning-and-distribution.md](15-release-versioning-and-distribution.md).

### `package.json` (essentials)

```json
{
  "name": "wp-mermaid-data",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "wp-scripts build --webpack-src-dir=block/src --output-path=block/build && npm run copy-mermaid",
    "start": "wp-scripts start --webpack-src-dir=block/src --output-path=block/build",
    "copy-mermaid": "node bin/copy-mermaid.mjs",
    "lint:js": "wp-scripts lint-js block/src tests/jest",
    "lint:css": "wp-scripts lint-style 'block/src/**/*.{css,scss}'",
    "format": "wp-scripts format block/src tests/jest",
    "test": "wp-scripts test-unit-js",
    "test:e2e": "playwright test",
    "wp-env": "wp-env",
    "i18n:pot": "wp i18n make-pot . languages/wp-mermaid-data.pot --domain=wp-mermaid-data",
    "i18n:json": "wp i18n make-json languages/ --no-purge"
  },
  "devDependencies": {
    "@wordpress/scripts": "^28",
    "@wordpress/env": "^10",
    "@wordpress/e2e-test-utils-playwright": "^1",
    "@playwright/test": "^1",
    "mermaid": "11.x.x"
  }
}
```

### `.wp-env.json`

```json
{
  "core": "WordPress/WordPress#6.8",
  "plugins": [ "." ],
  "config": {
    "WP_DEBUG": true,
    "WP_DEBUG_LOG": true,
    "WP_DEBUG_DISPLAY": false,
    "SCRIPT_DEBUG": true
  },
  "mappings": {
    "wp-content/uploads/wp-mermaid-data": "./tests/uploads-fixture"
  }
}
```

### `phpcs.xml.dist` (highlights)

```xml
<?xml version="1.0"?>
<ruleset name="WP Mermaid Data">
  <description>WPCS + PSR-12 compatible.</description>
  <file>src/</file>
  <file>tests/</file>
  <file>wp-mermaid-data.php</file>
  <file>uninstall.php</file>

  <arg value="psn"/>
  <arg name="extensions" value="php"/>

  <rule ref="WordPress-Core"/>
  <rule ref="WordPress-Docs"/>
  <rule ref="WordPress-Extra"/>
  <rule ref="PHPCompatibilityWP"/>
  <config name="testVersion" value="8.2-"/>

  <rule ref="WordPress.WP.I18n">
    <properties>
      <property name="text_domain" type="array" value="wp-mermaid-data"/>
    </properties>
  </rule>

  <rule ref="WordPress.NamingConventions.PrefixAllGlobals">
    <properties>
      <property name="prefixes" type="array" value="wpmd,CodeArachnid\WPMermaidData"/>
    </properties>
  </rule>
</ruleset>
```

### `phpstan.neon.dist`

```yaml
parameters:
  level: 8
  paths:
    - src
    - tests
  bootstrapFiles:
    - vendor/szepeviktor/phpstan-wordpress/bootstrap.php
  ignoreErrors: []
```

### Release zip layout

`bin/build-zip.sh` produces `dist/wp-mermaid-data.zip` containing:

```
wp-mermaid-data/
├── wp-mermaid-data.php
├── uninstall.php
├── readme.txt
├── LICENSE
├── languages/                    (.pot + .json)
├── block/build/                  (compiled JS/CSS)
├── src/                          (PHP source)
├── vendor/                       (prod, scoped, autoload only)
└── assets/                       (icons, mermaid.min.js)
```

Excluded: `tests/`, `specs/`, `bin/`, `.github/`, `node_modules/`,
`block/src/`, `.wp-env.json`, `composer.lock`, `package-lock.json`,
`.DS_Store`.

### Acceptance criteria

- `composer install && npm install && npm run build` on a clean clone
  produces a working plugin loadable in WP without errors.
- `composer lint` and `composer analyse` return zero issues on the
  initial scaffold.
- `bin/build-zip.sh` produces a zip that, when uploaded via WP Admin
  Plugins → Add New → Upload, installs and activates cleanly on a
  fresh WP 6.8 + PHP 8.2 site.
- `npm run wp-env start` boots in under 90s on a warm Docker.
