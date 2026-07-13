# 18 — Open Questions & v2 Roadmap

## Context

This file records decisions that were deliberately deferred during v1
spec authoring, plus the candidate features for v2 and beyond. Items
here are *not* commitments — they are the next conversation, organized
so we don't lose them.

When a question here is resolved, **delete the entry** and update the
relevant spec in the same PR. When a v2 candidate is greenlit, move it
into a new or updated spec.

## Open questions (block v1 release)

### Q1 — License

Repo currently ships **GPL v3**. wp.org distribution requires
GPLv2-or-later or a GPLv2-compatible license. Options:

- (A) Relicense to **GPL-2.0-or-later** before any external contributor
      commits. Cheapest now; impossible later without their sign-off.
- (B) Stay on GPLv3 and forfeit wp.org distribution unless we
      dual-license at the time of submission.
- (C) **Dual-license** GPL-2.0-or-later OR GPL-3.0-or-later. Zero
      downside, maximum compat.

Recommendation: (C). Decide before tagging `v1.0`. See
[15-release-versioning-and-distribution.md](15-release-versioning-and-distribution.md#license-open-question-current-file-is-gplv3-wporg-expects-gplv2-or-later).

### Q2 — Versioning hotfix segment

Locked in [00-overview.md](00-overview.md): `MAJOR.MINOR` for features,
`MAJOR.MINOR.PATCH` reserved for security hotfixes. Confirm this
captures intent. If you want strict two-segment with no patch ever,
say so and we'll change the spec.

## Open questions (do not block v1 release)

### Q3 — Render-error retention

[11-i18n-and-accessibility.md](11-i18n-and-accessibility.md) defaults to
14 days of log retention. Is that the right default? Common alternatives
are 7 or 30. Need user feedback to tune.

### Q4 — Cache TTL default

[08-settings-page.md](08-settings-page.md) defaults to 1 hour. Pages
with structural sources change rarely; we may want 24 hours. Will
revisit after dogfooding.

### Q5 — Block alignment options

Locked: `wide` and `full` block alignments are supported. Some themes
do not honor these for embed-category blocks. Consider adding a
`alignment="center"` attribute that the plugin's own CSS enforces
even when the theme doesn't.

### Q6 — Editor preview cache

The REST `/preview` endpoint currently re-runs the source on every
debounced editor change. If editor responsiveness suffers on large
graphs, consider a short-TTL editor-only preview cache keyed by
config hash.

## v2 roadmap (greenlit topics for spec work next cycle)

### R1 — Data-aggregation chart UI flows

Build admin UI that targets the *quantitative* use case: pie of post
counts by taxonomy, XY of posts published over time, Sankey of post
status transitions. The renderer already supports the diagram types
(v1) — v2 adds the query-builder UX and the sources that produce
those graphs.

### R2 — WPML / Polylang integration

Add language-aware data resolution and per-language cache buckets.
Auto-detected like ACF/Woo.

### R3 — Per-chart visibility setting

Per [07-security-and-permissions.md](07-security-and-permissions.md),
v1 uses standard CPT capabilities. v2 may add a per-chart "Who can
view?" dropdown (public / logged-in / role / specific users) that
becomes an additional cache key segment.

### R4 — Rendered-SVG caching

Currently we cache the Mermaid markdown and let the browser render.
For very large diagrams on cache-cold first views, this is slow. A v2
opt-in could capture the SVG client-side and POST it back for storage,
then serve the SVG directly on subsequent renders.

### R5 — WP-CLI render-all + smoke test

`wp mermaid render-all --check` would iterate every published chart,
re-render it, and exit non-zero if any failed. Useful for upgrade
validation.

### R6 — Custom DB table for render telemetry

If we add per-render performance/usage stats, a custom table is the
right place (high write, append-only, time-bucketed). Tracked here so
we don't accidentally put it in post-meta.

### R7 — Block "inline-create" affordance

v1 directs users to the CPT editor to create a chart. v2 may add a
modal in the block that authors a new chart inline. Lower priority;
the current flow is acceptable.

### R8 — Theme presets beyond the four Mermaid defaults

Curated themes that match popular WP block themes (Twenty Twenty-Five,
etc.) so charts look native without manual CSS-var tweaking.

## Permanently out of scope

These are recorded so they don't keep getting re-proposed:

- **Raw user-authored Mermaid syntax in the editor.** Conflicts with
  the "data sources produce diagrams" model and creates an output-XSS
  vector we don't want to police.
- **Server-side SVG rendering via headless Chromium / Node.** Not
  viable on shared WP hosts; explicitly rejected.
- **Real-time / WebSocket-driven charts.** No use case justifies the
  infrastructure.
- **External data sources** (third-party APIs, remote DBs, CSV files).
  The plugin's value proposition is *WordPress* data.
