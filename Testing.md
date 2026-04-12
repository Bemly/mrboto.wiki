# Testing

## Test Infrastructure

All tests are Android instrumented tests in `app/src/androidTest/kotlin/moe/bemly/mrboto/`.

### MrbotoTestRule

JUnit Rule that provides a fresh MRuby instance per test:

```kotlin
@get:Rule
val mrbotoRule = MrbotoTestRule()

private val mruby: MRuby
    get() = mrbotoRule.mruby
```

Each test:
1. Creates new `MRuby()` instance
2. Calls `registerAndroidClasses()`
3. Loads all 5 core Ruby scripts
4. Overrides `_app_context` with the test Context (since `ActivityThread.currentApplication()` returns null in instrumented tests)
5. Closes VM after test

### Running Tests

```bash
# All tests
./gradlew :mrboto:connectedAndroidTest

# Single class
./gradlew :mrboto:connectedAndroidTest -P android.testInstrumentationRunnerArguments.class=moe.bemly.mrboto.MRubyTest
```

## Test Files

### Core Tests

| File | Tests | Covers |
|---|---|---|
| `MRubyTest.kt` | 14 | `eval`, `version`, `gc`, `isOpen`, `close`, `registerJavaObject`, `lookupJavaObject`, `loadScript` |
| `ErrorHandlingTest.kt` | 15 | Syntax errors, runtime errors, nil eval, invalid registry IDs, closed VM |

### Bridge Tests

| File | Tests | Covers |
|---|---|---|
| `BridgeMethodsTest.kt` | 17 | `_toast`, `_start_activity`, `_get_extra`, `_sp_get/put_int`, `_app_context`, `_dp_to_px`, `_set_on_click`, `_set_content_view`, `_create_view`, `_run_on_ui_thread`, `_java_object_for`, `_call_java_method` |
| `RegistryStressTest.kt` | 6 | Sequential IDs, object retrieval, 4096 capacity limit, overflow rejection, invalid IDs |

### Ruby DSL Tests

| File | Tests | Covers |
|---|---|---|
| `LayoutConstantsTest.kt` | 16 | `MATCH_PARENT`, `WRAP_CONTENT`, Gravity, Orientation, `dp()` proportionality |
| `ActivityClassTest.kt` | 11 | `Mrboto::Activity` instantiation, content_view, title, lifecycle hooks |
| `WidgetsTest.kt` | 22 | Widget creation, attributes, nesting, `JAVA_CLASS_MAP`, `View.from_registry` |
| `CallbackDispatchTest.kt` | 8 | `register_callback`, `dispatch_callback`, `dispatch_text_changed`, `dispatch_checked` |
| `HelpersTest.kt` | 10 | `toast`, SharedPreferences, `package_name` |

### Lifecycle Tests

| File | Tests | Covers |
|---|---|---|
| `LifecycleDispatchTest.kt` | 7 | `dispatchLifecycle`, accessors, lifecycle hooks, hook ordering |

## Test Pattern

```kotlin
@Test
fun `some behavior`() {
    val result = mruby.eval("some_ruby_code")
    assertEquals("expected", result)
}
```

For tests requiring an Activity context:

```kotlin
private fun setupActivity() {
    val actId = mruby.registerJavaObject(mrbotoRule.context)
    mruby.eval("Mrboto.current_activity_id = $actId")
    mruby.eval("""
        class TestActivity < Mrboto::Activity
          def on_create(bundle); super; end
        end
        Mrboto.current_activity = TestActivity.new(Mrboto.current_activity_id)
    """.trimIndent())
}
```

## New Tests for C Bridge Methods (v26.4.11)

Three previously stubbed methods are now fully implemented. New tests cover:

### `_call_java_method`

```kotlin
@Test
fun `_call_java_method returns nil for non-existent method`() {
    val id = mruby.registerJavaObject("test")
    val result = mruby.eval("Mrboto._call_java_method($id, 'nonExistent')")
    assertEquals("nil", result)
}

@Test
fun `_call_java_method invokes toString on String object`() {
    val id = mruby.registerJavaObject("hello")
    val result = mruby.eval("Mrboto._call_java_method($id, 'toString')")
    assertEquals("hello", result)
}

@Test
fun `_call_java_method with integer argument`() {
    val sbId = mruby.registerJavaObject(java.lang.StringBuilder())
    mruby.eval("Mrboto._call_java_method($sbId, 'append', 'hello')")
    val len = mruby.eval("Mrboto._call_java_method($sbId, 'length')")
    assertEquals("5", len)
}
```

### `_java_object_for`

```kotlin
@Test
fun `_java_object_for returns wrapper for valid ID`() {
    val id = mruby.registerJavaObject("test")
    val result = mruby.eval("Mrboto._java_object_for($id)")
    assertNotEquals("nil", result)
}

@Test
fun `_java_object_for returns nil for invalid ID`() {
    val result = mruby.eval("Mrboto._java_object_for(99999)")
    assertEquals("nil", result)
}
```

### `_register_object`

```kotlin
@Test
fun `_register_object returns registry ID from wrapper`() {
    val id = mruby.registerJavaObject(Any())
    mruby.eval("obj = Mrboto._java_object_for($id)")
    val result = mruby.eval("Mrboto._register_object(obj)")
    assertEquals(id.toString(), result)
}
```
