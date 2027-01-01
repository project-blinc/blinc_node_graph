# blinc_node_graph

A metadata-driven node-graph editor toolkit built on
[`blinc_canvas_kit`]. Typed ports, bezier connectors with drag-to-
connect, immediate-mode content widgets inside node bodies, group
chrome, theme-aware rendering, frustum-culled paint, and a
signal + event API designed for reactive Blinc hosts.


<img alt="Blinc Node Editor" src="https://raw.githubusercontent.com/project-blinc/blinc_node_graph/main/blinc_node_graph_ui.png" />

The crate is generic over the host's port-type (`PortKind`) + per-
node / per-connection / per-group metadata (`<K, N, C, G>`). It
exposes a graph view; the host owns the authoritative graph state
and patches it in response to editor events.

[`blinc_canvas_kit`]: https://crates.io/crates/blinc_canvas_kit

## Status

`blinc_node_graph` 0.1 is on crates.io and works with Blinc 0.7. The core ships: typed ports, connectors, drag to connect, content slots, history, auto-layout, theming and the signal and event API. The API is pre-1.0, so a minor version can change it. [`ROADMAP.md`](https://github.com/project-blinc/blinc_node_graph/blob/main/ROADMAP.md) lists the work that remains. The crate was named `blinc_node_editor` in a first 0.1.0 release, and that name is retired.

## Install

```toml
[dependencies]
blinc_node_graph = "0.1"
```

The crate needs Rust 1.89 or newer, like the Blinc crates. It depends on `blinc_canvas_kit` 0.6 and `blinc_portal_ui` 0.1, and Cargo fetches both.

## Quick start

```rust
use blinc_node_graph::prelude::*;
use blinc_node_graph::{BadgeKind, Group, GroupId, StatusBadge};

let editor: NodeEditor<MyPortKind, (), (), ()> =
    NodeEditor::new("graph-1")
        .with_templates(build_templates())
        .with_snap(8.0);

editor.set_graph(nodes, connections, groups, exposed);
editor.element() // a Div the host mounts inside a full-screen Stateful
```

See [`examples/blinc_app_examples/examples/node_editor_demo.rs`](https://github.com/project-blinc/Blinc/blob/main/examples/blinc_app_examples/examples/node_editor_demo.rs)
in the Blinc workspace for a working setup wired to a `HostGraph`.

## Two design principles

1. **Metadata-driven.** Nodes + ports render from declarative
   `NodeTemplate`s carrying icon / subtitle / ports / config schema.
   Per-instance overrides on `NodeInstance` cover shape / icon /
   subtitle / variant / badge / disabled. Hosts never edit the
   renderer.
2. **Graph-model-agnostic.** Generic over `<K: PortKind, N, C, G>`.
   Compatibility logic lives in the host's `PortKind` impl, not in
   the editor — any DAG runtime plugs in by impl'ing `PortKind` for
   its own port type.

## Documentation

| Page | What it covers |
| ---- | -------------- |
| [Architecture](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/architecture.md) | Layering, core types and the modules of the crate. |
| [Graph, selection and commands](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/graph-and-commands.md) | Build and change the graph, selection, viewport, align and distribute, and command dispatch. |
| [Signals and events](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/signals-and-events.md) | Observable state, one-shot events, the validation callback and keyboard shortcuts. |
| [History](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/history.md) | Undo and redo, drag coalescing, host-defined transactions and re-syncs. |
| [Node content](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/node-content.md) | The soft-disabled state and the content slots inside node bodies. |
| [Property schema and rules](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/property-schema.md) | Typed node properties and the rules engine. |
| [Schema-driven content](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/content-walker.md) | The walker that builds content slots from a schema. |
| [Rendering](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/rendering.md) | Frustum cull, theming, auto-layout, subgraphs and performance defaults. |

## Roadmap

[`ROADMAP.md`](https://github.com/project-blinc/blinc_node_graph/blob/main/ROADMAP.md) tracks remaining work. Shipped:
sliding-port placement (direction-locked), align + distribute,
snap-to-grid, frustum cull, soft-disable (node + group), portal-ui
content slots, granular commands + event channel + signals,
keyboard shortcuts (`Esc`, `Shift+Delete` / `Shift+Backspace`,
`Shift+D`, `Cmd-A`, `Cmd-D`, `Cmd-Z`, `Cmd-Shift-Z`),
[History](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/history.md#history) module
(command-log + inverse, drag coalescing, host-defined
transactions), context menu, inline group rename, layered + force
auto-layouts (group-bbox-aware), typed
[property schema + rules engine](https://github.com/project-blinc/blinc_node_graph/blob/main/docs/property-schema.md#property-schema--rules-engine)
with `NodeConfigChanged` events, typed
[`RegionId`](https://github.com/project-blinc/blinc_node_graph/blob/main/src/region.rs) for canvas-kit hit-region keys.

## Building this crate

The crate builds on its own with `cargo build`. To build it against a local Blinc checkout, add a `[patch.crates-io]` table to the workspace `Cargo.toml` that points the Blinc crates at their local copies.

To run the demo from the Blinc workspace root:

```bash
cargo run -p blinc_app_examples --example node_editor_demo \
  --features="node-editor tabler-icons cn"
```

## License

Apache-2.0.
