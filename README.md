# tesela

Tesela is a declarative immediate-mode user-interface library for PenguScript. Each
frame, application code opens and closes row or column containers and adds box or
text nodes. Tesela measures the declared tree, arranges it inside a viewport, and
returns a flat list of rendering commands. The renderer executes those commands and
never computes layout.

Tesela is inspired by Clay's declarative layout model and Dear ImGui's
immediate-mode workflow, but it is an independent library with no CSS selectors or
style cascade. The core library is pure PenguScript and does not depend on Raylib,
windows, input devices, FFI, or unsafe code.

## Current state

Version 0 provides:

- Value types `Dimensions`, `Position`, `Rectangle`, `PaddingEdges`, and
  `LayoutStyle`. Colors use `std/color::Color` directly.
- Row and column containers plus leaf box and text nodes.
- Fit-content, fixed-size, and weighted-grow sizing with minimum and maximum limits.
- Padding, gaps, and cross-axis Start, Center, End, and Stretch alignment.
- Explicit `InterfaceContext` declaration API with a reusable per-frame node arena.
- Two-pass layout: bottom-up measurement followed by top-down arrangement.
- Renderer-injected `TextMeasurer` for deterministic, windowless layout tests.
- Owned render commands for rounded background rectangles and text labels.
- A Raylib demo under `examples/demo/` with a row of button-like text labels, a
  growing panel, and an English footer.

Version 0 does not provide real buttons, hover or click handling, focus, scrolling,
text input, wrapped or ellipsized text, animation, dropdowns or modals, images,
borders, shadows, clipping, or overflow shrinking. The Save and Cancel labels in the
demo are styled text nodes, not interactive controls.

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

A renderer supplies a text measurer and owns the returned command list. The
following example declares a frame with a primary and secondary label:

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

  interface_context.begin_frame(types::Dimensions(320.0, 180.0))

  mut column_style = types::LayoutStyle()
  column_style.width = types::Size(types::SizePolicy::Grow(1.0))
  column_style.height = types::Size(types::SizePolicy::Grow(1.0))
  column_style.padding = types::uniform_padding(8.0)
  column_style.gap = 6.0
  interface_context.open_column(column_style)

  mut button_style = types::LayoutStyle()
  button_style.padding = types::PaddingEdges(4.0, 8.0, 4.0, 8.0)
  button_style.background_color = color::from_rgb8(64, 132, 214)
  button_style.text_color = color::white()
  button_style.font_size = 16.0
  button_style.corner_radius = 4.0
  interface_context.add_text("Save", button_style)

  interface_context.close_container()
  commands = interface_context.finish_frame()

  -- Pass commands to a renderer such as examples/demo/src/renderer.pengu.
```

The context validates each call and panics with an English message on usage errors
such as closing without an open container, finishing with open containers, declaring
more than one root node, beginning a frame while another is active, or supplying
invalid dimensions, padding, gaps, font sizes, radii, sizes, or grow weights.

## Renderer contract

`finish_frame()` returns `vector<types::RenderCommand>`. Commands copy their strings
and contain only values, so they remain valid after the next frame starts or after
the context is destroyed. The context retains no frame command vector.

- `RenderCommand::BackgroundRectangle` carries a rectangle, fill color, and corner
  radius in logical pixels.
- `RenderCommand::TextLabel` carries owned text, a top-left position in logical
  pixels, text color, and font size in pixels.

Inspect commands with `command.as_background_rectangle()` and
`command.as_text_label()`, which return optional `BackgroundRectangleData` and
`TextLabelData` values. These accessor methods keep matches inside the types module.

The demo renderer maps background rectangles to `FrameGuard.draw_rectangle` or
`FrameGuard.draw_rectangle_rounded`, maps text labels to `FontHandle.draw`, and
measures text through `FontHandle.measure`. It does not compute positions or sizes.

## Layout behavior and overflow

All coordinates and lengths are logical pixels. Fit-content nodes measure their
content plus padding; fixed sizes override content; grow children measure their
fit-content basis and share positive remaining main-axis space in proportion to
their weights during arrangement. Minimum and maximum limits clamp results.

Grow is resolved in one distribution pass: if a child's maximum limit clamps its
share below the weighted amount, leftover space is not redistributed. On the cross
axis, a grow child stretches to the parent's inner cross extent, and a fit-content
child stretches only with `CrossAxisAlignment::Stretch`.

Version 0 does not shrink or clip overflowing content. When children exceed a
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

Run the standard commands from the repository root:

```sh
pengu fmt --check
pengu check src/lib.pengu
pengu test .
pengu audit --unsafe
```

If the installed `pengu` binary is older than the compiler checkout used to develop
version 0, invoke the source CLI instead:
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
spacer, and Save and Cancel text nodes with background color, padding, and rounded
corners. A growing panel absorbs window resize changes, and an English footer reports
that the labels are not interactive and shows the current viewport size.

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
- Interactive behavior, focus, and retained state by stable node IDs are planned for
  the next milestone after version 0.

The repository is licensed under the MIT license; see `LICENSE`.
