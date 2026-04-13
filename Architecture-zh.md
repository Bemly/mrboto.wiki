# 架构

mrboto 使用三层架构：

```
┌─────────────────────────────────────────────────┐
│              Ruby 应用层                         │
│  activity.rb · widgets.rb · helpers.rb          │
│  用户定义的 Activity 子类、UI DSL                │
│  44 种控件 + Dialog/Snackbar/PopupMenu/动画      │
├─────────────────────────────────────────────────┤
│              Kotlin API 层                       │
│  MRuby.kt · MrbotoActivityBase.kt              │
│  RubyActivity.kt · ViewListeners.kt            │
├─────────────────────────────────────────────────┤
│              C JNI 桥接层                        │
│  native-lib.c · jni-registry.c/h               │
│  jni-helpers.c/h · jni-ui.c/h · jni-bindings.c │
│  mruby VM、JNI GlobalRef 注册表、桥接函数        │
└─────────────────────────────────────────────────┘
```

## 零 Kotlin 应用架构

应用**不需要任何 Kotlin 代码**——只需 `AndroidManifest.xml` + Ruby 脚本：

```xml
<activity android:name="moe.bemly.mrboto.RubyActivity">
    <meta-data android:name="mrboto_script" android:value="main_activity.rb" />
</activity>
```

`RubyActivity` 是 mrboto 库中的通用 Activity 类，按以下顺序解析脚本：
1. Intent extra `mrboto_script_path`（来自 `startRubyActivity`）
2. Manifest meta-data `mrboto_script`

Ruby Activity 之间使用 `start_ruby_activity(script_path: "other.rb")` 导航。

## C JNI 桥接（模块化 C 文件）

### 原生方法

| 方法 | 用途 |
|---|---|
| `_toast(ctx_id, msg, duration)` | 显示 Android Toast |
| `_start_activity(ctx_id, cls_name)` | 启动另一个 Activity |
| `_get_extra(act_id, key)` | 读取 Intent extra |
| `_sp_get_string` / `_sp_put_string` | SharedPreferences 读写字符串 |
| `_sp_get_int` / `_sp_put_int` | SharedPreferences 读写整数（Stub） |
| `_app_context` | 获取 Application 上下文 |
| `_dp_to_px(value)` | 使用真实屏幕密度转换 dp 到像素 |
| `_create_view(ctx_id, class_name, attrs)` | 实例化 Android View |
| `_set_content_view(act_id, view_id)` | 调用 Activity.setContentView |
| `_set_on_click(view_id, callback_id)` | 在 View tag 上存储回调 ID |
| `_set_text_watcher(view_id, callback_id)` | Stub |
| `_java_object_for(id)` | 返回 registry ID 对应的 JavaObject |
| `_call_java_method(id, name, *args)` | 通过反射调用 Java 方法 |
| `_run_on_ui_thread(act_id, callback_id)` | 在 UI 线程执行回调 |
| `_register_object(obj)` | 从 JavaObject 提取注册表 ID |
| `_string_res(act_id, res_id)` | 获取字符串资源 |
| `_package_name` | 获取应用包名 |

**C 辅助桥接**（`jni-ui.c/h`）：

| 方法 | 用途 |
|---|---|
| `_show_dialog(ctx_id, title, message, buttons_json)` | AlertDialog.Builder |
| `_show_snackbar(ctx_id, view_id, message, duration)` | Snackbar.make + show |
| `_show_popup_menu(ctx_id, view_id, items_json)` | PopupMenu（测试中不调用 show()） |
| `_animate_fade/_animate_translate/_animate_scale` | View 动画 |

**JNI GlobalRef 注册表：** 4096 个槽位存储 `jobject` GlobalRef。

### `_call_java_method` — Java 反射

Ruby 调用 Java 方法的核心机制。使用 `Class.getMethod()` + `Method.invoke()` 替代 JNI 签名。

| mruby 类型 | param_type Class | java_arg 类型 |
|---|---|---|
| Integer | `Integer.TYPE` (`int.class`) | `java.lang.Integer` |
| Float | `Float.TYPE` (`float.class`) | `java.lang.Float` |
| Boolean | `Boolean.TYPE` (`boolean.class`) | `java.lang.Boolean` |
| String | `CharSequence.class` | `java.lang.String` |
| JavaObject (Data) | `View.class` | 真实 JNI GlobalRef |
| nil | `Object.class` | NULL |

原始类型匹配至关重要 — `Class.getMethod` 需要精确的参数类型匹配。`int.class` ≠ `Integer.class`。

## Kotlin API 层

### MRuby

管理 mruby VM 实例，实现 `AutoCloseable`。

```kotlin
val mruby = MRuby()
mruby.registerAndroidClasses()
mruby.eval("1 + 2")          // => "3"
mruby.loadScript("x = 42")   // => "ok"
mruby.close()
```

### MrbotoApplication

在应用启动时引导**全局** MRuby 运行时。

### MrbotoActivityBase

Ruby 驱动的 Activity 基类。生命周期流程：

```
onCreate:
  1. 获取/创建全局 MRuby
  2. 将 Activity 包装为 JavaObject
  3. 设置 Mrboto.current_activity_id
  4. 加载 Ruby 脚本（Intent extra > getScriptPath() > manifest meta-data）
  5. 实例化 Ruby Activity 类
  6. 分发 on_create(bundle)
```

关键方法：
- `setViewClickListener()` / `setTextWatcher()` — Ruby 侧事件绑定桥接
- `showErrorPage(title, message)` — 脚本加载失败时显示红色错误页面
- `startRubyActivity(scriptPath)` — 动态 Ruby Activity 导航
- `showDialog()` / `showSnackbar()` / `showPopupMenu()` — Kotlin 侧 UI 辅助方法
- `animateFade()` / `animateTranslate()` / `animateScale()` — 动画方法

### RubyActivity

通用 Activity 子类，加载任意 Ruby 脚本。应用在 manifest 中声明即可：
```xml
<activity android:name="moe.bemly.mrboto.RubyActivity">
    <meta-data android:name="mrboto_script" android:value="main_activity.rb" />
</activity>
```

脚本解析顺序：Intent extra `mrboto_script_path` → `getScriptPath()` 覆写 → manifest meta-data `mrboto_script`。

### ViewListeners

| 监听器 | 事件 | 回调签名 |
|---|---|---|
| `MrbotoClickListener` | View 点击 | `dispatch_callback(id, view_id)` |
| `MrbotoTextWatcher` | 文本变化 | `dispatch_text_changed(id, text)` |
| `MrbotoCheckChangeListener` | 勾选变化 | `dispatch_checked(id, is_checked)` |

## Ruby DSL 层

### core.rb

定义 `Mrboto` 模块、回调注册表、`JavaObject` 基类。

### layout.rb

布局常量和 `dp()` 转换。

### activity.rb

`Mrboto::Activity` 类，含生命周期钩子和 Kotlin 桥接方法。

- 生命周期：`on_create`、`on_start`、`on_resume`、`on_pause`、`on_stop`、`on_destroy`
- 属性：`content_view`、`title`、`bundle`
- 方法：`set_content_view`、`find_view_by_id`
- 桥接：`setViewClickListener`、`setTextWatcher`
- **实例方法**：`show_dialog`、`show_snackbar`、`show_popup_menu`

### widgets.rb

44 种 Widget 构建器和 View 包装器。

- 顶层 DSL：`linear_layout { }`、`button { }`、`text_view { }` 等
- 非 ViewGroup 的 widget（Button 等），block 自动成为 `on_click` 回调
- **View 实例方法**：`fade_in`、`fade_out`、`animate_translate`、`animate_scale`、`slide_in_bottom`、`pulse`、`clear_animation`、`width`、`height`、`visible?`、`show`、`hide`、`request_focus`、`perform_click`
- 嵌套 DSL 通过 `@_view_parent_stack` 和 `@_view_children` 追踪

### helpers.rb

Android 便利函数。

- `toast("消息")`、`dialog("标题", "内容", ["确定"])`、`snackbar(view_id, "消息")`
- `popup_menu(view_id, ["选项1", "选项2"])`
- `start_activity(class_name:)`、`start_ruby_activity(script_path:)`
- `get_extra("key")`、`shared_preferences("name")`
- `run_on_ui_thread { ... }`、`package_name`、`string_resource(res_id)`
- 动画：`fade`、`fade_in`、`fade_out`、`translate`、`scale`

## 事件流

### 点击事件

```
Ruby: button { toast("Hi") }
  → Widgets.create_view 注册回调 ID
  → Activity.setViewClickListener(view_id, callback_id)
  → MrbotoClickListener 附加到 Android View
  → 用户点击
  → MrbotoClickListener.onClick → mruby.eval
  → 执行 block
```

### 生命周期事件

```
Android: Activity.onResume()
  → MrbotoActivityBase.onResume()
  → mruby.dispatchLifecycle
  → mruby eval: Mrboto.current_activity.on_resume(bundle)
```

### View 创建

```
Ruby: linear_layout { } → Widgets.create_view() → C mrboto_create_view() →
  JNI FindClass + NewObject(Context) → 注册表 ID → View.from_registry(id)
```
