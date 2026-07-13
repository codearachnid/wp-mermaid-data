# 13 — Testing

## Context

The plugin commits to a full testing pyramid in v1: unit and integration
tests in PHP via PHPUnit + the WordPress test framework, unit tests for
the block JS via Jest, and end-to-end tests for the editor/frontend
golden path via Playwright. All tests run in CI on every PR.

## Decisions

### Three test suites, three runners

| Suite           | Runner                                  | Lives in                | Targets                                              |
| --------------- | --------------------------------------- | ----------------------- | ---------------------------------------------------- |
| PHP unit        | PHPUnit 10                              | `tests/phpunit/unit/`   | Pure-function PHP, no WP bootstrap.                  |
| PHP integration | PHPUnit 10 + WP test framework + wp-env | `tests/phpunit/integration/` | Code that needs `wpdb`, hooks, CPT, REST.       |
| JS unit         | Jest (provided by `@wordpress/scripts`) | `tests/jest/`           | Block components, helpers, reducers.                 |
| E2E             | Playwright via `@wordpress/e2e-test-utils-playwright` | `tests/playwright/` | Author flow, frontend render, fail-closed.    |

### PHP integration via wp-env

Integration tests boot the same `wp-env` environment used for local
dev. CI spins up wp-env in a Docker layer once per job and runs PHPUnit
against it. This avoids the "tests pass locally, fail in CI" class of
problems caused by environment drift.

### Coverage targets (advisory, not gated)

- `src/DataSource/` — 90%+ line coverage.
- `src/Cache/`, `src/Mermaid/`, `src/Support/Capabilities` — 85%+.
- `src/Render/`, `src/Block/`, `src/Shortcode/` — 75%+.
- Everything else — 50%+.

CI reports coverage but does not block PRs on coverage thresholds in
v1 (avoid coverage gaming).

### E2E covers the golden path

E2E is expensive and brittle; we keep it focused:

1. Logged-in editor creates a chart of each built-in source type, sees
   live preview, saves.
2. Anonymous viewer loads a published post embedding the chart, sees
   the chart render.
3. Anonymous viewer loads a post embedding a *private* chart, sees the
   silent error surface and no leaked data.
4. Admin flushes cache from Settings; next page render is a cache miss.

Anything finer-grained belongs in PHPUnit or Jest.

### Fixtures

`tests/phpunit/integration/fixtures/` contains:

- `register-post-types.php` — registers a `book` and `author` CPT, an
  `author` taxonomy linking them, and ACF field groups (when ACF is
  loaded in the test env).
- `seed-content.php` — creates a handful of posts/terms with known
  relationships for the post-type-schema and post-relationships sources.

The fixtures load via a PHPUnit bootstrap so every integration test
starts from the same baseline.

## Contract

### Directory layout

```
tests/
├── bootstrap.php               # Loads Composer autoload + WP test bootstrap
├── phpunit/
│   ├── unit/
│   │   ├── DataSource/...
│   │   ├── Mermaid/...
│   │   └── Support/...
│   └── integration/
│       ├── bootstrap.php
│       ├── fixtures/
│       ├── DataSource/...
│       ├── Block/...
│       ├── Rest/...
│       └── Render/...
├── jest/
│   ├── components/
│   └── reducers/
└── playwright/
    ├── playwright.config.ts
    └── specs/
        ├── editor-create-chart.spec.ts
        ├── frontend-render.spec.ts
        ├── frontend-private-chart.spec.ts
        └── settings-flush-cache.spec.ts
```

### CI matrix

```yaml
github_actions:
  php:
    - "8.2"
    - "8.3"
  wordpress:
    - "6.8"
    - "trunk"
  multisite:
    - "false"
    - "true"
  jobs:
    - "phpunit:unit"
    - "phpunit:integration (matrix product of php × wordpress × multisite)"
    - "jest"
    - "playwright (latest stable WP only)"
    - "phpcs"
    - "phpstan (level 8, see 14-build-tooling-and-dev-env.md)"
    - "eslint (via @wordpress/scripts)"
    - "stylelint"
    - "axe-core (against built admin assets)"
```

### Required test gates on PRs

```yaml
required_for_merge:
  - phpunit:unit
  - phpunit:integration (PHP 8.2 × WP 6.8 × single-site)
  - jest
  - phpcs
  - phpstan
  - eslint
advisory:
  - phpunit:integration (other matrix cells)
  - playwright
  - axe-core
```

### Acceptance criteria

- A clean `git clone` + `composer install` + `npm install` +
  `npm run build` + `composer test` passes all PHPUnit suites.
- A clean checkout + `npm run wp-env start` + `npm run test:e2e` passes
  all Playwright suites.
- Every public PHP class in `src/` has at least one unit test asserting
  its primary contract.
- Every built-in data source has at least one PHPUnit integration test
  per supported diagram type.
- The "private chart, anonymous viewer" Playwright spec asserts the
  HTML, headers, and HTTP status contain no chart data.
