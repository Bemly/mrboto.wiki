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
Mrboto._log(msg)                  # 输出到 Android logcat（标签：mrboto-bridge）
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

### Shell 命令

| 方法 | 说明 |
|---|---|
| `shell_exec(cmd, timeout: 10)` | 通过 `Runtime.exec()` 执行 Shell 命令。返回标准输出 String。超时返回 `"TIMEOUT"`。 |

```ruby
result = shell_exec("ls /data/local/tmp")
result = shell_exec("sleep 5", timeout: 2)  # => "TIMEOUT"
```

### 悬浮窗权限

悬浮窗（浮动窗口）权限需要在系统设置中手动授予。

| 方法 | 说明 |
|---|---|
| `check_overlay_permission` | 检查悬浮窗权限是否已授予 |
| `open_overlay_settings` | 打开系统设置页面授予悬浮窗权限 |

```ruby
# 检查权限
if Mrboto::Helpers.check_overlay_permission
  # 权限已授予，显示悬浮窗
  overlay_id = overlay_show(100, 100)
else
  # 打开设置页面授予权限
  Mrboto::Helpers.open_overlay_settings
end
```

### Intent

| 方法 | 说明 |
|---|---|
| `intent_view(url)` | 在默认浏览器中打开 URL |
| `intent_send(text, subject: "")` | 通过 Intent 选择器分享文本 |
| `intent_action(action, data: "", type: "")` | 通过 action 字符串发送 Intent |

```ruby
intent_view("https://example.com")
intent_send("你好世界", subject: "问候")
intent_action("android.intent.action.SETTINGS")
```

### 协程 / 定时器

| 方法 | 说明 |
|---|---|
| `run_async { ... }` | 在后台线程执行 block |
| `run_delayed(ms) { ... }` | 延迟指定毫秒后执行 block |
| `timer_start(interval_ms) { ... }` | 启动重复定时器，返回定时器 ID |
| `timer_stop(timer_id)` | 按 ID 停止定时器 |
| `timer_once(delay_ms) { ... }` | 延迟后执行一次 block |

```ruby
run_async { result = http_get("https://api.example.com") }
run_delayed(1000) { toast("延迟执行！") }
id = timer_start(5000) { toast("Tick") }
timer_stop(id)
```

### 文件编码与目录

| 方法 | 说明 |
|---|---|
| `file_read_encoding(name, encoding)` | 按指定编码读取文件（如 "UTF-8"、"GBK"） |
| `file_write_encoding(name, content, encoding)` | 按指定编码写入文件 |
| `file_list_dir(path = "")` | 列出目录文件，返回文件名数组 |
| `file_mkdir(path)` | 创建目录，返回 Boolean |
| `file_delete_dir(path)` | 删除目录，返回 Boolean |
| `file_exists_path(path)` | 检查路径是否存在，返回 Boolean |
| `file_is_dir(path)` | 检查是否为目录，返回 Boolean |

```ruby
file_write_encoding("data.txt", "你好", "UTF-8")
content = file_read_encoding("data.txt", "UTF-8")  # => "你好"
files = file_list_dir("/data/local/tmp")
file_mkdir("/data/local/tmp/new_dir")
```

### 无障碍服务

| 方法 | 说明 |
|---|---|
| `accessibility_enabled?` | 检查无障碍服务是否启用 |
| `accessibility_touch_exploration?` | 检查触摸探索模式是否激活 |
| `predictive_back_enabled?` | 检查可预见式返回手势是否可用（API 33+） |

### 截屏与录屏

| 方法 | 说明 |
|---|---|
| `request_screen_capture { ... }` | 请求截屏权限，授权后执行 block |
| `capture_screen(out_path)` | 截取屏幕并保存为 PNG |
| `start_record_screen(out_path)` | 开始录屏（H.264 MP4） |
| `stop_record_screen` | 停止当前录屏 |

```ruby
request_screen_capture {
  capture_screen("/data/local/tmp/screen.png")
}
```

### 手势（需要无障碍服务）

| 方法 | 说明 |
|---|---|
| `gesture_click(x, y)` | 模拟点击 (x, y) |
| `gesture_long_click(x, y)` | 模拟长按 (x, y) |
| `gesture_swipe(x1, y1, x2, y2, duration: 300)` | 模拟滑动手势 |
| `gesture_scroll(x1, y1, x2, y2, duration: 300)` | 模拟滚动（滑动的别名） |

### 悬浮窗

| 方法 | 说明 |
|---|---|
| `overlay_show(x, y, width: -2, height: -2, view_id: nil)` | 显示系统悬浮窗，返回悬浮窗 ID |
| `overlay_remove(overlay_id)` | 按 ID 移除悬浮窗 |
| `check_overlay_permission` | 检查悬浮窗权限是否已授予 |
| `open_overlay_settings` | 打开系统设置页面授予悬浮窗权限 |

需要 `SYSTEM_ALERT_WINDOW` 权限。

```ruby
# 简单悬浮窗（默认视图）
overlay_id = overlay_show(100, 100, width: 150, height: 80)

# 自定义悬浮窗（使用 Ruby 创建的视图）
overlay_view = linear_layout(
  orientation: :vertical,
  background_color: "80FF0000",
  padding: 8
) do
  text_view(text: "悬浮窗", text_size: 14, text_color: "FFFFFF")
end
overlay_id = overlay_show(100, 100, view_id: overlay_view._registry_id)

# 显示前检查权限
unless Mrboto::Helpers.check_overlay_permission
  Mrboto::Helpers.open_overlay_settings
end
```

### 找色

| 方法 | 说明 |
|---|---|
| `get_color_at(bitmap_path, x, y)` | 获取像素的十六进制颜色（如 `"#FF00AA"`） |
| `find_color(bitmap_path, color_hex, region: "")` | 精确查找所有匹配的颜色，返回 `{x, y}` JSON 数组 |
| `find_color_fuzzy(bitmap_path, color_hex, threshold: 32, region: "")` | 按通道容差模糊找色 |

```ruby
color = get_color_at("/data/local/tmp/img.png", 100, 200)  # => "#FF00AA"
matches = find_color("/data/local/tmp/img.png", "#FF0000")
```

### 图片处理

| 方法 | 说明 |
|---|---|
| `image_crop(path, x, y, w, h, out_path)` | 裁剪图片区域 |
| `image_scale(path, new_w, new_h, out_path)` | 缩放图片 |
| `image_rotate(path, degrees, out_path)` | 旋转图片 |
| `image_to_base64(path, format: "png")` | 将图片编码为 Base64 字符串 |
| `image_from_base64(base64, out_path)` | 将 Base64 解码为图片文件 |
| `image_pixel_color(path, x, y)` | 获取带透明度的像素颜色 |
| `image_width(path)` | 获取图片宽度（不解码全图） |
| `image_height(path)` | 获取图片高度（不解码全图） |

### 事件监听

| 方法 | 说明 |
|---|---|
| `observe_battery { \|level, status\| ... }` | 监听电池电量变化 |
| `observe_network { \|connected\| ... }` | 监听网络连接变化 |
| `network_connected?` | 检查网络是否已连接 |

### 设备控制

| 方法 | 说明 |
|---|---|
| `set_volume(stream_type, level, show_ui: false)` | 设置指定音频流的音量 |
| `get_volume(stream_type)` | 获取当前音量等级 |
| `set_brightness(level)` | 设置屏幕亮度（0-255） |
| `get_brightness` | 获取系统亮度（0-255） |
| `vibrate(duration: 200)` | 震动指定时长（毫秒） |
| `vibrate_pattern(pattern, repeat: -1)` | 按模式震动（JSON 数组，单位毫秒） |

音频流类型：`0`=通话，`1`=系统，`2`=铃声，`3`=媒体，`4`=闹钟。

### 传感器

| 方法 | 说明 |
|---|---|
| `start_gyroscope { \|x, y, z\| ... }` | 启动陀螺仪，返回传感器 ID |
| `stop_gyroscope(sensor_id)` | 停止陀螺仪 |
| `start_accelerometer { \|x, y, z\| ... }` | 启动加速度计，返回传感器 ID |
| `stop_accelerometer(sensor_id)` | 停止加速度计 |
| `start_proximity { \|distance\| ... }` | 启动距离传感器，返回传感器 ID |
| `stop_proximity(sensor_id)` | 停止距离传感器 |

```ruby
id = start_gyroscope { |x, y, z| toast("陀螺仪: #{x},#{y},#{z}") }
# 稍后...
stop_gyroscope(id)
```

### 摄像头

| 方法 | 说明 |
|---|---|
| `camera_available?` | 检查设备是否有摄像头 |
| `camera_info` | 获取摄像头信息 JSON（id、朝向、闪光灯） |
| `camera_take_photo { \|path\| ... }` | 启动相机拍照，回调接收文件路径 |
| `camera_record_video { \|uri\| ... }` | 启动相机录像，回调接收 URI |

### 界面信息

| 方法 | 说明 |
|---|---|
| `current_activity_name` | 获取当前顶层 Activity 的类名 |
| `current_layout_info` | 获取当前窗口布局信息 JSON（宽、高、类名、子 View 数） |
| `top_activity_package` | 获取顶层 Activity 的包名 |

### 多线程与原子操作

| 方法 | 说明 |
|---|---|
| `thread_start { ... }` | 启动新线程，返回线程 ID |
| `thread_join(thread_id)` | 等待线程完成（5 秒超时） |
| `atomic_get(counter_id)` | 获取原子计数器值 |
| `atomic_set(counter_id, value)` | 设置原子计数器值 |
| `atomic_increment(counter_id)` | 原子递增计数器，返回新值 |

```ruby
atomic_set(1, 0)
tid = thread_start { 10.times { atomic_increment(1) } }
thread_join(tid)
atomic_get(1)  # => 10
```

### HTTP 扩展

| 方法 | 说明 |
|---|---|
| `http_get_ex(url, headers: nil)` | HTTP GET（带 JSON Header 字符串） |
| `http_post_ex(url, body, headers: nil)` | HTTP POST（带 JSON Header 字符串） |
| `http_upload(url, file_path, field_name: "file")` | 多文件上传 |

```ruby
response = http_get_ex("https://api.example.com", headers: '{"Authorization":"Bearer xxx"}')
response = http_post_ex("https://api.example.com", '{"key":"value"}',
                        headers: '{"Content-Type":"application/json"}')
```

### OCR（预留）

| 方法 | 说明 |
|---|---|
| `ocr_recognize(image_path)` | OCR 文字识别（预留，返回空字符串） |
| `ocr_recognize_from_path(image_path)` | `ocr_recognize` 的别名 |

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
| `Mrboto::Helpers.shell_exec(cmd, timeout: 10)` | 执行 Shell 命令 |
| `Mrboto::Helpers.intent_view(url)` | 在浏览器中打开 URL |
| `Mrboto::Helpers.intent_send(text, subject: "")` | 通过 Intent 分享文本 |
| `Mrboto::Helpers.intent_action(action, data: "", type: "")` | 通过 action 发送 Intent |
| `Mrboto::Helpers.run_async { ... }` | 在后台线程执行 block |
| `Mrboto::Helpers.run_delayed(ms) { ... }` | 延迟执行 block |
| `Mrboto::Helpers.timer_start(interval_ms) { ... }` | 启动重复定时器 |
| `Mrboto::Helpers.timer_stop(id)` | 停止定时器 |
| `Mrboto::Helpers.timer_once(delay_ms) { ... }` | 一次性定时器 |
| `Mrboto::Helpers.file_read_encoding(name, enc)` | 按编码读取文件 |
| `Mrboto::Helpers.file_write_encoding(name, content, enc)` | 按编码写入文件 |
| `Mrboto::Helpers.file_list_dir(path)` | 列出目录 |
| `Mrboto::Helpers.file_mkdir(path)` | 创建目录 |
| `Mrboto::Helpers.file_delete_dir(path)` | 删除目录 |
| `Mrboto::Helpers.file_exists_path(path)` | 检查路径是否存在 |
| `Mrboto::Helpers.file_is_dir(path)` | 检查是否为目录 |
| `Mrboto::Helpers.accessibility_enabled?` | 无障碍服务是否启用 |
| `Mrboto::Helpers.accessibility_touch_exploration?` | 触摸探索是否启用 |
| `Mrboto::Helpers.predictive_back_enabled?` | 可预见式返回是否可用 |
| `Mrboto::Helpers.get_color_at(path, x, y)` | 获取像素颜色 |
| `Mrboto::Helpers.find_color(path, hex, region: "")` | 精确找色 |
| `Mrboto::Helpers.find_color_fuzzy(path, hex, threshold: 32)` | 模糊找色 |
| `Mrboto::Helpers.image_crop(path, x, y, w, h, out)` | 裁剪图片 |
| `Mrboto::Helpers.image_scale(path, w, h, out)` | 缩放图片 |
| `Mrboto::Helpers.image_rotate(path, deg, out)` | 旋转图片 |
| `Mrboto::Helpers.image_to_base64(path, format: "png")` | 图片转 Base64 |
| `Mrboto::Helpers.image_from_base64(b64, out)` | Base64 转图片 |
| `Mrboto::Helpers.image_pixel_color(path, x, y)` | 获取带透明度的像素颜色 |
| `Mrboto::Helpers.image_width(path)` | 获取图片宽度 |
| `Mrboto::Helpers.image_height(path)` | 获取图片高度 |
| `Mrboto::Helpers.observe_battery { ... }` | 监听电池变化 |
| `Mrboto::Helpers.observe_network { ... }` | 监听网络变化 |
| `Mrboto::Helpers.network_connected?` | 检查网络是否连接 |
| `Mrboto::Helpers.set_volume(type, level)` | 设置音量 |
| `Mrboto::Helpers.get_volume(type)` | 获取音量 |
| `Mrboto::Helpers.set_brightness(level)` | 设置屏幕亮度 |
| `Mrboto::Helpers.get_brightness` | 获取屏幕亮度 |
| `Mrboto::Helpers.vibrate(duration: 200)` | 震动设备 |
| `Mrboto::Helpers.vibrate_pattern(pattern, repeat: -1)` | 按模式震动 |
| `Mrboto::Helpers.start_gyroscope { ... }` | 启动陀螺仪 |
| `Mrboto::Helpers.stop_gyroscope(id)` | 停止陀螺仪 |
| `Mrboto::Helpers.start_accelerometer { ... }` | 启动加速度计 |
| `Mrboto::Helpers.stop_accelerometer(id)` | 停止加速度计 |
| `Mrboto::Helpers.start_proximity { ... }` | 启动距离传感器 |
| `Mrboto::Helpers.stop_proximity(id)` | 停止距离传感器 |
| `Mrboto::Helpers.camera_available?` | 摄像头是否可用 |
| `Mrboto::Helpers.camera_info` | 摄像头信息 JSON |
| `Mrboto::Helpers.camera_take_photo { ... }` | 拍照 |
| `Mrboto::Helpers.camera_record_video { ... }` | 录像 |
| `Mrboto::Helpers.current_activity_name` | 当前 Activity 名称 |
| `Mrboto::Helpers.current_layout_info` | 布局信息 JSON |
| `Mrboto::Helpers.top_activity_package` | 顶层 Activity 包名 |
| `Mrboto::Helpers.thread_start { ... }` | 启动线程 |
| `Mrboto::Helpers.thread_join(id)` | 等待线程完成 |
| `Mrboto::Helpers.atomic_get(id)` | 获取原子计数器 |
| `Mrboto::Helpers.atomic_set(id, value)` | 设置原子计数器 |
| `Mrboto::Helpers.atomic_increment(id)` | 递增计数器 |
| `Mrboto::Helpers.http_get_ex(url, headers: nil)` | HTTP GET（带 Header） |
| `Mrboto::Helpers.http_post_ex(url, body, headers: nil)` | HTTP POST（带 Header） |
| `Mrboto::Helpers.http_upload(url, path, field_name: "file")` | 上传文件 |
| `Mrboto::Helpers.ocr_recognize(path)` | OCR 文字识别 |
| `Mrboto::Helpers.gesture_click(x, y)` | 模拟点击 |
| `Mrboto::Helpers.gesture_swipe(x1, y1, x2, y2)` | 模拟滑动 |
| `Mrboto::Helpers.overlay_show(x, y, width: -2, height: -2, view_id: nil)` | 显示悬浮窗（可自定义视图） |
| `Mrboto::Helpers.overlay_remove(id)` | 移除悬浮窗 |
| `Mrboto::Helpers.check_overlay_permission` | 检查悬浮窗权限 |
| `Mrboto::Helpers.open_overlay_settings` | 打开悬浮窗设置页面 |
| `Mrboto::Helpers.request_screen_capture { ... }` | 请求截屏权限 |
| `Mrboto::Helpers.capture_screen(out_path)` | 截取屏幕 |
| `Mrboto::Helpers.version` | 获取 mrboto 版本 |
| `Mrboto::Helpers.gc` | 强制垃圾回收 |
| `Mrboto::Helpers.clear_registry` | 清理 JNI 注册表 |
| `Mrboto::Helpers.start_record_screen(out_path)` | 开始录屏 |
| `Mrboto::Helpers.stop_record_screen` | 停止录屏 |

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
