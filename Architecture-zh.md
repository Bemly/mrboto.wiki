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
| `_set_on_click(view_id, callback_id)` | 设置 View 点击监听 |
| `_set_text_watcher(view_id, callback_id)` | 设置 EditText 文本监听（Stub） |
| `_run_on_ui_thread(act_id, callback_id)` | 在 UI 线程执行回调 |
| `_string_res(act_id, res_id)` | 获取字符串资源 |

**JNI GlobalRef 注册表：** 4096 个槽位存储 `jobject` GlobalRef。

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

`Mrboto::Activity` 类，含生命周期钩子。

### widgets.rb

Widget 构建器。15 种 Widget：`linear_layout`、`text_view`、`button`、`edit_text` 等。

### helpers.rb

Android 便利函数：`toast`、`start_activity`、`shared_preferences` 等。

## 事件流

### 点击事件

```
Ruby: button { toast("Hi") }
  → Widgets.create_view 注册回调 ID
  → View.on_click 设置 MrbotoClickListener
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
