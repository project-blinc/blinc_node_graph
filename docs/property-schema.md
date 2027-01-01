# Property schema and rules

A typed schema for the properties of a node, and the rules engine that reacts to edits.

[Back to the README](../README.md)

## Property schema + rules engine

Templates declare an editable config via a strongly-typed
[`ConfigSchema`](../src/config.rs) — a list of `PropertyDefinition`s
the inspector renders as form widgets, plus an optional list of
`PropertyRule`s that drive reactive cascades when values change.

### Declaring a schema

```rust
use blinc_node_editor::prelude::*;

NodeTemplate::new("filter", "Filter")
    .with_input(PortDesc::new("in", "input", Direction::Input, MyKind::Number))
    .with_output(PortDesc::new("out", "pass?", Direction::Output, MyKind::Boolean))
    .with_property(
        NumberProperty::new("threshold", "Threshold")
            .description("Values >= this pass through")
            .default(0.5)
            .range(0.0, 1.0)
            .step(0.01),
    )
    .with_property(
        BooleanProperty::new("strict", "Strict mode")
            .description("Use > instead of >=")
            .default(false),
    )
    .with_property(
        SelectProperty::new("on_block", "On block")
            .option("drop", "Drop silently")
            .option("warn", "Log a warning")
            .option("error", "Raise an error")
            .default("warn"),
    )
```

Variants and their builders:

| Variant | Builder | Validation knobs |
| ------- | ------- | ---------------- |
| `Text` | `TextProperty::new(key, label)` | `placeholder`, `max_length` |
| `Textarea` | `TextareaProperty::new(key, label)` | `placeholder`, `rows` |
| `Number` | `NumberProperty::new(key, label)` | `min`, `max`, `range`, `step`, `integer`, `unit` |
| `Boolean` | `BooleanProperty::new(key, label)` | — |
| `Select` | `SelectProperty::new(key, label)` | `.option(value, label)` repeated, `multiple` |
| `Color` | `ColorProperty::new(key, label)` | `with_alpha` |
| `File` | `FileProperty::new(key, label)` | `accept(["png", "jpg", ...])` |
| `CodeEditor` | `CodeEditorProperty::new(key, label)` | `language`, `line_numbers`, `line_wrap` |
| `Custom` | `PropertyDefinition::Custom { meta, value }` | Opaque JSON payload for host-rendered widgets |

Every builder shares `.description(...)` + `.required(bool)`.

### Seeding + validating

```rust
use blinc_node_editor::prelude::{default_config, validate};

// Initial config for a freshly-inserted node — every property
// with a declared default lands at its key; rules run once over
// the seeded values so rule-driven defaults are honoured.
let initial = default_config(&template.config_schema);

// Inspector form generation: walk schema + current values together.
for field in blinc_node_editor::prelude::fields(&template.config_schema, &node.config) {
    // field.definition: &PropertyDefinition
    // field.current_value: Option<&Value>
    // field.issues: Vec<ValidationIssue>  (filtered to this field)
    render_widget(field);
}

// Validate the full config — duplicate keys, missing required
// values, out-of-range numbers, unknown select options, text
// max_length overflow. Returns `Vec<ValidationIssue>` partitioned
// by severity (Error / Warning).
let issues = validate(&template.config_schema, &node.config);
```

### Reactive rules

Rules declare a `triggers` list of keys, a `Predicate` over the
current config, and a list of `PropertyEffect`s (`Set` / `Clear`)
to apply when the predicate matches.

```rust
use blinc_node_editor::prelude::{Predicate, PropertyRule, JsonValue};

// Switching `on_block` to "error" implies strict semantics —
// auto-flip the `strict` toggle.
template = template.with_rule(
    PropertyRule::new()
        .trigger("on_block")
        .when(Predicate::Eq {
            key: "on_block".into(),
            value: JsonValue::String("error".into()),
        })
        .set("strict", JsonValue::Bool(true)),
);
```

`Predicate` composes: `Eq` / `NotEq` / `In` / `Truthy` / `Exists`
plus numeric `Gt` / `Lt` / `Gte` / `Lte`, and `All` / `Any` /
`Not` for boolean composition. `PropertyEffect` is one of `Set`
(write value) or `Clear` (remove key from config).

The cascade engine ([`cascade_rules`](../src/config.rs)) iterates
rules until the config stabilises:

- Rules within a single cascade pass evaluate in schema declaration
  order. Effects from earlier rules are visible to later rules in
  the same pass via the live config.
- An effect that doesn't actually change the value (Set with the
  current value; Clear on a missing key) is a no-op and doesn't
  re-trigger the cascade. Most ping-pong rule pairs self-terminate.
- Cascades that genuinely keep changing values (e.g. a `Clear` +
  `Set` ping-pong) cap at `MAX_RULE_CASCADE_DEPTH = 16` iterations
  and emit a `tracing::warn!` if they bail.

### Applying patches

Three editor methods drive config mutations, all of which run the
rule cascade + emit `NodeConfigChanged` events + bump
`graph_signal`:

```rust
editor.patch_node_config(&node_id, "threshold", json!(0.8));
//   Returns Vec<ValidationIssue> for the post-cascade config.

editor.set_node_config(&node_id, full_config_object);
//   Diffs prev vs new at the key level; rules fire only for keys
//   whose value actually changed.

editor.apply_inspector_patch(&InspectorPatchRequest { node, path, value });
//   Thin wrapper over patch_node_config for the inspector event flow.
```

`InspectorPatchRequest.path` is a **flat key** — it matches the
top-level `PropertyMeta::key` on the schema, not a dotted path
into nested structures. Hosts with nested config layouts (e.g.
`config.connection.host`) merge themselves before dispatching, or
emit one request per leaf.

### Observing changes

Each cascade step fires its own `NodeConfigChanged` event so hosts
can observe the full trail:

```rust
EditorEvent::NodeConfigChanged {
    node: NodeId,
    key: String,         // PropertyMeta::key — flat
    previous: Value,     // pre-change value (Null if unset before)
    value: Value,        // post-change value (Null if cleared)
    from_rule: bool,     // false = user/host patch, true = rule cascade override
}
```

A user-driven patch that triggers a cascade emits TWO events for
the touched key: the user-intent write (`from_rule=false`) then the
rule override (`from_rule=true`). Useful for telemetry, history
(see [History](history.md#history)), and propagating changes into the host's
runtime model.
