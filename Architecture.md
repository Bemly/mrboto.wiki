# Architecture

mrboto uses a three-layer architecture:

```
┌─────────────────────────────────────────────────┐
│              Ruby Application Layer              │
│  activity.rb · widgets.rb · helpers.rb          │
│  User-defined Activity subclasses, UI DSL       │
├─────────────────────────────────────────────────┤
│              Kotlin API Layer                   │
│  MRuby.kt · MrbotoActivityBase.kt              │
│  ViewListeners.kt · JavaObjectWrapper.kt       │
├─────────────────────────────────────────────────┤
│              C JNI Bridge Layer                 │
│  native-lib.c · android-jni-bridge.c           │
│  mruby VM, JNI GlobalRef registry, bridges     │
└─────────────────────────────────────────────────┘
```

## C JNI Bridge (`android-jni-bridge.c`)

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
| `_set_on_click(view_id, callback_id)` | Set click listener on View |
| `_set_text_watcher(view_id, callback_id)` | Set text watcher on EditText |
| `_java_object_for(id)` | Stub (Ruby-side uses `from_registry`) |
| `_call_java_method(id, name, *args)` | Stub for Ruby-side Java method calls |
| `_run_on_ui_thread(act_id, callback_id)` | Execute callback on UI thread |
| `_register_object(obj)` | Register Java object, return registry ID |
| `_string_res(act_id, res_id)` | Get string resource by ID |

**JNI GlobalRef Registry:**

- 4096-slot array storing `jobject` GlobalRefs
- `mrboto_register_ref()` — stores object, returns ID (1-4095), 0 on full
- `mrboto_lookup_ref()` — retrieves object by ID, NULL if invalid
- `mrboto_unregister_ref()` — deletes GlobalRef, frees slot for reuse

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
  4. Load Ruby script from assets
  5. Instantiate Ruby Activity class
  6. Dispatch on_create(bundle)
onStart / onResume / onPause / onStop / onDestroy:
  Dispatch corresponding Ruby lifecycle method
```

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

`Mrboto::Activity` class with lifecycle hooks.

- `on_create`, `on_start`, `on_resume`, `on_pause`, `on_stop`, `on_destroy`
- `set_content_view(view)`, `content_view`, `title`
- `find_view_by_id(id)`

### widgets.rb

Widget builders and View wrappers.

- Top-level DSL: `linear_layout { }`, `button { }`, `text_view { }`, etc.
- View subclasses: `View`, `TextView`, `Button`, `EditText`, `ImageView`
- ViewGroup subclasses: `LinearLayout`, `ScrollView`, `RelativeLayout`, `FrameLayout`

### helpers.rb

Android convenience functions.

- `toast("message")`, `start_activity(class_name:)`
- `get_extra("key")`, `shared_preferences("name")`
- `run_on_ui_thread { ... }`, `Mrboto.package_name`

## Event Flow

### Click Event

```
Ruby: button { toast("Hi") }
  → Widgets.create_view registers callback ID
  → View.on_click sets MrbotoClickListener on real Android View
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
