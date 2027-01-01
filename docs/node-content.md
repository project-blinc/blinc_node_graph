# Node content

The soft-disabled state and the content slots inside node bodies.

[Back to the README](../README.md)

## Soft-disabled state

A node or group can be soft-disabled — visually ghosted, dataflow
appears broken at that point, no other state changes. Member
nodes inherit a disabled group's state without their own
`disabled` flag being touched.

```rust
NodeInstance::new(id, comp, pos).with_disabled(true);
Group::new(id, name).with_disabled(true);

editor.set_node_disabled(&id, true);
editor.set_group_disabled(&gid, true);
```

Rendering effect:

- Node body / header / icon / title / badge paint at
  `theme.node_disabled_alpha()` (default 0.45) via a single
  opacity push.
- Group chrome (backdrop, border, header text, badge, chevron)
  dims the same way when `Group.disabled`.
- Every edge incident to a disabled node renders in the faded
  `Pending` style regardless of the connection's own `state`.

## Node content slots

Templates can attach an immediate-mode UI rendered inside the node
body via [`blinc_portal_ui`]. The portal owns its own widget
storage + signal subscriptions; changes to any signal the closure
reads repaint the canvas on the next frame.

```rust
NodeTemplate::new("filter", "Filter")
    .with_icon(my_icon())
    .with_input(PortDesc::new("in", "in", Direction::Input, MyKind::Number))
    .with_output(PortDesc::new("out", "out", Direction::Output, MyKind::Boolean))
    .with_content(80.0, |node_id, ui| {
        ui.label(&format!("threshold = {:.2}", threshold.get()));
        ui.slider_signal(&threshold, 0.0..1.0);
        if ui.button("Reset").clicked {
            threshold.set(0.5);
        }
    });
```

The slot grows automatically: the height arg is a MIN, the portal
reports its consumed height and the body grows on the next frame
when the closure paints more. The portal also enforces rect-clip
along the inset corner so widgets and `allocate_painter` paint
can't bleed outside the slot.

See [`blinc_portal_ui` README](https://github.com/project-blinc/blinc_portal_ui/blob/main/README.md) for
the widget catalogue (`label`, `button`, `slider`, `switch`,
`text_input`, each with a `_signal` form) + `allocate_painter` for
free-form draw (sparklines, sketches, custom visualisations) +
overlay-escape for popovers / dropdowns.

The closure above is the **static** path (you write the widgets). For
the **dynamic** path, where a host-supplied schema is composed into the
body automatically, see
[Schema-driven content slots](content-walker.md#schema-driven-content-slots-the-walker).

[`blinc_portal_ui`]: ../blinc_portal_ui
