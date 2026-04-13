# Ruby DSL

Ruby 侧 DSL 的完整 API 参考。所有模块和类从 `assets/mrboto/` 加载。

## 核心模块

### Mrboto（模块）

```ruby
# 访问器
Mrboto.current_activity         # => Mrboto::Activity 或 nil
Mrboto.current_activity_id      # => Integer（Activity 的注册表 ID）
Mrboto._app_context             # => Mrboto::JavaObject（Application 上下文）

# Activity 类注册
Mrboto.register_activity_class(类名)        # 注册 Activity 类供 Kotlin 实例化

# 脚本加载与执行
Mrboto.load_script(path)                    # 从 assets 加载并执行 Ruby 脚本
Mrboto.load_script_source(path)             # 获取脚本源码，不执行
Mrboto.ruby_eval(code)                      # 直接执行 Ruby 代码字符串（需要 current_activity）
Mrboto._eval(code)                          # 在 C 层直接执行（不需要 Activity，返回原始 mrb_value）

# 回调注册
Mrboto.register_callback { ... }       # => Integer（唯一 ID）
Mrboto.dispatch_callback(id, *args)    # 执行已注册的 block
Mrboto.dispatch_text_changed(id, text) # 调用文本变化处理
Mrboto.dispatch_checked(id, is_checked)# 调用勾选变化处理

# 原生方法（C 实现，通过 Java 反射调用）
Mrboto._toast(context_id, msg, duration)
Mrboto._start_activity(context_id, cls_name)
Mrboto._get_extra(activity_id, key)
Mrboto._sp_get_string(ctx_id, name, key, default_val)
Mrboto._sp_put_string(ctx_id, name, key, value)
Mrboto._sp_get_int(ctx_id, name, key, default_val)    # Stub，返回 nil
Mrboto._sp_put_int(ctx_id, name, key, value)          # Stub
Mrboto._app_context                                   # => JavaObject 或 nil
Mrboto._dp_to_px(value)                               # => Integer
Mrboto._create_view(ctx_id, class_name, attrs)        # => Integer（View ID）
Mrboto._set_content_view(activity_id, view_id)
Mrboto._set_on_click(view_id, callback_id)
Mrboto._set_text_watcher(view_id, callback_id)
Mrboto._java_object_for(id)       # => JavaObject 或 nil
Mrboto._call_java_method(id, name, *args)  # 通过反射调用 Java 方法
Mrboto._string_res(activity_id, res_id)
Mrboto._run_on_ui_thread(activity_id, callback_id)
Mrboto._register_object(obj)      # 从 JavaObject 提取注册表 ID
Mrboto.package_name               # => String（应用包名）
```

### Mrboto::JavaObject

所有 Java 对象包装器的基类。

```ruby
# 类方法
Mrboto::JavaObject.from_registry(id)  # => JavaObject 或 nil

# 实例方法
obj._registry_id           # => Integer（JNI GlobalRef ID）
obj.java_object            # => 底层 Java 对象（通过 _java_object_for）
obj.call_java_method(name) # => 调用 Java 方法（通过 _call_java_method）
```

---

## 布局常量

### Mrboto::LayoutParams

| 常量 | 值 |
|---|---|
| `MATCH_PARENT` | `-1` |
| `FILL_PARENT` | `-1` |
| `WRAP_CONTENT` | `-2` |

### Mrboto::Gravity

| 常量 | 值 |
|---|---|
| `CENTER` | 17 |
| `CENTER_VERTICAL` | 16 |
| `CENTER_HORIZONTAL` | 1 |
| `TOP` | 48 |
| `BOTTOM` | 80 |
| `LEFT` | 3 |
| `RIGHT` | 5 |

### Mrboto::Orientation

| 常量 | 值 |
|---|---|
| `VERTICAL` | 1 |
| `HORIZONTAL` | 0 |

### `dp(value)`

使用设备真实屏幕密度将 dp 转换为像素。

```ruby
dp(16)   # => xxhdpi 设备上约 24
dp(100)  # => xhdpi 设备上约 150
```

---

## Activity

### Mrboto::Activity

继承自 `Mrboto::JavaObject`。Ruby 开发者通过继承此类定义自己的界面。

```ruby
class MyActivity < Mrboto::Activity
  def on_create(bundle)
    super
    self.title = "我的应用"
    self.content_view = linear_layout(orientation: :vertical) {
      text_view(text: "你好")
    }
  end
end
Mrboto.register_activity_class(MyActivity)
```

### 生命周期方法

| 方法 | 调用时机 |
|---|---|
| `on_create(bundle)` | Activity.onCreate |
| `on_start` | Activity.onStart |
| `on_resume` | Activity.onResume |
| `on_pause` | Activity.onPause |
| `on_stop` | Activity.onStop |
| `on_destroy` | Activity.onDestroy |
| `on_restart` | Activity.onRestart |
| `on_post_create(bundle)` | onCreate 完成后 |

### 属性

| 方法 | 说明 |
|---|---|
| `content_view` | 获取当前内容 View |
| `content_view=(view)` | 设置内容 View + 调用原生 setContentView |
| `set_content_view(view)` | 同 content_view= |
| `title` | 获取 Activity 标题 |
| `title=(text)` | 设置 Activity 标题 |
| `bundle` | 传递给 onCreate 的 Bundle |
| `find_view_by_id(id)` | 通过资源 ID 查找 View |

### 桥接方法

| 方法 | 说明 |
|---|---|
| `setViewClickListener(view_id, callback_id)` | 桥接到 Kotlin 侧的点击监听器设置 |
| `setTextWatcher(view_id, callback_id)` | 桥接到 Kotlin 侧的文本监听器设置 |
| `show_dialog(title, message, buttons = nil)` | 显示 AlertDialog 对话框 |
| `show_snackbar(view, message, duration = :short)` | 显示 Snackbar 提示 |
| `show_popup_menu(view, items)` | 显示弹出菜单 |

```ruby
# 对话框
show_dialog("标题", "消息内容", ["确定", "取消"])

# Snackbar
show_snackbar(@my_view, "Snackbar 消息!", :short)

# 弹出菜单
show_popup_menu(@my_button, ["选项 1", "选项 2", "选项 3"])
```

---

## Widget

### 类继承关系

```
Mrboto::JavaObject
  └── Mrboto::View
        ├── Mrboto::TextView
        │     ├── Mrboto::Button
        │     └── Mrboto::EditText
        ├── Mrboto::ImageView
        └── Mrboto::ViewGroup
              ├── Mrboto::LinearLayout
              ├── Mrboto::ScrollView
              ├── Mrboto::RelativeLayout
              └── Mrboto::FrameLayout
```

### 可用 Widget（44种）

| DSL 方法 | Java 类 |
|---|---|
| `linear_layout` | `android.widget.LinearLayout` |
| `text_view` | `android.widget.TextView` |
| `button` | `android.widget.Button` |
| `edit_text` | `android.widget.EditText` |
| `image_view` | `android.widget.ImageView` |
| `scroll_view` | `android.widget.ScrollView` |
| `relative_layout` | `android.widget.RelativeLayout` |
| `check_box` | `android.widget.CheckBox` |
| `switch_widget` | `android.widget.Switch` |
| `progress_bar` | `android.widget.ProgressBar` |
| `spinner` | `android.widget.Spinner` |
| `radio_group` | `android.widget.RadioGroup` |
| `web_view` | `android.webkit.WebView` |
| `frame_layout` | `android.widget.FrameLayout` |
| `table_layout` | `android.widget.TableLayout` |
| `seek_bar` | `android.widget.SeekBar` |
| `rating_bar` | `android.widget.RatingBar` |
| `auto_complete_text_view` | `android.widget.AutoCompleteTextView` |
| `search_view` | `android.widget.SearchView` |
| `toolbar` | `androidx.appcompat.widget.Toolbar` |
| `number_picker` | `android.widget.NumberPicker` |
| `date_picker` | `android.widget.DatePicker` |
| `time_picker` | `android.widget.TimePicker` |
| `calendar_view` | `android.widget.CalendarView` |
| `video_view` | `android.widget.VideoView` |
| `chronometer` | `android.widget.Chronometer` |
| `text_clock` | `android.widget.TextClock` |
| `grid_view` | `android.widget.GridView` |
| `list_view` | `android.widget.ListView` |
| `nested_scroll_view` | `androidx.core.widget.NestedScrollView` |
| `horizontal_scroll_view` | `android.widget.HorizontalScrollView` |
| `view_pager` | `androidx.viewpager.widget.ViewPager` |
| `tab_layout` | `com.google.android.material.tabs.TabLayout` |
| `view_switcher` | `android.widget.ViewSwitcher` |
| `floating_action_button` | `com.google.android.material.floatingactionbutton.FloatingActionButton` |
| `material_button` | `com.google.android.material.button.MaterialButton` |
| `card_view` | `com.google.android.material.card.MaterialCardView` |
| `text_input_layout` | `com.google.android.material.textfield.TextInputLayout` |
| `text_input_edit_text` | `com.google.android.material.textfield.TextInputEditText` |
| `bottom_navigation_view` | `com.google.android.material.bottomnavigation.BottomNavigationView` |
| `app_bar_layout` | `com.google.android.material.appbar.AppBarLayout` |
| `drawer_layout` | `androidx.drawerlayout.widget.DrawerLayout` |
| `coordinator_layout` | `androidx.coordinatorlayout.widget.CoordinatorLayout` |
| `navigation_view` | `com.google.android.material.navigation.NavigationView` |

### View 属性

| 属性 | 类型 | 适用范围 | 说明 |
|---|---|---|---|
| `id` | Integer | 所有 View | View ID |
| `enabled` | Boolean | 所有 View | 启用/禁用 |
| `visibility` | `:gone`/`:invisible`/Integer | 所有 View | 可见性 |
| `background_color` | 字符串(十六进制) / Integer | 所有 View | 背景颜色 |
| `padding` | Integer (dp) | 所有 View | 均匀内边距 |
| `gravity` | 符号 / Integer | 所有 View | 内容对齐 |
| `text` | String | TextView | 文本内容 |
| `text_size` | Float | TextView | 文字大小（SP） |
| `text_color` | 字符串(十六进制) / Integer | TextView | 文字颜色 |
| `hint` | String | TextView | 提示文字 |
| `orientation` | `:vertical`/`:horizontal` | LinearLayout | 布局方向 |

### 创建示例

```ruby
linear_layout(orientation: :vertical, padding: 16) {
  text_view(text: "你好", text_size: 20)
  button(text: "点击") {
    toast("点击了！")
  }
}

# 非 ViewGroup 的 widget（如 Button），block 自动成为点击回调
button(text: "提示") { toast("Hello!") }
```

### 事件方法

| 方法 | 说明 |
|---|---|
| `View.on_click { \|view_id\| ... }` | 设置点击处理 |
| `button(...) { ... }` | 快捷方式 — block 自动作为 on_click 处理 |
| `EditText.on_text_changed { \|text\| ... }` | 设置文本变化处理 |
| `View.on_checked_changed { \|is_checked\| ... }` | 设置勾选变化处理 |

### View 类方法

| 方法 | 说明 |
|---|---|
| `View.from_registry(id)` | 通过注册表 ID 创建 View 包装器 |
| `View.from_java(jobject)` | 通过 Java 对象创建 View 包装器 |

### View 实例方法

| 方法 | 说明 |
|---|---|
| `fade_in(duration = 300)` | 淡入动画 |
| `fade_out(duration = 300)` | 淡出动画 |
| `animate_translate(from_x, from_y, to_x, to_y, duration = 300)` | 位移动画 |
| `animate_scale(from_x, from_y, to_x, to_y, duration = 300)` | 缩放动画 |
| `slide_in_bottom(duration = 300)` | 从底部滑入 |
| `pulse(factor = 1.2, duration = 200)` | 脉冲缩放 |
| `clear_animation` | 清除当前动画 |
| `width` | 获取 View 宽度（像素） |
| `height` | 获取 View 高度（像素） |
| `visible?` | 检查是否可见 |
| `show` | 显示 View |
| `hide` | 隐藏 View（visibility = :gone） |
| `request_focus` | 请求焦点 |
| `perform_click` | 程序触发点击 |

```ruby
# 使用示例
@my_view.fade_in(500)
@my_view.animate_translate(0.0, 0.0, 100.0, 0.0, 300)
@my_view.pulse(1.3, 200)
@my_view.clear_animation

puts "尺寸: #{@my_view.width} x #{@my_view.height}"
@my_view.hide
```

---

## Helpers

### 顶层方法

| 方法 | 说明 |
|---|---|
| `toast(message, duration = :short)` | 显示 Toast。时长：`:short` 或 `:long` |
| `dialog(title, message, buttons = nil)` | 显示 AlertDialog |
| `snackbar(view_id, message, duration = :short)` | 通过 View 注册表 ID 显示 Snackbar |
| `popup_menu(view_id, items)` | 通过 View 注册表 ID 显示弹出菜单 |
| `start_activity(class_name:, package: nil)` | 启动另一个 Activity |
| `start_ruby_activity(script_path:)` | 启动另一个 Ruby Activity |
| `get_extra(key)` | 获取当前 Activity 的 Intent extra |
| `shared_preferences(name)` | 获取 SharedPreferences 封装 |
| `run_on_ui_thread { ... }` | 在 UI 线程执行 block |
| `package_name` | 获取应用包名 |
| `load_script(path)` | 从 assets 加载并执行 Ruby 脚本 |
| `load_script_source(path)` | 获取脚本源码，不执行 |
| `ruby_eval(code)` | 直接执行 Ruby 代码字符串 |

### 动画辅助方法

| 方法 | 说明 |
|---|---|
| `fade(view_id, from, to, duration = 300)` | 透明度动画 |
| `fade_in(view_id, duration = 300)` | 淡入 |
| `fade_out(view_id, duration = 300)` | 淡出 |
| `translate(view_id, from_x, from_y, to_x, to_y, duration = 300)` | 位移动画 |
| `scale(view_id, from_x, from_y, to_x, to_y, duration = 300)` | 缩放动画 |

### Mrboto::Helpers

| 方法 | 说明 |
|---|---|
| `Mrboto::Helpers.toast(message, duration)` | 同顶层 toast |
| `Mrboto::Helpers.start_activity(...)` | 同顶层 start_activity |
| `Mrboto::Helpers.get_extra(key)` | 同顶层 get_extra |
| `Mrboto::Helpers.shared_preferences(name)` | 同顶层 shared_preferences |
| `Mrboto::Helpers.package_name` | 获取应用包名 |
| `Mrboto::Helpers.run_on_ui_thread { ... }` | 同顶层 run_on_ui_thread |
| `Mrboto::Helpers.string_resource(res_id)` | 通过 ID 获取字符串资源 |

### Mrboto::SharedPreferences

```ruby
sp = shared_preferences("my_prefs")
sp.put_string("key", "value")
sp.get_string("key", "default")  # => "value"
sp.put_int("count", 42)
sp.get_int("count", 0)           # => nil（Stub）
```

| 方法 | 说明 |
|---|---|
| `get_string(key, default = nil)` | 获取字符串值 |
| `put_string(key, value)` | 设置字符串值，返回 `"ok"` |
| `get_int(key, default = 0)` | 获取整数值（Stub） |
| `put_int(key, value)` | 设置整数值（Stub，返回 `"ok"`） |
