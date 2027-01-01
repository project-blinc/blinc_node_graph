# Signals and events

The state that a host can observe, the one-shot events, the validation callback and the keyboard shortcuts.

[Back to the README](../README.md)

## Signals (continuous observable state)

Each signal bumps on every change to its associated state; pair
with `derived(...)` or `effect_with_deps(...)` to react.

```rust
editor.graph_signal()       -> SignalId;   // any graph mutation
editor.drag_state_signal()  -> SignalId;   // drag-to-connect FSM transitions
editor.hover_signal()       -> SignalId;   // hovered node / port / edge changes
editor.events_signal()      -> SignalId;   // any EditorEvent pushed
editor.canvas_kit().viewport_signal()      // pan / zoom
editor.canvas_kit().selection_signal()     // selection set
editor.canvas_kit().interaction_signal()   // hover / active
```

Paired state getters (call from inside `derived` / `effect`):

```rust
editor.graph_revision()  -> u64;
editor.drag_state()      -> DragConnect;
editor.hovered()         -> Option<HoverTarget>;  // Node/Port/Edge/Group
editor.last_render_stats() -> RenderStats;        // { visible_nodes, total_nodes, ... }
```

## Events (discrete one-shots)

Drained reactively by depending on `events_signal()`:

```rust
let evts = editor.events_signal();
effect_with_deps([evts], move || {
    for evt in editor.drain_events() {
        match evt {
            EditorEvent::NodeDragged { id, position }   => host.move_node(id, position),
            EditorEvent::ConnectionAccepted(req)        => host.add_edge(req),
            EditorEvent::DeleteNodesRequested(ids)      => host.delete_nodes(ids),
            EditorEvent::DeleteConnectionRequested(id)  => host.delete_edge(id),
            EditorEvent::CreateGroupRequested(req)      => host.create_group(req),
            EditorEvent::AddToGroupRequested(req)       => host.add_to_group(req),
            EditorEvent::RemoveFromGroupRequested(req)  => host.remove_from_group(req),
            EditorEvent::ToggleCollapseRequested(req)   => editor.set_group_collapsed(&req.group, req.collapsed),
            EditorEvent::DeleteGroupRequested(req)      => host.delete_group(req.group),
            EditorEvent::LayoutApplied(positions)       => host.apply_layout(positions),
            EditorEvent::MultiSelectionSettled { node_ids, anchor_screen } => host.show_toolbar(node_ids, anchor_screen),
            EditorEvent::SelectionCleared               => host.hide_toolbar(),
            EditorEvent::NodeClicked { id, modifiers }  => host.handle_click(id, modifiers),
            EditorEvent::EdgeClicked { id }             => host.handle_edge_click(id),
            EditorEvent::ConnectionRejected { from, to, reason } => host.show_reject_toast(from, to, reason),
            EditorEvent::EditGroupTitleRequested { group, current, anchor_screen } => host.open_title_editor(group, current, anchor_screen),
            EditorEvent::EditGroupDescriptionRequested { group, current, anchor_screen } => host.open_description_editor(group, current, anchor_screen),
            EditorEvent::NodeConfigChanged { node, key, previous, value, from_rule } => {
                // Propagate the new value into the host's runtime model.
                // `from_rule=true` distinguishes cascade overrides from
                // direct user / inspector patches. See
                // [Property schema + rules engine](property-schema.md#property-schema--rules-engine).
                host.on_config_changed(node, key, previous, value, from_rule);
            }
            // Keyboard-originated one-shots (Cmd-A / Cmd-D / Cmd-Z / Cmd-Shift-Z):
            EditorEvent::SelectAllRequested            => host.select_all(),
            EditorEvent::DuplicateNodesRequested(ids)  => host.duplicate_nodes(ids),
            EditorEvent::UndoRequested                 => history.undo(&editor),
            EditorEvent::RedoRequested                 => history.redo(&editor),
        }
    }
});
```

`UndoRequested` / `RedoRequested` are one-shot signals — the editor
never tracks history itself. Hosts wire them to a `History` stack
([History](history.md#history)) or to their own undo / redo engine. The
duplicate / select-all events are similarly host-defined: the
editor doesn't mint fresh `NodeId`s and doesn't presume what
"select all" means when off-canvas siblings exist.

## Validation callback (sync)

The only callback surface — used for drag-time validation where a
host needs to answer mid-gesture:

```rust
editor.on_connect_request(|req: &ConnectRequest<K>| -> ValidationOutcome {
    // Synchronous answer drives the in-flight preview line's
    // colour (green = accept, red = reject) BEFORE the gesture
    // settles. ValidationOutcome::Accept | RejectWithReason(s).
});
```

## Keyboard shortcuts

Built into the canvas div when the editor has focus (clicking the
canvas takes focus automatically). On macOS the modifier is `Cmd`;
on every other platform it is `Ctrl` — `blinc_core::events::Modifiers::command`
picks the right one and the editor reads it from the live
`KeyDown` event:

| Key | Action |
| --- | ------ |
| `Esc` | Cancel an in-flight drag-to-connect gesture (no-op otherwise so the host can route to dialogs). |
| `Shift` + `Delete` / `Shift` + `Backspace` | Fire `EditorEvent::DeleteNodesRequested` / `DeleteConnectionRequested` / `DeleteGroupRequested` for every selected entity. The Shift modifier is required so plain `Delete` / `Backspace` is released back to focused text widgets (search box, inline title editor) without the canvas hijacking the keystroke. |
| `Shift` + `D` | Toggle soft-disabled on every selected node + group. Mixed-state selections all flip together based on the first entity's state. The Shift modifier is required for the same reason as `Shift+Delete` — plain `D` belongs to focused text widgets so a search query containing `D` doesn't lose the character to the canvas-side disable toggle. |
| `Cmd` / `Ctrl` + `A` | Emit `EditorEvent::SelectAllRequested`. Host calls `editor.canvas_kit().set_selection(...)` with whatever shape "all" means for it. |
| `Cmd` / `Ctrl` + `D` | Emit `EditorEvent::DuplicateNodesRequested(node_ids)` carrying every `node:`-prefixed id in the current selection (suppressed when empty). Host mints fresh `NodeId`s + offsets the clone positions. |
| `Cmd` / `Ctrl` + `Z` | Emit `EditorEvent::UndoRequested`. Host pops its [History](history.md#history) stack. |
| `Cmd` / `Ctrl` + `Shift` + `Z` | Emit `EditorEvent::RedoRequested`. |

`handle_key_down` is also exposed as a public method:

```rust
editor.handle_key_down(kc: KeyCode, mods: Modifiers) -> bool;
```

Returns `true` when the editor consumed the key. Hosts that own
their own canvas div (or want to layer shortcuts on top) can call
it directly to either intercept BEFORE the editor (skip the call)
or AFTER (check the bool and fall through to host shortcuts when
`false`). The default wiring (`canvas.on_key_down(...)`) is set up
automatically by `editor.element()`.
