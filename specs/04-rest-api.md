# 04 — REST API

## Context

The block editor needs to: (1) list available data sources and their
config schemas, (2) discover what diagram types each source supports,
(3) generate a live preview of a chart before saving. The plugin also
exposes the CPT itself via WordPress's auto-generated REST routes
(per `register_post_type` config in [03-data-model.md](03-data-model.md)).

## Decisions

### Two custom endpoints, plus the auto-generated CPT route

- `GET  /wp-mermaid-data/v1/sources`         — list registered sources.
- `POST /wp-mermaid-data/v1/preview`         — render a chart from an in-flight (unsaved) config.

CPT CRUD uses `GET|POST|PUT|DELETE /wp-mermaid-data/v1/charts[/{id}]`
auto-registered by `register_post_type` with `rest_namespace` and
`rest_base` set in [03-data-model.md](03-data-model.md#custom-post-type-registration).

### All endpoints require `edit_posts` (at minimum) and a nonce

There is no public REST surface. The plugin produces public-facing
output only via the block render callback and the shortcode handler,
both of which run server-side in the page lifecycle.

### Preview returns Mermaid markdown, not SVG

The browser already has Mermaid loaded in the editor. Returning
markdown keeps the request small and lets the editor reuse the same
client-side renderer as the frontend (which prevents preview-vs-prod
drift). Errors are returned as a structured `WP_Error` (HTTP 4xx/5xx
as appropriate).

### Rate limiting

A soft cap of **30 preview requests / minute / user** is enforced via
a user-meta sliding window. Block-editor previews are debounced
client-side (300ms) to stay well under this. Exceeded → HTTP 429.

## Contract

### Endpoint: `GET /wp-mermaid-data/v1/sources`

```yaml
auth:
  capability: edit_posts
  nonce: required (X-WP-Nonce header per wp-api-fetch defaults)
request:
  query:
    diagram_type:
      type: string
      required: false
      description: "If provided, only return sources that support this diagram type."
response_200:
  type: object
  properties:
    sources:
      type: array
      items:
        type: object
        required: [id, label, description, config_schema, supported_diagrams]
        properties:
          id:                  { type: string }
          label:               { type: string }
          description:         { type: string }
          config_schema:       { type: object }  # JSON Schema draft 2020-12
          supported_diagrams:  { type: array, items: { type: string } }
errors:
  - 401: not logged in
  - 403: capability missing
caching:
  - "Cache-Control: private, max-age=60. Source list is stable for a request."
```

### Endpoint: `POST /wp-mermaid-data/v1/preview`

```yaml
auth:
  capability: edit_posts
  nonce: required
request:
  body:
    type: object
    required: [source_id, source_config, diagram_type]
    properties:
      source_id:       { type: string }
      source_config:   { type: object }              # validated against source's config_schema
      diagram_type:    { type: string, enum: [flowchart, erDiagram, mindmap, sequenceDiagram, gantt, sankey, xychart] }
      diagram_options: { type: object, default: {} }
      chart_id:        { type: integer, description: "Optional. If present, used for cache key and viewer resolution." }
response_200:
  type: object
  required: [markdown, status]
  properties:
    markdown:
      type: string
      description: "Mermaid source markdown ready to render."
    status:
      type: string
      enum: [ok, truncated]
    meta:
      type: object
      properties:
        node_count: { type: integer }
        edge_count: { type: integer }
        elapsed_ms: { type: integer }
        truncated_reason: { type: string, description: "Present iff status==truncated." }
errors:
  - 400: invalid source_id | config fails source schema | diagram_type unsupported by source
  - 401: not logged in
  - 403: capability missing
  - 429: rate limited
  - 500: data source threw (returns sanitized message; full stack to plugin log)
viewer_resolution:
  - "Query runs as wp_get_current_user() (the editor's user)."
  - "This MAY differ from how anonymous frontend viewers see it. The editor MUST display a hint when the viewer is not 'logged-out'."
```

### Auto-registered CPT routes (reference only)

```
GET    /wp-mermaid-data/v1/charts
POST   /wp-mermaid-data/v1/charts
GET    /wp-mermaid-data/v1/charts/{id}
PUT    /wp-mermaid-data/v1/charts/{id}
DELETE /wp-mermaid-data/v1/charts/{id}
```

All require `edit_posts` (and the chart-specific `edit_wpmd_chart` /
`delete_wpmd_chart` mapped via `map_meta_cap` — see
[07-security-and-permissions.md](07-security-and-permissions.md)).

The `meta` field on responses includes the keys registered in
[03-data-model.md](03-data-model.md#post-meta-keys).

### Error response shape

All custom endpoints return WP's standard error envelope on failure:

```json
{
  "code": "wpmd_invalid_config",
  "message": "Source 'taxonomy_hierarchy' rejected the supplied config.",
  "data": {
    "status": 400,
    "errors": [{ "path": "/taxonomy", "message": "must be a string" }]
  }
}
```

Error codes defined by the plugin (all prefixed `wpmd_`):

| Code                         | Meaning                                                 |
| ---------------------------- | ------------------------------------------------------- |
| `wpmd_unknown_source`        | `source_id` not registered.                             |
| `wpmd_invalid_config`        | Config fails the source's JSON Schema.                  |
| `wpmd_unsupported_diagram`   | Source does not support the requested diagram type.    |
| `wpmd_source_failed`         | Data source threw an exception.                         |
| `wpmd_render_failed`         | Mermaid builder rejected the graph.                     |
| `wpmd_rate_limited`          | Per-user preview rate exceeded.                         |

### Acceptance criteria

- All custom endpoints register via `rest_api_init` and respect the
  `wp-mermaid-data/v1` namespace constant.
- Anonymous requests to any custom endpoint return 401 with the
  standard WP `rest_not_logged_in` code.
- A logged-in user lacking `edit_posts` receives 403 with
  `rest_forbidden`.
- Preview requests with invalid JSON Schema return 400 with a
  `data.errors[]` array of JSON-Pointer paths.
- Successful preview responses are stable: the same input + same user
  + same chart state produces byte-identical `markdown`.
