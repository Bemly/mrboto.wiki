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
