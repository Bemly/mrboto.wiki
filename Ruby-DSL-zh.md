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
Mrboto._sp_get_int(ctx_id, name, key, default_val)
Mrboto._sp_put_int(ctx_id, name, key, value)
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

### 可用 Widget（45种）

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
| `view_pager_2` | `androidx.viewpager2.widget.ViewPager2` |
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

---

## Helpers

### 顶层方法

| 方法 | 说明 |
|---|---|
| `toast(message, duration = :short)` | 显示 Toast。时长：`:short` 或 `:long` |
| `dialog(title, message, buttons = nil)` | 显示 AlertDialog |
| `snackbar(view_id, message, duration = :short)` | 通过 View 注册表 ID 显示 Snackbar |
| `popup_menu(view_id, items)` | 通过 View 注册表 ID 显示弹出菜单 |
| `start_activity(class_name:, package: nil, extras: nil)` | 启动另一个 Activity，可选传入 extras 哈希 |
| `start_ruby_activity(script_path:)` | 启动另一个 Ruby Activity |
| `get_extra(key)` | 获取当前 Activity 的 String Intent extra |
| `get_extra_int(key)` | 获取 Integer Intent extra（缺失返回 0） |
| `get_extra_bool(key)` | 获取 Boolean Intent extra（缺失返回 false） |
| `get_extra_float(key)` | 获取 Float Intent extra（缺失返回 0.0） |
| `get_all_extras` | 获取所有 Intent extras，返回 Hash |
| `shared_preferences(name)` | 获取 SharedPreferences 封装 |
| `run_on_ui_thread { ... }` | 在 UI 线程执行 block |
| `package_name` | 获取应用包名 |
| `string_resource(res_id)` | 通过 ID 获取字符串资源 |
| `load_script(path)` | 从 assets 加载并执行 Ruby 脚本 |
| `load_script_source(path)` | 获取脚本源码，不执行 |
| `ruby_eval(code)` | 直接执行 Ruby 代码字符串 |

### 剪贴板（内存）

| 方法 | 说明 |
|---|---|
| `clipboard_copy(text)` | 复制文本到内存剪贴板 |
| `clipboard_paste` | 从内存剪贴板粘贴文本 |
| `clipboard_has_text?` | 检查内存剪贴板是否有内容 |

```ruby
clipboard_copy("你好")
clipboard_paste        # => "你好"
clipboard_has_text?    # => true
```

### 权限

| 方法 | 说明 |
|---|---|
| `permission_granted?(permission)` | 检查权限是否已授予（返回 Boolean） |
| `request_permission(permission)` | 检查单个权限（返回 Boolean） |
| `request_permissions(array)` | 检查多个权限（返回 Hash {权限 => 是否授予}） |

```ruby
if permission_granted?(Mrboto::Helpers::PERMISSION_CAMERA)
  # 相机可用
end

result = request_permissions([
  Mrboto::Helpers::PERMISSION_CAMERA,
  Mrboto::Helpers::PERMISSION_RECORD_AUDIO
])
# result => { "android.permission.CAMERA" => true, ... }
```

#### 权限常量

| 常量 | 值 |
|---|---|
| `PERMISSION_CAMERA` | `android.permission.CAMERA` |
| `PERMISSION_INTERNET` | `android.permission.INTERNET` |
| `PERMISSION_RECORD_AUDIO` | `android.permission.RECORD_AUDIO` |
| `PERMISSION_ACCESS_FINE_LOCATION` | `android.permission.ACCESS_FINE_LOCATION` |
| `PERMISSION_ACCESS_COARSE_LOCATION` | `android.permission.ACCESS_COARSE_LOCATION` |
| `PERMISSION_READ_EXTERNAL_STORAGE` | `android.permission.READ_EXTERNAL_STORAGE` |
| `PERMISSION_WRITE_EXTERNAL_STORAGE` | `android.permission.WRITE_EXTERNAL_STORAGE` |
| `PERMISSION_POST_NOTIFICATIONS` | `android.permission.POST_NOTIFICATIONS` |
| `PERMISSION_READ_CONTACTS` | `android.permission.READ_CONTACTS` |
| `PERMISSION_WRITE_CONTACTS` | `android.permission.WRITE_CONTACTS` |
| `PERMISSION_CALL_PHONE` | `android.permission.CALL_PHONE` |
| `PERMISSION_READ_PHONE_STATE` | `android.permission.READ_PHONE_STATE` |
| `PERMISSION_SEND_SMS` | `android.permission.SEND_SMS` |
| `PERMISSION_RECEIVE_SMS` | `android.permission.RECEIVE_SMS` |
| `PERMISSION_READ_SMS` | `android.permission.READ_SMS` |
| `PERMISSION_BODY_SENSORS` | `android.permission.BODY_SENSORS` |
| `PERMISSION_ACTIVITY_RECOGNITION` | `android.permission.ACTIVITY_RECOGNITION` |

### 通知

| 方法 | 说明 |
|---|---|
| `notify(id, title, message, channel: "default")` | 显示简单通知 |
| `notify_big(id, title, big_text, channel: "default")` | 显示大文本通知 |
| `notify_progress(id, title, message, progress, max, channel: "default")` | 显示进度通知 |
| `notify_cancel(id)` | 按 ID 取消通知 |

```ruby
notify(1, "下载", "文件正在下载...")
notify_progress(1, "下载", "下载中...", 50, 100)
notify_cancel(1)
```

### 网络

| 方法 | 说明 |
|---|---|
| `http_get(url, headers: nil)` | HTTP GET 请求，返回响应体 String |
| `http_post(url, body, headers: nil)` | HTTP POST 请求，返回响应体 String |
| `http_download(url, filepath)` | 下载文件到本地路径，返回 Boolean |

```ruby
# 简单 GET
response = http_get("https://api.example.com/data")

# 带 Header 的 GET
response = http_get("https://api.example.com/data", headers: { "Authorization" => "Bearer xxx" })

# POST
response = http_post("https://api.example.com/submit", '{"key":"value"}',
                     headers: { "Content-Type" => "application/json" })

# 下载
ok = http_download("https://example.com/file.zip", "/data/file.zip")
```

### 文件操作

#### 内部存储

| 方法 | 说明 |
|---|---|
| `FileOps.write(name, content)` | 写入内部文件，返回 Boolean |
| `FileOps.read(name)` | 读取内部文件，返回 String |
| `FileOps.exists?(name)` | 检查内部文件是否存在，返回 Boolean |
| `FileOps.delete(name)` | 删除内部文件，返回 Boolean |
| `FileOps.list(dir = "")` | 列出内部目录文件，返回 Array |
| `FileOps.size(name)` | 获取文件大小（字节），返回 Integer |

#### 外部存储

| 方法 | 说明 |
|---|---|
| `FileOps.external_write(name, content)` | 写入外部文件，返回 Boolean |
| `FileOps.external_read(name)` | 读取外部文件，返回 String |

#### 缓存

| 方法 | 说明 |
|---|---|
| `FileOps.cache_write(name, content)` | 写入缓存文件，返回 Boolean |
| `FileOps.cache_read(name)` | 读取缓存文件，返回 String |

```ruby
include Mrboto::Helpers

FileOps.write("data.txt", "你好世界")
FileOps.read("data.txt")       # => "你好世界"
FileOps.exists?("data.txt")    # => true
FileOps.size("data.txt")       # => 12
FileOps.list                   # => ["data.txt"]
FileOps.delete("data.txt")

FileOps.cache_write("tmp.dat", "缓存数据")
FileOps.cache_read("tmp.dat")  # => "缓存数据"
```

### SQLite

```ruby
db = sqlite_open("my_database")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")

db.insert("users", { "name" => "Alice", "age" => 30 })
db.insert("users", { "name" => "Bob", "age" => 25 })

rows = db.query("SELECT * FROM users WHERE age > ?", [20])
rows.each { |row| puts row["name"] }

db.update("users", { "age" => 31 }, "name = 'Alice'")
db.delete("users", "age < 25")

db.close
```

#### SQLiteDB 实例方法

| 方法 | 说明 |
|---|---|
| `execute(sql)` | 执行 DDL/DML 语句，返回 Boolean |
| `insert(table, values_hash)` | 插入行，返回最后插入 ID（Integer） |
| `query(sql)` | 执行 SELECT，返回 Hash 数组 |
| `raw_query(sql)` | 同 query |
| `update(table, values_hash, where_clause)` | 更新行，返回影响行数 |
| `delete(table, where_clause)` | 删除行，返回删除行数 |
| `close` | 关闭数据库 |

### 动画辅助方法

| 方法 | 说明 |
|---|---|
| `fade(view_id, from, to, duration = 300)` | 透明度动画 |
| `fade_in(view_id, duration = 300)` | 淡入 |
| `fade_out(view_id, duration = 300)` | 淡出 |
| `translate(view_id, from_x, from_y, to_x, to_y, duration = 300)` | 位移动画 |
| `scale(view_id, from_x, from_y, to_x, to_y, duration = 300)` | 缩放动画 |
| `slide_in_bottom(view_id, duration = 300)` | 从底部滑入 |
| `pulse(view_id, factor = 1.2, duration = 200)` | 脉冲缩放 |

### Mrboto::Helpers（模块方法）

所有顶层方法同样可通过模块方法访问：

| 方法 | 说明 |
|---|---|
| `Mrboto::Helpers.toast(message, duration)` | 显示 Toast |
| `Mrboto::Helpers.start_activity(...)` | 启动 Activity |
| `Mrboto::Helpers.get_extra(key)` | 获取 Intent extra |
| `Mrboto::Helpers.get_extra_int(key)` | 获取 Int Intent extra |
| `Mrboto::Helpers.get_extra_bool(key)` | 获取 Bool Intent extra |
| `Mrboto::Helpers.get_extra_float(key)` | 获取 Float Intent extra |
| `Mrboto::Helpers.get_all_extras` | 获取所有 extras 为 Hash |
| `Mrboto::Helpers.shared_preferences(name)` | 获取 SharedPreferences |
| `Mrboto::Helpers.package_name` | 获取包名 |
| `Mrboto::Helpers.run_on_ui_thread { ... }` | 在 UI 线程执行 |
| `Mrboto::Helpers.string_resource(res_id)` | 获取字符串资源 |
| `Mrboto::Helpers.clipboard_copy(text)` | 复制到剪贴板 |
| `Mrboto::Helpers.clipboard_paste` | 从剪贴板粘贴 |
| `Mrboto::Helpers.clipboard_has_text?` | 检查剪贴板 |
| `Mrboto::Helpers.permission_granted?(perm)` | 检查权限 |
| `Mrboto::Helpers.request_permission(perm)` | 检查单个权限 |
| `Mrboto::Helpers.request_permissions(array)` | 检查多个权限 |
| `Mrboto::Helpers.notify(...)` | 显示通知 |
| `Mrboto::Helpers.notify_cancel(id)` | 取消通知 |
| `Mrboto::Helpers.sqlite_open(name)` | 打开 SQLite 数据库 |
| `Mrboto::Helpers.http_get(url)` | HTTP GET |
| `Mrboto::Helpers.http_post(url, body)` | HTTP POST |
| `Mrboto::Helpers.http_download(url, path)` | 下载文件 |

### Mrboto::SharedPreferences

```ruby
sp = shared_preferences("my_prefs")
sp.put_string("key", "value")
sp.get_string("key", "default")  # => "value"
sp.put_int("count", 42)
sp.get_int("count", 0)           # => 42
```

| 方法 | 说明 |
|---|---|
| `get_string(key, default = nil)` | 获取字符串值 |
| `put_string(key, value)` | 设置字符串值，返回 `"ok"` |
| `get_int(key, default = 0)` | 获取整数值 |
| `put_int(key, value)` | 设置整数值，返回 `"ok"` |
