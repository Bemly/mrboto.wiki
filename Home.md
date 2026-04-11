# mrboto

Embed [mruby 3.4.0](https://mruby.org/) into Android applications as a reusable library, with a glue framework enabling 100% Ruby Android app development.

## Architecture

Three layers from native to user-facing:

| Layer | Language | Purpose |
|---|---|---|
| C JNI Bridge | C | Embeds mruby, bridges Ruby calls to Android Java APIs |
| Kotlin Wrapper | Kotlin | Manages mruby VM lifecycle, Java object registry, event listeners |
| Ruby DSL | Ruby | User-facing DSL for UI, lifecycle, helpers |

See [Architecture](Architecture) for details.

## Maven Coordinates

```
moe.bemly.mrboto:mrboto:26.4.11
```

## Quick Start

### 1. Add dependency

```kotlin
// build.gradle.kts
dependencies {
    implementation("moe.bemly.mrboto:mrboto:26.4.11")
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
    set_content_view linear_layout(orientation: :vertical, padding: 16) {
      button(text: "Click me", text_size: 20) {
        toast("Hello from mruby!")
      }
    }
  end
end
Mrboto._ruby_activity_class = MainActivity
```

## API Reference

| Document | Contents |
|---|---|
| [Kotlin API](Kotlin-API) | `MRuby`, `MrbotoApplication`, `MrbotoActivityBase` |
| [Ruby DSL](Ruby-DSL) | All Ruby classes, modules, and top-level methods |
| [C Bridge](C-Bridge) | Native method signatures and registry |

## Technical Stack

| Component | Version |
|---|---|
| mruby | 3.4.0 |
| Android NDK | r29 |
| minSdk | API 33 |
| targetSdk | API 36 |
| AGP | 9.1.0 |
