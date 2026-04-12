# 架构

mrboto 使用三层架构：

```
┌─────────────────────────────────────────────────┐
│              Ruby 应用层                         │
│  activity.rb · widgets.rb · helpers.rb          │
│  用户定义的 Activity 子类、UI DSL                │
├─────────────────────────────────────────────────┤
│              Kotlin API 层                       │
│  MRuby.kt · MrbotoActivityBase.kt              │
│  ViewListeners.kt · JavaObjectWrapper.kt       │
├─────────────────────────────────────────────────┤
│              C JNI 桥接层                        │
│  native-lib.c · android-jni-bridge.c           │
│  mruby VM、JNI GlobalRef 注册表、桥接函数        │
└─────────────────────────────────────────────────┘
```

## C JNI 桥接（`android-jni-bridge.c`）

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
  4. 加载 Ruby 脚本
  5. 实例化 Ruby Activity 类
  6. 分发 on_create(bundle)
```

提供 `setViewClickListener()` 和 `setTextWatcher()` 桥接方法，供 Ruby 侧绑定事件。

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

### widgets.rb

Widget 构建器。15 种 Widget：`linear_layout`、`text_view`、`button`、`edit_text` 等。

- 非 ViewGroup 的 widget（Button 等），block 自动成为 `on_click` 回调
- 嵌套 DSL 通过 `@_view_parent_stack` 和 `@_view_children` 追踪

### helpers.rb

Android 便利函数：`toast`、`start_activity`、`shared_preferences` 等。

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
