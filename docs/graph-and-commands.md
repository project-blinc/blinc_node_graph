# Graph, selection and commands

How a host builds the graph, changes it, moves the viewport and drives the editor with commands.

[Back to the README](../README.md)

## Construction + configuration

```rust
NodeEditor::new(key: impl Into<String>) -> Self
    .with_templates(impl IntoIterator<Item = NodeTemplate<K>>)
    .add_template(NodeTemplate<K>)               // post-construction
    .with_theme(NodeEditorTheme)                 // override theme tokens
    .with_layout(LayoutStrategy)                 // default Manual
    .with_background(CanvasBackground)           // kit background (grid, dots, solid)
    .with_snap(spacing: f32)                     // enable snap-to-grid
```

Runtime config:

```rust
editor.set_snap_enabled(bool);
editor.snap_enabled() -> bool;
editor.snap_point(Point) -> Point;
editor.canvas_kit() -> &CanvasKit;               // for kit-level config (zoom, marquee)
```

## Graph mutations (granular)

Every method bumps `graph_signal` exactly once when state actually
changes:

```rust
editor.set_graph(nodes, connections, groups, exposed);   // bulk replace
editor.insert_node(NodeInstance<N>);
editor.remove_node(&NodeId);                              // also drops incident connections
editor.update_node_position(&NodeId, Point);              // respects snap-to-grid
editor.insert_connection(Connection<C>);
editor.remove_connection(ConnectionId);
editor.insert_group(Group<G>);
editor.remove_group(&GroupId);
editor.set_group_members(&GroupId, Vec<NodeId>);
editor.set_group_collapsed(&GroupId, bool);
```

## Runtime observability shortcuts

State-only updates that avoid the cost of a full `set_graph`:

```rust
editor.set_node_badge(&NodeId, Option<StatusBadge>);
editor.set_node_disabled(&NodeId, bool);
editor.set_group_disabled(&GroupId, bool);
editor.set_connection_state(ConnectionId, ConnectionState);
editor.flash_node(NodeId, FlashKind, Duration);          // transient highlight
```

## Selection

```rust
editor.select(&[NodeId]);
editor.select_one(&NodeId);
editor.add_to_selection(&NodeId);
editor.clear_selection();
editor.selected_node_ids() -> Vec<NodeId>;
editor.selected_connection_ids() -> Vec<ConnectionId>;
```

Selection lives on the underlying `CanvasKit`. Subscribe to
`editor.canvas_kit().selection_signal()` to react.

## Viewport

```rust
editor.focus_on_node(&NodeId);                            // pan + zoom to centre
editor.zoom_to_fit();                                     // frame all nodes
editor.zoom_to_selection();
editor.set_viewport(zoom: f32, pan: Point);
editor.viewport() -> CanvasViewport;
```

## Align + distribute

Operate on snapshots; no anchor moves toward an arbitrary point —
the target derives from the bundle's existing extent.

```rust
editor.align_nodes(&[NodeId], AlignEdge);
//   AlignEdge::{Left, Right, CenterX, Top, Bottom, CenterY}
//   `Left` / `Top` pick the bundle's minimum coord.
//   `Right` / `Bottom` pick the maximum.
//   `CenterX` / `CenterY` average every node's centre.

editor.distribute_nodes(&[NodeId], DistributeAxis);
//   DistributeAxis::{Horizontal, Vertical}
//   The two outermost nodes anchor; interior nodes space evenly.
//   No-op for `ids.len() < 3`.
```

Both route through `update_node_position`, so snap-to-grid +
`graph_signal` bump apply to every move.

## Single-entry command dispatch

Same surface as the granular methods, packaged into one enum for
hosts that want a uniform / queued / cross-thread channel.

```rust
editor.dispatch(EditorCommand::InsertNode(node));
```

Variants:

| Group | Variant |
| ----- | ------- |
| Graph mutation | `InsertNode`, `RemoveNode`, `UpdateNodePosition`, `InsertConnection`, `RemoveConnection`, `InsertGroup`, `RemoveGroup`, `SetGroupMembers`, `SetGroupCollapsed` |
| Selection | `Select`, `SelectOne`, `AddToSelection`, `ClearSelection` |
| Viewport | `FocusOnNode`, `ZoomToFit`, `ZoomToSelection`, `SetViewport { zoom, pan }` |
| Observability | `SetNodeBadge`, `SetNodeDisabled`, `SetGroupDisabled`, `SetConnectionState`, `FlashNode` |
| Bulk | `SetGraph { nodes, connections, groups, exposed }`, `ApplyLayout` |
| Layout actions | `AlignNodes(ids, AlignEdge)`, `DistributeNodes(ids, DistributeAxis)` |
| Composite | `Composite(Vec<EditorCommand>)` — sequence multiple commands as one atomic dispatch. Used by [History](history.md#history) for compound inverses (re-insert node + incident edges + group membership in one undo step). |
