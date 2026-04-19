# C Bridge

Native C code lives in `app/src/main/cpp/`, bridging mruby with Android Java APIs.

## Files

| File | Purpose |
|---|---|
| `native-lib.c` | mruby VM lifecycle (open/close/eval/version/gc) |
| `android-jni-bridge.c` | JNI GlobalRef registry, Android bridge methods, mruby method binding |

---

## mruby VM Lifecycle (`native-lib.c`)

### JNI Methods

| JNI Method | Kotlin Caller | Description |
|---|---|---|
| `nativeOpen()` | `MRuby.nativeOpen()` | Creates mrb_state, returns pointer jlong |
| `nativeClose(mrbPtr)` | `MRuby.nativeClose()` | mrb_close, frees VM |
| `nativeEvalString(mrbPtr, code)` | `MRuby.nativeEvalString()` | mrb_load_string, returns jstring |
| `nativeEvalBytecode(mrbPtr, bytecode)` | `MRuby.nativeEvalBytecode()` | mrb_load_irep_buf, returns jstring |
| `nativeVersion(mrbPtr)` | `MRuby.nativeVersion()` | Gets MRUBY_VERSION constant |
| `nativeGC(mrbPtr)` | `MRuby.nativeGC()` | mrb_full_gc |

### Error Handling

When an exception occurs, `mrb_value_to_jstring` extracts the error message via `mrb_funcall(mrb->exc, "message")`. The exception is cleared so the VM can continue.

---

## JNI GlobalRef Registry (`android-jni-bridge.c`)

### Structure

```c
#define MRBOTO_REGISTRY_MAX 4096
typedef struct {
    jobject refs[MRBOTO_REGISTRY_MAX];
    bool used[MRBOTO_REGISTRY_MAX];
    int next_id;
} mrboto_ref_registry_t;
```

### Functions

| Function | Returns | Description |
|---|---|---|
| `mrboto_register_ref(env, obj)` | int (1-4095, 0 if full) | Stores jobject as JNI GlobalRef |
| `mrboto_lookup_ref(env, id)` | jobject (NULL if invalid) | Retrieves jobject by ID |
| `mrboto_unregister_ref(env, id)` | void | Removes GlobalRef, frees slot |
| `mrboto_wrap_java_object(mrb, env, obj)` | mrb_value | Wraps as mruby Data object |
| `mrboto_unwrap_java_object(mrb, val, &env)` | jobject | Extracts jobject from mruby Data |
| `mrboto_register_java_object(mrb, env, obj)` | int | Wrap + register, returns ID |
| `mrboto_get_app_context(mrb)` | jobject | Gets Application via ActivityThread |

### JNI_OnLoad

Caches the JavaVM pointer on library load. Supports JNI calls from any thread.

---

## Bridge Methods

All methods are bound to the `Mrboto` module during `registerAndroidClasses`.

### `_toast(context_id, msg, duration)`

| Param | Type | Description |
|---|---|---|
| `context_id` | int | Registry ID of Context |
| `msg` | string | Toast message text |
| `duration` | int | 0 = short, 1 = long |

Implementation: `Toast.makeText(context, msg, duration).show()`

### `_start_activity(context_id, cls_name)`

| Param | Type | Description |
|---|---|---|
| `context_id` | int | Registry ID of Context |
| `cls_name` | string | Fully qualified class name |

Implementation: Creates Intent with ComponentName(package, cls_name) and calls `startActivity`.

### `_get_extra(activity_id, key)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `key` | string | Intent extra key |

Returns: mrb_value string or nil.

Implementation: `activity.getIntent().getExtras().getString(key)`

### `_sp_get_string(context_id, name, key, default_val)`

| Param | Type | Description |
|---|---|---|
| `context_id` | int | Registry ID of Context |
| `name` | string | SharedPreferences file name |
| `key` | string | Key to retrieve |
| `default_val` | string | Default value |

Implementation: `context.getSharedPreferences(name, 0).getString(key, default)`

### `_sp_put_string(context_id, name, key, value)`

| Param | Type | Description |
|---|---|---|
| `context_id` | int | Registry ID of Context |
| `name` | string | SharedPreferences file name |
| `key` | string | Key to store |
| `value` | string | Value to store |

Implementation: `context.getSharedPreferences(name, 0).edit().putString(key, value).apply()`

### `_sp_get_int(context_id, name, key)` — **Stub**

Returns `mrb_nil_value()`. Not yet implemented.

### `_sp_put_int(context_id, name, key)` — **Stub**

No-op. Placeholder.

### `_app_context`

Returns the Application Context, wrapped as mruby JavaObject.

Implementation: `ActivityThread.currentApplication()` → fallback to `currentActivityThread().getApplication()`.

### `_dp_to_px(value)`

Converts dp to pixels using the device's real display metrics.

| Param | Type | Description |
|---|---|---|
| `value` | float | Density-independent pixels |

Returns: mrb_value fixnum (rounded pixel value).

Implementation: `Resources.getSystem().getDisplayMetrics().density`

### `_create_view(context_id, class_name, attrs)`

| Param | Type | Description |
|---|---|---|
| `context_id` | int | Registry ID of Context |
| `class_name` | string | Full Java class name (e.g. "android.widget.TextView") |
| `attrs` | hash | View attributes (currently unused on C side) |

Returns: int (view registry ID, 0 on failure).

Implementation: `FindClass` + `NewObject(Context)` + `register_ref`.

### `_set_content_view(activity_id, view_id)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `view_id` | int | Registry ID of View |

Implementation: Calls `activity.setContentView(view)` via JNI.

### `_set_on_click(view_id, callback_id)`

| Param | Type | Description |
|---|---|---|
| `view_id` | int | Registry ID of View |
| `callback_id` | int | mruby callback ID |

Implementation: Stores callback ID via `setTag(new Integer(callbackId))`. Actual listener is attached by Kotlin's `MrbotoActivityBase.setViewClickListener`.

### `_set_text_watcher(view_id, callback_id)` — **Stub**

No-op. Placeholder.

### `_java_object_for(registry_id)`

Returns the mruby JavaObject wrapper for the given registry ID.

| Param | Type | Description |
|---|---|---|
| `registry_id` | int | Registry ID of Java object |

Returns: mrb_value (wrapped JavaObject) or nil (invalid ID).

### `_call_java_method(registry_id, name, *args)`

Calls a Java method on the object identified by registry_id. Uses Java reflection — `Class.getMethod` + `Method.invoke` — to avoid JNI signature strings.

| Param | Type | Description |
|---|---|---|
| `registry_id` | int | Registry ID of target Java object |
| `name` | string | Java method name |
| `*args` | varargs | Arguments (int→Integer, float→Float, bool→Boolean, string→String, Data→real Java object) |

Returns: mrb_value (wrapped result JavaObject) or nil (method not found, void return, or exception).

**Parameter type matching:** `Class.getMethod` requires exact parameter type matches:

| mruby type | param_type Class | java_arg type |
|---|---|---|
| Integer | `Integer.TYPE` (`int.class`) | `java.lang.Integer` |
| Float | `Float.TYPE` (`float.class`) | `java.lang.Float` |
| Boolean | `Boolean.TYPE` (`boolean.class`) | `java.lang.Boolean` |
| String | `CharSequence.class` | `java.lang.String` |
| JavaObject (Data) | `View.class` | actual JNI GlobalRef |

Primitive type matching is critical — `int.class` ≠ `Integer.class`. String args use `CharSequence.class` since methods like `setText` declare CharSequence parameters.

### `_register_object(obj)`

Extracts the registry ID from an mrb Data-wrapped JavaObject.

| Param | Type | Description |
|---|---|---|
| `obj` | mruby Data | JavaObject already wrapped in mruby |

Returns: int (registry ID), or 0 if not a valid mrboto Data wrapper.

### `_run_on_ui_thread(activity_id, callback_id)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `callback_id` | int | mruby callback ID |

Implementation: Accesses `@@callbacks` via `mrb_singleton_class` + `mrb_cv_get`, fetches proc with `mrb_hash_fetch`, invokes via `mrb_funcall(proc, "call")`.

### `_package_name`

Returns the application's package name.

Implementation: `ActivityThread.currentApplication().getPackageName()`.

### `_string_res(activity_id, res_id)`

Returns a string resource by ID.

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `res_id` | int | String resource ID |

Returns: mrb_value string or nil.

Implementation: `activity.getResources().getString(res_id)`.

### `_log(msg)`

Output a message to Android logcat.

| Param | Type | Description |
|---|---|---|
| `msg` | string | Message to log |

Log tag: `mrboto-bridge`, level: INFO. Returns nil.

Implementation: `__android_log_print(ANDROID_LOG_INFO, "mrboto-bridge", "%s", msg)`.

---

## Lifecycle Dispatch (`nativeDispatchLifecycle`)

Called by Kotlin `MRuby.dispatchLifecycle()`.

| Param | Type | Description |
|---|---|---|
| `mrbPtr` | jlong | mruby VM pointer |
| `activityId` | jint | Registry ID of Activity |
| `callbackName` | jstring | Method name (e.g. "on_create") |
| `argsId` | jint | Registry ID of Bundle argument (0 = nil) |

Implementation: Gets `Mrboto.current_activity` via `mrb_iv_get`, calls `$activity.$callbackName($bundle)`. Returns `"ok"` on success.

---

## Script Loading (`nativeLoadScript`)

Called by Kotlin `MRuby.loadScript()`.

| Param | Type | Description |
|---|---|---|
| `mrbPtr` | jlong | mruby VM pointer |
| `script` | jstring | Ruby source code |

Returns: `"ok"` on success, error message on failure.
