# Rendering

Frustum cull, theming, auto-layout, subgraphs and the performance defaults.

[Back to the README](../README.md)

## Frustum cull

`render_frame` skips nodes + edges whose bounds don't intersect
the visible canvas-content rect (inflated 25 % on each axis for
slack). The cull is transparent — read counts via
`editor.last_render_stats()`:

```rust
let s = editor.last_render_stats();
// RenderStats { visible_nodes, total_nodes, visible_edges, total_edges }
```

`total_*` excludes collapsed-group members (those are hidden, not
culled), so a HUD that reads this surface visualises only the
viewport effect.

## Theming

Every visible chrome value resolves through `ThemeResolver`:

```rust
editor.with_theme(NodeEditorTheme {
    node_corner_radius: Some(12.0),
    node_body_fill: Some(my_color),
    // every field is Option<_> — None falls back to the active
    // ThemeBundle's tokens (Surface, Border, Accent, etc.)
    ..NodeEditorTheme::default()
});
```

Theme swaps invalidate the slot cache via a bumped
`theme_revision`, so existing nodes re-layout cleanly.

## Auto-layout

```rust
editor.with_layout(LayoutStrategy::Manual);            // default; positions come from host
editor.with_layout(LayoutStrategy::Layered(LayeredConfig::default()));
editor.with_layout(LayoutStrategy::Force(ForceConfig::default()));
editor.apply_layout();                                 // fires LayoutApplied event with new positions
```

- `Manual` returns the host's `NodeInstance.position` values
  untouched.
- `Layered(LayeredConfig)` runs a Sugiyama-style pipeline
  (cycle-break → longest-path layering → median in-layer ordering
  → coordinate assignment) and emits left-to-right or top-to-bottom
  flows via `LayeredConfig.top_to_bottom`.
- `Force(ForceConfig)` runs Fruchterman-Reingold repulsion + edge-
  spring attraction. Suitable for cyclic / organic graphs.
- Both `Layered` and `Force` are **group-bbox-aware**: each group's
  members lay out internally first, then a super-graph of (groups
  + free nodes) lays out together, then group-relative positions
  resolve into the super-graph slot. A group keeps its members
  together regardless of the algorithm's global pull.
- `Custom(CustomLayoutFn)` invokes a host closure with the graph
  snapshot — useful for bespoke domain layouts.

Hosts subscribe to `EditorEvent::LayoutApplied(updates)` to commit
the new positions back into their model + drive an animated
transition.

## Subgraphs

`ExposedPort<K>` + `InternalTarget` + `NavigationCrumb` types exist
for declaring graph boundaries. The editor itself doesn't navigate
between graphs — the host pushes a crumb onto its own stack and
calls `set_graph` with the inner graph.

## Performance defaults that matter

- **Slot cache** — per-template node interior layout is computed
  off-render in `slot::warm_slot_cache` via rayon. Fingerprinted by
  template + per-instance overrides; cleared on theme changes.
- **Frustum cull** — see above.
- **Sliding port hysteresis** — none. Sides are pinned to
  `PortDesc::resolved_position()` (input → Left, output → Right by
  default; per-port override via `with_position`). Sort order
  within a side is sort-key driven so multi-port nodes pack toward
  their counterparts but no port ever crosses to another side.
- **Group auto-bounds** — computed from live `node_bounds_for`
  results, so portal-grown content nodes (whose body height grows
  beyond the template min) contribute their real extent.
