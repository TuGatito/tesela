# Tesela Core and Layout Completion Plan

This document records the architecture and implemented phases through version 0.6.0. All repository prose, comments, identifiers, tests, and user-visible demo strings are English.

## 1. Goals

Tesela is a declarative immediate-mode UI core for PenguScript. Application code declares a tree each frame; the core owns measurement, arrangement, clipping, layering, retained interaction state, scrolling, and flat render-command emission. Renderers execute commands and never compute layout.

The 0.6 foundation completes the core and layout before building a widget library, with adaptive desktop and mobile constraints treated as first-class inputs.

## 2. Module Layout

- `src/constants.pengu`: named logical-pixel defaults, alignment factors, refinement limits, opacity limits, grid minimums.
- `src/types.pengu`: geometry, text contracts, sizing basis, environment, grid/overlay content, pointer/key/scroll types, layout styles, render commands and accessors.
- `src/validation.pengu`: pure English error-message validators.
- `src/layout.pengu`: intrinsic measurement, text refinement, responsive environment resolution, grow/shrink distribution, wrap, grid, alignment, absolute positioning, clips, scroll offsets, and final geometry metrics.
- `src/hit_testing.pengu`: clipped rounded hit tests, stable z-ordered traversal, interactive and wheel scroll-chain discovery.
- `src/commands.pengu`: opacity inheritance, clip intersections, z-ordered emission, and primitive/image/custom command construction.
- `src/lib.pengu`: `InterfaceContext` arena, declaration API, overlays, retained state, pointers, focus, scroll, programmatic scroll/focus, and frame finish.
- `src/widgets/button.pengu`: reusable button widget built only on generic core APIs; core never imports it.

## 3. Completed Phases

### Phase 0: Stabilization

- `scroll_content_size` is computed from final arranged child local geometry without scroll offset or duplicate padding, with correct axis assignment for rows, columns, grids, wrap lines, and absolute children.
- Scroll offsets are clamped and re-laid out in a bounded convergence loop (up to `maximum_scroll_layout_passes`) after resize, content change, programmatic scroll, or wheel input.
- Stale interaction, scroll, and pointer-capture state is pruned when identifiers disappear.

### Phase 1: Flexible Sizing and Intrinsic Measurement

- `SizeBasis`: `FitContent`, `Fixed(double)`, `Percent(double)`, `MinContent`, `ViewportPercent(double)`.
- `Size`: `basis`, `grow_weight`, `shrink_weight`, `minimum`, `maximum`; factories `fit_content_size`, `fixed_size`, `percent_size`, `minimum_content_size`, `viewport_percent_size`, `grow_size`.
- Positive main-axis surplus is distributed to grow weights with bounded simultaneous limit freezing and redistribution.
- Main-axis deficits shrink by shrink weight, floored at `max(minimum, minimum_content_size)`.
- Separate preferred and minimum content sizes through `IntrinsicContentSize`; containers, grids, and leaves preserve distinct intrinsic minima, wrap min-content uses the largest child minimum, fixed bases establish minimum floors, and absolute children do not contribute to flow/intrinsic sizing.
- Text width refinement runs per root subtree only and uses named convergence epsilon `text_width_convergence_epsilon_pixels` bounded by `maximum_measurement_refinement_passes`; available width is inner content width with no duplicate padding subtraction.
- `aspect_ratio` derives a missing definite dimension; explicit axes win; limits apply after derivation.

### Phase 2: Layout Environment

- `LayoutEnvironment`: viewport dimensions, safe-area insets, keyboard insets, device pixel ratio, text scale.
- Usable viewport removes safe-area and keyboard insets with zero clamp and translates the root origin.
- Root Grow and Percent bases use the usable viewport; `ViewportPercent` resolves against usable width or height.
- Effective text font size is `style.font_size * environment.text_scale`; renderers do not apply text scale again.
- DPR is carried as environment metadata for renderer conversion; layout remains logical-pixel based.

### Phase 3: Wrap and Grid

- Wrap forms lines using child base main extents and main gap. Each line measures cross base extents without stretching; final line cross space feeds Stretch/alignment and cross offsets; percent sizing still resolves against parent inner cross extent.
- `AlignContent` supports Start, Center, End, SpaceBetween, SpaceAround, SpaceEvenly, and Stretch. Stretch adds equal extra cross space to each line without changing child main sizes.
- Row/column gap overrides apply to main and cross gaps; baseline alignment works per line, with columns treating baseline as Start.
- Grid: `GridDefinition(columns, column_gap_pixels, row_gap_pixels)` and `GridColumns::FixedCount(int)` or `AutoFit(GridAutoFit)`.
- Auto-fit computes equal columns from `floor((inner_width + gap) / (minimum_track_width + gap))` clamped to at least one and optional maximum. Children occupy row-major cells one each; base row height comes from the largest non-stretched child, `align_content` distributes leftover row space, cells honor `justify_self`, `align_self`, percent/viewport/min-content bases, grow fill, and aspect ratio; grid minimum intrinsic uses a single auto-fit column.

### Phase 4: Overlays and Layers

- `open_overlay(style, options, placement)` / `close_overlay()` declare independent overlay roots outside the main container tree. `OverlayPlacement` supports Start/Center/End/Stretch; absolute overlays apply insets inside the usable viewport with insets taking precedence over placement.
- All roots (main then overlays in declaration order) are stable-sorted by ascending `z_index` for painting and reverse hit testing; overlays escape parent clips and blocking flags stop descent into lower layers.
- Focus traps resolve from the topmost trapping root in paint order; overlay previous-focus entries restore focus to the previous still-open overlay or main tree on close, emitting focus events once.
- `arranged_rectangle`, `arranged_clip_rectangle`, and focus restoration support anchoring and modal behavior.

### Phase 5: Generic Interaction and Focus

- `FrameInput` holds pointer snapshots and chronological typed events:
  - pointer pressed/moved/released/cancelled with `PointerId`, `PointerKind`, position, and primary flag;
  - wheel deltas X/Y with optional pointer ID;
  - typed `KeyCode` events with modifiers and repeat flag;
  - text entered events.
- Pointer captures are keyed by pointer ID and survive across frames. Release inside the captured node emits click/activation; cancellation releases capture without click; touch pointers do not drive persistent hover.
- Retained `InteractionState` tracks hovered, pointer-pressed, pointer-down, focused, keyboard-pressed, and active booleans.
- Focus order follows declaration order; Tab/Shift+Tab wraps within the topmost trapping overlay; arrow keys choose nearest directional neighbors; click focuses focusable targets; `request_focus`/`clear_focus` are queued for finish; closing a trapping overlay restores prior focus.
- Visual resolvers return optional overrides for background/text/radius/border/opacity based on interaction state; layout geometry is not changed by visual resolution.
- Button appearance and declaration live in `src/widgets/button.pengu`.

### Phase 6: Scroll Completion

- `ScrollState` exposes offset, maximum offset magnitudes, viewport size, and content size.
- `scroll_metrics`, `scroll_node`, and `scroll_to` support deterministic programmatic scrolling.
- Wheel input targets the deepest scrollable container under the pointer; unused delta propagates through ancestor scroll containers unless a node blocks wheel handling.
- Each container emits `ScrollChanged` with the actual clamped delta consumed. Horizontal and vertical axes are both supported and clamped after resize/content changes.

### Phase 7: Render Contract

- Commands: `BackgroundRectangle`, rounded `Border` (corner radius carried), `PositionedTextLabel`, `Line`, `Circle`, `Image`, and opaque `Custom`.
- All commands carry resolved `ClipShape` (rectangle plus corner radius) and multiplicative opacity.
- Emission walks the tree in stable z order among siblings; opacity multiplies along paths; empty clips omit painting.
- `Image` carries asset identifier, fitted rectangle, `ImageFit`, and optional source region; decoding belongs to the renderer. Missing assets are skipped deterministically.
- Custom command identifiers use `namespace.name@version`; payload is opaque. Renderers either handle a registered identifier or ignore it deterministically.
- The demo renderer uses scissor rectangles for clipping, draws rounded backgrounds, borders, lines, circles, and text lines, applies opacity, and explicitly skips unresolved images/custom commands.
- DPI contract: layout is logical pixels; renderers convert to physical pixels using environment DPR, keeping minimum 1-physical-pixel stroke rounding without changing layout.

## 4. Ownership and Memory

- `InterfaceContext` owns arena nodes, open-container stacks, main/overlay root lists, retained state maps, pointer captures, scroll offsets, and queued focus/scroll requests.
- `begin_frame` clears declaration vectors/maps while preserving capacity; retained interaction/scroll/focus state persists across frames until nodes disappear or are pruned.
- Nodes are appended during declaration; arena indices stay stable for the frame.
- `finish_frame` returns owned `FrameOutput` commands and events containing copied strings and values. Output remains valid after the next frame or context destruction.
- No global mutable state, no unsafe/FFI/raw in core. The demo boundary converts values to Raylib structs.

## 5. Validation and Error Handling

Pure validators return `string?` (`none` valid, `some(message)` error). `InterfaceContext` turns errors into `assert::fail`. Validated inputs include dimensions, padding, insets, sizes and weights, opacity, border width, aspect ratio, layout environment, grid definitions, identifiers, options, frame lifecycle, roots count, and frame input finiteness. Usage errors fail fast with descriptive English messages.

## 6. Testing and Verification

Windowless tests use a deterministic fake measurer (glyph width `0.5 * font`, line height `1.25 * font`, baseline `0.8 * font`, greedy wrap, ellipsis, longest-token minimum width).

Test files:

- `tests/layout.test.pengu`: environment safe areas/keyboard/text scale, viewport and parent percents, grow max redistribution, aspect ratio, grid autofit, wrap alignment, scroll metrics.
- `tests/interaction.test.pengu`: pointer click/focus/Enter activation, multi-pointer capture and cancellation, overlay trap/restore, directional focus, XY wheel scroll, chaining, programmatic scroll, scroll_to clamping, resize reclamp.
- `tests/commands_validation.test.pengu`: wrapped/centered text, rounded clip/border, opacity multiplication, primitives, image/custom metadata, ellipsis, validation errors.
- `tests/layout_intrinsic.test.pengu`: min-content basis, longest-word text minimum, nested shrink floor, single-track grid minimum.
- `tests/layout_wrap.test.pengu`: line-local cross extents, stretch distribution, align-content stretch, and align-self within wrapped line.
- `tests/layout_scroll.test.pengu`: padded scroll content bounds, grid/absolute overflow bounds, and scroll reclamp after resize.
- `tests/layout_grid.test.pengu`: grid cell sizing, self alignment, row alignment, and aspect ratio.
- `tests/layout_overlay.test.pengu`: overlay placement, absolute insets, global z order, focus traps/stack restoration, and arranged rectangle queries.
- `tests/text_layout.test.pengu`: wrapped text padding, ellipsis line limits, and refinement isolation between roots.

Verification commands use the checked-out source CLI because installed binaries may lag the checkout:

```sh
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts fmt --check .
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts check src/lib.pengu
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts test .
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts audit --unsafe
```

Demo builds from `examples/demo` target desktop, Emscripten, and Android APK using the same source CLI.

## 7. Compiler Workarounds Applied

- Top-level same-realm helpers called from rune methods fail codegen: helpers are private methods or separate modules.
- `echo Color = color::Color` in rune fields hangs C++ emission: use `std/color::Color` directly.
- Match on imported omens fails: exhaustive matches live in omen methods in `types.pengu`.
- Relative imports require explicit aliases.
- `size_t` to `int` casts require `unsafe`: arena counts use `size_t`; conversion helpers use `std/int`.
- Inferred omen/method locals sometimes codegen incorrectly: annotate local types when needed.
- Unit omen variants with empty parentheses can codegen invalid calls: omit parentheses.
- Build `--out` destination parent directories must exist.

## 8. Roadmap After 0.6

1. Theme tokens and style state composition; richer text runs, RTL/bidi, configurable line-height/letter spacing.
2. Widget library: text input, scrollbars, checkbox/switch, lists, menus, dialogs/sheets, tooltips.
3. Renderer capability expansion: rounded clip masks/stencil clipping, images/textures, shadows/elevation, gradients, transforms, animation hooks.
4. Scroll gestures/inertia/kinetic physics layered above core offsets; accessibility roles/labels and focus semantics.
5. Extract standalone Raylib renderer package and cross-platform CI (desktop/web/Android).
