# Tesela Widget Reference

Complete reference for all **91 widgets** under `src/widgets/`.

All widgets are pure PenguScript with no windowing, rendering, or FFI dependencies. Most interactive widgets accept `ctx: mut tesela::InterfaceContext`, a unique `id: string`, optional caller-owned mutable state, optional `base_style: types::LayoutStyle`, and optional `*Theme` overrides.

> **Global Theming**: Widgets marked with `ThemeTokens` automatically read `ctx.theme()` (`dark_theme()`, `light_theme()`, `custom_dark_theme(...)`, `custom_light_theme(...)`) when their local theme fields are `none`.

## Categories

- [Forms & Inputs (24)](#forms-inputs)
- [Navigation & Structure (24)](#navigation-structure)
- [Data, Charts & Media (20)](#data-charts-media)
- [Feedback & Overlays (9)](#feedback-overlays)
- [Desktop / IDE & Node Graph (14)](#desktop-ide-node-graph)

---

## Forms & Inputs

### `button`

**File:** [button.pengu](../src/widgets/button.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Button widget built on Tesela's core layout and interaction primitives.

**Types:** `rune ButtonTheme`

```pengu
button(mut ctx: tesela::InterfaceContext, id: string, label: string, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ButtonTheme = ButtonTheme()) -> bool
```

### `checkbox`

**File:** [checkbox.pengu](../src/widgets/checkbox.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Checkbox and Toggle widgets built on Tesela.

**Types:** `rune CheckboxTheme`

```pengu
checkbox(mut ctx: tesela::InterfaceContext, id: string, label: string, mut checked: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: CheckboxTheme = CheckboxTheme()) -> bool
toggle(mut ctx: tesela::InterfaceContext, id: string, label: string, mut checked: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: CheckboxTheme = CheckboxTheme()) -> bool
```

### `switch`

**File:** [switch.pengu](../src/widgets/switch.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Switch widget for boolean form fields.

**Types:** `rune SwitchTheme`

```pengu
toggle_switch(mut ctx: tesela::InterfaceContext, id: string, label: string, mut checked: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: SwitchTheme = SwitchTheme()) -> bool
```

### `radio`

**File:** [radio.pengu](../src/widgets/radio.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Radio button and RadioGroup widgets built on Tesela.

**Types:** `rune RadioTheme`

```pengu
radio(mut ctx: tesela::InterfaceContext, id: string, label: string, selected: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: RadioTheme = RadioTheme()) -> bool
radio_group(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut selected: size_t, horizontal: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: RadioTheme = RadioTheme()) -> bool
```

### `slider`

**File:** [slider.pengu](../src/widgets/slider.pengu) · `ThemeTokens` · Depends on: `number_input.pengu`

Reusable immediate-mode Slider widget built on Tesela.

**Types:** `rune SliderTheme`

```pengu
slider(mut ctx: tesela::InterfaceContext, id: string, mut value: double, min_val: double = 0.0, max_val: double = 100.0, step: double = 0.0, show_value: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: SliderTheme = SliderTheme()) -> bool
```

### `range_slider`

**File:** [range_slider.pengu](../src/widgets/range_slider.pengu) · Depends on: `number_input.pengu`

Reusable immediate-mode dual-thumb RangeSlider widget built on Tesela.

**Types:** `rune RangeSliderTheme`

```pengu
range_slider(mut ctx: tesela::InterfaceContext, id: string, mut low_val: double, mut high_val: double, min_val: double = 0.0, max_val: double = 100.0, step: double = 0.0, show_labels: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: RangeSliderTheme = RangeSliderTheme()) -> bool
```

### `number_input`

**File:** [number_input.pengu](../src/widgets/number_input.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode NumberInput (with +/- stepper buttons) built on Tesela.

**Types:** `rune NumberInputState`, `rune NumberInputTheme`

```pengu
format_number(val: double, decimals: size_t) -> string
parse_number(s: string) -> double?
number_input(mut ctx: tesela::InterfaceContext, id: string, mut num_state: NumberInputState, min_val: double = -1000000.0, max_val: double = 1000000.0, step: double = 1.0, base_style: types::LayoutStyle = types::LayoutStyle(), theme: NumberInputTheme = NumberInputTheme()) -> bool
```

### `text_input`

**File:** [text_input.pengu](../src/widgets/text_input.pengu) · `ThemeTokens` · Depends on: core only

Reusable single-line TextInput widget with UTF-8 safe cursor editing, horizontal scroll tracking, and placeholder support.

**Types:** `rune TextInputState`, `rune TextInputTheme`

```pengu
text_input(mut ctx: tesela::InterfaceContext, id: string, mut input_state: TextInputState, placeholder: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: TextInputTheme = TextInputTheme()) -> bool
```

### `text_area`

**File:** [text_area.pengu](../src/widgets/text_area.pengu) · `ThemeTokens` · Depends on: core only

Reusable multi-line TextArea widget with UTF-8 safe cursor editing, line navigation, word wrapping, vertical scrolling, and placeholder support.

**Types:** `rune TextAreaState`, `rune TextAreaTheme`

```pengu
text_area(mut ctx: tesela::InterfaceContext, id: string, mut area_state: TextAreaState, placeholder: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: TextAreaTheme = TextAreaTheme()) -> bool
```

### `password_input`

**File:** [password_input.pengu](../src/widgets/password_input.pengu) · `ThemeTokens` · Depends on: `text_input.pengu`

Reusable immediate-mode PasswordInput widget with show/hide toggle.

**Types:** `rune PasswordInputTheme`

```pengu
password_input(mut ctx: tesela::InterfaceContext, id: string, mut input_state: ti::TextInputState, mut revealed: bool, placeholder: string = "Password...", base_style: types::LayoutStyle = types::LayoutStyle(), theme: PasswordInputTheme = PasswordInputTheme()) -> bool
```

### `search_input`

**File:** [search_input.pengu](../src/widgets/search_input.pengu) · `ThemeTokens` · Depends on: `text_input.pengu`

Reusable immediate-mode SearchInput widget with prefix indicator and one-click clear button built on Tesela's TextInput.

**Types:** `rune SearchInputTheme`

```pengu
search_input(mut ctx: tesela::InterfaceContext, id: string, mut input_state: ti::TextInputState, placeholder: string = "Search...", base_style: types::LayoutStyle = types::LayoutStyle(), theme: SearchInputTheme = SearchInputTheme()) -> bool
```

### `masked_input`

**File:** [masked_input.pengu](../src/widgets/masked_input.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode MaskedInput widget for formatted text (phone, zip, card number, IP, etc.). Mask tokens: `#` = ASCII digit (`0`-`9`) `A` = ASCII letter (`A`-`Z`, `a`-`z`) `*` = ASCII alphanumeric any other character = literal separator inserted automatically

**Types:** `rune MaskedInputTheme`

```pengu
apply_mask(raw_input: string, mask: string) -> string
strip_mask(formatted: string, mask: string) -> string
masked_input(mut ctx: tesela::InterfaceContext, id: string, mut value: string, mask: string, placeholder: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: MaskedInputTheme = MaskedInputTheme()) -> bool
```

### `otp_input`

**File:** [otp_input.pengu](../src/widgets/otp_input.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode OTP / PIN verification code input (4-6 digits).

**Types:** `rune OtpTheme`

```pengu
otp_input(mut ctx: tesela::InterfaceContext, id: string, mut code: string, digit_count: size_t = 6, masked: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: OtpTheme = OtpTheme()) -> bool
```

### `tag_input`

**File:** [tag_input.pengu](../src/widgets/tag_input.pengu) · Depends on: `badge.pengu`, `text_input.pengu`

Reusable immediate-mode TagInput widget (removable chips + Enter-to-add).

**Types:** `rune TagInputTheme`

```pengu
tag_input(mut ctx: tesela::InterfaceContext, id: string, mut tags: vector<string>, mut draft: ti::TextInputState, placeholder: string = "Add tag...", base_style: types::LayoutStyle = types::LayoutStyle(), theme: TagInputTheme = TagInputTheme()) -> bool
```

### `dropdown`

**File:** [dropdown.pengu](../src/widgets/dropdown.pengu) · `ThemeTokens` · Depends on: core only

Reusable Dropdown / Select widget using Tesela anchored overlays.

**Types:** `rune DropdownTheme`

```pengu
dropdown(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut selected_index: size_t, mut is_open: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: DropdownTheme = DropdownTheme()) -> bool
```

### `combobox`

**File:** [combobox.pengu](../src/widgets/combobox.pengu) · Depends on: `text_input.pengu`

Reusable immediate-mode Combobox / Autocomplete widget with live filtering and an anchored overlay suggestion menu.

**Types:** `rune ComboboxTheme`

```pengu
combobox(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut input_state: ti::TextInputState, mut is_open: bool, placeholder: string = "Type to filter...", base_style: types::LayoutStyle = types::LayoutStyle(), theme: ComboboxTheme = ComboboxTheme()) -> bool
```

### `multi_select`

**File:** [multi_select.pengu](../src/widgets/multi_select.pengu) · Depends on: `badge.pengu`

Reusable immediate-mode MultiSelect widget combining removable chips with an anchored overlay checklist menu.

**Types:** `rune MultiSelectTheme`

```pengu
multi_select(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut selected_indices: vector<size_t>, mut is_open: bool, placeholder: string = "Select options...", base_style: types::LayoutStyle = types::LayoutStyle(), theme: MultiSelectTheme = MultiSelectTheme()) -> bool
```

### `date_picker`

**File:** [date_picker.pengu](../src/widgets/date_picker.pengu) · Depends on: core only

Reusable immediate-mode DatePicker widget with a monthly calendar overlay.

**Types:** `rune DateValue`, `rune DatePickerTheme`

```pengu
is_leap_year(year: int) -> bool
days_in_month(year: int, month: int) -> int
day_of_week(year: int, month: int, day: int) -> int
format_date(d: DateValue) -> string
date_picker(mut ctx: tesela::InterfaceContext, id: string, mut value: DateValue, mut is_open: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: DatePickerTheme = DatePickerTheme()) -> bool
```

### `time_picker`

**File:** [time_picker.pengu](../src/widgets/time_picker.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode TimePicker widget (12h/24h) built on Tesela.

**Types:** `rune TimeValue`, `rune TimePickerTheme`

```pengu
format_time(t: TimeValue, use_24h: bool = true) -> string
time_picker(mut ctx: tesela::InterfaceContext, id: string, mut time: TimeValue, use_24h: bool = true, minute_step: int = 1, base_style: types::LayoutStyle = types::LayoutStyle(), theme: TimePickerTheme = TimePickerTheme()) -> bool
```

### `color_picker`

**File:** [color_picker.pengu](../src/widgets/color_picker.pengu) · Depends on: `slider.pengu`

Reusable immediate-mode ColorPicker widget with preset swatches and RGB sliders in an anchored overlay.

**Types:** `rune ColorPickerTheme`

```pengu
format_hex(c: color::Color) -> string
color_picker(mut ctx: tesela::InterfaceContext, id: string, mut selected_color: color::Color, mut is_open: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ColorPickerTheme = ColorPickerTheme()) -> bool
```

### `rating`

**File:** [rating.pengu](../src/widgets/rating.pengu) · Depends on: core only

Reusable immediate-mode Rating selector (1..max_stars) built on Tesela.

**Types:** `rune RatingTheme`

```pengu
rating(mut ctx: tesela::InterfaceContext, id: string, mut value: int, max_stars: int = 5, read_only: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: RatingTheme = RatingTheme()) -> bool
```

### `form_field`

**File:** [form_field.pengu](../src/widgets/form_field.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode FormField container (label, required marker, control slot, and validation error / helper hint) built on Tesela.

**Types:** `rune FormFieldTheme`

```pengu
begin_form_field(mut ctx: tesela::InterfaceContext, id: string, label: string, required: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: FormFieldTheme = FormFieldTheme()) -> void
end_form_field(mut ctx: tesela::InterfaceContext, error_msg: string = "", hint_msg: string = "", theme: FormFieldTheme = FormFieldTheme()) -> void
```

### `drop_zone`

**File:** [drop_zone.pengu](../src/widgets/drop_zone.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode DropZone file upload target for PC and Web.

**Types:** `rune DropZoneTheme`

```pengu
drop_zone(mut ctx: tesela::InterfaceContext, id: string, title: string = "Drop files here", subtitle: string = "or click to browse", drag_over: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: DropZoneTheme = DropZoneTheme()) -> bool
```

### `attachment_list`

**File:** [attachment_list.pengu](../src/widgets/attachment_list.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode AttachmentList widget for displaying and removing uploaded/selected files (companion to DropZone).

**Types:** `rune AttachmentItem`, `rune AttachmentListTheme`

```pengu
format_file_size(bytes: int) -> string
attachment_list(mut ctx: tesela::InterfaceContext, id: string, mut items: vector<AttachmentItem>, base_style: types::LayoutStyle = types::LayoutStyle(), theme: AttachmentListTheme = AttachmentListTheme()) -> size_t?
```

---

## Navigation & Structure

### `tabs`

**File:** [tabs.pengu](../src/widgets/tabs.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Tabs navigation bar widget built on Tesela.

**Types:** `rune TabsTheme`

```pengu
tabs(mut ctx: tesela::InterfaceContext, id: string, labels: vector<string>, mut active_tab: size_t, base_style: types::LayoutStyle = types::LayoutStyle(), theme: TabsTheme = TabsTheme()) -> bool
```

### `breadcrumb`

**File:** [breadcrumb.pengu](../src/widgets/breadcrumb.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Breadcrumb navigation trail widget built on Tesela.

**Types:** `rune BreadcrumbTheme`

```pengu
breadcrumb(mut ctx: tesela::InterfaceContext, id: string, segments: vector<string>, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BreadcrumbTheme = BreadcrumbTheme()) -> size_t?
```

### `pagination`

**File:** [pagination.pengu](../src/widgets/pagination.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Pagination widget for CRUD list views.

**Types:** `rune PaginationTheme`

```pengu
pagination(mut ctx: tesela::InterfaceContext, id: string, mut current_page: size_t, total_pages: size_t, max_visible: size_t = 5, base_style: types::LayoutStyle = types::LayoutStyle(), theme: PaginationTheme = PaginationTheme()) -> bool
```

### `accordion`

**File:** [accordion.pengu](../src/widgets/accordion.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Accordion / Collapsible section widget built on Tesela.

**Types:** `rune AccordionTheme`

```pengu
begin_accordion(mut ctx: tesela::InterfaceContext, id: string, title: string, mut expanded: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: AccordionTheme = AccordionTheme()) -> bool
end_accordion(mut ctx: tesela::InterfaceContext) -> void
```

### `drawer`

**File:** [drawer.pengu](../src/widgets/drawer.pengu) · `ThemeTokens` · Depends on: `button.pengu`

Reusable immediate-mode Drawer / SidePanel overlay built on Tesela.

**Types:** `rune DrawerTheme`

```pengu
begin_drawer(mut ctx: tesela::InterfaceContext, id: string, title: string, mut is_open: bool, right_side: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: DrawerTheme = DrawerTheme(), close_on_outside_click: bool = true) -> bool
end_drawer(mut ctx: tesela::InterfaceContext) -> void
```

### `toolbar`

**File:** [toolbar.pengu](../src/widgets/toolbar.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Toolbar container and vertical separator built on Tesela.

**Types:** `rune ToolbarTheme`

```pengu
begin_toolbar(mut ctx: tesela::InterfaceContext, id: string, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ToolbarTheme = ToolbarTheme()) -> void
toolbar_separator(mut ctx: tesela::InterfaceContext, height: double = 22.0, theme: ToolbarTheme = ToolbarTheme()) -> void
end_toolbar(mut ctx: tesela::InterfaceContext) -> void
```

### `menu`

**File:** [menu.pengu](../src/widgets/menu.pengu) · Depends on: core only

Reusable immediate-mode MenuBar and ContextMenu overlay widgets built on Tesela.

**Types:** `rune MenuItem`, `rune MenuAction`, `rune MenuTheme`

```pengu
context_menu(mut ctx: tesela::InterfaceContext, id: string, anchor_id: string, items: vector<MenuItem>, mut is_open: bool, side: types::OverlaySide = types::OverlaySide::Bottom, theme: MenuTheme = MenuTheme()) -> size_t?
menu_bar(mut ctx: tesela::InterfaceContext, id: string, titles: vector<string>, menus: vector<vector<MenuItem>>, mut open_menu: size_t?, base_style: types::LayoutStyle = types::LayoutStyle(), theme: MenuTheme = MenuTheme()) -> MenuAction?
```

### `app_bar`

**File:** [app_bar.pengu](../src/widgets/app_bar.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode AppBar / TopBar widget for desktop, web, and mobile.

**Types:** `rune AppBarTheme`

```pengu
begin_app_bar(mut ctx: tesela::InterfaceContext, id: string, title: string, leading_label: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: AppBarTheme = AppBarTheme()) -> bool
end_app_bar(mut ctx: tesela::InterfaceContext) -> void
```

### `bottom_nav_bar`

**File:** [bottom_nav_bar.pengu](../src/widgets/bottom_nav_bar.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode BottomNavBar widget for mobile/Android and responsive web layouts.

**Types:** `rune NavItem`, `rune BottomNavTheme`

```pengu
bottom_nav_bar(mut ctx: tesela::InterfaceContext, id: string, items: vector<NavItem>, mut active_index: size_t, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BottomNavTheme = BottomNavTheme()) -> bool
```

### `navigation_rail`

**File:** [navigation_rail.pengu](../src/widgets/navigation_rail.pengu) · `ThemeTokens` · Depends on: `bottom_nav_bar.pengu`

Reusable immediate-mode NavigationRail / Sidebar widget for desktop and wide web layouts. Reuses `NavItem` from `bottom_nav_bar`.

**Types:** `rune NavigationRailTheme`

```pengu
navigation_rail(mut ctx: tesela::InterfaceContext, id: string, items: vector<bnav::NavItem>, mut active_index: size_t, expanded: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: NavigationRailTheme = NavigationRailTheme()) -> bool
```

### `segmented_control`

**File:** [segmented_control.pengu](../src/widgets/segmented_control.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode SegmentedControl pill selector built on Tesela.

**Types:** `rune SegmentedTheme`

```pengu
segmented_control(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut selected_index: size_t, base_style: types::LayoutStyle = types::LayoutStyle(), theme: SegmentedTheme = SegmentedTheme()) -> bool
```

### `stepper`

**File:** [stepper.pengu](../src/widgets/stepper.pengu) · Depends on: core only

Reusable immediate-mode Stepper / Wizard progress indicator built on Tesela.

**Types:** `rune StepperTheme`

```pengu
stepper(mut ctx: tesela::InterfaceContext, id: string, labels: vector<string>, mut current_step: size_t, clickable: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: StepperTheme = StepperTheme()) -> bool
```

### `command_palette`

**File:** [command_palette.pengu](../src/widgets/command_palette.pengu) · Depends on: `modal.pengu`, `search_input.pengu`, `text_input.pengu`

Reusable immediate-mode CommandPalette overlay (Ctrl+K style) built on Tesela.

**Types:** `rune CommandItem`, `rune CommandPaletteState`

```pengu
command_palette_nav(mut ctx: tesela::InterfaceContext, id: string, commands: vector<CommandItem>, mut query_state: ti::TextInputState, mut palette_state: CommandPaletteState, mut is_open: bool, title: string = "Command Palette", base_style: types::LayoutStyle = types::LayoutStyle()) -> string?
command_palette(mut ctx: tesela::InterfaceContext, id: string, commands: vector<CommandItem>, mut query_state: ti::TextInputState, mut is_open: bool, title: string = "Command Palette", base_style: types::LayoutStyle = types::LayoutStyle()) -> string?
```

### `bottom_sheet`

**File:** [bottom_sheet.pengu](../src/widgets/bottom_sheet.pengu) · `ThemeTokens` · Depends on: `button.pengu`

Reusable immediate-mode BottomSheet overlay for mobile/Android and responsive web layouts.

**Types:** `rune BottomSheetTheme`

```pengu
begin_bottom_sheet(mut ctx: tesela::InterfaceContext, id: string, title: string, mut is_open: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BottomSheetTheme = BottomSheetTheme(), close_on_outside_click: bool = true, close_on_escape: bool = true) -> bool
end_bottom_sheet(mut ctx: tesela::InterfaceContext) -> void
```

### `action_sheet`

**File:** [action_sheet.pengu](../src/widgets/action_sheet.pengu) · Depends on: core only

Reusable immediate-mode ActionSheet overlay for mobile/Android and touch web.

**Types:** `rune SheetAction`

```pengu
action_sheet(mut ctx: tesela::InterfaceContext, id: string, title: string, actions: vector<SheetAction>, mut is_open: bool, cancel_label: string = "Cancel") -> string
```

### `fab`

**File:** [fab.pengu](../src/widgets/fab.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Floating Action Button (FAB) overlay built on Tesela.

**Types:** `rune FabTheme`

```pengu
fab(mut ctx: tesela::InterfaceContext, id: string, icon: string = "+", label: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: FabTheme = FabTheme()) -> bool
```

### `speed_dial_fab`

**File:** [speed_dial_fab.pengu](../src/widgets/speed_dial_fab.pengu) · Depends on: core only

Reusable immediate-mode SpeedDialFAB overlay (expandable FAB with quick sub-actions) for mobile/Android and touch web apps.

**Types:** `rune DialAction`

```pengu
speed_dial_fab(mut ctx: tesela::InterfaceContext, id: string, actions: vector<DialAction>, mut expanded: bool, margin_x: double = 20.0, margin_y: double = 20.0) -> string
```

### `split_pane`

**File:** [split_pane.pengu](../src/widgets/split_pane.pengu) · `ThemeTokens` · Depends on: core only

Reusable SplitPane widget with draggable divider for sidebars, editors, and multi-pane explorers.

**Types:** `rune SplitState`, `rune SplitTheme`

```pengu
begin_split_pane(mut ctx: tesela::InterfaceContext, id: string, mut split: SplitState, is_horizontal: bool = true, base_style: types::LayoutStyle = types::LayoutStyle(), theme: SplitTheme = SplitTheme()) -> bool
split_second_pane(mut ctx: tesela::InterfaceContext, id: string, is_horizontal: bool = true, theme: SplitTheme = SplitTheme()) -> void
end_split_pane(mut ctx: tesela::InterfaceContext) -> void
```

### `dock_panel`

**File:** [dock_panel.pengu](../src/widgets/dock_panel.pengu) · Depends on: core only

Reusable immediate-mode DockPanel / TabbedPane widget with closable tabs for IDE, editor, and desktop workbench layouts.

**Types:** `rune DockTab`, `rune DockPanelEvent`

```pengu
begin_dock_panel(mut ctx: tesela::InterfaceContext, id: string, tabs: vector<DockTab>, mut active_index: size_t, show_add_btn: bool = true, base_style: types::LayoutStyle = types::LayoutStyle()) -> DockPanelEvent
end_dock_panel(mut ctx: tesela::InterfaceContext) -> void
```

### `card`

**File:** [card.pengu](../src/widgets/card.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Card / Panel container with optional header and divider built on Tesela.

**Types:** `rune CardTheme`

```pengu
begin_card(mut ctx: tesela::InterfaceContext, id: string, title: string = "", subtitle: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: CardTheme = CardTheme()) -> void
end_card(mut ctx: tesela::InterfaceContext) -> void
```

### `divider`

**File:** [divider.pengu](../src/widgets/divider.pengu) · Depends on: core only

Reusable immediate-mode Divider and Spacer layout helpers built on Tesela.

```pengu
divider(mut ctx: tesela::InterfaceContext, label: string = "", line_color: color::Color = color::Color(0.24, 0.30, 0.40, 1.0), text_color: color::Color = color::Color(0.58, 0.65, 0.76, 1.0), font_size: double = 12.0, thickness: double = 1.0, id: string = "") -> void
vertical_divider(mut ctx: tesela::InterfaceContext, height: types::Size = types::percent_size(1.0), line_color: color::Color = color::Color(0.24, 0.30, 0.40, 1.0), thickness: double = 1.0, id: string = "") -> void
spacer(mut ctx: tesela::InterfaceContext, weight: double = 1.0) -> void
```

### `carousel`

**File:** [carousel.pengu](../src/widgets/carousel.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Carousel / Pager widget with arrows and dots.

**Types:** `rune CarouselTheme`

```pengu
begin_carousel(mut ctx: tesela::InterfaceContext, id: string, slide_count: size_t, mut active_slide: size_t, base_style: types::LayoutStyle = types::LayoutStyle(), theme: CarouselTheme = CarouselTheme()) -> bool
end_carousel(mut ctx: tesela::InterfaceContext, id: string, slide_count: size_t, active_slide: size_t, theme: CarouselTheme = CarouselTheme()) -> void
```

### `onboarding_pager`

**File:** [onboarding_pager.pengu](../src/widgets/onboarding_pager.pengu) · Depends on: `button.pengu`

Reusable OnboardingPager widget with title/body slides, dots, Skip, Next, and Done actions for mobile/Android and web welcome flows.

**Types:** `rune OnboardingSlide`, `rune OnboardingEvent`

```pengu
onboarding_pager(mut ctx: tesela::InterfaceContext, id: string, slides: vector<OnboardingSlide>, mut current_index: size_t, base_style: types::LayoutStyle = types::LayoutStyle()) -> OnboardingEvent
```

### `swipe_row`

**File:** [swipe_row.pengu](../src/widgets/swipe_row.pengu) · Depends on: `skeleton.pengu`

Reusable immediate-mode SwipeRow (quick actions) and RefreshIndicator widgets for mobile/Android and touch web interfaces.

**Types:** `rune RowAction`

```pengu
swipe_row(mut ctx: tesela::InterfaceContext, id: string, title: string, subtitle: string, actions: vector<RowAction>, mut revealed: bool, base_style: types::LayoutStyle = types::LayoutStyle()) -> string
refresh_indicator(mut ctx: tesela::InterfaceContext, id: string, refreshing: bool, pull_progress: double = 0.0, phase: double = 0.0) -> void
```

---

## Data, Charts & Media

### `table`

**File:** [table.pengu](../src/widgets/table.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Data Table widget with column headers, zebra rows, row selection, and click-to-sort state for CRUD views.

**Types:** `rune TableColumn`, `rune TableSortState`, `rune TableTheme`

```pengu
table(mut ctx: tesela::InterfaceContext, id: string, columns: vector<TableColumn>, rows: vector<vector<string>>, mut selected_row: size_t?, mut sort_state: TableSortState, base_style: types::LayoutStyle = types::LayoutStyle(), theme: TableTheme = TableTheme()) -> bool
```

### `virtual_list`

**File:** [virtual_list.pengu](../src/widgets/virtual_list.pengu) · Depends on: core only

Reusable VirtualList widget for rendering thousands of uniform-height rows (CRUD tables, file lists, logs) while declaring only the visible slice.

**Types:** `rune VirtualRange`

```pengu
compute_virtual_range(total_items: size_t, row_height: double, row_gap: double, scroll_offset_y: double, viewport_height: double, overscan: size_t = 2) -> VirtualRange
begin_virtual_list(mut ctx: tesela::InterfaceContext, id: string, total_items: size_t, row_height: double, base_style: types::LayoutStyle = types::LayoutStyle(), overscan: size_t = 2) -> VirtualRange
end_virtual_list(mut ctx: tesela::InterfaceContext, range: VirtualRange) -> void
```

### `tree_node`

**File:** [tree_node.pengu](../src/widgets/tree_node.pengu) · `ThemeTokens` · Depends on: core only

Reusable TreeNode widget for file explorers, outlines, and hierarchical data.

**Types:** `rune TreeNodeTheme`

```pengu
tree_node(mut ctx: tesela::InterfaceContext, id: string, label: string, depth: size_t, is_folder: bool, mut expanded: bool, selected: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: TreeNodeTheme = TreeNodeTheme()) -> bool
```

### `list_tile`

**File:** [list_tile.pengu](../src/widgets/list_tile.pengu) · Depends on: core only

Reusable immediate-mode ListTile widget (leading badge/initials, title, subtitle, trailing label/chevron) for settings, lists, and mobile screens.

**Types:** `rune ListTileTheme`

```pengu
list_tile(mut ctx: tesela::InterfaceContext, id: string, title: string, subtitle: string = "", leading_text: string = "", trailing_text: string = ">", selected: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ListTileTheme = ListTileTheme()) -> bool
```

### `avatar`

**File:** [avatar.pengu](../src/widgets/avatar.pengu) · Depends on: core only

Reusable immediate-mode Avatar widget with initials and optional status dot.

**Types:** `omen AvatarStatus`

```pengu
avatar(mut ctx: tesela::InterfaceContext, id: string, initials: string, size: double = 40.0, bg: color::Color = color::Color(0.24, 0.46, 0.80, 1.0), text_color: color::Color = color::Color(0.98, 0.99, 1.0, 1.0), status: AvatarStatus = AvatarStatus::None, base_style: types::LayoutStyle = types::LayoutStyle()) -> void
```

### `badge`

**File:** [badge.pengu](../src/widgets/badge.pengu) · Depends on: core only

Reusable immediate-mode Badge and removable Chip widgets built on Tesela.

**Types:** `omen BadgeVariant`, `rune BadgeTheme`

```pengu
badge(mut ctx: tesela::InterfaceContext, id: string, label: string, variant: BadgeVariant = BadgeVariant::Neutral, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BadgeTheme = BadgeTheme()) -> void
chip(mut ctx: tesela::InterfaceContext, id: string, label: string, removable: bool = true, variant: BadgeVariant = BadgeVariant::Neutral, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BadgeTheme = BadgeTheme()) -> bool
```

### `stat_card`

**File:** [stat_card.pengu](../src/widgets/stat_card.pengu) · `ThemeTokens` · Depends on: `badge.pengu`

Reusable immediate-mode StatCard / KPI metric card built on Tesela.

**Types:** `rune StatCardTheme`

```pengu
stat_card(mut ctx: tesela::InterfaceContext, id: string, title: string, value: string, delta_text: string = "", delta_positive: bool = true, subtitle: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: StatCardTheme = StatCardTheme()) -> void
```

### `bar_chart`

**File:** [bar_chart.pengu](../src/widgets/bar_chart.pengu) · `ThemeTokens` · Depends on: `number_input.pengu`

Reusable backend-agnostic BarChart and Sparkline widgets built purely on Tesela layout primitives (rectangles + text).

**Types:** `rune BarDatum`, `rune BarChartTheme`

```pengu
bar_chart(mut ctx: tesela::InterfaceContext, id: string, data: vector<BarDatum>, chart_height: double = 160.0, base_style: types::LayoutStyle = types::LayoutStyle(), theme: BarChartTheme = BarChartTheme()) -> void
sparkline(mut ctx: tesela::InterfaceContext, id: string, values: vector<double>, height: double = 32.0, bar_color: color::Color = color::Color(0.28, 0.72, 0.56, 1.0), gap: double = 2.0) -> void
```

### `line_chart`

**File:** [line_chart.pengu](../src/widgets/line_chart.pengu) · `ThemeTokens` · Depends on: core only

Reusable backend-agnostic LineChart widget built on Tesela's emit_line command primitive (auto-scaled Y axis, grid lines, optional point dots).

**Types:** `rune LineChartTheme`

```pengu
line_chart(mut ctx: tesela::InterfaceContext, id: string, values: vector<double>, labels: vector<string> = [], chart_height: double = 160.0, base_style: types::LayoutStyle = types::LayoutStyle(), theme: LineChartTheme = LineChartTheme()) -> void
```

### `donut_chart`

**File:** [donut_chart.pengu](../src/widgets/donut_chart.pengu) · Depends on: core only

Reusable backend-agnostic DonutChart widget rendered with ring segments via Tesela's emit_line primitive plus a percentage legend.

**Types:** `rune DonutSlice`

```pengu
donut_chart(mut ctx: tesela::InterfaceContext, id: string, slices: vector<DonutSlice>, center_label: string = "", diameter: double = 120.0, thickness: double = 16.0, show_legend: bool = true, base_style: types::LayoutStyle = types::LayoutStyle()) -> void
```

### `heatmap`

**File:** [heatmap.pengu](../src/widgets/heatmap.pengu) · Depends on: core only

Reusable immediate-mode Heatmap matrix widget (GitHub contributions style).

**Types:** `rune HeatmapTheme`

```pengu
heatmap_cell_color(intensity: double, empty_c: color::Color, active_c: color::Color) -> color::Color
heatmap(mut ctx: tesela::InterfaceContext, id: string, matrix: vector<vector<double>>, base_style: types::LayoutStyle = types::LayoutStyle(), theme: HeatmapTheme = HeatmapTheme()) -> void
```

### `timeline`

**File:** [timeline.pengu](../src/widgets/timeline.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode Timeline / ActivityFeed widget built on Tesela.

**Types:** `rune TimelineEvent`, `rune TimelineTheme`

```pengu
timeline(mut ctx: tesela::InterfaceContext, id: string, events: vector<TimelineEvent>, base_style: types::LayoutStyle = types::LayoutStyle(), theme: TimelineTheme = TimelineTheme()) -> void
```

### `key_value_grid`

**File:** [key_value_grid.pengu](../src/widgets/key_value_grid.pengu) · Depends on: core only

Reusable immediate-mode KeyValueGrid / DescriptionList widget for record detail views across desktop, web, and mobile.

**Types:** `rune KeyValuePair`, `rune KeyValueTheme`

```pengu
key_value_grid(mut ctx: tesela::InterfaceContext, id: string, pairs: vector<KeyValuePair>, columns: size_t = 2, base_style: types::LayoutStyle = types::LayoutStyle(), theme: KeyValueTheme = KeyValueTheme()) -> void
```

### `media_controls`

**File:** [media_controls.pengu](../src/widgets/media_controls.pengu) · Depends on: `slider.pengu`

Reusable immediate-mode MediaControls playback bar (play/pause, scrubber, elapsed/duration clock, mute toggle).

**Types:** `rune MediaState`

```pengu
format_duration(secs: double) -> string
media_controls(mut ctx: tesela::InterfaceContext, id: string, mut media: MediaState, base_style: types::LayoutStyle = types::LayoutStyle()) -> bool
```

### `image_view`

**File:** [image_view.pengu](../src/widgets/image_view.pengu) · Depends on: core only

Reusable backend-agnostic ImageView container built on Tesela. Emits a placeholder box and a custom render command (`identifier = "image"`) so backends (Raylib, SDL, Canvas/WebGL, Android) can blit textures cleanly.

**Types:** `omen ImageFit`

```pengu
image_view(mut ctx: tesela::InterfaceContext, id: string, texture_id: string, fit: ImageFit = ImageFit::Contain, placeholder: string = "Image", base_style: types::LayoutStyle = types::LayoutStyle(), corner_radius: double = 6.0) -> void
```

### `kanban_board`

**File:** [kanban_board.pengu](../src/widgets/kanban_board.pengu) · Depends on: core only

Reusable immediate-mode KanbanBoard widget with columns, cards, tags, and left/right column move buttons.

**Types:** `rune KanbanCard`, `rune KanbanColumn`, `rune KanbanEvent`

```pengu
kanban_board(mut ctx: tesela::InterfaceContext, id: string, mut columns: vector<KanbanColumn>, column_width: double = 240.0, base_style: types::LayoutStyle = types::LayoutStyle()) -> KanbanEvent
```

### `chat_bubble`

**File:** [chat_bubble.pengu](../src/widgets/chat_bubble.pengu) · Depends on: core only

Reusable immediate-mode ChatBubble widget for messaging threads and support chats across PC, Web, and Android.

```pengu
chat_bubble(mut ctx: tesela::InterfaceContext, id: string, message: string, is_mine: bool = false, author: string = "", timestamp: string = "", read_status: string = "", max_width: double = 340.0) -> void
```

### `comment_thread`

**File:** [comment_thread.pengu](../src/widgets/comment_thread.pengu) · Depends on: core only

Reusable immediate-mode CommentThread widget for nested discussions and review replies.

**Types:** `rune CommentItem`

```pengu
comment_thread(mut ctx: tesela::InterfaceContext, id: string, comments: vector<CommentItem>, indent_step: double = 24.0, base_style: types::LayoutStyle = types::LayoutStyle()) -> string
```

### `pricing_card`

**File:** [pricing_card.pengu](../src/widgets/pricing_card.pengu) · Depends on: `button.pengu`

Reusable immediate-mode PricingCard widget for SaaS plan comparisons.

```pengu
pricing_card(mut ctx: tesela::InterfaceContext, id: string, title: string, price: string, period: string, features: vector<string>, cta_label: string = "Choose plan", highlighted: bool = false, base_style: types::LayoutStyle = types::LayoutStyle()) -> bool
```

### `wheel_picker`

**File:** [wheel_picker.pengu](../src/widgets/wheel_picker.pengu) · Depends on: core only

Reusable immediate-mode WheelPicker selector for touch/mobile and compact numeric or option selection.

```pengu
wheel_picker(mut ctx: tesela::InterfaceContext, id: string, options: vector<string>, mut selected_index: size_t, width: double = 120.0, wrap_around: bool = false, base_style: types::LayoutStyle = types::LayoutStyle()) -> bool
```

---

## Feedback & Overlays

### `alert`

**File:** [alert.pengu](../src/widgets/alert.pengu) · Depends on: core only

Reusable immediate-mode Alert banner and Toast overlay widgets built on Tesela.

**Types:** `omen AlertVariant`, `rune AlertTheme`

```pengu
alert(mut ctx: tesela::InterfaceContext, id: string, title: string, message: string, variant: AlertVariant = AlertVariant::Info, dismissible: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: AlertTheme = AlertTheme()) -> bool
toast(mut ctx: tesela::InterfaceContext, id: string, title: string, message: string, mut open: bool, variant: AlertVariant = AlertVariant::Info, base_style: types::LayoutStyle = types::LayoutStyle(), theme: AlertTheme = AlertTheme()) -> bool
```

### `snackbar_queue`

**File:** [snackbar_queue.pengu](../src/widgets/snackbar_queue.pengu) · Depends on: `alert.pengu`

Reusable immediate-mode Snackbar / Notification stack queue built on Tesela.

**Types:** `rune SnackbarEntry`

```pengu
push_snackbar(mut queue: vector<SnackbarEntry>, entry_id: string, title: string, message: string = "", variant: alert_w::AlertVariant = alert_w::AlertVariant::Info, duration_secs: double = 4.0, max_items: size_t = 4) -> void
snackbar_queue(mut ctx: tesela::InterfaceContext, id: string, mut queue: vector<SnackbarEntry>, dt_secs: double = 0.0, top_right: bool = true, theme: alert_w::AlertTheme = alert_w::AlertTheme()) -> size_t
```

### `modal`

**File:** [modal.pengu](../src/widgets/modal.pengu) · `ThemeTokens` · Depends on: `button.pengu`

Reusable Modal / Dialog widget built on Tesela's centered overlay + scrim.

**Types:** `rune ModalTheme`

```pengu
begin_modal(mut ctx: tesela::InterfaceContext, id: string, title: string, mut is_open: bool, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ModalTheme = ModalTheme(), close_on_escape: bool = true) -> bool
end_modal(mut ctx: tesela::InterfaceContext) -> void
```

### `confirm_dialog`

**File:** [confirm_dialog.pengu](../src/widgets/confirm_dialog.pengu) · Depends on: `modal.pengu`, `button.pengu`

Reusable immediate-mode ConfirmDialog built on Tesela's Modal and Button.

**Types:** `omen ConfirmResult`

```pengu
confirm_dialog(mut ctx: tesela::InterfaceContext, id: string, title: string, message: string, mut is_open: bool, confirm_label: string = "Confirm", cancel_label: string = "Cancel", destructive: bool = false, base_style: types::LayoutStyle = types::LayoutStyle()) -> ConfirmResult
```

### `tooltip`

**File:** [tooltip.pengu](../src/widgets/tooltip.pengu) · Depends on: core only

Reusable immediate-mode Tooltip (hover overlay) and Popover (click-anchored floating panel) widgets built on Tesela.

**Types:** `rune TooltipTheme`, `rune PopoverTheme`

```pengu
tooltip(mut ctx: tesela::InterfaceContext, id: string, anchor_id: string, text: string, side: types::OverlaySide = types::OverlaySide::Top, theme: TooltipTheme = TooltipTheme()) -> void
begin_popover(mut ctx: tesela::InterfaceContext, id: string, anchor_id: string, mut open: bool, side: types::OverlaySide = types::OverlaySide::Bottom, base_style: types::LayoutStyle = types::LayoutStyle(), theme: PopoverTheme = PopoverTheme()) -> bool
end_popover(mut ctx: tesela::InterfaceContext) -> void
```

### `progress_bar`

**File:** [progress_bar.pengu](../src/widgets/progress_bar.pengu) · Depends on: core only

Reusable immediate-mode ProgressBar widget (determinate and indeterminate).

**Types:** `rune ProgressBarTheme`

```pengu
progress_bar(mut ctx: tesela::InterfaceContext, id: string, progress: double, show_label: bool = false, base_style: types::LayoutStyle = types::LayoutStyle(), theme: ProgressBarTheme = ProgressBarTheme()) -> void
```

### `skeleton`

**File:** [skeleton.pengu](../src/widgets/skeleton.pengu) · Depends on: core only

Reusable immediate-mode Skeleton placeholder and Spinner loading indicator.

```pengu
skeleton(mut ctx: tesela::InterfaceContext, id: string, width: types::Size = types::percent_size(1.0), height: double = 18.0, corner_radius: double = 6.0, phase: double = 0.0, base_color: color::Color = color::Color(0.20, 0.24, 0.32, 1.0)) -> void
spinner(mut ctx: tesela::InterfaceContext, id: string, label: string = "", phase: double = 0.0, size: double = 18.0, color_override: color::Color = color::Color(0.45, 0.72, 1.0, 1.0), text_color: color::Color = color::Color(0.84, 0.88, 0.96, 1.0)) -> void
```

### `empty_state`

**File:** [empty_state.pengu](../src/widgets/empty_state.pengu) · Depends on: `button.pengu`

Reusable immediate-mode EmptyState placeholder view for tables and lists.

**Types:** `rune EmptyStateTheme`

```pengu
empty_state(mut ctx: tesela::InterfaceContext, id: string, title: string, description: string = "", action_label: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: EmptyStateTheme = EmptyStateTheme()) -> bool
```

### `connection_banner`

**File:** [connection_banner.pengu](../src/widgets/connection_banner.pengu) · Depends on: core only

Reusable ConnectionBanner strip for Offline / Reconnecting / Online states in mobile/Android and web apps.

**Types:** `omen ConnectionState`

```pengu
connection_banner(mut ctx: tesela::InterfaceContext, id: string, state: ConnectionState, show_when_online: bool = false, retry_label: string = "Retry") -> bool
```

---

## Desktop / IDE & Node Graph

### `code_editor`

**File:** [code_editor.pengu](../src/widgets/code_editor.pengu) · `ThemeTokens` · Depends on: `text_area.pengu`

Reusable immediate-mode CodeEditor widget with line-number gutter built on Tesela's TextArea.

**Types:** `rune CodeEditorTheme`

```pengu
count_lines(text: string) -> size_t
code_editor(mut ctx: tesela::InterfaceContext, id: string, mut editor_state: ta::TextAreaState, placeholder: string = "", base_style: types::LayoutStyle = types::LayoutStyle(), theme: CodeEditorTheme = CodeEditorTheme()) -> bool
```

### `property_inspector`

**File:** [property_inspector.pengu](../src/widgets/property_inspector.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode PropertyInspector panel for node editors, CAD, and CRUD detail sidebars.

**Types:** `rune InspectorTheme`

```pengu
begin_inspector(mut ctx: tesela::InterfaceContext, id: string, title: string = "Inspector", base_style: types::LayoutStyle = types::LayoutStyle(), theme: InspectorTheme = InspectorTheme()) -> void
begin_property_row(mut ctx: tesela::InterfaceContext, label: string, theme: InspectorTheme = InspectorTheme()) -> void
end_property_row(mut ctx: tesela::InterfaceContext) -> void
end_inspector(mut ctx: tesela::InterfaceContext) -> void
```

### `status_bar`

**File:** [status_bar.pengu](../src/widgets/status_bar.pengu) · `ThemeTokens` · Depends on: core only

Reusable immediate-mode StatusBar widget for desktop and web applications.

**Types:** `rune StatusBarTheme`

```pengu
begin_status_bar(mut ctx: tesela::InterfaceContext, id: string, base_style: types::LayoutStyle = types::LayoutStyle(), theme: StatusBarTheme = StatusBarTheme()) -> void
status_item(mut ctx: tesela::InterfaceContext, text: string, color_override: color::Color? = none, theme: StatusBarTheme = StatusBarTheme()) -> void
end_status_bar(mut ctx: tesela::InterfaceContext) -> void
```

### `log_viewer`

**File:** [log_viewer.pengu](../src/widgets/log_viewer.pengu) · Depends on: `virtual_list.pengu`

Reusable immediate-mode LogViewer / Console panel with level filtering (INFO, WARN, ERROR) and virtualized scrolling for large log streams.

**Types:** `omen LogLevel`, `rune LogEntry`

```pengu
log_viewer(mut ctx: tesela::InterfaceContext, id: string, entries: vector<LogEntry>, min_level: LogLevel = LogLevel::Info, row_height: double = 22.0, base_style: types::LayoutStyle = types::LayoutStyle()) -> size_t
```

### `diff_viewer`

**File:** [diff_viewer.pengu](../src/widgets/diff_viewer.pengu) · Depends on: core only

Reusable immediate-mode unified DiffViewer widget for code/text review.

**Types:** `omen DiffKind`, `rune DiffLine`

```pengu
diff_viewer(mut ctx: tesela::InterfaceContext, id: string, lines: vector<DiffLine>, base_style: types::LayoutStyle = types::LayoutStyle()) -> void
```

### `keycap`

**File:** [keycap.pengu](../src/widgets/keycap.pengu) · Depends on: core only

Reusable Keycap shortcut badge and HotkeyRecorder widgets for desktop UIs.

```pengu
keycap(mut ctx: tesela::InterfaceContext, label: string, font_size: double = 12.0) -> void
shortcut_combo(mut ctx: tesela::InterfaceContext, keys: vector<string>, font_size: double = 12.0) -> void
hotkey_recorder(mut ctx: tesela::InterfaceContext, id: string, mut binding: string, mut recording: bool, base_style: types::LayoutStyle = types::LayoutStyle()) -> bool
```

### `canvas_ruler`

**File:** [canvas_ruler.pengu](../src/widgets/canvas_ruler.pengu) · Depends on: core only

Reusable CanvasRuler widget (horizontal/vertical ticks synced with pan/zoom) for CAD, 2D canvas, timeline, and video editor layouts.

```pengu
canvas_ruler(mut ctx: tesela::InterfaceContext, id: string, horizontal: bool = true, pan: double = 0.0, zoom: double = 1.0, major_step: double = 100.0, thickness: double = 24.0) -> void
```

### `node_canvas`

**File:** [node_canvas.pengu](../src/widgets/node_canvas.pengu) · Depends on: core only

Reusable immediate-mode NodeCanvas (pan, zoom, grid background, world/screen coordinate mapping) for node-graph editors like ComfyUI and Unreal Blueprints.

**Types:** `rune NodeCanvasState`, `rune NodeCanvasTheme`

```pengu
screen_to_world(state: NodeCanvasState, canvas_rect: types::Rect, screen_pt: types::Point) -> types::Point
world_to_screen(state: NodeCanvasState, canvas_rect: types::Rect, world_pt: types::Point) -> types::Point
begin_node_canvas(mut ctx: tesela::InterfaceContext, id: string, mut state: NodeCanvasState, base_style: types::LayoutStyle = types::LayoutStyle(), theme: NodeCanvasTheme = NodeCanvasTheme()) -> types::Rect
end_node_canvas(mut ctx: tesela::InterfaceContext) -> void
```

### `graph_node`

**File:** [graph_node.pengu](../src/widgets/graph_node.pengu) · Depends on: `node_canvas.pengu`

Reusable immediate-mode GraphNode, typed Pin, and Bezier Wire primitives for ComfyUI / Unreal Blueprints style node editors.

**Types:** `omen PinKind`, `rune PinDef`, `rune GraphNodeData`, `rune GraphLink`, `rune NodeGraphState`

```pengu
pin_color(kind: PinKind) -> color::Color
can_connect(from_kind: PinKind, to_kind: PinKind) -> bool
graph_link_exists(links: vector<GraphLink>, from_node: string, from_pin: string, to_node: string, to_pin: string) -> bool
cancel_pending_link(mut graph_state: NodeGraphState) -> void
draw_graph_node(mut ctx: tesela::InterfaceContext, canvas_state: nc::NodeCanvasState, canvas_rect: types::Rect, mut node: GraphNodeData, mut graph_state: NodeGraphState, mut links: vector<GraphLink>, canvas_id: string = "") -> bool
draw_node_wires(mut ctx: tesela::InterfaceContext, links: vector<GraphLink>, graph_state: NodeGraphState, clip_rect: types::Rect, thickness: double = 2.5, segments: size_t = 18, zoom: double = 1.0) -> void
```

### `node_minimap`

**File:** [node_minimap.pengu](../src/widgets/node_minimap.pengu) · Depends on: `node_canvas.pengu`, `graph_node.pengu`

Reusable immediate-mode NodeMinimap overview widget for large node graphs.

```pengu
node_minimap(mut ctx: tesela::InterfaceContext, id: string, canvas_state: nc::NodeCanvasState, canvas_rect: types::Rect, nodes: vector<gn::GraphNodeData>, selected_node_id: string = "", width: double = 180.0, height: double = 110.0) -> void
```

### `add_node_menu`

**File:** [add_node_menu.pengu](../src/widgets/add_node_menu.pengu) · Depends on: `search_input.pengu`, `text_input.pengu`

Reusable searchable AddNodeMenu overlay for ComfyUI / Blueprints node graphs.

**Types:** `rune NodeTypeEntry`, `rune AddNodeMenuState`

```pengu
add_node_menu_nav(mut ctx: tesela::InterfaceContext, id: string, entries: vector<NodeTypeEntry>, mut query: ti::TextInputState, mut menu_state: AddNodeMenuState, mut is_open: bool, anchor: types::Point = types::Point(120.0, 120.0)) -> string
add_node_menu(mut ctx: tesela::InterfaceContext, id: string, entries: vector<NodeTypeEntry>, mut query: ti::TextInputState, mut is_open: bool, anchor: types::Point = types::Point(120.0, 120.0)) -> string
```

### `group_frame`

**File:** [group_frame.pengu](../src/widgets/group_frame.pengu) · Depends on: `node_canvas.pengu`

Reusable GroupFrame backdrop container for grouping nodes on a NodeCanvas.

**Types:** `rune GroupFrameData`, `rune GroupFrameDrag`

```pengu
group_frame(mut ctx: tesela::InterfaceContext, canvas_state: nc::NodeCanvasState, canvas_rect: types::Rect, mut frame: GroupFrameData, mut drag: GroupFrameDrag) -> types::Point
```

### `reroute_dot`

**File:** [reroute_dot.pengu](../src/widgets/reroute_dot.pengu) · Depends on: `node_canvas.pengu`, `graph_node.pengu`

Reusable minimal draggable RerouteDot node for organizing long wires on a NodeCanvas (ComfyUI / Blueprints style).

**Types:** `rune RerouteDotData`

```pengu
reroute_dot(mut ctx: tesela::InterfaceContext, canvas_state: nc::NodeCanvasState, canvas_rect: types::Rect, mut dot: RerouteDotData, mut graph_state: gn::NodeGraphState) -> bool
```

### `node_inline_control`

**File:** [node_inline_control.pengu](../src/widgets/node_inline_control.pengu) · Depends on: `number_input.pengu`

Compact inline parameter controls (numeric stepper + boolean toggle) designed to live inside GraphNode cards or PropertyInspectors.

```pengu
inline_number(mut ctx: tesela::InterfaceContext, id: string, label: string, mut value: double, min_val: double = 0.0, max_val: double = 100.0, step: double = 1.0, decimals: size_t = 0) -> bool
inline_toggle(mut ctx: tesela::InterfaceContext, id: string, label: string, mut value: bool) -> bool
```
