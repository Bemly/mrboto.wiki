# Kotlin API

## MRuby

**包名：** `moe.bemly.mrboto`

mruby VM 的核心封装，实现 `AutoCloseable`。

### 构造方法

| 方法 | 说明 |
|---|---|
| `MRuby()` | 打开新的 mruby VM。失败时抛出 `IllegalStateException`。 |

### 核心方法

| 方法 | 返回 | 说明 |
|---|---|---|
| `eval(code: String)` | `String` | 执行 Ruby 源代码。返回序列化结果或错误消息。 |
| `evalBytecode(bytecode: ByteArray)` | `String` | 执行预编译 .mrb 字节码。 |
| `loadScript(script: String)` | `String` | 加载执行 Ruby 脚本。成功返回 `"ok"`。 |
| `loadAssetScript(assets, path)` | `String` | 从 Android assets 加载 Ruby 脚本。 |
| `version()` | `String` | mruby 版本号（如 "4.0.0"）。 |
| `gc()` | `Unit` | 执行一次完整的垃圾回收。 |

### 生命周期

| 方法 | 返回 | 说明 |
|---|---|---|
| `isOpen` | `Boolean` | VM 是否处于打开状态。 |
| `close()` | `Unit` | 关闭并释放 mruby VM。 |
| `registerAndroidClasses()` | `Unit` | 注册 `Mrboto` 模块、`JavaObject`、原生方法绑定。必须在加载 Ruby 脚本前调用。 |

### Java 对象注册表

| 方法 | 返回 | 说明 |
|---|---|---|
| `registerJavaObject(obj: Any)` | `Int` | 将 Java 对象存入 JNI GlobalRef 注册表。返回 ID（1-4095）。 |
| `lookupJavaObject<T>(id: Int)` | `T?` | 通过 ID 取回 Java 对象。无效 ID 返回 `null`。 |

### View 集成

| 方法 | 说明 |
|---|---|
| `setOnClick(viewId, callbackId)` | 为 View 附加点击监听器。 |
| `setContentView(activityId, viewId)` | 通过 JNI 调用 `Activity.setContentView(view)`。 |

### 分发

| 方法 | 返回 | 说明 |
|---|---|---|
| `dispatchLifecycle(id, name, argsId)` | `String` | 分发生命周期回调到 Ruby Activity。成功返回 `"ok"`。 |

---

## MrbotoApplication

**包名：** `moe.bemly.mrboto`

在应用启动时引导**全局** MRuby 运行时。

### 配置

添加到 `AndroidManifest.xml`：

```xml
<application android:name="moe.bemly.mrboto.MrbotoApplication" ...>
```

### 行为

1. 创建 `MRuby()` 实例
2. 调用 `registerAndroidClasses()`
3. 加载 `assets/mrboto/` 下全部 5 个核心 Ruby 脚本

---

## MrbotoActivityBase

**包名：** `moe.bemly.mrboto`

Ruby 驱动的 Activity 基类。

### 抽象方法

| 方法 | 说明 |
|---|---|
| `getScriptPath(): String` | 返回 Ruby 脚本路径（如 `"main_activity.rb"`）。 |

### 生命周期代理

| Android 回调 | 调用的 Ruby 方法 |
|---|---|
| `onCreate` | `Mrboto.current_activity.on_create(bundle)` |
| `onStart` | `Mrboto.current_activity.on_start` |
| `onResume` | `Mrboto.current_activity.on_resume` |
| `onPause` | `Mrboto.current_activity.on_pause` |
| `onStop` | `Mrboto.current_activity.on_stop` |
| `onDestroy` | `Mrboto.current_activity.on_destroy` |

### 内部方法

| 方法 | 说明 |
|---|---|
| `setViewClickListener(viewId, callbackId)` | 为 View 附加 `MrbotoClickListener`。 |
| `setTextWatcher(viewId, callbackId)` | 为 EditText 附加 `MrbotoTextWatcher`。 |

---

## ViewListeners

将 Android 事件桥接到 mruby 回调的 Kotlin 监听器。

| 监听器 | 事件 | 回调 |
|---|---|---|
| `MrbotoClickListener` | View 点击 | `dispatch_callback(id, view_id)` |
| `MrbotoTextWatcher` | 文本变化 | `dispatch_text_changed(id, text)` |
| `MrbotoCheckChangeListener` | 勾选变化 | `dispatch_checked(id, is_checked)` |
