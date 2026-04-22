# Kotlin API

## MRuby

**Package:** `moe.bemly.mrboto`

Core wrapper for the mruby VM. Implements `AutoCloseable`.

```kotlin
class MRuby : AutoCloseable
```

### Constructor

| Method | Description |
|---|---|
| `MRuby()` | Opens a new mruby VM. Throws `IllegalStateException` on failure. |

### Core Methods

| Method | Return | Description |
|---|---|---|
| `eval(code: String)` | `String` | Evaluate Ruby source. Returns serialized result or error message. |
| `evalBytecode(bytecode: ByteArray)` | `String` | Evaluate precompiled .mrb bytecode. |
| `loadScript(script: String)` | `String` | Load and execute Ruby script. Returns `"ok"` on success. |
| `loadAssetScript(assets: AssetManager, path: String)` | `String` | Load Ruby script from Android assets. |
| `version()` | `String` | mruby version string (e.g. "4.0.0"). |
| `gc()` | `Unit` | Run a full garbage collection cycle. |

### Lifecycle

| Method | Return | Description |
|---|---|---|
| `isOpen` | `Boolean` | True if VM is open. |
| `close()` | `Unit` | Close and free the mruby VM. |
| `registerAndroidClasses()` | `Unit` | Register `Mrboto` module, `JavaObject`, and all native method bindings. Must be called before loading Ruby scripts. |

### Java Object Registry

| Method | Return | Description |
|---|---|---|
| `registerJavaObject(obj: Any)` | `Int` | Store Java object in JNI GlobalRef registry. Returns registry ID (1-4095). |
| `lookupJavaObject<T>(id: Int)` | `T?` | Retrieve Java object by registry ID. Returns `null` for invalid IDs. |

### View Integration

| Method | Description |
|---|---|
| `setOnClick(viewId: Int, callbackId: Int)` | Attach click listener to View (uses Kotlin-side `MrbotoClickListener`). |
| `setContentView(activityId: Int, viewId: Int)` | Call `Activity.setContentView(view)` via JNI. |

### Dispatch

| Method | Return | Description |
|---|---|---|
| `dispatchLifecycle(rubyInstanceId: Int, callbackName: String, argsId: Int = 0)` | `String` | Dispatch lifecycle callback to Ruby Activity. Returns `"ok"` on success. |

---

## MrbotoApplication

**Package:** `moe.bemly.mrboto`

```kotlin
class MrbotoApplication : Application()
```

Bootstraps a **global** MRuby runtime at app startup.

### Setup

Add to `AndroidManifest.xml`:

```xml
<application android:name="moe.bemly.mrboto.MrbotoApplication" ...>
```

### Behavior on `onCreate`

1. Creates `MRuby()` instance
2. Calls `registerAndroidClasses()`
3. Loads all 5 core Ruby scripts from `assets/mrboto/`

### Properties

| Property | Type | Description |
|---|---|---|
| `mruby` | `MRuby` | Internal. The global mruby VM instance. |

---

## MrbotoActivityBase

**Package:** `moe.bemly.mrboto`

```kotlin
abstract class MrbotoActivityBase : Activity()
```

Base class for Ruby-backed Activities. All lifecycle callbacks are delegated to mruby.

### Abstract Methods

| Method | Description |
|---|---|
| `getScriptPath(): String` | Return the Ruby script asset path (e.g. `"main_activity.rb"`). |

### Lifecycle Delegation

| Android callback | Ruby method called |
|---|---|
| `onCreate` | `Mrboto.current_activity.on_create(bundle)` |
| `onStart` | `Mrboto.current_activity.on_start` |
| `onResume` | `Mrboto.current_activity.on_resume` |
| `onPause` | `Mrboto.current_activity.on_pause` |
| `onStop` | `Mrboto.current_activity.on_stop` |
| `onDestroy` | `Mrboto.current_activity.on_destroy` |

### onCreate Flow

1. Get/create global `MRuby` from `MrbotoApplication`
2. Wrap `this` Activity as JavaObject (gets registry ID)
3. Set `Mrboto.current_activity_id`
4. Load Ruby script from assets
5. Instantiate Ruby Activity class via `Mrboto._ruby_activity_class`
6. Set `Mrboto.current_activity`
7. Dispatch `on_create` with bundle

### Internal Methods

| Method | Description |
|---|---|
| `setViewClickListener(viewId: Int, callbackId: Int)` | Attach `MrbotoClickListener` to a View. Called from Ruby `View.on_click`. |
| `setTextWatcher(viewId: Int, callbackId: Int)` | Attach `MrbotoTextWatcher` to an EditText. Called from Ruby `EditText.on_text_changed`. |

---

## ViewListeners

Kotlin listeners that bridge Android events to mruby callbacks.

### MrbotoClickListener

```kotlin
class MrbotoClickListener(
    activity: MrbotoActivityBase,
    callbackId: Int
) : View.OnClickListener
```

On click: `mruby.eval("Mrboto.dispatch_callback($callbackId, $viewId)")`

### MrbotoTextWatcher

```kotlin
class MrbotoTextWatcher(
    activity: MrbotoActivityBase,
    onChangeCallbackId: Int
) : TextWatcher
```

On text change: `mruby.eval("Mrboto.dispatch_text_changed($callbackId, \"$text\")")`

### MrbotoCheckChangeListener

```kotlin
class MrbotoCheckChangeListener(
    activity: MrbotoActivityBase,
    callbackId: Int
) : CompoundButton.OnCheckedChangeListener
```

On check change: `mruby.eval("Mrboto.dispatch_checked($callbackId, $isChecked)")`
