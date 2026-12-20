# tesela

Tesela is a declarative immediate-mode user-interface library for PenguScript. Each frame, application code opens containers and adds leaf nodes; Tesela measures and arranges the tree, updates generic interaction and scroll state, and returns owned render commands and events. Renderers execute commands and never compute layout.

The core is pure PenguScript with no Raylib, window, FFI, or `unsafe` dependency.

## Current state: version 0.13.0

Implemented core and layout capabilities:

- **Flexible sizing**: `Size` separates `SizeBasis` (`FitContent`, `Fixed`, `Percent`, `MinContent`, `ViewportPercent`), `grow_weight`, `shrink_weight`, `minimum`, and `maximum`. Positive main-axis surplus uses bounded iterative grow freezing; deficits shrink proportionally to minimum-content floors. `shrinkable_size(...)` and `fixed_shrinkable_size(...)` set an explicit minimum that overrides the automatic min-content floor, allowing CSS-style `min-width: 0` shrinking. Flow children honor `order`, and relative positioning offsets a node without changing its flow slot.
- **Intrinsic measurement**: containers, grids, text, and leaves maintain distinct preferred and minimum content sizes. Wrapped flow minimum main extent uses the largest child minimum; fixed bases contribute their explicit minimum; absolute children do not contribute to flow intrinsics.
- **Aspect ratio**: `LayoutStyle.aspect_ratio` derives the missing definite dimension; explicit width and height take precedence.
- **Responsive environment**: `LayoutEnvironment` carries viewport, safe-area insets, keyboard insets, device pixel ratio, and text scale. Layout works in logical pixels in the usable viewport; effective text size is `font_size * text_scale`.
- **Containers**: rows, columns, and grid. Grid supports fixed equal column counts and auto-fit tracks with minimum track width and optional maximum column count, row-major one child per cell. Grid intrinsic heights aggregate per-row maxima and include row gaps; `row_gap_pixels`/`column_gap_pixels` on the style take precedence over the definition gap, then fall back to `gap`. Grid cells honor `justify_self`, `AlignSelf`, percent/viewport/min-content bases, grow fill, aspect ratio, and align-content row distribution.
- **Wrap and alignment**: `FlexWrap::Wrap`, `AlignContent` (including Stretch), `CrossAxisAlignment::Baseline`, `AlignSelf`, `justify_self`, main/cross gaps, `justify_content`, padding, and absolute positioning with `InsetEdges`, `z_index`, and containing blocks. Each wrapped line measures its own cross extent before alignment.
- **Text**: constrained `TextMeasurer` contract returning lines with widths, heights, baselines, block size, and minimum width. Supports wrap, ellipsis, maximum line count, and text alignment inside nodes. Layout refines constrained width per root subtree with named convergence epsilon bounds.
- **Overflow and clipping**: `Visible`, `Hidden`, and `Scroll` per axis. Clips are `ClipShape` values with rectangle and corner radius, intersected independently per axis and attached to every command. Content boxes and clips exclude padding and effective border width. Scroll content bounds derive from final local child geometry without double-counting padding, and track leading (left/top) overflow in addition to trailing overflow; scroll offsets can reach both ranges and are retained by `NodeId`.
- **Overlays**: `open_overlay(style, options, placement)`/`close_overlay()` declare independent root trees measured against the usable viewport. `OverlayPlacement` supports Start/Center/End/Stretch alignment and optional anchor placement (`anchor_node_id`, `OverlaySide`, offsets) that follows the anchor, flips when it would overflow, and shifts inside the usable viewport. Absolute overlays apply insets inside the usable viewport. `uses_full_viewport` ignores safe-area and keyboard insets for edge-to-edge scrims and media, and `scrim_color` emits a full-viewport background command behind the overlay. All roots paint in stable ascending `z_index` order with main before overlays at ties; overlays escape parent clips and are hit-tested first.
- **Generic interaction**: pointer IDs, pointer kinds (Mouse/Touch/Pen), typed pointer capture, cancellable pointers, hover only for mouse/pen, typed key codes, directional focus navigation, Tab/Shift+Tab wrapping, focus traps for overlays, focus restoration, activation events for pointer and keyboard, and visual style resolvers. Core has no button types; the reusable button lives in `src/widgets/button.pengu`.
- **Scroll**: horizontal and vertical scroll containers with wheel delta X/Y, upward chaining of unused delta, retained offsets, `scroll_node`, `scroll_to`, `scroll_metrics`, and bounded clamp/re-layout convergence after every layout. Scroll metrics expose reachable axes and thumb visibility fractions.
- **Render commands**: background rectangles, rounded borders, positioned text lines, lines, circles, images with fit/source-region metadata, and opaque custom commands. All commands carry `ClipShape`, opacity, and stable declaration/z ordering.
- **Diagnostics/validation**: pure validation helpers produce English error messages; `InterfaceContext` fails fast with assertions.

## Adding Tesela as a dependency

Once this repository has a committed commit or tag, add it as a package dependency:

```sh
pengu add https://github.com/TuGatito/tesela --name tesela
```

```toml
[dependencies.tesela]
git = "https://github.com/TuGatito/tesela"
ref = "<commit-or-tag>"
```

PenguScript has no filesystem path dependency. The demo imports the working tree with a relative `invoke`, while declaring its Raylib bindings as a normal `file://` git dependency.

## Usage sketch

```pengu
invoke "std/color"
invoke "tesela/src/lib" as tesela
invoke "tesela/src/types" as types

measure_text = (request: types::TextLayoutRequest) -> types::TextLayout
  -- Replace with renderer font measurement.
  line = types::TextLine(request.text, 0.0, request.font_size_pixels * 1.25, request.font_size_pixels * 0.8)
  mut lines: vector<types::TextLine> = []
  lines.push(line)
  types::TextLayout(lines, types::Dimensions(0.0, line.height_pixels), line.baseline_pixels, 0.0)

main = -> void
  mut interface_context = tesela::InterfaceContext(types::TextMeasurer(measure_text))
  environment = types::LayoutEnvironment(types::Dimensions(960.0, 640.0))

  mut root_style = types::LayoutStyle()
  root_style.width = types::grow_size(1.0)
  root_style.height = types::grow_size(1.0)
  root_style.padding = types::uniform_padding(16.0)

  mut options = types::NodeOptions()
  options.node_id = types::NodeId("root_panel")

  interface_context.begin_frame(environment)
  interface_context.open_column(root_style, options)
  interface_context.add_text("Hello Tesela", types::LayoutStyle())
  interface_context.close_container()
  output = interface_context.finish_frame()
  -- output.commands contains owned render commands; output.events contains input events.
```

## Layout semantics

- Coordinates and lengths are logical pixels.
- Percent basis resolves against the parent inner extent; viewport percent resolves against the usable viewport width or height; root percent resolves against the usable viewport.
- Grow uses main-axis surplus only; cross-axis stretching is controlled by `CrossAxisAlignment` and `AlignSelf`.
- Shrink reduces main-axis deficit by `shrink_weight` down to `max(minimum, minimum_content_size)`.
- Grid columns are equal-width tracks inside the inner width, with optional column/row gaps. Grid children resolve width against their track and height against their row; fit-content cells keep their content width unless `justify_self` stretches or grows, and rows distribute free cross space through `align_content`.
- Wrapped flow lines measure base cross extents without stretching; Stretch alignment then fills the line's final cross extent, and align-content distributes leftover cross space between lines.
- Overflowing, clipped content remains deterministic and is never shrunk unless shrink weights request it; hit testing respects effective per-axis clips including rounded clip bounds. Visible descendants outside an unclipped parent remain hit-testable. Containers propagate their first descendant baseline to parent alignment.

## Input, focus, and scroll

`FrameInput` carries `pointer_id`-tagged snapshots and chronological events. Pointer events carry kind, position, and primary status. Points captured on press receive release and click only if released inside the captured node; cancelled pointers never click. Focusable nodes are traversed in declaration order; overlays with `traps_focus` confine Tab traversal and restore previous focus when closed. Arrow keys move focus to nearest candidates in the chosen direction.

Scroll containers clip their children per axis and retain offsets by `NodeId`. Wheel events start at the deepest scrollable node under the pointer and propagate leftover delta upward unless a node blocks wheel handling. Offsets are clamped on every layout after resize or content changes, including positive offsets for content above or left of the origin. Optional snap steps (`scroll_snap_step_x_pixels`, `scroll_snap_step_y_pixels`), and opt-in track/thumb colors emit scrollbar commands with configurable width and minimum thumb size. `PositionType::Sticky` keeps headers and footers inside the scrollport with `sticky_inset_pixels`. Touch pointers drag the deepest scroll container under the finger, `scroll_into_view(node_id, padding_pixels)` reveals an offscreen node in its ancestor scrollports, and focused scroll containers respond to Home, End, PageUp, and PageDown. Scrollbar tracks and thumbs page on press and drag proportionally to the full scroll range. Releasing a touch drag starts a decaying inertial fling along the last drag direction.

## Renderer contract

`finish_frame()` returns `FrameOutput` with owned commands and events. Commands are inspected through `as_background_rectangle()`, `as_border()`, `as_text_label()`, `as_line()`, `as_circle()`, `as_image()`, and `as_custom()`. Every command carries its resolved `ClipShape`, opacity, and ordering. Renderer-specific concerns such as asset lookup, text rasterization, scissor/mask implementation, DPI application, and custom command handling stay outside the core.

Custom command identifiers follow `namespace.name@version`; payload strings are opaque. Unknown identifiers and unresolved image assets are skipped deterministically by the demo renderer.

## Testing

Windowless deterministic tests live in `tests/`:

- `layout.test.pengu`: environment/safe areas/keyboard/text scale, viewport/percent sizing, grow/shrink redistribution, aspect ratio, grid auto-fit, wrap alignment, scroll metrics.
- `layout_intrinsic.test.pengu`: minimum-content basis, longest-word text minimum, nested shrink floors, and single-track grid minimums.
- `layout_wrap.test.pengu`: wrapped line cross extents, line-local stretch, align-content stretch, and align-self within a line.
- `layout_scroll.test.pengu`: padded scroll content bounds, grid and absolute overflow bounds, and resize reclamping.
- `layout_grid.test.pengu`: grid cell percent/fit/stretch sizing, justify/align self, row alignment, and aspect ratio.
- `layout_overlay.test.pengu`: overlay placement, absolute insets, global z paint order, focus traps/stack restoration, and layout queries.
- `text_layout.test.pengu`: wrapped padding, ellipsis line limits, and root-subtree refinement isolation.
- `interaction.test.pengu`: pointer click, capture, cancellation, multi-pointer capture, Tab/arrow focus, focus traps and restore, vertical/horizontal scroll, chaining, programmatic scroll, resize clamping.
- `commands_validation.test.pengu`: wrapped/ellipsized text, alignment, rounded border/clip, opacity multiplication, primitives, images, custom payloads, validation errors.
- `layout_p0.test.pengu`: explicit minimum override, overflow hit testing outside unclipped parents, per-axis clipping, negative scroll reach, grid intrinsic height/style gaps, and border-box subtraction.
- `layout_p1.test.pengu`: anchored overlay shift/flip, fixed viewport positioning escaping clips, relative positioning, order, and scrollbar reach/thumb metrics.
- `layout_p1_completion.test.pengu`: scroll snap and scrollbar commands, sticky headers, full-viewport overlay scrims, RTL alignment, environment queries, scroll-into-view, touch-drag scrolling, scrollbar dragging, keyboard paging, and inertial touch flings.

Run from the repository root:

```sh
pengu fmt --check .
pengu check src/lib.pengu
pengu test .
pengu audit --unsafe
```

## Raylib demo

`examples/demo/` has its own `pengu.toml` and lockfile. From that directory:

```sh
mkdir -p build build/web build/android
pengu build src/main.pengu --release --out build/tesela-demo
./build/tesela-demo

pengu build src/main.pengu --platform emscripten --out build/web/app.html
pengu build src/main.pengu --platform android --android-abi arm64-v8a --out build/android/tesela-demo.apk
```

The demo window is titled `Tesela` and contains a space-between header with real Save and Cancel buttons, a percent-width sidebar, a growing panel, and an English footer reporting clicks and viewport size. The demo renderer maps every command primitive, applies scissor clips and opacity, skips unresolved images, and treats custom commands as explicit no-ops.

## Recent updates (91 widgets + P0 foundations)

Tesela now ships **91 reusable widgets** under `src/widgets/` covering PC, Web, Android, and ComfyUI/Blueprints-style node graphs:

- **Forms & Inputs**: `text_input` (selection, clipboard paste, IME preview, undo/redo, Text cursor), `text_area` (`wrap_text` + caret cache), `password_input`, `search_input`, `number_input`, `slider`, `range_slider`, `checkbox`, `radio`, `switch`, `dropdown`, `combobox`, `multi_select`, `date_picker`, `time_picker`, `otp_input`, `masked_input`, `color_picker`, `tag_input`, `rating`, `form_field`, `attachment_list`, `drop_zone`.
- **Navigation & Layout**: `tabs`, `breadcrumb`, `pagination`, `accordion`, `drawer`, `toolbar`, `menu`, `app_bar`, `bottom_nav_bar`, `navigation_rail`, `segmented_control`, `stepper`, `command_palette`, `bottom_sheet`, `action_sheet`, `fab`, `speed_dial_fab`, `split_pane`, `dock_panel`, `card`, `divider`, `onboarding_pager`, `carousel`, `swipe_row`.
- **Data, Charts & Media**: `table`, `virtual_list`, `tree_node`, `list_tile`, `avatar`, `badge`, `stat_card`, `bar_chart`, `line_chart`, `donut_chart`, `heatmap`, `timeline`, `key_value_grid`, `media_controls`, `image_view`, `kanban_board`, `chat_bubble`, `comment_thread`, `pricing_card`, `wheel_picker`.
- **Feedback & Overlays**: `alert`, `snackbar_queue`, `modal`, `confirm_dialog`, `tooltip`, `progress_bar`, `skeleton`, `empty_state`, `connection_banner`.
- **Desktop / IDE & Node Graph**: `code_editor`, `property_inspector`, `status_bar`, `log_viewer`, `diff_viewer`, `keycap`, `canvas_ruler`, `node_canvas`, `graph_node`, `node_minimap`, `add_node_menu`, `group_frame`, `reroute_dot`, `node_inline_control`.

Core P0 additions:
- **Extended `FrameInput` & `CursorKind`** (`secondary_*` right-click, `double_clicked`, `clipboard_text`, `ime_composition`, `ctx.cursor_kind()` / `ctx.set_cursor()`).
- **Global `ThemeTokens`** in `src/theme.pengu` (`dark_theme()`, `light_theme()`, `.with_accent(...)`, `ctx.theme()` / `ctx.set_theme()`).
- **Z-ordered attached render commands** (`emit_line`, `emit_bezier`, `emit_custom`) emitted inside each container's layer.
- **Scroll/clip automatic `min_size = pad`** so virtualized lists and scrollable panels never force ancestor expansion.

## Limitations and roadmap

Remaining work for full commercial readiness:
- TTF/OTF font loading & texture atlas blitting in official platform renderers (Raylib, SDL, Web Canvas/WebGL, Android).
- Animations/easing transitions, i18n/localization, RTL shaping, and accessibility semantics.
- Full text selection/clipboard/undo parity in `text_area` / `code_editor` and native host clipboard/IME bindings.
- Applying `ThemeTokens` across all widget default themes automatically.

## Compiler notes

The checked-out compiler source is used through `bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts`. Documented workarounds in the source include cross-realm helpers instead of same-realm top-level references from rune methods, direct `std/color::Color` use, omen accessor methods for cross-realm matching, explicit import aliases, `size_t` arena indices, and typed local annotations. `pengu doc` currently emits module summaries and declarations rather than per-symbol doc comments; full documentation is written beside every public declaration.

See `docs/PLAN.md` for architecture, algorithms, ownership, and phase details. Licensed under MIT; see `LICENSE`.
