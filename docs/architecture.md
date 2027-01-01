# Architecture

How the crate sits in a Blinc app, the types it is built from, and its modules.

[Back to the README](../README.md)

## Layering

```
host crate                  ← graph-runtime binding: model, port types, templates
blinc_node_editor           ← typed ports, connectors, palette types, layout
blinc_portal_ui             ← imgui-style widgets inside node body slots
blinc_canvas_kit            ← viewport, hit-testing, selection, drag, snap
blinc_core / blinc_layout   ← DrawContext, signals, Div/Canvas/Stateful
```

The host owns the model + the inspector / palette / minimap UI;
this crate owns the canvas, the graph data view, and the command +
event API hosts drive it with.

## Core types

| Type | Role |
| ---- | ---- |
| `NodeEditor<K, N, C, G>` | The view + command surface. Constructed once per canvas; clone-cheap. |
| `NodeTemplate<K>` | Declarative node shape — component name, ports, icon, content slot. |
| `NodeInstance<N>` | One placed node — id, position, per-instance overrides, host metadata. |
| `Connection<C>` | Typed edge between two `PortAddress`es with optional state + host metadata. |
| `Group<G>` | Visual grouping over a set of node ids, with collapse / disable / badge. |
| `PortDesc<K>` | A node template's port — direction, kind, label, description, optional position override. |
| `ConnectionState` | `Normal` / `Pending` / `Running` / `Success` / `Error` — drives edge animation + tint. |
| `StatusBadge` | Header badge — kind (`Running` / `Success` / `Info` / `Error` / `Warning`), count, tooltip. |
| `NodeIcon` | SVG-backed icon. Construct via `NodeIcon::from_svg_str(...)`. |
| `NodeContent` | Portal-ui closure rendered inside the node body. See [Node content slots](node-content.md#node-content-slots). |
| `ConfigSchema` | Typed schema for a template's editable config — a list of `PropertyDefinition`s + an optional list of `PropertyRule`s. See [Property schema + rules engine](property-schema.md#property-schema--rules-engine). |
| `PropertyDefinition` | One inspector field — `Text` / `Textarea` / `Number` / `Boolean` / `Select` / `Color` / `File` / `CodeEditor` / `Custom`. Each variant carries per-kind validation + defaults. |
| `PropertyRule` | Reactive cascade: triggers + `Predicate` + `PropertyEffect`s. The editor applies rules whenever a config key changes; results emit as `NodeConfigChanged` events. |
| `InspectorPatchRequest` | One inspector edit — `{ node, path: flat-key, value }`. Hosts route it through `editor.apply_inspector_patch(...)` to run validation + the rule cascade. |
| `LayoutStrategy` | `Manual` (default) — `Layered(LayeredConfig)` for DAGs, `Force(ForceConfig)` for cyclic / organic graphs, both group-bbox-aware via a hierarchical pipeline. `Custom` accepts a host closure. |
| `ThemeResolver` / `NodeEditorTheme` | Theme tokens + per-host overrides for colors, radii, shadows, fonts. |

## Crate layout

| Module | Contents |
| ------ | -------- |
| `editor` | `NodeEditor`, `RenderStats`, dispatch, all granular methods. |
| `node` | `NodeId`, `NodeTemplate`, `NodeInstance`, `NodeShape`, `NodeContent`. |
| `port` | `PortKind`, `PortDesc`, `PortAddress`, `PortPosition`, `PortMetadata`, `PortCategory`. |
| `connection` | `Connection`, `ConnectionId`, `ConnectionState`, `ConnectionEvent`, `ConnectRequest`, `ValidationOutcome`. |
| `group` | `Group`, `GroupId`, `StatusBadge`, `BadgeKind`, plus group-request types. |
| `event` | `EditorEvent` (incl. `UndoRequested` / `RedoRequested` / `DuplicateNodesRequested` / `SelectAllRequested`), `EditorCommand` (incl. `Composite`), `ClickModifiers`, `FlashKind`, `HoverTarget`, `AlignEdge`, `DistributeAxis`. |
| `history` | `History`, `HistoryEntry`, `CoalesceKey`, `TransactionFn`, `DEFAULT_CAP`. |
| `icon` | `NodeIcon` — SVG-backed icon resource. |
| `subgraph` | `ExposedPort`, `InternalTarget`, `NavigationCrumb`. |
| `layout` | `LayoutStrategy`, `apply_layout`, `LayeredConfig`, `ForceConfig`. |
| `interaction` | `DragConnect`, drag-membership classification helpers. |
| `theme` | `NodeEditorTheme`, `ThemeResolver`, all colour / radius / shadow accessors. |
| `render` | Free-function paint routines + `content_slot_rects`. |
| `slot` | Off-render layout compute + cache. |
