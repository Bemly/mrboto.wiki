# mrboto

Embed [mruby 4.0.0](https://mruby.org/) into Android applications as a reusable library, with a glue framework enabling 100% Ruby Android app development.

## Screenshot

![mrboto Demo](https://github.com/Bemly/mrboto/raw/master/screenshot/1.jpg)

## Architecture

Three layers from native to user-facing:

| Layer | Language | Purpose |
|---|---|---|
| C JNI Bridge | C | Embeds mruby, bridges Ruby calls to Android Java APIs |
| Kotlin Wrapper | Kotlin | Manages mruby VM lifecycle, Java object registry, event listeners |
| Ruby DSL | Ruby | User-facing DSL for UI, lifecycle, helpers |

See [Architecture](Architecture) for details.

## Two UI Modes

mrboto supports both View-based and Compose-based UI:

- **View DSL** — Android native Views (`linear_layout`, `edit_text`, etc.). See [Ruby DSL](Ruby-DSL).
- **Compose DSL** — Jetpack Compose (`column`, `outlined_text_field`, etc.). See [Compose DSL](Compose-DSL).

## Maven Coordinates

```
moe.bemly.mrboto:mrboto:26.4.23
```

## Quick Start

### 1. Add dependency

```kotlin
// build.gradle.kts
dependencies {
    implementation("moe.bemly.mrboto:mrboto:26.4.23")
}
```

### 2. Configure Application

```xml
<!-- AndroidManifest.xml -->
<application
    android:name="moe.bemly.mrboto.MrbotoApplication"
    ...>
```

### 3. Create an Activity

```kotlin
// src/main/kotlin/.../MainActivity.kt
class MainActivity : MrbotoActivityBase() {
    override fun getScriptPath() = "main_activity.rb"
}
```

### 4. Write Ruby UI

```ruby
# src/main/assets/main_activity.rb
class MainActivity < Mrboto::Activity
  def on_create(bundle)
    super
    self.title = "Hello mrboto"
    self.content_view = linear_layout(orientation: :vertical, padding: 16) {
      text_view(text: "Hello", text_size: 20)
      button(text: "Click me") {
        toast("Hello from mruby!")
      }
    }
  end
end
Mrboto.register_activity_class(MainActivity)
```

## API Reference

| Document | Contents |
|---|---|
| [Kotlin API](Kotlin-API) | `MRuby`, `MrbotoApplication`, `MrbotoActivityBase` |
| [Ruby DSL](Ruby-DSL) | All Ruby classes, modules, and top-level methods |
| [C Bridge](C-Bridge) | Native method signatures and registry |
| [Architecture](Architecture) | Three-layer architecture overview |
| [Testing](Testing) | Instrumented test suite |

### Ruby DSL Highlights

45 widgets, SQLite CRUD, HTTP client, file operations, clipboard, notifications, permissions, animations, shell commands, intent/URL scheme, coroutine/timer, file encoding/directory, accessibility, screen capture/recording, gesture, overlay, color finding, image processing, event listeners, device control (volume/brightness/vibration), sensors (gyroscope/accelerometer/proximity), camera, window info, threading/atomic, and more. See [Ruby DSL](Ruby-DSL) for the complete API.

## Technical Stack

| Component | Version |
|---|---|
| mruby | 4.0.0 |
| Android NDK | r29 |
| minSdk | API 33 |
| targetSdk | API 36 |
| AGP | 9.1.0 |
| CMake | 4.1.2 |
