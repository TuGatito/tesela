<p align="center">
  <img src="docs/assets/tesela-logo.png" alt="Tesela Logo" width="160" />
</p>

<h1 align="center">Tesela</h1>

<p align="center">
  A backend-agnostic, immediate-mode UI layout &amp; widget library for <strong>PenguScript</strong>.<br/>
  Inspired by <a href="https://github.com/nicbarker/clay">Clay</a> and <a href="https://github.com/ocornut/imgui">Dear ImGui</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PenguScript-Pure%20Core-3b82f6?style=flat-square" alt="Pure PenguScript" />
  <img src="https://img.shields.io/badge/widgets-91-22c55e?style=flat-square" alt="91 widgets" />
  <img src="https://img.shields.io/badge/unsafe-0-06b6d4?style=flat-square" alt="Zero unsafe" />
  <img src="https://img.shields.io/badge/targets-PC%20%7C%20Web%20%7C%20Android-6366f1?style=flat-square" alt="PC Web Android" />
  <img src="https://img.shields.io/badge/license-MIT-94a3b8?style=flat-square" alt="MIT License" />
</p>

---

## Why Tesela?

Tesela computes layout, hit-testing, focus, scrolling, and render commands in **pure PenguScript** with zero windowing, FFI, or `unsafe` dependencies. Backends (Raylib, SDL, Web Canvas/WebGL, Android) simply feed a `FrameInput` snapshot and draw the returned `RenderCommand` list.

- **Clay-style multi-pass layout**: `Row`, `Column`, `Grid`, `Fit` / `Fixed` / `Grow` / `Percent`, `FlexWrap`, `Absolute`, `Overlay` with scrims and z-ordering, and automatic scroll/clip minimum sizing.
- **91 reusable widgets**: forms, CRUD tables, virtualized lists, charts, desktop/IDE panels, mobile/touch controls, and ComfyUI/Blueprints-style node graphs.
- **Global theming (`ThemeTokens`)**: switch effortlessly between `dark_theme()`, `light_theme()`, `custom_dark_theme(...)`, `custom_light_theme(...)`, or fluent `.with_*()` builders.
- **Ready for real apps**: right-click, double-click, `CursorKind` hints, `clipboard_text`, IME pre-edit preview, Undo/Redo & selection in `text_input` and `text_area`, `animation` (`Tween`/`Spring`/`damp`), `i18n`, `accessibility`, and `drag_drop`.
- **Complete Raylib adapter**: reusable module in [`adapters/raylib/`](adapters/raylib/) with TTF/OTF fonts, text-measure caching, texture blitting (`contain`/`cover`/`stretch`), scissor batching, `Ctrl`/`Shift`, key repeat, full UTF-8, `Ctrl+V` clipboard, dropped files, and touch fallback.

---

## Quick Start

```pengu
invoke "std/color"
invoke "tesela/src/lib" as tesela
invoke "tesela/src/theme" as theme
invoke "tesela/src/types" as types
invoke "tesela/src/widgets/button" as btn
invoke "tesela/src/widgets/card" as card_w
invoke "tesela/src/widgets/text_input" as ti

main = -> void
  -- Pick a built-in theme or build your own dark/light palette
  my_theme = theme::custom_dark_theme(
    color::Color(0.06, 0.08, 0.12, 1.0),
    color::Color(0.11, 0.14, 0.20, 1.0),
    color::Color(0.24, 0.62, 0.98, 1.0)
  )

  mut ctx = tesela::InterfaceContext(types::TextMeasurer(), my_theme)
  mut name = ti::TextInputState("Tesela")
  mut clicks: int = 0
  viewport = types::Dimensions(800.0, 600.0)

  -- Each frame:
  ctx.begin_frame(viewport, types::FrameInput())
  th = ctx.theme()

  root = types::LayoutStyle()
    .with_size(types::grow_size(1.0), types::grow_size(1.0))
    .with_padding(types::uniform_padding(24.0))
    .with_bg(th.bg)
    .with_alignment(types::MainAxisAlignment::Center, types::CrossAxisAlignment::Center)

  ctx.open_column(root, "root")
  card_w::begin_card(mut ctx, "hello_card", "Welcome to Tesela", "Pure PenguScript UI", types::LayoutStyle().with_size(types::fixed_size(340.0), types::fit_size()))
  ti::text_input(mut ctx, "name_input", mut name, "Your name...")
  if btn::button(mut ctx, "hello_btn", "Say Hello (#{clicks})")
    clicks += 1
  if btn::button(mut ctx, "theme_btn", if th.is_dark then "Switch to Light" else "Switch to Dark")
    ctx.set_theme(if th.is_dark then theme::light_theme() else theme::dark_theme())
  card_w::end_card(mut ctx)
  ctx.close_container()

  ctx.finish_frame()
  cmds = ctx.render_commands() -- Pass `cmds` to your Raylib/SDL/Web/Android renderer
```

---

## Documentation

| Guide | Description |
|---|---|
| **[docs/LAYOUT.md](docs/LAYOUT.md)** | Multi-pass layout solver, sizing modes, alignment, wrap, clipping, scrolling, overlays, render commands, and companion modules. |
| **[docs/WIDGETS.md](docs/WIDGETS.md)** | Reference for all **91 widgets**: description, exact function signatures, types, theming support, and dependencies. |

---

## Project Structure

```text
tesela/
├─ src/
│  ├─ lib.pengu           # InterfaceContext public API
│  ├─ layout.pengu        # Multi-pass Clay-style layout solver
│  ├─ interaction.pengu   # Hit-testing, capture, focus, scroll wheel
│  ├─ commands.pengu      # RenderCommand list emitter & z-ordering
│  ├─ types.pengu         # Core geometry, styles, FrameInput, CursorKind
│  ├─ theme.pengu         # ThemeTokens (dark, light, custom builders)
│  ├─ animation.pengu     # Easing, lerp, damp, Tween, Spring
│  ├─ i18n.pengu          # LocaleStrings (EN/ES + custom overrides)
│  ├─ accessibility.pengu # Backend-agnostic A11yRole / A11yTree
│  ├─ drag_drop.pengu     # Generic in-app drag-and-drop coordinator
│  └─ widgets/            # 91 reusable UI widgets
├─ adapters/
│  └─ raylib/             # Reusable Raylib input & renderer adapter
├─ examples/
│  └─ demo/               # Interactive showcase (Explorer, CRUD, Node Graph)
├─ docs/
│  ├─ LAYOUT.md           # Layout engine documentation
│  ├─ WIDGETS.md          # Complete 91-widget catalog
│  └─ assets/             # Logo and media
└─ tests/                 # Deterministic windowless test suites
```

---

## Adding Tesela as a Dependency

```sh
pengu add https://github.com/TuGatito/tesela --name tesela
```

```toml
[dependencies.tesela]
git = "https://github.com/TuGatito/tesela"
ref = "main"
```

---

## Running the Raylib Demo

```sh
pengu build examples/demo/src/main.pengu -o examples/demo/build/tesela-demo
./examples/demo/build/tesela-demo
```

The demo showcases 3 interactive tabs:
1. **Explorer & VirtualList**: `SplitPane`, `TreeNode`, `TextInput`, `Dropdown`, `Checkbox`, and a 5,000-row `VirtualList`.
2. **Form & CRUD**: `Card`, `FormField`, `NumberInput`, `Slider`, `ToggleSwitch`, `RadioGroup`, sortable `Table`, `Alert`, and `Toast`.
3. **Node Graph**: ComfyUI / Blueprints-style `NodeCanvas` with pan/zoom, draggable `GraphNode` cards, typed Bezier wires, and `NodeMinimap`.

---

## Running Tests & Audits

```sh
pengu fmt --check .
pengu check src/lib.pengu
pengu test .
pengu audit --unsafe
```

---

## License

Licensed under the [MIT License](LICENSE).
