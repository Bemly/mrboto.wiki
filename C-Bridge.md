# C Bridge

Native C code in `app/src/main/cpp/` that bridges mruby to Android Java APIs.

## Files

| File | Purpose |
|---|---|
| `native-lib.c` | mruby VM lifecycle (open/close/eval/version/gc) |
| `android-jni-bridge.c` | JNI GlobalRef registry, Android bridges, mruby method bindings |

---

## mruby VM Lifecycle (`native-lib.c`)

### JNI Methods

| JNI Method | Kotlin caller | Description |
|---|---|---|
| `nativeOpen()` | `MRuby.nativeOpen()` | Create mrb_state, return pointer as jlong |
| `nativeClose(mrbPtr)` | `MRuby.nativeClose()` | mrb_close, free VM |
| `nativeEvalString(mrbPtr, code)` | `MRuby.nativeEvalString()` | mrb_load_string, return result as jstring |
| `nativeEvalBytecode(mrbPtr, bytecode)` | `MRuby.nativeEvalBytecode()` | mrb_load_irep_buf, return result as jstring |
| `nativeVersion(mrbPtr)` | `MRuby.nativeVersion()` | Get MRUBY_VERSION constant |
| `nativeGC(mrbPtr)` | `MRuby.nativeGC()` | mrb_full_gc |

### Error Handling

On exception, `mrb_value_to_jstring` extracts the error message via `mrb_funcall(mrb->exc, "message")`. The exception is cleared so the VM can continue.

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
| `mrboto_register_ref(env, obj)` | int (1-4095, 0 if full) | Store jobject as JNI GlobalRef |
| `mrboto_lookup_ref(env, id)` | jobject (NULL if invalid) | Retrieve jobject by ID |
| `mrboto_unregister_ref(env, id)` | void | Delete GlobalRef, free slot |
| `mrboto_wrap_java_object(mrb, env, obj)` | mrb_value | Wrap as mruby Data object |
| `mrboto_unwrap_java_object(mrb, val, &env)` | jobject | Extract jobject from mruby Data |
| `mrboto_register_java_object(mrb, env, obj)` | int | Wrap + register, return ID |
| `mrboto_get_app_context(mrb)` | jobject | Get Application via ActivityThread |

### JNI_OnLoad

Caches the JavaVM pointer on library load. Enables JNI calls from any thread.

---

## Bridge Methods

All methods are bound to the `Mrboto` module at `registerAndroidClasses` time.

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

Does nothing. Placeholder for future implementation.

### `_app_context`

Returns the Application context as a wrapped mruby JavaObject.

Implementation: `ActivityThread.currentApplication()` → fallback to `currentActivityThread().getApplication()`.

### `_dp_to_px(value)`

Convert dp to pixels using real device display metrics.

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
| `attrs` | hash | View attributes (currently unused in C) |

Returns: int (view registry ID, 0 on failure).

Implementation: `FindClass` + `NewObject(Context)` + `register_ref`.

### `_set_content_view(activity_id, view_id)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `view_id` | int | Registry ID of View |

Implementation: `activity.setContentView(view)` via JNI.

### `_set_on_click(view_id, callback_id)`

| Param | Type | Description |
|---|---|---|
| `view_id` | int | Registry ID of View |
| `callback_id` | int | mruby callback ID |

Implementation: Stores callback ID as View tag via `setTag(new Integer(callbackId))`. The actual listener is attached by Kotlin's `MrbotoActivityBase.setViewClickListener`.

### `_set_text_watcher(view_id, callback_id)` — **Stub**

Logs the call. Actual implementation is pending.

### `_java_object_for(registry_id)`

Returns a wrapped mruby JavaObject for the given registry ID.

| Param | Type | Description |
|---|---|---|
| `registry_id` | int | Registry ID of a Java object |

Returns: mrb_value (wrapped JavaObject) or nil if ID is invalid.

### `_call_java_method(registry_id, name, *args)`

Calls a Java method on the object identified by registry_id. Supports primitive arguments (integers, floats, booleans), strings, and wrapped JavaObjects.

| Param | Type | Description |
|---|---|---|
| `registry_id` | int | Registry ID of the target Java object |
| `name` | string | Java method name |
| `*args` | varargs | Arguments (int→Integer, float→Float, bool→Boolean, string→String, Data→actual Java object) |

Returns: mrb_value (wrapped result JavaObject) or nil if method not found, returns void, or exception occurs.

Implementation: Uses Java reflection — `Class.getMethod(name, paramTypes)` to find the method without needing a JNI signature, then `Method.invoke(target, args)` to call it. The JVM handles auto-boxing and method overload resolution automatically. mruby integers are wrapped as `java.lang.Integer`, floats as `java.lang.Float`, booleans as `java.lang.Boolean`, strings as `java.lang.String`, and Data-wrapped objects are looked up by registry ID to get the actual Java object.

### `_register_object(obj)`

Extracts the registry ID from a mrb Data-wrapped JavaObject.

| Param | Type | Description |
|---|---|---|
| `obj` | mruby Data | A JavaObject already wrapped in mruby |

Returns: int (registry ID), 0 if the object is not a valid mrboto Data wrapper.

### `_string_res(activity_id, res_id)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `res_id` | int | Android string resource ID |

Returns: mrb_value string or nil.

Implementation: `activity.getResources().getString(res_id)`

### `_run_on_ui_thread(activity_id, callback_id)`

| Param | Type | Description |
|---|---|---|
| `activity_id` | int | Registry ID of Activity |
| `callback_id` | int | mruby callback ID |

Implementation: Accesses the `@@callbacks` class variable stored in the singleton class of the Mrboto module via `mrb_singleton_class` + `mrb_cv_get`, fetches the proc with `mrb_hash_fetch`, and invokes it synchronously with `mrb_funcall(proc, "call")`.

---

## Lifecycle Dispatch (`nativeDispatchLifecycle`)

Called from Kotlin `MRuby.dispatchLifecycle()`.

| Param | Type | Description |
|---|---|---|
| `mrbPtr` | jlong | mruby VM pointer |
| `activityId` | jint | Registry ID of Activity |
| `callbackName` | jstring | Method name (e.g. "on_create") |
| `argsId` | jint | Registry ID of Bundle arg (0 = nil) |

Implementation: Gets `Mrboto.current_activity` from mruby, calls `$activity.$callbackName($bundle)`. Returns `"ok"` on success.

---

## Script Loading (`nativeLoadScript`)

Called from Kotlin `MRuby.loadScript()`.

| Param | Type | Description |
|---|---|---|
| `mrbPtr` | jlong | mruby VM pointer |
| `script` | jstring | Ruby source code |

Returns: `"ok"` on success, error message on failure.
