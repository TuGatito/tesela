# Tesela Layout Engine

Tesela uses a pure, deterministic, **Clay-style multi-pass immediate-mode layout solver** implemented in [`src/layout.pengu`](../src/layout.pengu) with zero windowing, rendering, or FFI dependencies.

Every frame runs the same predictable lifecycle:

```
begin_frame_env(env, input)
  └─ open_row / open_column / open_grid / open_overlay / add_box / add_text
finish_frame()
  ├─ 1. measure_text_initial()   (unconstrained text widths & baselines)
  ├─ 2. measure_intrinsic_pass() (bottom-up fit & min sizes)
  ├─ 3. resolve_sizes_pass()     (top-down grow, shrink, percent, grid, wrap)
  ├─ 4. refine_wrapped_text()    (up to 3 passes re-wrapping constrained text)
  ├─ 5. position_pass()          (final x/y, clips, scrollbars, sticky, overlays)
  └─ 6. process_interaction()    (hit-testing, hover/active/focus, wheel scroll)
render_commands()                (owned RenderCommand list + attached node commands)
```

---

## Sizing Modes

Defined in [`src/types.pengu`](../src/types.pengu):

| Helper | Behavior |
|---|---|
| `types::fit_size()` | Shrink-wraps to intrinsic content size (clamped to optional `min`/`max`). |
| `types::fixed_size(px)` | Exact logical pixel size. |
| `types::grow_size(weight)` | Expands to absorb remaining main-axis surplus proportionally to `weight`. |
| `types::percent_size(fraction)` | Fraction (`0.0`–`1.0`) of the parent's inner content box (or viewport for roots). |
| `.with_bounds(min, max)` | Clamps any sizing mode to `[min, max]` logical pixels. |

### Automatic Scroll/Clip Minimum Size

Following CSS Flexbox & Clay rules, containers with `Overflow::Scroll` (or `Overflow::Hidden` on a `Grow`/`Percent` axis) compute an automatic intrinsic minimum equal to their padding + border inset rather than summing all child minimums. This allows panels and `virtual_list` containers to shrink cleanly to their available viewport without forcing ancestor expansion.

---

## Containers & Alignment

- **Row (`open_row`)**: lays children out left-to-right.
- **Column (`open_column`)**: lays children out top-to-bottom.
- **Grid (`open_grid`)**: supports fixed column counts and auto-fit minimum tracks (`GridConfig`).
- **Alignment**:
  - `MainAxisAlignment`: `Start`, `Center`, `End`, `SpaceBetween`
  - `CrossAxisAlignment`: `Start`, `Center`, `End`, `Stretch`, `Baseline`
- **Flex Wrap**: `FlexWrap::Wrap` wraps overflowing flow children onto multiple lines and propagates line heights back up to `Fit` ancestors.
- **Spacing**: `padding` (inner), `gap` (main axis), `cross_gap` (between wrapped lines / grid rows), and `border_width` (subtracted cleanly via border-box inset).

---

## Positioning Modes

- **`Relative` (default)**: participates in normal flow; optional `.with_offset(dx, dy)` shifts visually without altering sibling placement.
- **`Absolute`**: removed from flow and placed relative to its parent's content box using `InsetEdges(left, right, top, bottom)`. Useful for carets, graph nodes, minimaps, badges, and tooltips.
- **`Overlay` (`open_overlay` / `close_overlay`)**: independent root-level tree that escapes all parent clip rectangles, renders in ascending `z_index` order, supports optional scrim backdrops (`OverlayPlacement.scrim_color`), and is hit-tested before the main tree.

---

## Clipping, Scrolling & Retained State

- Each axis independently supports `Overflow::Visible`, `Overflow::Hidden`, or `Overflow::Scroll`.
- Effective `clip_rect` is intersected down the tree after subtracting padding and border inset.
- Scroll offsets are retained across frames by `id` inside `InterfaceContext` and clamped to valid `[0, max_scroll]` bounds on every `position_pass`.
- Wheel events start at the deepest scrollable node under the pointer and chain unconsumed delta upward to ancestor scroll containers.
- Programmatic helpers:
  - `ctx.scroll_node(id, dx, dy)`
  - `ctx.set_scroll(id, x, y)`
  - `ctx.scroll_into_view(id, padding_px)`
  - `ctx.scroll_metrics(id)` (previous frame during active frame, current after `finish_frame`)
  - `ctx.node_rect(id)` / `ctx.node_clip(id)`

---

## Text Measurement Contract

Tesela never calls a font library directly. Hosts provide a `types::TextMeasurer` callback receiving `TextMeasureRequest`:

- `text`, `font_id`, `font_size` (already multiplied by `LayoutEnvironment.text_scale`)
- `max_width`, `wrap`, `max_lines`, `ellipsis`

It returns `TextLayout` containing wrapped `TextLine` entries, `total_width`, `total_height`, `min_width` (longest unbreakable word), and `baseline`.

---

## Render Commands & Attached Layers

`ctx.render_commands()` returns an owned `vector<commands::RenderCommand>` containing:

- `CommandKind::Rectangle` (filled box with optional `corner_radius`)
- `CommandKind::Border` (stroked border with optional `corner_radius`)
- `CommandKind::Text` (single positioned line)
- `CommandKind::Line` (segment for wires, rulers, charts)
- `CommandKind::Custom` (opaque backend payload, e.g. `"image"` textures)

Commands emitted via `ctx.emit_line(...)`, `ctx.emit_bezier(...)`, and `ctx.emit_custom(...)` while a container is open attach to that container's layer (`build_render_commands_ex`) so they paint **above the container's background/text and below its children, modals, and overlays**.

---

## Interaction, Input & Companion Modules

- **Interaction (`src/interaction.pengu`)**: hit-testing respecting overlays and clips, primary/secondary (right-click) capture, double-click flags, `Tab`/`Shift+Tab` focus traversal with overlay focus trapping, and keyboard activation (`Enter`/`Space`).
- **Cursor hints**: widgets call `ctx.set_cursor(types::CursorKind::...)`; hosts read `ctx.cursor_kind()`.
- **Global theming (`src/theme.pengu`)**: `ThemeTokens` with `dark_theme()`, `light_theme()`, `custom_dark_theme(...)`, `custom_light_theme(...)`, and fluent `.with_*()` builders.
- **Animation (`src/animation.pengu`)**: `lerp`, `lerp_color`, `damp`, easing curves, `Tween`, and `Spring`.
- **i18n (`src/i18n.pengu`)**: `LocaleStrings` with English and Spanish presets.
- **Accessibility (`src/accessibility.pengu`)**: `A11yRole`, `A11yNode`, and `A11yTree`.
- **Drag & Drop (`src/drag_drop.pengu`)**: generic `DragDropState` coordinator.
