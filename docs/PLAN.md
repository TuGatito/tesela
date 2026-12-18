# Tesela Version 0 Plan

## 1. Purpose and Product Shape

Tesela is a declarative immediate-mode user-interface library for PenguScript. Each
frame, an application opens and closes layout containers and adds box or text nodes.
Tesela measures the declared tree, arranges it in a viewport, and returns a flat list
of rendering commands. Application code never computes layout manually, and the
renderer never computes layout.

The concepts are inspired by Clay's declarative layout model and Dear ImGui's
immediate-mode workflow. Tesela is not a port of either project and does not adopt
CSS selectors or cascading style sheets.

Version 0 targets the smallest complete slice that proves the architecture:

- Core types for geometry, colors, sizing policies, style, nodes, and commands.
- An explicit `InterfaceContext` owning per-frame storage.
- Row and column containers plus leaf box and text nodes.
- Two-pass layout: bottom-up measurement and top-down arrangement.
- A renderer-supplied text measurer, injected through a `TextMeasurer` value.
- Render commands for rounded rectangles and text.
- Windowless, deterministic layout tests using a fake text measurer.
- A Raylib demo application with a row of two button-like labels, a growing panel,
  and an English footer.

Everything committed to this repository is written in English: source code, public
and internal documentation, comments, test names, error messages, demo labels, and
this plan. The only external names retained as-is are commands, paths, package names,
and upstream API names.

No git commit or push is part of this work.

## 2. Sources Consulted and Environment

### 2.1 Repository and toolchain

- Repository: `/home/tugatito/Documentos/GitHub/tesela`, branch `main`.
- Initial tracked files: `LICENSE` (MIT, Copyright 2026 TuGatito) and `README.md`
  (`# tesela` only). Both are preserved; `README.md` is expanded later.
- Compiler repository: `/home/tugatito/Documentos/GitHub/PenguScript`, source HEAD
  `032a259a` (December 17, 2026).
- The prompt referred to `psc`, but the installed executable is `pengu`. Running
  `pengu version` reports `pengu 0.1.0 (PenguScript 0.4.0)`.
- The installed binaries in `/home/tugatito/.bun/bin/pengu`,
  `/home/tugatito/.local/bin/pengu`, and the checked-out `dist/pengu` are stale
  relative to the compiler source checkout: they reject the current Raylib bindings
  manifest's `[android]` section with `E0310`. The source CLI accepts it. All
  verification commands in this plan therefore use the checked-out source CLI:
  `bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts <command>`.
  The final report records this environment mismatch; no external compiler repository
  is modified.
- `pengu doctor` with the source CLI reports: bun 1.4.5, g++ 16, clang++ 23.1.6,
  C++ 16, Android NDK 30.0.16248370, adb with no attached devices, Emscripten 7.0.5,
  and embedded standard library hash `402930dc63ffd4ca`.

### 2.2 Documentation and source evidence

Consulted from `/home/tugatito/Documentos/GitHub/PenguScript`:

- `AGENTS.md`, `README.md`, `package.json`, `pengu.toml`.
- `docs/packages.md`, `docs/testing.md`, `docs/templates.md`, `docs/api_docs.md`,
  `docs/safety.md`, `docs/cheatsheet.md`, `docs/libraries.md`.
- `src/main.ts`, `src/cli/` command implementations, `src/templates/` scaffold
  templates.
- `std/color.pengu`, `std/geometry.pengu`, `std/math.pengu`, `std/optional.pengu`,
  `std/result.pengu`, `std/string.pengu`, `std/test.pengu`, `std/vector.pengu`,
  `std/json.pengu`, and several examples under `examples/`.

Consulted from `/home/tugatito/Documentos/GitHub/raylib-penguscript` (version 0.9.1,
kind `cpp`, clean `main`, HEAD `6064be0`):

- `README.md`, `pengu.toml`, `docs/penguray.md`, and example programs.
- `src/penguray.pengu` for `Window`, `FrameGuard`, `FontHandle`, and the raw
  `rl::Color`, `rl::Rectangle`, and `rl::Vector2` types from `native/raylib.d`.

Language facts verified with small compiler spikes:

- A module starts with `realm <name>` and imports with
  `invoke "<path>" [as <alias>]`. Imports belong to one file and do not leak into
  consumers.
- Runes declare fields, constructors, and destructors in the `rune` block. Methods
  live in a separate `enchanting Type` block. `@` accesses fields.
- Runes support default field values, constructors with default arguments, and
  implicit zero-argument construction when fields have defaults.
- Omens are algebraic sum types with `when VariantName then ...` matches.
- Vectors support `.push`, `.clear`, `.size`, indexing, `#value` length, and
  `for item in vector` iteration. `mut` parameters require `mut` at the call site.
- Top-level functions can be passed as `function<(...) -> R>` values and stored in
  rune fields. Closures capture copyable values by copy and cannot capture `ref`
  values.
- There are current compiler limitations that shape module boundaries:
  - A rune constructor or method cannot directly reference a top-level constant or
    function from the same realm. Calling cross-realm constants and functions works.
    Tesela therefore keeps defaults, validation, layout helpers, and commands in
    separate modules and calls them with module qualification.
  - C++ emission hangs when an `echo Color = color::Color` alias is used in rune
    fields or constructors. Tesela uses `std/color::Color` directly instead of
    declaring a `Color` alias.
  - Matching an imported omen outside its defining realm is rejected by the checker.
    Omens therefore expose methods that perform matches inside their defining realm
    and return plain values or optionals.
  - Relative local imports without an explicit `as` alias pass semantic checking but
    emit an unqualified namespace in C++. Demo and core modules always use explicit
    aliases when the namespace is referenced.
  - Casting `size_t` to `int` requires `unsafe`, so arena indices and counts stay
    `size_t`.
- `pengu test` discovers `*.test.pengu` recursively, excluding `.git`,
  `.pengu-cache`, `node_modules`, `dist`, and `build`; each test file is a standalone
  program with `main`.
- `pengu fmt` rewrites `.pengu` files with two-space indentation, normalized blank
  lines and trailing newline, with no project-specific formatter configuration.
- `pengu doc` only retains the initial file comment block as a module summary and
  discards comments attached to individual declarations. Tesela still places real
  documentation comments on every public declaration as required by the project
  style; generated API documentation will contain module summaries and declarations.

### 2.3 Package and dependency findings

- Official template `pengu-lib` creates `pengu.toml`, `src/lib.pengu`,
  `examples/demo.pengu`, `README.md`, and `.gitignore`.
- Scaffolding refuses to overwrite existing files. Because this repository already
  has `README.md` and `LICENSE`, the scaffold is generated in a temporary directory
  and only needed files are adapted, preserving the existing repository files.
- Dependencies are declared with `git` plus `ref` or `version`, optionally
  `subpath`. The package manager has no local filesystem path dependency syntax.
  `file://` points at a git repository and resolves a commit, which cannot include
  uncommitted Tesela files. Therefore the in-repository demo imports Tesela with a
  relative `invoke` path to test the working tree without a commit, while declaring
  the Raylib bindings as a normal git dependency. External consumers will add Tesela
  through `pengu add` once Tesela is committed or published.
- The local Raylib bindings checkout has version 0.9.1 and the current safe wrapper
  API; old tags use an incompatible module layout and lack web and Android support.
  The demo depends on the local checkout through `file://` for this working session
  and records the resolved reference in `pengu.lock`.

## 3. Pengunic Style Guide for Tesela

Tesela follows the conventions visible in the PenguScript standard library, tests,
examples, and official library templates.

1. **Module structure.** Every module starts with a block comment beginning with a
   single-sentence responsibility, then states what it does not do, its dependencies,
   and its ownership model. A `realm` declaration follows before imports. Imports
   are grouped at the top, before declarations.
   Evidence: `std/color.pengu`, `std/geometry.pengu`, `std/json.pengu` begin with
   `--` summary blocks before `invoke` declarations; all examples declare `realm`.
2. **Types and values.** Use PascalCase nouns for runes and omens (`Color`, `Vec2`,
   `FontHandle`, `FrameGuard`, `JsonParser`, `Result`). Use algebraic omens and
   exhaustive `match` for closed variants (`JsonValue`, `Result`). Tesela keeps
   matches inside the defining realm through omen methods because of the current
   compiler limitation, while preserving the same closed algebraic modeling.
   Constructors are rune constructors or free functions (`rgb`, `from_rgb8`,
   `vec2`), not builder chains or class hierarchies. Methods are declared in
   `enchanting` blocks and use predicates such as `is_empty`, `is_some`, `is_opaque`,
   `is_valid`, and `is_closed`.
   Evidence: `std/color.pengu`, `std/optional.pengu`, `std/result.pengu`,
   `src/penguray.pengu`.
3. **Names.** Public and internal identifiers use full descriptive English words:
   `Identifiers`, `TextMeasurer`, `InterfaceContext`, `measure_layout_node`,
   `arrange_layout_node_children`, `calculate_total_grow_weight`,
   `distribute_remaining_main_axis_space`, `has_background_color`,
   `should_stretch_on_cross_axis`. Short forms such as `ctx`, `cfg`, `btn`, `rect`,
   `pos`, `dim`, `idx`, `tmp`, `val`, `str`, `num`, `mgr`, `util`, `utils`, `helper`,
   `misc`, and bare `data` are not used. Universal terms such as `ui`, `id`, `x`, and
   `y` are acceptable. Function and method names start with verbs or clear nouns;
   boolean names read as questions.
4. **Constants and units.** Named constants replace unexplained literal values.
   Coordinate, sizing, spacing, radius, and font-size values are expressed in logical
   pixels, documented once in `src/types.pengu` and restated in this plan. User-facing
   parameter names use `_pixels` where a unit is otherwise ambiguous. Zero and one
   are used directly where their meaning is obvious. Constants live in a separate
   module so rune methods can reference them across realms without hitting the
   compiler limitation described above.
5. **Functions.** Functions are small and single-purpose. Helpers are extracted
   when a function has more than one distinct responsibility, rather than separated
   by narration comments. High-level layout helpers are free functions that accept
   `mut` node arenas; context methods call them across module boundaries.
6. **Errors and validation.** Programmer usage errors call `assert::fail` with
   English messages that name the failed operation, expected behavior, and received
   values where applicable. Pure validation functions return `string?`, where `none`
   means valid and `some(message)` is a complete English error message; these are
   unit-testable without exception handling. Panics unwind destructors, so owned
   vectors and strings are released on assertion failure.
   Evidence: `std/assert::fail` messages in standard-library tests and Raylib
   wrapper validation.
7. **Ownership.** Values are copied by default; `ref<T>` borrows without owning for a
   call, `mut` marks mutation contracts, `optional<T>` represents absent values, and
   owning fields such as `vector<T>` and `string` release resources automatically at
   scope exit. Names mark ownership only where non-obvious. No `unsafe`, `extern`,
   `raw`, or FFI appears in Tesela core; only the Raylib bindings and demo renderer
   boundary use native functionality.
8. **Documentation.** Every public type, field with non-obvious meaning or units,
   function, and method has a preceding `--` comment that states what it does,
   parameter meaning, return value, ownership/lifetime, errors or assertions, and a
   short example when behavior is non-obvious. Module header comments use the format
   consumed by `pengu doc`. Internal comments explain invariants and reasons, not
   line-by-line narration. `TODO` comments require milestone/context, rationale, and
   an unblock condition; no vague TODOs are introduced in version 0.
9. **Tests.** Tests are standalone PenguScript programs under `tests/` named
   `*.test.pengu` with a descriptive `main`. They use `std/test::equal`,
   `test::is_true`, `test::is_false` with explicit behavioral messages, for example
   `"grow children share remaining space by weight"`. Test helper modules do not end
   in `.test.pengu` so the runner does not execute them as test programs.
   Evidence: `docs/testing.md`, `std/test.pengu`.
10. **Formatting.** Two-space indentation, single blank line maximum, and
    `pengu fmt` output are mandatory. `pengu fmt --check` must pass.

## 4. Architecture

Tesela has three pieces with one-directional dependencies.

### 4.1 Declaration phase

`InterfaceContext` owns a reusable arena vector of `LayoutNode` values, a stack of
open container node indices, a vector of root node indices, the current viewport,
and a copy of the injected `TextMeasurer`.

Public calls append nodes or change the stack; mutating methods require a `mut`
context binding:

- `begin_frame(viewport)` validates the viewport, clears the arena and stacks while
  preserving capacity, and marks the frame active.
- `open_column(style)` and `open_row(style)` create a container node with its
  layout direction, attach it to the currently open container (or root list), and
  push its arena index onto the stack.
- `add_box(style)` and `add_text(text, style)` create leaf nodes and attach them to
  the currently open container or root list.
- `close_container()` pops the innermost open container after validating that one
  is open.
- `finish_frame()` validates that the frame is active, no container is open, and
  exactly one root node exists; it runs layout and emits commands.

Arena indices are used because parent nodes refer to children and the open-container
stack refers to ancestors while the arena grows. Indices remain stable as long as
nodes are only appended during a frame and never removed until `begin_frame` clears
the arena for the next frame. This is the justified exception to preferring direct
value iteration; indexed access is confined to the arena module.

The arena vector is cleared with `.clear()` at `begin_frame`, preserving capacity
across frames. Each declaration owns its text string and style value by copy. There
are no implicit global contexts, global node lists, or hidden caches.

### 4.2 Layout phase

Layout is pure with respect to rendering and input. It needs only nodes, the
measured text callback, and viewport dimensions.

**Coordinate system and units.** All layout values are logical pixels. The origin
is the top-left corner of the viewport, with `x` increasing to the right and `y`
increasing downward. The renderer converts logical pixels to device values.

**Measurement (`measure_layout_node`).** Bottom-up pass computing each node's
desired outer dimensions and storing them in `node.desired_size`.

1. Measure children recursively first.
2. For a container, compute content extent:
   - Column: desired main height is the sum of child desired heights plus
     `gap * (child_count - 1)` when there is more than one child; desired cross width
     is the maximum child desired width.
   - Row: desired main width is the sum of child desired widths plus gaps; desired
     cross height is the maximum child desired height.
   - Empty container: both content dimensions are zero.
3. Add padding to content dimensions to get fit-content dimensions. Padding counts
   in the node's own measured size, so a padded label measures larger than its text
   and looks like a button.
4. For a box leaf, content dimensions are zero; fit-content size is padding only.
5. For a text leaf, call `text_measurer.measure(text, font_size)` to obtain the
   text extent, then add horizontal and vertical padding.
6. Resolve each axis independently:
   - `FitContent`: use the measured content-plus-padding dimension.
   - `Fixed(pixels)`: use the fixed value, then clamp to the size's minimum and
     maximum limits.
   - `Grow(weight)`: use the same fit-content dimension during measurement and clamp
     to the size's minimum and maximum limits.

`Grow` measures as fit-content on purpose: the surplus space is not known until the
parent is arranged, and measuring grow children as fit-content gives every
participant a content-based basis before surplus is distributed. The weight is only
applied during arrangement along the parent's main axis.

**Arrangement (`arrange_layout_node`).** Top-down pass assigning each node an outer
rectangle.

1. Resolve the root rectangle from the viewport:
   - Root axis policy `FitContent`: use measured desired extent.
   - Root axis policy `Fixed(pixels)`: use fixed extent (clamped to limits).
   - Root axis policy `Grow(weight)`: fill the viewport extent on that axis, clamped
     to the size's minimum and maximum limits.
   - The root origin is `(0, 0)`. If the root is smaller than the viewport, it stays
     at the origin; alignment of the root is the application's responsibility in
     version 0. A root with `Grow` on both axes, such as the demo root, fills the
     window and tracks resizes.
2. Compute the container's inner rectangle by removing padding on each side. Outer
   dimensions never shrink below padding in version 0; validation requires
   nonnegative padding, and fit measurement includes padding. If an explicit fixed
   size is smaller than padding, child content uses a zero inner extent rather than a
   negative extent.
3. Determine child main extents:
   - Base extent is the child's measured desired extent on the main axis for
     `FitContent` and `Grow` children, and the child's fixed extent for `Fixed`
     children (already clamped by measurement).
   - Sum base extents plus gaps.
   - Remaining main-axis space is `inner_main_extent - occupied_extent`.
   - Only if remaining space is positive, calculate total grow weight among children
     with `Grow` policy and distribute remaining space proportionally using
     `distribute_remaining_main_axis_space`. Each allocation is added to the child's
     base extent and clamped to that child's minimum and maximum limits.
   - Version 0 does not implement shrink or overflow clipping. If children exceed the
     container's inner extent, remaining space is negative, no grow space is
     distributed, and children keep their base extents and overflow the container.
     Later siblings are placed after earlier ones with the configured gap, following
     the declaration order. This behavior is documented for users and tested as a
     known version 0 limitation.
4. Determine each child's cross extent:
   - A `Fixed` cross size stays at its fixed value, clamped to limits.
   - A `Grow` cross size stretches to the parent's inner cross extent and is clamped
     to limits. On the cross axis, the grow weight does not divide space; stretching
     fills the parent's available cross extent.
   - A `FitContent` child keeps its measured cross extent unless the parent's
     `CrossAxisAlignment` is `Stretch`, in which case it stretches to the inner cross
     extent and is clamped to limits.
5. Position children along the main axis sequentially starting at the inner main
   start, adding the configured `gap` after each child. Position each child on the
   cross axis using the parent's `CrossAxisAlignment`:
   - `Start`: inner cross start.
   - `Center`: inner cross start plus half of the difference between inner cross
     extent and child cross extent.
   - `End`: inner cross end minus child cross extent.
   - `Stretch`: inner cross start (size already stretched in step 4).
6. Recursively arrange container children with their assigned rectangles. Leaf
   rectangles are stored in the arena for command emission.

When children do not fit, the arrangement still terminates deterministically and
never produces negative child extents. `distribute_remaining_main_axis_space` uses a
single proportional pass in version 0; if a child's maximum limit clamps it below its
weighted share, the leftover space remains unused. This keeps the first version
deterministic and simple; redistributing clamped leftovers is a documented future
refinement.

### 4.3 Draw phase

`emit_render_commands` walks the arranged tree depth-first in declaration order and
appends flat, owned `RenderCommand` values:

- If a node has `background_color` present, emit a rectangle command with the
  node's outer rectangle, that color, and the style's corner radius.
- If a node is a text node, emit a text command with its copied text, a top-left
  position at the node's inner content start (rectangle position plus left/top
  padding), the style's text color, and the style's font size.
- Then visit container children in order.

Text is drawn at the inner content start. Text nodes can carry background color and
padding, which produces the button-like label in the demo. Version 0 has no text
alignment or wrapping inside a node.

The command vector contains copied strings and plain values, so it remains valid
after the context advances to another frame or is destroyed. The context itself owns
no frame output vector after returning; the caller owns the returned vector.

## 5. Data Structures and Public API

All values in this section reflect the implemented PenguScript API. Module
qualification shown in comments reflects the actual file layout.

### 5.1 Constants

`src/constants.pengu` (`realm tesela_constants`) owns named logical-pixel defaults:

- `default_font_size_pixels = 16.0`
- `default_gap_pixels = 0.0`
- `default_corner_radius_pixels = 0.0`
- `minimum_size_extent_pixels = 0.0`
- `minimum_grow_weight = 0.0`
- `center_alignment_factor = 0.5`

All coordinates and lengths are logical pixels.

### 5.2 Core types (`src/types.pengu`, `realm tesela_types`)

Tesela reuses `std/color::Color` directly in every field and signature instead of
declaring a `types::Color` type alias. The current compiler hangs during C++ code
generation when an `echo` alias of `color::Color` is used in rune fields and
constructors, so declarations spell `color::Color` explicitly. Components are
floating-point RGBA values in the range 0.0 to 1.0 as defined by `std/color`.

```pengu
invoke "std/color"
invoke "./constants" as constants

rune Dimensions
  width: double = 0.0
  height: double = 0.0
  constructor(width: double = 0.0, height: double = 0.0)

rune Position
  x: double = 0.0
  y: double = 0.0
  constructor(x: double = 0.0, y: double = 0.0)

rune Rectangle
  x: double = 0.0
  y: double = 0.0
  width: double = 0.0
  height: double = 0.0
  constructor(x: double = 0.0, y: double = 0.0, width: double = 0.0, height: double = 0.0)

rune PaddingEdges
  top: double = 0.0
  right: double = 0.0
  bottom: double = 0.0
  left: double = 0.0
  constructor(top: double = 0.0, right: double = 0.0, bottom: double = 0.0, left: double = 0.0)

-- PaddingEdges also exposes horizontal() and vertical() extent sums.
uniform_padding = (amount: double) -> PaddingEdges

omen SizePolicy
  FitContent
  Fixed(double)
  Grow(double) -- finite weight greater than minimum_grow_weight

enchanting SizePolicy
  is_fit_content = -> bool
  is_grow = -> bool
  fixed_extent_pixels = -> double?
  grow_weight = -> double
  resolve_measured_extent = (fit_content_extent: double) -> double

rune Size
  policy: SizePolicy = SizePolicy::FitContent
  minimum: double = 0.0
  maximum: double? = none
  constructor(policy: SizePolicy = SizePolicy::FitContent, minimum: double = 0.0, maximum: double? = none)

omen LayoutDirection
  Row
  Column
enchanting LayoutDirection
  is_horizontal = -> bool

omen CrossAxisAlignment
  Start
  Center
  End
  Stretch
enchanting CrossAxisAlignment
  is_stretch = -> bool
  calculate_offset = (inner_cross_extent: double, child_cross_extent: double) -> double

rune LayoutStyle
  width: Size = Size()
  height: Size = Size()
  padding: PaddingEdges = PaddingEdges()
  gap: double = constants::default_gap_pixels
  cross_axis_alignment: CrossAxisAlignment = CrossAxisAlignment::Start
  background_color: color::Color? = none
  text_color: color::Color = color::black()
  font_size: double = constants::default_font_size_pixels
  corner_radius: double = constants::default_corner_radius_pixels
enchanting LayoutStyle
  has_background_color = -> bool

omen NodeContent
  Container(LayoutDirection)
  Box
  Text(string)
enchanting NodeContent
  is_container = -> bool
  container_direction = -> LayoutDirection?
  text_content = -> string?

rune LayoutNode
  style: LayoutStyle = LayoutStyle()
  content: NodeContent = NodeContent::Box
  children: vector<size_t> = []
  desired_size: Dimensions = Dimensions()
  arranged_rectangle: Rectangle = Rectangle()

omen RenderCommand
  BackgroundRectangle(Rectangle, color::Color, double)
  TextLabel(string, Position, color::Color, double)

-- Accessor data values exist because matching imported omens is not accepted by
-- the current compiler outside the omen's own realm.
rune BackgroundRectangleData
  rectangle: Rectangle
  color: color::Color
  corner_radius: double
  constructor(rectangle: Rectangle, color: color::Color, corner_radius: double)

rune TextLabelData
  text: string
  position: Position
  color: color::Color
  font_size: double
  constructor(text: string, position: Position, color: color::Color, font_size: double)

enchanting RenderCommand
  as_background_rectangle = -> BackgroundRectangleData?
  as_text_label = -> TextLabelData?

rune TextMeasurer
  measure_text: function<(string, double) -> Dimensions>
  constructor(measure_text: function<(string, double) -> Dimensions>)
enchanting TextMeasurer
  measure = (text: string, font_size: double) -> Dimensions
```

The omen methods (`SizePolicy`, `LayoutDirection`, `CrossAxisAlignment`,
`NodeContent`, and `RenderCommand`) live in `types.pengu` because the current
compiler rejects matching an imported omen from another realm. Each method performs
the exhaustive `match` inside the defining realm and returns plain values or
optionals, keeping callers independent of the compiler limitation. Rune methods and
constructors also call constants and functions only across module boundaries to avoid
the same-realm code-generation limitation.

### 5.3 Validation (`src/validation.pengu`, `realm tesela_validation`)

Pure functions return `string?`, with `none` for valid input and `some(message)` for
an English error message:

- `validate_dimensions(dimensions: Dimensions, operation_name: string) -> string?`
- `validate_padding_edges(padding: PaddingEdges, operation_name: string) -> string?`
- `validate_size(size: Size, operation_name: string) -> string?` checks finite
  nonnegative minimum and maximum, `maximum >= minimum` when present, finite
  nonnegative fixed values, and finite grow weights greater than
  `minimum_grow_weight`.
- `validate_layout_style(style: LayoutStyle, operation_name: string) -> string?`
  checks gap, finite positive font size, finite nonnegative corner radius, padding,
  and both axis sizes.
- `validate_close_container(can_close_container: bool) -> string?` returns
  `"Failed to close container: no container is currently open."` when false.
- `validate_finish_frame(is_frame_in_progress: bool, open_container_count: size_t,
  root_node_count: size_t) -> string?` reports inactive frame, open-container count
  expected zero, or root count expected one with received counts.
- `validate_begin_frame(is_frame_in_progress: bool, viewport: Dimensions) -> string?`
  reports an active frame or invalid viewport dimensions.

`InterfaceContext` calls these validators and invokes `assert::fail(message)` when a
message is present. Arena indices and counts use `size_t` because the current
compiler requires `unsafe` to cast `size_t` to `int`.

### 5.4 Layout helpers (`src/layout.pengu`, `realm tesela_layout`)

Free functions operate on the mutable arena and measurer:

- `clamp_extent_to_size_limits(extent: double, size: Size) -> double`
- `resolve_size_with_limits(fit_content_extent: double, size: Size) -> double`
- `calculate_total_gap_extent(gap: double, child_count: int) -> double`
- `main_axis_size(style: LayoutStyle, main_axis_is_horizontal: bool) -> Size`
- `calculate_total_grow_weight(children: vector<size_t>, nodes: vector<LayoutNode>,
  main_axis_is_horizontal: bool) -> double`
- `calculate_base_main_extent(node: LayoutNode, main_axis_is_horizontal: bool) -> double`
- `distribute_remaining_main_axis_space(remaining_space: double,
  total_grow_weight: double, child_grow_weight: double) -> double`
- `calculate_child_main_extent(child: LayoutNode, main_axis_is_horizontal: bool,
  remaining_space: double, total_grow_weight: double) -> double`
- `resolve_child_cross_extent(child: LayoutNode, inner_cross_extent: double,
  main_axis_is_horizontal: bool, alignment: CrossAxisAlignment) -> double`
- `measure_box_desired_size(style: LayoutStyle) -> Dimensions`
- `measure_text_desired_size(style: LayoutStyle, text: string,
  measurer: TextMeasurer) -> Dimensions`
- `measure_container_desired_size(mut nodes: vector<LayoutNode>,
  children: vector<size_t>, style: LayoutStyle, direction: LayoutDirection,
  measurer: TextMeasurer) -> Dimensions`
- `measure_layout_node(mut nodes: vector<LayoutNode>, node_index: size_t,
  measurer: TextMeasurer) -> Dimensions`
- `resolve_root_axis_extent(desired_extent: double, size: Size,
  viewport_extent: double) -> double`
- `arrange_layout_node(mut nodes: vector<LayoutNode>, node_index: size_t,
  assigned_rectangle: Rectangle) -> void`
- `arrange_layout_node_children(mut nodes: vector<LayoutNode>, node_index: size_t) -> void`
- `measure_and_arrange_root(mut nodes: vector<LayoutNode>, root_index: size_t,
  viewport: Dimensions, measurer: TextMeasurer) -> Rectangle`

### 5.5 Command emission (`src/commands.pengu`, `realm tesela_commands`)

- `emit_node_commands(nodes: vector<LayoutNode>, node_index: size_t, mut commands:
  vector<RenderCommand>) -> void` appends background, text, and recursively child
  commands in declaration order.
- `emit_render_commands(nodes: vector<LayoutNode>, root_index: size_t) ->
  vector<RenderCommand>` creates and returns the owned command list for a frame.

### 5.6 Interface context (`src/lib.pengu`, `realm tesela`)

```pengu
rune InterfaceContext
  private layout_nodes: vector<types::LayoutNode> = []
  private open_container_indices: vector<size_t> = []
  private root_node_indices: vector<size_t> = []
  private viewport_dimensions: types::Dimensions = types::Dimensions()
  private text_measurer: types::TextMeasurer
  private is_frame_active: bool = false
  private interaction_states: map<string, types::InteractionState>
  private used_node_ids: map<string, bool>
  private frame_input: types::FrameInput
  private active_pointer_target_id: string?
  constructor(text_measurer: types::TextMeasurer)

enchanting InterfaceContext
  mut begin_frame = (
    viewport: types::Dimensions,
    input: types::FrameInput = types::FrameInput()
  ) -> void
  mut open_column = (style: types::LayoutStyle, node_id: types::NodeId? = none) -> void
  mut open_row = (style: types::LayoutStyle, node_id: types::NodeId? = none) -> void
  mut add_box = (style: types::LayoutStyle, node_id: types::NodeId? = none) -> void
  mut add_text = (
    text: string,
    style: types::LayoutStyle,
    node_id: types::NodeId? = none
  ) -> void
  mut add_button = (
    text: string,
    node_id: types::NodeId,
    style: types::ButtonStyle
  ) -> void
  mut close_container = -> void
  interaction_state = (node_id: types::NodeId) -> types::InteractionState
  mut finish_frame = -> types::FrameOutput
```

All mutating methods require a `mut interface_context` binding at the call site.
`finish_frame` validates that the frame is active, no container remains open, has
exactly one root, runs measure and arrange, processes pointer events against arranged
interactive nodes, updates retained state, resolves button appearances, prunes stale
identifiers, and returns `FrameOutput` containing owned commands and events.

### 5.7 Usage example

```pengu
-- The renderer supplies a measurer wrapping Raylib's FontHandle.measure.
measurer = types::TextMeasurer(text_measurer_function)
mut interface_context = tesela::InterfaceContext(measurer)

-- Once per frame:
interface_context.begin_frame(
  types::Dimensions(viewport_width, viewport_height),
  types::FrameInput(pointer_position, is_pointer_down, input_events)
)
interface_context.open_column(root_style)
interface_context.open_row(row_style)
interface_context.add_button("Save", types::NodeId("save_button"), save_button_style)
interface_context.add_button("Cancel", types::NodeId("cancel_button"), cancel_button_style)
interface_context.close_container()
interface_context.add_box(panel_style)
interface_context.close_container()
frame_output = interface_context.finish_frame()
-- Render frame_output.commands and inspect frame_output.events.
```

### 5.8 Interactive foundation API (version 0.2)

`src/types.pengu` additionally defines:

- `NodeId` (`value: string`) for stable interaction identity.
- `InteractionState` (`is_hovered`, `is_pressed`) copies exposed by
  `interaction_state`.
- `InputEvent` (`PrimaryPointerPressed(Position)`, `PrimaryPointerReleased(Position)`)
  with `pointer_press_position` and `pointer_release_position` extraction methods.
- `FrameInput` (`pointer_position`, `is_primary_pointer_down`, `events`) in logical
  pixel coordinates.
- `ButtonAppearance` (`background_color`, `text_color`, `corner_radius`) and
  `ButtonStyle` (`layout`, `normal`, `hovered`, `pressed`) with
  `appearance_for(state)`.
- `InteractionBehavior` (`None`, `Button(ButtonStyle)`) attached to `LayoutNode`.
- `FrameEvent::ButtonClicked(NodeId)` with `clicked_node_id()`.
- `FrameOutput` (`commands`, `events`) returned by `finish_frame()`.

`LayoutNode` adds `node_id: NodeId?` and `interaction_behavior: InteractionBehavior`.
`src/validation.pengu` adds `validate_node_id`, `validate_unique_node_id`,
`validate_button_appearance`, `validate_button_style`, and `validate_frame_input`;
`validate_begin_frame` accepts an optional `FrameInput` and validates finite pointer
positions.

`src/hit_testing.pengu` (`realm tesela_hit_testing`) is a pure geometry module:

- `point_is_inside_rectangle(rectangle, point) -> bool` uses half-open bounds
  (`x <= point.x < x + width`, `y <= point.y < y + height`) and rejects nonpositive
  extents.
- `find_topmost_interactive_node(nodes, root_index, pointer_position) -> size_t?`
  traverses children in reverse paint order and returns the topmost button index.

Interaction lifecycle inside `finish_frame()`:

1. Measure and arrange the declared tree.
2. Process `FrameInput.events` in chronological order. Press captures the topmost
   button at the press position. Release emits `ButtonClicked` only when its position
   resolves to the captured button, then clears capture.
3. If capture remains while `is_primary_pointer_down` is false, cancel it to prevent
   a stuck pressed state.
4. Update hover and pressed state for every declared button; compute hover from
   `pointer_position` and pressed from capture plus current hover.
5. Remove states for identifiers not declared in this frame and cancel capture for
   removed buttons.
6. Resolve each button's selected `ButtonAppearance` into its node style after layout
   (colors and corner radius do not affect layout) before emitting commands.
7. Return owned `FrameOutput(commands, events)`.

Commands and events own all copied strings and values; the context retains only the
interaction-state map and pointer capture across frames.

## 6. Ownership and Memory Model

- **Context owns the arena.** `layout_nodes`, `open_container_indices`,
  `root_node_indices`, `viewport_dimensions`, a copy of `text_measurer`, the
  retained `interaction_states` map, the per-frame `used_node_ids` registry,
  `frame_input`, and `active_pointer_target_id` live in the `InterfaceContext` rune.
  There are no globals.
- **Retained interaction lifetime.** Interaction states persist across frames keyed
  by `NodeId.value`, but entries whose identifiers are absent from the current frame
  are pruned during `finish_frame`; pointer capture is cleared on release, stale
  removal, or when the snapshot reports no held button.
- **Frame input and output ownership.** `begin_frame` copies `FrameInput` and its
  event vector for that frame. `finish_frame` returns an owned `FrameOutput` whose
  commands and events copy all strings and values; the context does not retain frame
  output after returning.
- **Node lifetime.** Nodes live from declaration until the next `begin_frame`
  clears the arena. Arena indices are stable within that frame because nodes are only
  appended and never removed during declaration. Children and the open-container
  stack store indices, not borrowed references into the vector, so pushing more nodes
  never invalidates existing relationships.
- **Text ownership.** `add_text` copies the caller's string into the node. Eventual
  command emission copies it into `RenderCommand::TextLabel`. Callers may drop their
  original string immediately after `add_text`.
- **Measurer lifetime.** The `TextMeasurer` function value is copied into the
  context at construction. A renderer closure that captures a copyable resource such
  as Raylib's shared `FontHandle` keeps that resource alive for the context lifetime.
- **Frame storage and reuse.** `begin_frame` calls `.clear()` on each vector, which
  drops previous frame elements and preserves capacity. Repeated frames allocate
  only for growth and for the returned command list; no per-frame history or hidden
  state accumulates. `finish_frame` does not store the command vector in the context.
- **Command lifetime.** Returned commands own copies of any strings and contain only
  values. They remain valid after the next frame starts or after the context is
  destroyed.
- **Destruction.** Rune destruction automatically releases vectors and strings when
  the context or command list leaves scope. `InterfaceContext` requires no manual
  release method in version 0. If a future renderer cache needs explicit release, it
  belongs to the renderer resource, not to core.
- **No unsafe or FFI in core.** Tesela core uses only portable PenguScript and
  standard-library types. `pengu audit --unsafe` must accept the core package. The
  demo imports the safe Raylib wrapper and performs the conversion to raw `rl`
  structs only at the renderer boundary.

## 7. Error Handling

Tesela version 0 has no recoverable UI runtime errors. Incorrect declaration order,
invalid sizes, or rendering styles passed by application code are programmer errors.
The library fails fast with `assert::fail` and an English message:

- Closing without an open container.
- Finishing a frame with open containers, no frame, no root, or multiple roots.
- Beginning a frame while a frame is active.
- Invalid dimensions, sizes, weights, limits, padding, gap, font size, or corner
  radius, including negative, NaN, or infinite values where finite is required.

Expected messages follow the form `"Failed to <operation>: <expectation>, received
<value>."` Pure validation helpers return these messages for direct unit tests;
`InterfaceContext` turns them into assertions. Clamping is reserved for limits that
are themselves valid: a fixed size larger than its maximum is clamped to maximum, and
a clamped grow allocation respects minimum and maximum. Malformed styles are never
silently clamped. Overflowing children are not an error in version 0 because shrink
and clipping are out of scope; they deterministically overflow as documented.

## 8. Proposed Project Tree

```text
tesela/
  LICENSE                         existing MIT license
  README.md                       English overview, status, usage, limitations
  pengu.toml                      library manifest (type lib, kind pengu)
  pengu.lock                      root lockfile generated by pengu install (no core dependencies)
  .gitignore                      ignores .pengu-cache/ and build outputs
  docs/
    PLAN.md                       this design and implementation plan
  src/
    lib.pengu                     realm tesela: InterfaceContext, retained state, events
    types.pengu                   realm tesela_types: values, style, IDs, input, commands
    constants.pengu               realm tesela_constants: named defaults and units
    validation.pengu              realm tesela_validation: English validation messages
    layout.pengu                 realm tesela_layout: measure and arrange passes
    hit_testing.pengu             realm tesela_hit_testing: geometry and hit testing
    commands.pengu                realm tesela_commands: command emission
  tests/
    fake_text_measurer.pengu      deterministic text measurer helper
    layout.test.pengu             behavioral layout tests
    usage_errors.test.pengu       validation and error-behavior tests
    interface_context.test.pengu  lifecycle, arena reuse, and command tests
    node_id.test.pengu            stable identifier validation tests
    input.test.pengu              frame input values and validation tests
    hit_testing.test.pengu        geometric hit-testing tests
    button.test.pengu             buttons, retained state, appearances, events tests
  examples/
    demo/
      .gitignore                  ignores demo caches and build outputs
      pengu.toml                  executable demo manifest with Raylib dependency
      pengu.lock                  resolved Raylib dependency lockfile
      src/
        constants.pengu           named demo window, layout, identifiers, palette
        input.pengu               Raylib-to-FrameInput adapter
        main.pengu                application loop, UI declaration, event handling
        renderer.pengu            Raylib text measurer and command execution
```

The root package is the pure Tesela library with no Raylib dependency. Tests live at
the repository root and run without a window or Raylib. The demo is a separate
PenguScript application project under `examples/demo`. It uses the official `bin`
template layout (`src/main.pengu`) and declares the Raylib bindings dependency. The
renderer is first kept in the demo; if a separate renderer package is published later
it can depend on Tesela core without changing core.

## 9. Scaffolding and Build Commands

All compiler commands use the checked-out source CLI until the installed binary is
updated. Paths shown with `$PENGU_SOURCE` stand for
`/home/tugatito/Documentos/GitHub/PenguScript/src/main.ts`.

```sh
# Generate official library template into a temporary directory, inspect it, and
# copy only needed files while preserving existing README.md and LICENSE.
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts new \
  /tmp/opencode/tesela-library-scaffold --template pengu-lib --name tesela

# Generate official executable template for the demo project.
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts new \
  /tmp/opencode/tesela-demo-scaffold --template bin --name tesela-demo

# Add the local Raylib bindings checkout as a normal git dependency of the demo.
# The lockfile records the resolved commit. (The demo source imports engine
# through package modules using the alias raylib_penguscript.)
cd examples/demo
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts add \
  file:///home/tugatito/Documentos/GitHub/raylib-penguscript \
  --name raylib_penguscript
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts install

# Core verification (from repository root):
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts fmt
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts fmt --check
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts check src/lib.pengu
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts test .
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts audit --unsafe

# Demo verification (from examples/demo; create output directories first because
# the build command copies into an existing destination directory):
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts check src/main.pengu
mkdir -p build build/web build/android
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts build src/main.pengu \
  --release --out build/tesela-demo
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts build src/main.pengu \
  --platform emscripten --out build/web/app.html
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts build src/main.pengu \
  --platform android --android-abi arm64-v8a --out build/android/tesela-demo.apk
```

Exact flag spelling is confirmed against source CLI behavior during execution; any
difference is recorded in the final report. Running the desktop binary briefly depends
on display availability and is reported honestly if the environment has no display.
Web and Android builds are attempted according to the bindings documentation; if a
toolchain component is missing, the missing component and expected command are
reported rather than blocking core work.

For external consumers, once Tesela has a committed or published reference, adding it
is a normal package command:

```sh
bun run /home/tugatito/Documentos/GitHub/PenguScript/src/main.ts add \
  https://github.com/TuGatito/tesela --name tesela
```

The in-repository demo cannot use that uncommitted git reference, so its source uses
a relative `invoke` import of `src/lib.pengu`. This is a temporary repository-local
convenience, not a public consumer requirement.

## 10. Testing Strategy

### 10.1 Deterministic fake measurer

`tests/fake_text_measurer.pengu` exposes `fake_measure_text(text: string, font_size:
double) -> types::Dimensions` and `fake_text_measurer() -> types::TextMeasurer` with
simple deterministic behavior:

- width is the text byte length multiplied by `font_size * 0.5` logical pixels;
- height is `font_size` logical pixels.

The factors are documented constants in the test helper. Tests use short ASCII
strings, so byte length equals character count. This makes expected values exact
without Raylib or window state.

### 10.2 Layout tests (`tests/layout.test.pengu`)

Test names and messages describe behavior in English:

- Empty container measures to its padding (and zero content without padding).
- Single child produces no phantom gap.
- Nested row inside column and column inside row measure and arrange correctly.
- Padding counts in measured size and offsets child content.
- Gap is inserted between adjacent children only.
- Grow children with equal and unequal weights share positive remaining main-axis
  space in proportion to weight.
- Grow children do not receive space when remaining space is non-positive (overflow
  behavior is deterministic, without shrinking).
- Cross-axis Start, Center, and End placement produces expected offsets.
- CrossAxisAlignment::Stretch and grow on the cross axis stretch fit children.
- Fixed width or height overrides measured content.
- Minimum and maximum limits clamp fit, fixed, and grow results.
- Text with padding measures as text extent plus padding and looks button-sized.
- Box with background emits rectangle command with style radius; text emits text
  command at padded content origin with style color and font size.

### 10.3 Usage error tests (`tests/usage_errors.test.pengu`)

Validation helpers are tested directly for every failure:

- Closing without an open container returns an error.
- Finishing with open containers reports expected zero and received count.
- Finishing without a frame, with zero roots, or with multiple roots reports errors.
- Beginning a frame while active returns an error.
- Negative, non-finite, and inconsistent sizes, weights, padding, gap, font size,
  and corner radius return descriptive errors mentioning the operation.
- Empty and duplicate node identifiers and invalid button styles return descriptive
  errors naming the declaration operation.

Context-level panic behavior is additionally smoke-tested with a tiny temporary
program executed through the source CLI, checking non-zero exit and exact English
message text; this verifies that context operations invoke validators and assert.

### 10.4 Context and command tests (`tests/interface_context.test.pengu`)

- One complete frame returns expected commands and rectangle geometry.
- Repeated frames reuse the context without accumulating previous nodes or commands.
- A context with many frames produces identical command counts and no stale text.
- Commands own copied strings and remain correct after starting a new frame.
- Optional identifiers on non-interactive nodes do not affect commands.
- Empty frame and close-too-many operations fail through context calls (smoke
  program) while pure validation is covered in unit tests.

### 10.5 Interaction tests

- `tests/node_id.test.pengu`: nonempty accepted; empty, duplicate, and empty-duplicate
  identifiers rejected with operation-specific English messages.
- `tests/input.test.pengu`: neutral defaults, event position accessors, negative and
  outside-viewport pointer positions accepted, non-finite snapshot and event
  positions rejected.
- `tests/hit_testing.test.pengu`: half-open rectangle bounds, empty/negative rects,
  nested buttons, reverse paint-order overlap, non-interactive nodes, shared edges.
- `tests/button.test.pengu`: layout plus padding measurement, normal/hover/pressed
  appearances, stable geometry across states, press/release capture, same-frame
  clicks, release outside cancellation, drag out and back, cross-button release,
  ordered multiple clicks, owned events and non-accumulation, removed/reappeared
  button state cleanup.

### 10.6 Tooling checks

Run `fmt`, `fmt --check`, `check`, `test .`, and `audit --unsafe` after each
implementation milestone, plus `syntax`/`check` on demo sources and platform builds.
Final acceptance requires clean formatting, passing tests, no Raylib imports in core,
and all repository text in English.

## 11. Demo Design

`examples/demo/src/main.pengu` creates a Raylib window titled `"Tesela"` with
`penguray::Window`, default font, and a closure measuring text through
`FontHandle.measure`. `examples/demo/src/input.pengu` translates Raylib mouse
position, primary-button snapshot, and press/release transitions into a pure
`FrameInput`; coordinates are logical pixels at 1:1 scale. The renderer maps Tesela
types to Raylib:

- `RenderCommand::BackgroundRectangle` becomes `FrameGuard.draw_rectangle` when radius
  is zero or `FrameGuard.draw_rectangle_rounded` with roundness equal to
  `min(corner_radius / min(width, height), 1.0)` and a named segment count.
  Empty or negative rectangles are skipped before calling Raylib.
- `RenderCommand::TextLabel` becomes `FontHandle.draw` at the command position with
  logical pixel font size, named spacing, and converted color.
- `color::Color` byte accessors (`red8`, `green8`, `blue8`, `alpha8`) convert to
  `rl::Color` `uint8_t` fields through checked `uint8_t::from` conversions.
- Commands are inspected with `as_background_rectangle()` and `as_text_label()`
  accessor methods rather than matching the omen in the renderer realm.

UI declaration per frame:

- Root column with `Grow` width and height (weight 1.0), background color, padding,
  and gap.
- Header row containing the text title `"Tesela"`, a growing spacer box, and real
  buttons `"Save"` and `"Cancel"` created with `add_button` and stable identifiers
  `"save_button"` and `"cancel_button"`. Each button has a shared `ButtonStyle`
  layout plus distinct normal, hovered, and pressed appearances.
- A box panel with `Grow` height/width weight and a distinct background so it absorbs
  window resize changes, plus surrounding content that keeps the footer at the bottom
  as layout dictates.
- English footer text showing Save and Cancel click counters, resize guidance, and
  the current viewport size.
- `finish_frame()` returns `FrameOutput`; the main loop increments click counters by
  inspecting `ButtonClicked` events through `clicked_node_id()` and executes
  `output.commands` through the renderer.
- Resizing the window changes the viewport passed to `begin_frame`; the root and
  growing panel absorb the changed dimensions, while button labels stay fit-content
  with padding and keep identical geometry across hover and pressed states.

The demo renderer is exemplary, commented in English, and contains no layout
computation. No text is translated to Spanish.

## 12. Post-Version-0 Roadmap

Version 0.2 completed the interactive foundation: stable `NodeId`, pure
`FrameInput`/`InputEvent`, geometric hit testing, retained hover/pressed/capture
state, real pointer buttons with state appearances, and `FrameOutput` events.
Remaining work ordered by dependency and value:

1. **Justify and percent sizing.** Extend `SizePolicy` with percentage-of-parent and
   free-space justification while preserving the existing measurement/arrangement
   split and open `Size` construction.
2. **Focus and keyboard input.** Add keyboard event variants, focus state by stable
   `NodeId`, Tab traversal in declaration order, Enter/Space activation, and
   keyboard-driven pressed/click behavior on top of the existing event model.
3. **Clipping and scrolling.** Add an overflow axis policy, clip rectangles in
   render commands, scroll offsets, and wheel/drag input injection. Layout must emit
   clip metadata without renderer layout calculations.
4. **Wrapped and ellipsized text.** Extend the measurer contract with constrained
   width and wrapping modes, measure multi-line heights, and emit line or clip
   metadata. This requires an explicit `TextMeasurer` API extension and renderer
   support.
5. **Themes and style states.** Introduce reusable theme values and state-dependent
   style resolution without CSS selectors or cascading rules. Style resolution stays
   explicit in the declaration or theme lookup.
6. **Custom drawing node.** Permit application-provided draw callbacks or custom
   render command payloads that participate in layout as leaves without leaking
   renderer-specific types into core.
7. **Text input.** Add focus state, caret, selection, editing callbacks, and
   measurement integration on top of retained IDs, text input events, and clipping.

Other deferred items: shrink-to-fit and overflow negotiation, redistribution of
leftover grow space when limits clamp a child, borders and shadows, images, modals
and floating layers, animations, high-DPI scale policy, and accessibility.

## 13. Risks and Open Questions

- **Stale installed compiler binary.** Local `pengu` binaries are older than the
  checked-out compiler source and reject the Raylib manifest's `[android]` table.
  Work proceeds with the source CLI; the repository targets the current source
  behavior. Updating the installed binary is an environment action for the user.
- **No local path dependencies.** The package manager only supports git-style
  dependencies. The demo uses a relative source import for uncommitted Tesela and a
  `file://` git dependency for Raylib; consumers should use `pengu add` after Tesela
  is committed or published.
- **Compiler limitations discovered during implementation.** Same-realm top-level
  constants and function calls from constructors/methods fail; `echo Color =
  color::Color` in rune fields hangs C++ emission; matching imported omens is rejected
  outside the defining realm; relative imports without an explicit `as` alias can
  emit an unqualified namespace; `size_t` to `int` casts require `unsafe`; and an
  omen accessor method called on an inferred local sometimes emits as a free
  function, so tests annotate the local with its `types::InputEvent` type. Tesela
  works around each with separate modules, direct `std/color::Color`, omen methods,
  explicit aliases, `size_t` indices, and typed local annotations where needed.
  Revisit when the compiler fixes these issues.
- **Documentation generator scope.** `pengu doc` captures module headers but not
  per-symbol comments. Tesela maintains full source documentation comments and can
  augment generated docs manually if needed later.
- **Renderer text positioning.** Raylib `FontHandle.measure` and `FontHandle.draw`
  use top-left semantics compatible with layout, but baseline and spacing choices must
  be verified visually if a display is available; text spacing is a named demo
  constant.
- **Grow limits with clamping.** Version 0 leaves surplus unallocated when a grow
  child hits its maximum. If product needs demand that every pixel is filled, a later
  iteration can redistribute leftover among unclamped grow children without changing
  public input types.
- **Overflow behavior.** Version 0 neither shrinks nor clips overflowing children.
  Tests and README document this honestly; clipping and scroll are scheduled after
  retained state.
- **Web and Android verification.** Toolchains are present, but no Android device is
  attached and display availability for a desktop run is checked during execution.
  Builds validate compilation and packaging; interactive behavior is reported only if
  actually run.
