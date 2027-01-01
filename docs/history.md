# History

Undo and redo: the command log, drag coalescing, host-defined transactions and re-syncs.

[Back to the README](../README.md)

## History

Undo / redo lives in `History<K, N, C, G>` (re-exported from the
crate root). The editor never tracks history itself — it just
emits `UndoRequested` / `RedoRequested` events on `Cmd-Z` /
`Cmd-Shift-Z`. The host owns the stack, decides what counts as
one user gesture, and calls `History::undo` / `History::redo` from
its event drain.

The strategy is command-log + inverse, not full snapshots: each
entry stores the forward `EditorCommand` that was applied plus the
inverse needed to undo it. Memory is bounded by entry count (default
cap `100`, ~200 KB worst case) rather than graph size.

```rust
use blinc_node_editor::{History, CoalesceKey, EditorCommand};

let history: History<DemoPort, (), (), ()> = History::with_default_cap();
// or History::new(cap); cap of 0 silently discards every push.

// Record a single user edit.
history.push(
    EditorCommand::InsertConnection(conn.clone()),
    EditorCommand::RemoveConnection(conn.id),
    "Add Connection",
);

// Drag gestures collapse into one entry: every per-frame
// UpdateNodePosition shares the same CoalesceKey::DragNode(id),
// so a 60 fps drag is ONE undoable step.
history.push_coalesced(
    CoalesceKey::DragNode(id.clone()),
    EditorCommand::UpdateNodePosition(id.clone(), new_pos),
    EditorCommand::UpdateNodePosition(id, gesture_start_pos),
    "Move Node",
);

// Undo / redo dispatch against the editor with recording suspended,
// so the inverse doesn't re-land on the stack. The Option carries
// the entry's label for transient UI feedback.
if let Some(label) = history.undo(&editor) {
    host_resync_from_editor(&editor);
    toast(format!("Undid {label}"));
}
history.can_undo();           // -> bool
history.can_redo();           // -> bool
history.next_undo_label();    // -> Option<&'static str>
history.clear();              // swap-document boundary
```

Destructive edits use `EditorCommand::Composite` for the inverse —
e.g. `RemoveNode` undoes as a `Composite` re-inserting the node, every
incident connection, and each affected group's previous member
list. The editor's `graph_snapshot()` accessor is the cheapest way
to read the post-undo state back into a host mirror:

```rust
let (nodes, connections, groups, exposed) = editor.graph_snapshot();
```

### Host-defined transactions

Some gestures mutate state the editor doesn't know about (host
project file, preset library, inspector caches). `push_transaction`
records a pair of `Fn` closures that re-apply / reverse the gesture
in one shot, so the user still sees one undoable step:

```rust
let editor_t = editor.clone();
let host_t = host.clone();
let new_preset = preset.clone();
let old_preset = host.read_preset(&node_id);
history.push_transaction(
    {
        let editor_t = editor_t.clone();
        let host_t = host_t.clone();
        let new_preset = new_preset.clone();
        move || {
            host_t.apply_preset(&node_id, &new_preset);
            editor_t.set_node_badge(&node_id, Some(StatusBadge::info(0)));
        }
    },
    {
        move || {
            host_t.apply_preset(&node_id, &old_preset);
            editor_t.set_node_badge(&node_id, None);
        }
    },
    "Apply Preset",
);
```

Closures are `Fn + Send + Sync + 'static` (each entry can be
replayed any number of times). Recording is suspended for the
duration of the closure, so calling `history.push` from inside is
a no-op — no self-recording loops. Transactions never coalesce
(`push_coalesced` only folds over a back-most `Command` entry).

### Programmatic re-syncs

Runtime instrumentation that the user shouldn't be able to undo —
runtime badges from a deploy pipeline, connection-state ticks,
host re-syncs after a model swap — bypasses history. Either skip
the `push` entirely OR wrap with `with_recording_off`:

```rust
history.with_recording_off(|| {
    editor.set_graph(snapshot.nodes, snapshot.connections, snapshot.groups, snapshot.exposed);
});
```

`set_graph` is also the natural place to `history.clear()`: a new
document shouldn't let the user "undo" back into the previous one.
