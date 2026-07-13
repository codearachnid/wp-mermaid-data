# 05 — Block & Shortcode

## Context

Authors embed charts in two ways: the block editor (modern, primary) or
the shortcode (classic editor, page builders, template code).
Both reference a chart by ID/slug and resolve to the **same**
server-side render path. There is no duplicated logic between the two.

## Decisions

### Dynamic block, not static

The block stores only a small attribute set in `post_content` and
delegates rendering to a PHP callback. This is required because:

- Chart data is live; static markup would freeze at save time.
- Viewer-respecting permissions ([07-security-and-permissions.md](07-security-and-permissions.md))
  require the query to run as the current viewer.
- Cache invalidation needs to happen at render time, not save time.

### Editor UX: chart picker first, inline-create second

The block's edit UI is intentionally simple:

1. A chart picker that searches existing `wpmd_chart` posts.
2. An "Create new chart…" affordance that opens the chart editor in a
   new tab (the CPT edit screen) — *not* an inline form. v1 keeps chart
   authoring on the CPT edit screen to avoid duplicating UI; the block
   is purely an embed.

This mirrors the Reusable Block model and keeps the block code small.

### Shortcode is a thin wrapper, ID/slug only

Per the locked decision, the shortcode supports `id` or `slug` only.
No inline overrides in v1. This keeps sanitization trivial and
prevents the shortcode from becoming a second config surface.

## Contract

### Block: `wp-mermaid-data/chart`

#### `block.json` (source of truth)

```json
{
  "$schema": "https://schemas.wp.org/trunk/block.json",
  "apiVersion": 3,
  "name": "wp-mermaid-data/chart",
  "title": "Mermaid Chart",
  "category": "embed",
  "icon": "chart-area",
  "description": "Embed a saved Mermaid chart.",
  "textdomain": "wp-mermaid-data",
  "keywords": ["mermaid", "diagram", "chart", "er", "flowchart"],
  "supports": {
    "html": false,
    "align": ["wide", "full"],
    "spacing": { "margin": true, "padding": true },
    "anchor": true
  },
  "attributes": {
    "chartId":   { "type": "integer", "default": 0 },
    "chartSlug": { "type": "string",  "default": "" },
    "themeOverride": {
      "type": "string",
      "enum": ["", "default", "dark", "forest", "neutral"],
      "default": ""
    },
    "alignment": {
      "type": "string",
      "enum": ["", "center"],
      "default": ""
    },
    "showTitle": { "type": "boolean", "default": true },
    "captionOverride": { "type": "string", "default": "" }
  },
  "render": "file:./render.php",
  "editorScript":   "file:./index.js",
  "editorStyle":    "file:./editor.css",
  "style":          "file:./style.css"
}
```

#### Attribute resolution

- If both `chartId` and `chartSlug` are present, `chartId` wins.
- If neither resolves to a published `wpmd_chart` the viewer can read,
  the render callback returns the error surface (see [07-security-and-permissions.md](07-security-and-permissions.md#failure-ux)).

#### Render callback responsibilities

`Block\ChartBlock::render( array $attrs, string $content, WP_Block $block ): string` MUST:

1. Resolve the chart post (by ID, then slug).
2. Re-check `current_user_can( 'read_post', $chart_post )`.
3. Delegate to `Render\ChartRenderer::render( $chart_post, $attrs )`.
4. Wrap the result in a `<figure class="wp-block-wp-mermaid-data-chart">` with attribute-driven classes.
5. Enqueue Mermaid + frontend init only here (lazy enqueue —
   see [06-rendering-and-caching.md](06-rendering-and-caching.md#asset-enqueueing)).

### Editor UI components (`block/src/`)

```
block/src/
├── block.json
├── index.js                  # registerBlockType( name, { edit, save: () => null } )
├── edit.jsx                  # Top-level edit component
├── components/
│   ├── ChartPicker.jsx       # Autocomplete over /wp/v2/wpmd_chart (search by title/slug)
│   ├── ChartPreview.jsx      # Calls /wp-mermaid-data/v1/preview, renders inline
│   ├── InspectorControls.jsx # Theme override, alignment, show-title toggle, caption
│   └── EmptyState.jsx        # When chartId == 0
├── editor.scss
└── style.scss                # Frontend + editor shared
```

All UI controls MUST be reachable and operable via keyboard.

### Shortcode: `[wp_mermaid_chart]`

```yaml
tag: wp_mermaid_chart
attributes:
  id:
    type: integer
    description: "Chart post ID. One of id|slug is required."
  slug:
    type: string
    description: "Chart post slug. One of id|slug is required."
behavior:
  - "Resolve chart (id wins over slug)."
  - "If chart not found or not readable by current user: emit error surface."
  - "Reuse Render\\ChartRenderer; identical output to the block."
  - "Lazy-enqueue Mermaid + frontend init."
sanitization:
  - "absint() on id; sanitize_title() on slug."
  - "Reject and emit error for any other attribute (defense-in-depth)."
escaping:
  - "All output passes through wp_kses_post() with a custom allowed-tags array that includes <pre class=\"mermaid\">, <figure>, <figcaption>, <span>, <div>, <p>, <small>, role/aria-* attributes."
```

### Acceptance criteria

- Inserting the block, picking a chart, and saving produces a
  `post_content` block comment with only the documented attributes
  serialized (no leakage of stale state).
- The shortcode and the block produce **byte-identical** HTML for
  the same chart and viewer.
- Editor live preview reflects changes within 300ms of attribute
  changes (debounced).
- Removing or trashing a referenced chart renders the error surface
  cleanly on the next page load (no fatal, no stale markup).
- The block save callback returns `null` (dynamic block contract).
- A keyboard-only user can complete the full "insert → pick chart →
  toggle inspector controls → preview" loop.
