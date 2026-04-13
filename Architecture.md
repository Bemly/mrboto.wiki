# Architecture

mrboto uses a three-layer architecture:

```
┌─────────────────────────────────────────────────┐
│              Ruby Application Layer              │
│  activity.rb · widgets.rb · helpers.rb          │
│  User-defined Activity subclasses, UI DSL       │
│  44 widgets + Dialog/Snackbar/PopupMenu/Anim    │
├─────────────────────────────────────────────────┤
│              Kotlin API Layer                   │
│  MRuby.kt · MrbotoActivityBase.kt              │
│  RubyActivity.kt · ViewListeners.kt            │
├─────────────────────────────────────────────────┤
│              C JNI Bridge Layer                 │
│  native-lib.c · jni-registry.c/h               │
│  jni-helpers.c/h · jni-ui.c/h · jni-bindings.c │
│  mruby VM, JNI GlobalRef registry, bridges     │
└─────────────────────────────────────────────────┘
```

## Zero-Kotlin App Architecture

Apps require **no Kotlin code** — only `AndroidManifest.xml` + Ruby scripts:

```xml
<activity android:name="moe.bemly.mrboto.RubyActivity">
    <meta-data android:name="mrboto_script" android:value="main_activity.rb" />
</activity>
```

`RubyActivity` is a generic class in the mrboto library that resolves scripts in this order:
1. Intent extra `mrboto_script_path` (from `startRubyActivity`)
2. Manifest meta-data `mrboto_script`

Sub-navigation between Ruby Activities uses `start_ruby_activity(script_path: "other.rb")`.

## C JNI Bridge (modular C files)

**Native method stubs** registered on `Mrboto` module at VM startup:

| Method | Purpose |
|---|---|
| `_toast(ctx_id, msg, duration)` | Show Android Toast |
| `_start_activity(ctx_id, cls_name)` | Launch another Activity |
| `_get_extra(act_id, key)` | Read Intent extra |
| `_sp_get_string(ctx, name, key, default)` | SharedPreferences.getString |
| `_sp_put_string(ctx, name, key, value)` | SharedPreferences.putString |
| `_sp_get_int(ctx, name, key, default)` | SharedPreferences.getInt (stub) |
| `_sp_put_int(ctx, name, key, value)` | SharedPreferences.putInt (stub) |
| `_app_context` | Get Application context |
| `_dp_to_px(value)` | Convert dp to pixels using real display metrics |
| `_create_view(ctx_id, class_name, attrs)` | Instantiate Android View |
| `_set_content_view(act_id, view_id)` | Activity.setContentView |
| `_set_on_click(view_id, callback_id)` | Store callback ID on View tag |
| `_set_text_watcher(view_id, callback_id)` | Stub |
| `_java_object_for(id)` | Return JavaObject wrapper for registry ID |
| `_call_java_method(id, name, *args)` | Call Java method via reflection |
| `_run_on_ui_thread(act_id, callback_id)` | Execute callback on UI thread |
| `_register_object(obj)` | Extract registry ID from JavaObject wrapper |
| `_string_res(act_id, res_id)` | Get string resource by ID |
| `_package_name` | Get application package name |

**C Helper bridges** (`jni-ui.c/h`):

| Method | Purpose |
|---|---|
| `_show_dialog(ctx_id, title, message, buttons_json)` | AlertDialog.Builder |
| `_show_snackbar(ctx_id, view_id, message, duration)` | Snackbar.make + show |
| `_show_popup_menu(ctx_id, view_id, items_json)` | PopupMenu (NO show() in tests) |
| `_animate_fade/_animate_translate/_animate_scale` | View animations |

**JNI GlobalRef Registry:**

- 4096-slot array storing `jobject` GlobalRefs
- `mrboto_register_ref()` — stores object, returns ID (1-4095), 0 on full
- `mrboto_lookup_ref()` — retrieves object by ID, NULL if invalid
- `mrboto_unregister_ref()` — deletes GlobalRef, frees slot for reuse

### `_call_java_method` — Java Reflection

Core mechanism for Ruby-to-Java method calls. Uses `Class.getMethod()` + `Method.invoke()` instead of JNI signatures.

| mruby type | param_type Class | java_arg type |
|---|---|---|
| Integer | `Integer.TYPE` (`int.class`) | `java.lang.Integer` |
| Float | `Float.TYPE` (`float.class`) | `java.lang.Float` |
| Boolean | `Boolean.TYPE` (`boolean.class`) | `java.lang.Boolean` |
| String | `CharSequence.class` | `java.lang.String` |
| JavaObject (Data) | `View.class` | actual JNI GlobalRef |
| nil | `Object.class` | NULL |

Primitive type matching is critical — `Class.getMethod` requires exact parameter type matches. `int.class` ≠ `Integer.class`.

## Kotlin API Layer

### MRuby

Manages the mruby VM instance. Each `MRuby` is an `AutoCloseable`.

```kotlin
val mruby = MRuby()
mruby.registerAndroidClasses()
mruby.loadAssetScript(assets, "mrboto/core.rb")
mruby.eval("1 + 2")          // => "3"
mruby.loadScript("x = 42")   // => "ok"
mruby.close()
```

### MrbotoApplication

Bootstraps a **global** MRuby runtime at app startup.

1. Creates `MRuby` instance
2. Calls `registerAndroidClasses()`
3. Loads all 5 core Ruby scripts from assets

### MrbotoActivityBase

Base class for Ruby-backed Activities. Lifecycle flow:

```
onCreate:
  1. Get/create global MRuby from Application
  2. Wrap 'this' Activity as JavaObject (registry ID)
  3. Set Mrboto.current_activity_id
  4. Load Ruby script from assets (Intent extra > getScriptPath() > manifest meta-data)
  5. Instantiate Ruby Activity class
  6. Dispatch on_create(bundle)
onStart / onResume / onPause / onStop / onDestroy:
  Dispatch corresponding Ruby lifecycle method
```

Key methods:
- `setViewClickListener()` / `setTextWatcher()` — bridge for Ruby-side event binding
- `showErrorPage(title, message)` — red error screen for script failures
- `startRubyActivity(scriptPath)` — dynamic Ruby Activity navigation
- `showDialog()` / `showSnackbar()` / `showPopupMenu()` — Kotlin-side UI helpers
- `animateFade()` / `animateTranslate()` / `animateScale()` — animation methods

### RubyActivity

Generic Activity subclass that loads any Ruby script. Apps declare it in manifest:
```xml
<activity android:name="moe.bemly.mrboto.RubyActivity">
    <meta-data android:name="mrboto_script" android:value="main_activity.rb" />
</activity>
```

Script resolution: Intent extra `mrboto_script_path` → `getScriptPath()` override → manifest meta-data `mrboto_script`.

### ViewListeners

Bridge Android listeners to mruby callbacks:

| Listener | Event | Callback signature |
|---|---|---|
| `MrbotoClickListener` | View click | `dispatch_callback(id, view_id)` |
| `MrbotoTextWatcher` | Text change | `dispatch_text_changed(id, text)` |
| `MrbotoCheckChangeListener` | Check change | `dispatch_checked(id, is_checked)` |

## Ruby DSL Layer

### core.rb

Defines the `Mrboto` module, callback registry, and `JavaObject` base class.

- `Mrboto.register_callback { ... }` → int ID
- `Mrboto.dispatch_callback(id, *args)` → execute registered block
- `Mrboto::JavaObject.from_registry(id)` → create wrapper from registry ID

### layout.rb

Layout constants and `dp()` helper.

- `Mrboto::MATCH_PARENT`, `Mrboto::WRAP_CONTENT`
- `Mrboto::Gravity`, `Mrboto::Orientation`
- `dp(value)` → convert dp to pixels

### activity.rb

`Mrboto::Activity` class with lifecycle hooks and Kotlin bridge methods.

- `on_create`, `on_start`, `on_resume`, `on_pause`, `on_stop`, `on_destroy`
- `set_content_view(view)`, `content_view`, `title`
- `find_view_by_id(id)`
- `setViewClickListener(view_id, callback_id)` — bridge to Kotlin
- `setTextWatcher(view_id, callback_id)` — bridge to Kotlin
- `show_dialog(title, message, buttons)` — AlertDialog
- `show_snackbar(view, message, duration)` — Snackbar
- `show_popup_menu(view, items)` — PopupMenu

### widgets.rb

44 Widget builders and View wrappers.

- Top-level DSL: `linear_layout { }`, `button { }`, `text_view { }`, etc.
- For non-ViewGroup widgets (Button, etc.), the block becomes an `on_click` handler
- View instance methods: `fade_in`, `fade_out`, `animate_translate`, `animate_scale`, `slide_in_bottom`, `pulse`, `clear_animation`, `width`, `height`, `visible?`, `show`, `hide`, `request_focus`, `perform_click`
- View subclasses: `View`, `TextView`, `Button`, `EditText`, `ImageView`, `SeekBar`, `RatingBar`, etc.
- ViewGroup subclasses: `LinearLayout`, `ScrollView`, `RelativeLayout`, `FrameLayout`, `CardView`, `DrawerLayout`, etc.
- Nested DSL via `@_view_parent_stack` and `@_view_children` tracking

### helpers.rb

Android convenience functions.

- `toast("message")`, `dialog("Title", "Message", ["OK"])`, `snackbar(view_id, "msg")`
- `popup_menu(view_id, ["Item 1", "Item 2"])`
- `start_activity(class_name:)`, `start_ruby_activity(script_path:)`
- `get_extra("key")`, `shared_preferences("name")`
- `run_on_ui_thread { ... }`, `package_name`, `string_resource(res_id)`
- Animations: `fade`, `fade_in`, `fade_out`, `translate`, `scale`

## Event Flow

### Click Event

```
Ruby: button { toast("Hi") }
  → Widgets.create_view registers callback ID via Mrboto.register_callback
  → Activity.setViewClickListener(view_id, callback_id)
  → MrbotoClickListener attached to real Android View
  → User taps
  → MrbotoClickListener.onClick → mruby.eval("Mrboto.dispatch_callback($id, $viewId)")
  → Block executes
```

### Lifecycle Event

```
Android: Activity.onResume()
  → MrbotoActivityBase.onResume()
  → mruby.dispatchLifecycle(rubyId, "on_resume")
  → C: nativeDispatchLifecycle
  → mruby eval: Mrboto.current_activity.on_resume(bundle)
```

### View Creation

```
Ruby: linear_layout { } → Widgets.create_view() → C mrboto_create_view() →
  JNI FindClass + NewObject(Context) → registry ID → View.from_registry(id)
```
