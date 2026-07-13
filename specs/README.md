# WP Mermaid Data — Specifications

This folder is the **source of truth** for what `wp-mermaid-data` is and how it behaves.
It is written for two audiences in parallel:

1. **AI coding agents** implementing the plugin. Each spec ends with a
   `## Contract` section containing unambiguous, machine-readable details
   (file paths, namespaces, hook names, schemas, acceptance criteria).
2. **Human developers** maintaining the plugin. Each spec opens with a
   `## Context` / `## Decisions` narrative that explains *why* a choice was
   made and what alternatives were considered.

When the narrative and the contract appear to disagree, **the contract wins**.
Update the narrative in the same PR that changes the contract.

## How to use this folder

- Read `00-overview.md` first.
- Read specs in numbered order on first pass; skip around after that.
- When implementing a feature, find the spec that owns it, follow the
  `## Contract` section literally, and only deviate via a PR that updates
  the spec.
- New decisions go in the relevant spec, *not* in commit messages or PRs alone.
- Significant deferred items live in `18-open-questions-and-v2-roadmap.md`.

## Index

| #  | File                                                  | Owns                                                                  |
| -- | ----------------------------------------------------- | --------------------------------------------------------------------- |
| 00 | [overview](00-overview.md)                            | Product scope, v1 vs v2, audience, glossary pointers                  |
| 01 | [architecture](01-architecture.md)                    | File layout, namespaces, autoloading, lifecycle, naming               |
| 02 | [data-sources](02-data-sources.md)                    | `DataSource` interface, built-in sources, depth limits, dev filters   |
| 03 | [data-model](03-data-model.md)                        | CPT schema, post meta, options, custom tables (none in v1)            |
| 04 | [rest-api](04-rest-api.md)                            | Editor-facing REST endpoints                                          |
| 05 | [block-and-shortcode](05-block-and-shortcode.md)      | Dynamic block, shortcode contract, editor UI                          |
| 06 | [rendering-and-caching](06-rendering-and-caching.md)  | Mermaid pipeline, asset enqueue, cache layer, invalidation            |
| 07 | [security-and-permissions](07-security-and-permissions.md) | Capabilities, nonces, sanitization, view-time perms, failure UX  |
| 08 | [settings-page](08-settings-page.md)                  | Settings page schema, defaults, validation                            |
| 09 | [integrations](09-integrations.md)                    | ACF and WooCommerce optional integrations                             |
| 10 | [multisite](10-multisite.md)                          | Multisite behavior, network admin                                     |
| 11 | [i18n-and-accessibility](11-i18n-and-accessibility.md) | Translation, ARIA, fallback text                                     |
| 12 | [wp-cli](12-wp-cli.md)                                | `wp mermaid …` commands                                               |
| 13 | [testing](13-testing.md)                              | PHPUnit, Jest, Playwright, fixtures, CI                               |
| 14 | [build-tooling-and-dev-env](14-build-tooling-and-dev-env.md) | `@wordpress/scripts`, Composer, wp-env, linting               |
| 15 | [release-versioning-and-distribution](15-release-versioning-and-distribution.md) | Versioning, changelog, GitHub flow, wp.org readiness |
| 16 | [uninstall](16-uninstall.md)                          | Uninstall behavior and data retention                                 |
| 17 | [glossary](17-glossary.md)                            | Canonical terminology                                                 |
| 18 | [open-questions-and-v2-roadmap](18-open-questions-and-v2-roadmap.md) | Deferred decisions, v2+ candidates                       |

## Conventions used in every spec

- **MUST / SHOULD / MAY** are used in the [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) sense.
- File paths are relative to the plugin root unless stated otherwise.
- PHP fully-qualified names use a leading backslash (e.g. `\CodeArachnid\WPMermaidData\Plugin`).
- Hook names are written as `do_action('wpmd_…')` / `apply_filters('wpmd_…')`.
- Option keys, post-meta keys, CPT slugs, and REST namespaces follow the
  prefixes defined in [01-architecture.md](01-architecture.md#contract).
