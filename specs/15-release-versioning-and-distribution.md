# 15 — Release, Versioning & Distribution

## Context

The plugin starts on a **private GitHub repo**, will move to a **public
GitHub repo**, and may eventually be distributed via the **WordPress.org
plugin directory** and/or a paid feature tier. Decisions made now keep
the wp.org door open by following its compatibility rules from day 1,
even before we publish there.

## Decisions

### Versioning: `MAJOR.MINOR` for releases, `MAJOR.MINOR.PATCH` reserved for hotfixes

Feature releases are 2-segment (`1.0`, `1.1`, `2.0`). Emergency security
fixes that cannot wait for the next feature release use a third segment
(`1.0.1`). MAJOR bumps for breaking changes; MINOR for new features and
non-breaking fixes; PATCH only for security hotfixes.

The version is pinned in **three** places and they MUST agree:

1. `wp-mermaid-data.php` plugin header `Version: 1.0`.
2. `package.json` `version`.
3. `composer.json` `version` (optional but kept in sync).

A release-time check in CI fails if the three disagree.

### Changelog: Keep a Changelog format, dual-published

The canonical changelog is `CHANGELOG.md` at the repo root. The
`readme.txt` `== Changelog ==` section is generated from it at release
time (CI script `bin/sync-changelog.php`).

### Release flow (private + public)

```
1. Open PR with version bump + CHANGELOG entry.
2. CI runs full test matrix.
3. Merge to main.
4. Tag main: `git tag -s v1.1 -m "Release 1.1"`.
5. Push tag. CI workflow `.github/workflows/release.yml` triggers.
6. CI:
   - Runs full test suite once more.
   - Builds the release zip via bin/build-zip.sh.
   - Creates a GitHub Release with the zip attached and changelog entry as body.
   - (Future, when wp.org-published) syncs to wp.org SVN trunk and tag.
```

### License: open question (current file is GPLv3; wp.org expects GPLv2-or-later)

The repo currently ships **GPL v3** (`LICENSE`). The wp.org plugin
directory requires GPLv2-or-later or a GPLv2-compatible license. GPLv3
**is one-way compatible** with WP core (which is GPLv2-or-later), but
relicensing GPLv3 plugin code under GPLv2 later is not trivial —
contributions accumulate under GPLv3.

**Decision required before v1.0 release.** Options:

- (A) Relicense to GPL-2.0-or-later. Safest for wp.org. Requires
  contributor sign-off (only Tim so far → low cost now, higher later).
- (B) Stay on GPLv3. Forecloses wp.org distribution unless dual-licensed.
- (C) Dual-license GPL-2.0-or-later **or** GPL-3.0-or-later. Maximum
  compat, costs nothing.

This is tracked in [18-open-questions-and-v2-roadmap.md](18-open-questions-and-v2-roadmap.md).
The contract below uses GPL-2.0-or-later as the *intended* target so
implementation work doesn't trip on inconsistent metadata.

### Auto-update on private/public GitHub installs

Before wp.org publication, sites need a way to receive updates. The
plugin embeds the [Plugin Update Checker](https://github.com/YahnisElsts/plugin-update-checker)
library (prefixed via php-scoper to avoid conflicts) pointed at GitHub
Releases. The library is dormant when the plugin is installed from
wp.org (detected via the presence of `wordpress.org/plugins/wp-mermaid-data/`
in the update transient).

### wp.org-readiness checklist (followed from v1.0 even if not published)

- [ ] No minified-only JS/CSS in the shipped zip (sources accompany or
      are buildable via `npm run build` from the repo).
- [ ] No external services called at runtime without explicit user
      consent (Mermaid is bundled, not CDN).
- [ ] `readme.txt` in wp.org format (sections: Description, Installation,
      FAQ, Screenshots, Changelog, Upgrade Notice).
- [ ] Tested up to: <current WP version at release time>.
- [ ] Requires at least: 6.8.
- [ ] Requires PHP: 8.2.
- [ ] Stable tag matches the released version.
- [ ] License: GPLv2-or-later (or dual; see open question).
- [ ] All translatable strings use the textdomain `wp-mermaid-data`.
- [ ] No "premium" features behind a paywall hidden in the wp.org-distributed
      code. A future paid tier ships as a separate add-on plugin.

## Contract

### `wp-mermaid-data.php` header

```php
<?php
/**
 * Plugin Name:       WP Mermaid Data
 * Plugin URI:        https://github.com/codearachnid/wp-mermaid-data
 * Description:       Render Mermaid diagrams of your WordPress data — post-type schema, taxonomy hierarchies, menus, and post relationships.
 * Version:           1.0
 * Requires at least: 6.8
 * Requires PHP:      8.2
 * Author:            Timothy Wood
 * Author URI:        https://codearachnid.com/
 * License:           GPL-2.0-or-later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       wp-mermaid-data
 * Domain Path:       /languages
 * Update URI:        https://github.com/codearachnid/wp-mermaid-data
 * Network:           false
 */
```

### `readme.txt` skeleton

```
=== WP Mermaid Data ===
Contributors: codearachnid
Tags: mermaid, diagram, chart, visualization, schema
Requires at least: 6.8
Tested up to: 7.0
Requires PHP: 8.2
Stable tag: 1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Render Mermaid diagrams of your WordPress data.

== Description == …
== Installation == …
== Frequently Asked Questions == …
== Screenshots == …
== Changelog == (generated)
== Upgrade Notice == …
```

### CI release workflow (sketch)

```yaml
name: Release
on:
  push:
    tags: ["v*.*"]
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with: { php-version: "8.2" }
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: composer install --no-dev --optimize-autoloader
      - run: npm ci
      - run: npm run build
      - run: bin/verify-version-consistency.sh
      - run: bin/build-zip.sh
      - uses: softprops/action-gh-release@v2
        with:
          files: dist/wp-mermaid-data.zip
          body_path: CHANGELOG-RELEASE-EXCERPT.md
```

### Acceptance criteria

- Version strings in `wp-mermaid-data.php`, `package.json`, and
  `composer.json` are byte-identical (modulo SemVer-vs-2-segment
  representation).
- A tagged release on GitHub auto-publishes a downloadable zip.
- The release zip passes the wp.org-readiness checklist above.
- Installing the GitHub-released zip on a fresh WP 6.8 / PHP 8.2 site
  activates without errors.
- The Plugin Update Checker library (when shipped) is namespace-prefixed
  and does not collide with another plugin's vendored copy.
