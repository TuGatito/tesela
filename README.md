# tesela

Tesela is a declarative immediate-mode user-interface library for PenguScript. Each
frame, application code opens and closes row or column containers, adds box or text
nodes, and can declare buttons with stable identifiers. Tesela measures the declared
tree, arranges it inside a viewport, updates pointer interaction state, and returns a
flat list of rendering commands plus frame events. The renderer executes commands
and never computes layout.

Tesela is inspired by Clay's declarative layout model and Dear ImGui's
immediate-mode workflow, but it is an independent library with no CSS selectors or
style cascade. The core library is pure PenguScript and does not depend on Raylib,
windows, input devices, FFI, or unsafe code.

## Current state

Version 0.2 provides:

- Value types `Dimensions`, `Position`, `Rectangle`, `PaddingEdges`, and
  `LayoutStyle`. Colors use `std/color::Color` directly.
- Row and column containers plus leaf box and text nodes.
- Fit-content, fixed-size, and weighted-grow sizing with minimum and maximum limits.
- Padding, gaps, and cross-axis Start, Center, End, and Stretch alignment.
- Explicit `InterfaceContext` declaration API with a reusable per-frame node arena.
- Two-pass layout: bottom-up measurement followed by top-down arrangement.
- Renderer-injected `TextMeasurer` for deterministic, windowless layout tests.
- Stable `NodeId` identifiers and per-frame uniqueness validation.
- Renderer-independent `FrameInput` and `InputEvent` values.
- Geometric hit testing over final arranged rectangles in reverse paint order.
- Retained button state by ID inside `InterfaceContext`: hovered, pressed, pointer
  capture across frames, click events, and cleanup when a node disappears.
- Real pointer-driven buttons through `add_button` and `ButtonStyle`, with separate
  normal, hovered, and pressed appearances.
- `FrameOutput` containing owned render commands and interaction events such as
  `FrameEvent::ButtonClicked(NodeId)`.
- A Raylib demo under `examples/demo/` with real Save and Cancel buttons, a growing
  panel, click counters, and an English footer.

Version 0.2 does not provide keyboard focus or Tab/Enter/Space navigation, scrolling,
text input, wrapped or ellipsized text, animation, dropdowns or modals, images,
borders, shadows, clipping, or overflow shrinking. Hover and pressed states do not
change layout geometry.

## Adding Tesela as a dependency

Once this repository has a committed tag or commit to reference, add it as a normal
PenguScript package dependency:

```sh
pengu add https://github.com/TuGatito/tesela --name tesela
```

Or declare it directly in `pengu.toml`:

```toml
[dependencies.tesela]
git = "https://github.com/TuGatito/tesela"
ref = "<commit-or-tag>"
```

PenguScript currently has no local filesystem path dependency syntax. The demo in
this repository therefore imports the uncommitted working tree through a relative
`invoke` path while declaring its Raylib bindings as a normal dependency in
`examples/demo/pengu.toml`. See `docs/PLAN.md` for the package-system findings.

## Usage

A renderer supplies a text measurer, converts native pointer input into `FrameInput`,
draws commands, and reads frame events. The following core example declares a frame
with an interactive button:

```pengu
invoke "std/color"
invoke "tesela/src/lib" as tesela
invoke "tesela/src/types" as types

-- Replace this placeholder with renderer font measurement.
measure_text = (text: string, font_size_pixels: double) -> types::Dimensions
  types::Dimensions(0.0, font_size_pixels)

main = -> void
  measurer = types::TextMeasurer(measure_text)
  mut interface_context = tesela::InterfaceContext(measurer)

  mut events: vector<types::InputEvent> = []
  input = types::FrameInput(types::Position(20.0, 20.0), false, events)
  interface_context.begin_frame(types::Dimensions(320.0, 180.0), input)

  mut button_layout = types::LayoutStyle()
  button_layout.padding = types::PaddingEdges(8.0, 16.0, 8.0, 16.0)
  button_layout.font_size = 16.0
  normal = types::ButtonAppearance(color::from_rgb8(64, 132, 214), color::white(), 6.0)
  hovered = types::ButtonAppearance(color::from_rgb8(86, 150, 232), color::white(), 6.0)
  pressed = types::ButtonAppearance(color::from_rgb8(44, 104, 180), color::white(), 6.0)
  button_style = types::ButtonStyle(button_layout, normal, hovered, pressed)
  interface_context.add_button("Save", types::NodeId("save_button"), button_style)

  output = interface_context.finish_frame()
  -- output.commands contains owned render commands; output.events contains clicks.
  for event in output.events
    clicked_id = event.clicked_node_id()
    if clicked_id.is_some()
      -- React to clicked_id.value().value in application state.
```

The context validates calls and panics with an English message on usage errors such
as closing without an open container, finishing with open containers, declaring more
than one root node, beginning a frame while another is active, supplying invalid
dimensions or styles, using an empty identifier, or reusing an identifier in the
same frame.

## Input and interaction model

`FrameInput` is pure data independent of any windowing library:

- `pointer_position: Position` is the current pointer position in logical pixels and
  drives hover.
- `is_primary_pointer_down: bool` is the current primary button snapshot.
- `events: vector<InputEvent>` contains `PrimaryPointerPressed(Position)` and
  `PrimaryPointerReleased(Position)` in chronological order. Events carry their own
  positions, so press and release can happen at different places or in the same
  frame.

`finish_frame()` runs layout, hit-tests arranged interactive nodes in reverse paint
order, processes press/release events, retains pointer capture until release, and
returns `FrameOutput`:

- `commands: vector<RenderCommand>` for background rectangles and text labels.
- `events: vector<FrameEvent>` containing `ButtonClicked(NodeId)` values.

Press captures a button. Release clicks only when it resolves to the same captured
button; releasing elsewhere cancels the click. A button disappears cleanly when its
identifier is omitted from a frame: stale state and pointer capture are removed.
Events and commands own copies of all strings and values, remain valid after the
next frame starts, and are never accumulated across frames.

## Renderer contract

`finish_frame()` returns `types::FrameOutput`. Commands copy strings and contain only
values, so they remain valid after the next frame starts or after the context is
destroyed. The context retains no frame output vector.

- `RenderCommand::BackgroundRectangle` carries a rectangle, fill color, and corner
  radius in logical pixels.
- `RenderCommand::TextLabel` carries owned text, a top-left position in logical
  pixels, text color, and font size in pixels.

Inspect commands with `command.as_background_rectangle()` and
`command.as_text_label()`, which return optional `BackgroundRectangleData` and
`TextLabelData` values. Inspect events with `event.clicked_node_id()`. These accessor
methods keep matches inside the types module.

The demo renderer maps background rectangles to `FrameGuard.draw_rectangle` or
`FrameGuard.draw_rectangle_rounded`, maps text labels to `FontHandle.draw`, and
measures text through `FontHandle.measure`. The demo input adapter maps Raylib mouse
state to `FrameInput`. Neither computes layout.

## Layout behavior and overflow

All coordinates and lengths are logical pixels. Fit-content nodes measure their
content plus padding; fixed sizes override content; grow children measure their
fit-content basis and share positive remaining main-axis space in proportion to their
weights during arrangement. Minimum and maximum limits clamp results.

Grow is resolved in one distribution pass: if a child's maximum limit clamps its
share below the weighted amount, leftover space is not redistributed. On the cross
axis, a grow child stretches to the parent's inner cross extent, and a fit-content
child stretches only with `CrossAxisAlignment::Stretch`.

Version 0.2 does not shrink or clip overflowing content. When children exceed a
container's inner extent, remaining space is negative, no grow space is distributed,
and children keep their base sizes. Later siblings are positioned sequentially after
earlier ones with the configured gap and overflow the container deterministically.

## Testing

The core test suite is windowless and deterministic. It uses a fake measurer where
text width equals byte length multiplied by half the font size and text height equals
the font size. Test files live under `tests/`:

- `layout.test.pengu`
- `usage_errors.test.pengu`
- `interface_context.test.pengu`
- `node_id.test.pengu`
- `input.test.pengu`
- `hit_testing.test.pengu`
- `button.test.pengu`

Run the standard commands from the repository root:

```sh
pengu fmt --check
pengu check src/lib.pengu
pengu test .
pengu audit --unsafe
```

If the installed `pengu` binary is older than the compiler checkout used to develop
this version, invoke the source CLI instead:
`bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts <command>`.

## Raylib demo

The demo project in `examples/demo/` declares its Raylib dependency in
`examples/demo/pengu.toml` and records the resolved commit in
`examples/demo/pengu.lock`. From `examples/demo/`:

```sh
mkdir -p build build/web build/android
pengu build src/main.pengu --release --out build/tesela-demo
./build/tesela-demo

pengu build src/main.pengu --platform emscripten --out build/web/app.html
pengu build src/main.pengu --platform android --android-abi arm64-v8a --out build/android/tesela-demo.apk
```

The desktop window is titled `Tesela`. Its header row contains the title, a growing
spacer, and Save and Cancel buttons with distinct normal, hovered, and pressed colors.
Clicking a button increments a counter displayed in the English footer. A growing
panel absorbs window resize changes, and the footer also reports the current viewport
size. The demo coordinates are logical pixels at a 1:1 scale.

## Documentation and limitations

`docs/PLAN.md` contains the design rationale, upstream PenguScript style evidence,
layout algorithm, ownership model, test strategy, roadmap, and documented compiler
workarounds.

Notable current limitations:

- `std/color::Color` is used directly instead of a `types::Color` alias because the
  current compiler hangs during C++ emission when an `echo` color alias is used in
  rune fields.
- `pengu doc` currently emits module summaries and declarations but not per-symbol
  inline documentation comments; full documentation lives beside each public
  declaration in the source files.
- Keyboard focus, keyboard activation, scrolling, and text editing are deferred to
  later milestones. Buttons are pointer-driven only.
- `NodeId.value` values are explicit and must be nonempty and unique within a frame;
  automatic structural identifier generation is not implemented.

The repository is licensed under the MIT license; see `LICENSE`.
