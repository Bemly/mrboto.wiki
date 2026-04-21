# Compose DSL (Chinese) / Compose DSL（中文）

> This page documents the Jetpack Compose DSL for mrboto. See [Ruby DSL](Ruby-DSL) for the View-based DSL.

## Overview / 概述

mrboto 框架同时支持两种 UI 渲染模式：

- **View DSL** — 基于 Android 原生 View（`linear_layout`, `edit_text`, `button` 等）
- **Compose DSL** — 基于 Jetpack Compose（`column`, `text`, `button`, `outlined_text_field` 等）

两种模式共享同一个 mruby VM、回调注册机制和所有辅助 API。

## Quick Start / 快速开始

### Compose Mode

```ruby
class MyActivity < Mrboto::ComposeActivity
  def on_create(bundle)
    super
    set_title("Hello Compose")
    column {
      text("Hello Compose!", font_size: 24)
      button("Click") { toast("Clicked!") }
    }
    set_compose_content
  end
end
Mrboto.register_activity_class(MyActivity)
```

## Layouts / 布局

### Column

```ruby
column(vertical_arrangement: :center, horizontal_alignment: :center) {
  text("First")
  text("Second")
}
```

| Parameter | Type | Values |
|---|---|---|
| vertical_arrangement | Symbol | `:top`, `:center`, `:bottom`, `:space_between`, `:space_evenly` |
| horizontal_alignment | Symbol | `:start`, `:center`, `:end` |

### Row

```ruby
row(horizontal_arrangement: :space_evenly, vertical_alignment: :center) {
  text("A")
  text("B")
}
```

| Parameter | Type | Values |
|---|---|---|
| horizontal_arrangement | Symbol | `:start`, `:center`, `:end`, `:space_between`, `:space_evenly` |
| vertical_alignment | Symbol | `:top`, `:center`, `:bottom` |

### Box

```ruby
box(content_alignment: :center) {
  text("Background")
  text("Foreground", font_size: 24)
}
```

### Scrolling / 滚动

```ruby
vertical_scroll {
  (1..20).each { |i| text("Item #{i}") }
}
```

### Lazy Lists

```ruby
lazy_column {
  items.each { |item| text(item) }
}
```

## Components / 组件

### Text

```ruby
text("Hello", color: "FF0000", font_size: 20, text_align: :center, font_family: :monospace)
```

### Buttons

```ruby
button("点击") { toast("Clicked!") }
text_button("文字按钮") { toast("点击！") }
icon_button(icon: "settings") { toast("设置") }
floating_action_button { icon(name: "add") } { toast("添加") }
```

Supported icons: `light_mode`, `dark_mode`, `settings`, `delete`, `add`, `close`, `menu`, `search`, `home`, `arrow_back`, `arrow_forward`, `refresh`, `play_arrow`, `save`, `content_copy`, `content_paste`, `info`

### Input Fields

```ruby
text_field(@value) { |v| @value = v }
outlined_text_field(@code, hint: "输入代码...", single_line: false, max_lines: 9999) { |v| @code = v }
```

### Controls

```ruby
switch(checked: true) { |checked| toast("开关: #{checked}") }
checkbox(checked: false) { |checked| toast("勾选: #{checked}") }
slider(value: 0.5, value_range: [0.0, 1.0]) { |v| toast("值: #{v}") }
```

### Material3

```ruby
scaffold(
  top_bar: -> { top_app_bar("标题", actions: [
    { icon: "settings", on_click: -> { toast("设置") } }
  ]) },
  bottom_bar: -> { row { button("按钮1") { } } }
) {
  column { text("主内容") }
}
```

### Card, Divider

```ruby
card { column(padding: 16) { text("标题") } }
divider
```

## Modifiers / 修饰符

```ruby
text("Hello", modifier: fill_max_width.padding(16).background_color("1E1E2E"))
```

| Method | Description |
|---|---|
| `padding(value)` | 内边距 |
| `fill_max_width(factor)` | 填充最大宽度 |
| `fill_max_height(factor)` | 填充最大高度 |
| `weight(value)` | 权重 |
| `width(value)` / `height(value)` | 宽高（dp） |
| `background_color(hex)` | 背景色 |
| `align(value)` | 对齐 |
| `aspect_ratio(value)` | 宽高比 |
| `clip` | 圆角裁剪 |
| `then(other)` | 拼接修饰符 |

## AndroidView / 嵌入原生视图

```ruby
android_view(view_type: "moe.bemly.mrboto.LiquidGlassView") {
  row { button("按钮") { } }
}
```

### Liquid Glass Example

```ruby
liquid_glass_view(shape_type: "rounded_rect", corner_radius: 24.0, blur_radius: 25.0, vibrancy: true) {
  row(horizontal_arrangement: :space_evenly, padding: 12) {
    button("▶ Run") { run_code }
    button("💾 Save") { save_code }
  }
}
```

## Glass Bottom Bar / 液态玻璃底部栏

Powered by [kyant.backdrop](https://kyant.gitbook.io/backdrop). Two usage modes:

### High-Level — `glass_bar`

Full-screen component that auto-manages the backdrop. First child = content area, remaining children = bottom bar buttons (each auto-wrapped in a glass cell):

```ruby
glass_bar(
  shape_type: :rounded_rect,
  corner_radius: 24.0,
  blur_radius: 25.0,
  vibrancy: true,
  top_bar: -> { top_app_bar("Title", actions: [
    { icon: "settings", on_click: -> { toast("Settings") } }
  ]) }
) {
  # First child = main content area
  column { text("Main content") }

  # Remaining children = bar buttons (each gets glass effect)
  text_button("Run", icon: :play_arrow) { run_code }
  text_button("Save", icon: :save) { save_code }
}
```

| Parameter | Type | Description |
|---|---|---|
| shape_type | Symbol | `:rounded_rect`, `:circle` |
| corner_radius | Float | Corner radius (dp) |
| blur_radius | Float | Blur radius |
| vibrancy | Boolean | Enable vibrancy enhancement |
| surface_color | String | Surface color (hex) |
| surface_alpha | Float | Surface opacity (0.0-1.0) |
| top_bar | Proc | Top app bar (returns top_app_bar node) |

### Low-Level API — Flexible Composition

Use `remember_layer_backdrop` + `layer_backdrop` + `draw_backdrop_glass` for full control:

```ruby
remember_layer_backdrop(1) {
  # Capture content into backdrop
  layer_backdrop(1) {
    column { text("Main content") }
  }

  # Draw glass panel
  draw_backdrop_glass(backdrop_id: 1, shape: :rounded_rect, corner_radius: 24.0, blur_radius: 25.0) {
    row { text_button("Button") }
  }
}
```

| Node | Description |
|---|---|
| `remember_layer_backdrop(id)` | Create backdrop reference, ID links layer and draw |
| `layer_backdrop(id)` | Wrap content to capture into backdrop |
| `draw_backdrop_glass(id:, ...)` | Draw glass effect layer, same params as `glass_bar` |

### How It Works

kyant.backdrop uses the LayerBackdrop pattern:
1. `rememberLayerBackdrop()` creates a shared backdrop
2. `.layerBackdrop(backdrop)` captures content into the backdrop
3. `.drawBackdrop(backdrop, shape, effects)` renders glass on top

Each button in `glass_bar` gets its own `drawBackdrop` Box, following the official tutorial.

### Per-Button Config — `glass_cell`

Wrap each button with `glass_cell` for independent shape, layout, tint:

```ruby
glass_bar(blur_radius: 25.0) {
  column { text("Main content") }

  glass_cell(shape: :circle) {
    text_button("Run", icon: :play_arrow) { run_code }
  }
  glass_cell(shape: :continuous_capsule, layout: :aspect_ratio,
             surface_color: "0088FF", blend_mode: :hue) {
    text_button("", icon: :settings) { toast("Settings") }
  }
}
```

| Parameter | Type | Values |
|---|---|---|
| shape | Symbol | `:circle`, `:continuous_capsule`, `:rounded_rect` |
| layout | Symbol | `:aspect_ratio` (1:1) or default equal-width |
| surface_color | String | Hex color code |
| surface_alpha | Float | Opacity (0.0-1.0) |
| blend_mode | Symbol | `:hue`, `:saturation`, `:color`, etc. |
| press_animation | Boolean | `false` to disable press animation |

### Nav Bar Mode — `nav_cell` + `right_cell`

Use `nav_cell` inside `glass_cell` for a vertical icon+text nav bar layout. Add `right_cell` for a right-side separator:

```ruby
glass_bar(blur_radius: 25.0, top_bar: -> { top_app_bar("Title") }) {
  column { text("Main content") }

  # Left cells — evenly distributed
  glass_cell {
    nav_cell(icon: :ic_menu_code, content: "代码") { navigate_to_code }
  }
  glass_cell {
    nav_cell(icon: :ic_menu_file, content: "文件") { navigate_to_file }
  }
  glass_cell {
    nav_cell(icon: :ic_menu_log, content: "日志") { navigate_to_log }
  }

  # Right cell — separated by spacer
  right_cell {
    glass_cell {
      nav_cell(icon: :ic_menu_search, content: "搜索") { navigate_to_search }
    }
  }
}
```

Each cell contains a `nav_cell` which renders as a vertical icon-on-top, text-below layout. The `right_cell` wraps a `glass_cell` that gets pushed to the right side with a spacer.

| Icon | Description |
|---|---|
| `ic_menu_code` | Code icon (for "代码") |
| `ic_menu_file` | Folder icon (for "文件") |
| `ic_menu_log` | Article icon (for "日志") |
| `ic_menu_search` | Search icon (for "搜索") |

---

## Glass Bottom Sheet / 液态玻璃底部面板

Using [kyant.backdrop](https://kyant.gitbook.io/backdrop/tutorials/glass-bottom-sheet) for a full-screen bottom sheet.

```ruby
column(fill_max_width: true) {
  text("Main content area")
}

glass_bottom_sheet(
  corner_radius: 44.0,
  blur_radius: 4.0,
  vibrancy: true,
  lens_height: 24.0,
  lens_amount: 48.0,
  surface_color: "FFFFFF",
  surface_alpha: 0.5,
  thumb_size: 56.0
) {
  spacer(height: 200)
  text("Sheet content")
}
```

| Parameter | Type | Description |
|---|---|---|
| corner_radius | Float | Corner radius (dp) |
| blur_radius | Float | Blur radius |
| vibrancy | Boolean | Enable vibrancy enhancement |
| lens_height | Float | Lens refraction height |
| lens_amount | Float | Lens refraction amount |
| lens_chromatic | Boolean | Enable chromatic aberration |
| surface_color | String | Surface color (hex) |
| surface_alpha | Float | Surface opacity (0.0-1.0) |
| thumb_size | Float | Bottom thumb button height (dp) |

---

## Glass Slider / 液态玻璃滑块

Using [kyant.backdrop](https://kyant.gitbook.io/backdrop/tutorials/glass-slider) for a glass-effect slider.

```ruby
glass_slider(
  track_color: "0088FF",
  track_height: 6.0,
  thumb_width: 56.0,
  thumb_height: 32.0,
  lens_chromatic: true,
  padding_horizontal: 24.0
)
```

| Parameter | Type | Description |
|---|---|---|
| track_color | String | Track color (hex) |
| track_height | Float | Track height (dp) |
| thumb_width | Float | Thumb width (dp) |
| thumb_height | Float | Thumb height (dp) |
| blur_radius | Float | Blur radius |
| lens_height | Float | Lens refraction height |
| lens_amount | Float | Lens refraction amount |
| lens_chromatic | Boolean | Enable chromatic aberration |
| padding_horizontal | Float | Horizontal padding |
| thumb_offset | Float | Thumb offset (dp) |

---

## Theme Toggle / 主题切换

```ruby
def toggle_theme
  @dark_mode = !@dark_mode
  rebuild_ui
end

def rebuild_ui
  Mrboto::ComposeBuilder.instance_variable_set(:@_compose_parent_stack, [])
  build_ui
end
```
