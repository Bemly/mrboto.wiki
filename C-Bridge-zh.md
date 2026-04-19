# C 桥接

原生 C 代码位于 `app/src/main/cpp/`，负责将 mruby 与 Android Java API 桥接。

## 文件

| 文件 | 用途 |
|---|---|
| `native-lib.c` | mruby VM 生命周期（open/close/eval/version/gc） |
| `android-jni-bridge.c` | JNI GlobalRef 注册表、Android 桥接方法、mruby 方法绑定 |

---

## mruby VM 生命周期（`native-lib.c`）

### JNI 方法

| JNI 方法 | Kotlin 调用者 | 描述 |
|---|---|---|
| `nativeOpen()` | `MRuby.nativeOpen()` | 创建 mrb_state，返回指针 jlong |
| `nativeClose(mrbPtr)` | `MRuby.nativeClose()` | mrb_close，释放 VM |
| `nativeEvalString(mrbPtr, code)` | `MRuby.nativeEvalString()` | mrb_load_string，返回 jstring |
| `nativeEvalBytecode(mrbPtr, bytecode)` | `MRuby.nativeEvalBytecode()` | mrb_load_irep_buf，返回 jstring |
| `nativeVersion(mrbPtr)` | `MRuby.nativeVersion()` | 获取 MRUBY_VERSION 常量 |
| `nativeGC(mrbPtr)` | `MRuby.nativeGC()` | mrb_full_gc |

### 错误处理

发生异常时，`mrb_value_to_jstring` 通过 `mrb_funcall(mrb->exc, "message")` 提取错误信息。异常会被清除以便 VM 继续使用。

---

## JNI GlobalRef 注册表（`android-jni-bridge.c`）

### 结构

```c
#define MRBOTO_REGISTRY_MAX 4096
typedef struct {
    jobject refs[MRBOTO_REGISTRY_MAX];
    bool used[MRBOTO_REGISTRY_MAX];
    int next_id;
} mrboto_ref_registry_t;
```

### 函数

| 函数 | 返回 | 描述 |
|---|---|---|
| `mrboto_register_ref(env, obj)` | int (1-4095, 满时为 0) | 存储 jobject 为 JNI GlobalRef |
| `mrboto_lookup_ref(env, id)` | jobject (无效时为 NULL) | 根据 ID 检索 jobject |
| `mrboto_unregister_ref(env, id)` | void | 删除 GlobalRef，释放槽位 |
| `mrboto_wrap_java_object(mrb, env, obj)` | mrb_value | 包装为 mruby Data 对象 |
| `mrboto_unwrap_java_object(mrb, val, &env)` | jobject | 从 mruby Data 提取 jobject |
| `mrboto_register_java_object(mrb, env, obj)` | int | 包装 + 注册，返回 ID |
| `mrboto_get_app_context(mrb)` | jobject | 通过 ActivityThread 获取 Application |

### JNI_OnLoad

在加载库时缓存 JavaVM 指针。支持从任何线程进行 JNI 调用。

---

## 桥接方法

所有方法在 `registerAndroidClasses` 时绑定到 `Mrboto` 模块。

### `_toast(context_id, msg, duration)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `context_id` | int | Context 的注册 ID |
| `msg` | string | Toast 消息文本 |
| `duration` | int | 0 = 短, 1 = 长 |

实现：`Toast.makeText(context, msg, duration).show()`

### `_start_activity(context_id, cls_name)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `context_id` | int | Context 的注册 ID |
| `cls_name` | string | 完全限定的类名 |

实现：创建包含 ComponentName(package, cls_name) 的 Intent 并调用 `startActivity`。

### `_get_extra(activity_id, key)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `activity_id` | int | Activity 的注册 ID |
| `key` | string | Intent 额外键 |

返回：mrb_value 字符串或 nil。

实现：`activity.getIntent().getExtras().getString(key)`

### `_sp_get_string(context_id, name, key, default_val)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `context_id` | int | Context 的注册 ID |
| `name` | string | SharedPreferences 文件名 |
| `key` | string | 要检索的键 |
| `default_val` | string | 默认值 |

实现：`context.getSharedPreferences(name, 0).getString(key, default)`

### `_sp_put_string(context_id, name, key, value)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `context_id` | int | Context 的注册 ID |
| `name` | string | SharedPreferences 文件名 |
| `key` | string | 要存储的键 |
| `value` | string | 要存储的值 |

实现：`context.getSharedPreferences(name, 0).edit().putString(key, value).apply()`

### `_sp_get_int(context_id, name, key)` — **存根**

返回 `mrb_nil_value()`。尚未实现。

### `_sp_put_int(context_id, name, key)` — **存根**

不执行任何操作。占位符。

### `_app_context`

返回应用程序 Context，包装为 mruby JavaObject。

实现：`ActivityThread.currentApplication()` → 回退到 `currentActivityThread().getApplication()`。

### `_dp_to_px(value)`

使用设备真实显示指标将 dp 转换为像素。

| 参数 | 类型 | 描述 |
|---|---|---|
| `value` | float | 密度无关像素 |

返回：mrb_value fixnum（四舍五入的像素值）。

实现：`Resources.getSystem().getDisplayMetrics().density`

### `_create_view(context_id, class_name, attrs)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `context_id` | int | Context 的注册 ID |
| `class_name` | string | 完整 Java 类名（如 "android.widget.TextView"） |
| `attrs` | hash | 视图属性（C 侧当前未使用） |

返回：int（视图注册 ID，失败时为 0）。

实现：`FindClass` + `NewObject(Context)` + `register_ref`。

### `_set_content_view(activity_id, view_id)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `activity_id` | int | Activity 的注册 ID |
| `view_id` | int | View 的注册 ID |

实现：通过 JNI 调用 `activity.setContentView(view)`。

### `_set_on_click(view_id, callback_id)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `view_id` | int | View 的注册 ID |
| `callback_id` | int | mruby 回调 ID |

实现：通过 `setTag(new Integer(callbackId))` 存储回调 ID。实际监听器由 Kotlin 侧的 `MrbotoActivityBase.setViewClickListener` 附加。

### `_java_object_for(registry_id)`

返回给定注册 ID 对应的 mruby JavaObject 包装。

| 参数 | 类型 | 描述 |
|---|---|---|
| `registry_id` | int | Java 对象的注册 ID |

返回：mrb_value（包装的 JavaObject）或 nil（ID 无效时）。

### `_call_java_method(registry_id, name, *args)`

调用注册 ID 标识的 Java 对象上的 Java 方法。使用 Java 反射 — `Class.getMethod` + `Method.invoke` — 无需 JNI 签名字符串。

| 参数 | 类型 | 描述 |
|---|---|---|
| `registry_id` | int | 目标 Java 对象的注册 ID |
| `name` | string | Java 方法名 |
| `*args` | varargs | 参数（int→Integer, float→Float, bool→Boolean, string→String, Data→真实 Java 对象） |

返回：mrb_value（包装的结果 JavaObject）或 nil（方法未找到、返回 void 或发生异常时）。

**参数类型匹配：** `Class.getMethod` 需要精确的参数类型匹配。整数使用 `Integer.TYPE`（int.class），浮点使用 `Float.TYPE`（float.class），布尔使用 `Boolean.TYPE`（boolean.class）。字符串参数使用 `CharSequence.class`（因为 setText 等方法声明为 CharSequence）。JavaObject 参数使用 `View.class`（因为 addView 声明为 View 而非具体子类）。

### `_register_object(obj)`

从 mrb Data 包装的 JavaObject 中提取注册 ID。

| 参数 | 类型 | 描述 |
|---|---|---|
| `obj` | mruby Data | 已包装在 mruby 中的 JavaObject |

返回：int（注册 ID），如果对象不是有效的 mrboto Data 包装则返回 0。

### `_run_on_ui_thread(activity_id, callback_id)`

| 参数 | 类型 | 描述 |
|---|---|---|
| `activity_id` | int | Activity 的注册 ID |
| `callback_id` | int | mruby 回调 ID |

实现：通过 `mrb_singleton_class` + `mrb_cv_get` 访问 `@@callbacks`，用 `mrb_hash_fetch` 查找 proc，通过 `mrb_funcall(proc, "call")` 调用。

### `_package_name`

返回应用程序的包名。

实现：`ActivityThread.currentApplication().getPackageName()`。

### `_string_res(activity_id, res_id)`

通过 ID 返回字符串资源。

| 参数 | 类型 | 描述 |
|---|---|---|
| `activity_id` | int | Activity 的注册 ID |
| `res_id` | int | 字符串资源 ID |

返回：mrb_value 字符串或 nil。

### `_log(msg)`

输出消息到 Android logcat。

| 参数 | 类型 | 描述 |
|---|---|---|
| `msg` | string | 要输出的消息 |

日志标签：`mrboto-bridge`，级别：INFO。返回 nil。

实现：`__android_log_print(ANDROID_LOG_INFO, "mrboto-bridge", "%s", msg)`。

---

## 生命周期调度（`nativeDispatchLifecycle`）

由 Kotlin `MRuby.dispatchLifecycle()` 调用。

| 参数 | 类型 | 描述 |
|---|---|---|
| `mrbPtr` | jlong | mruby VM 指针 |
| `activityId` | jint | Activity 的注册 ID |
| `callbackName` | jstring | 方法名（如 "on_create"） |
| `argsId` | jint | Bundle 参数的注册 ID（0 = nil） |

实现：通过 `mrb_iv_get` 获取 `Mrboto.current_activity`，调用 `$activity.$callbackName($bundle)`。成功时返回 `"ok"`。

---

## 脚本加载（`nativeLoadScript`）

由 Kotlin `MRuby.loadScript()` 调用。

| 参数 | 类型 | 描述 |
|---|---|---|
| `mrbPtr` | jlong | mruby VM 指针 |
| `script` | jstring | Ruby 源代码 |

返回：成功时 `"ok"`，失败时错误信息。
