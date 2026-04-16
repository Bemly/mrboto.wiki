# Ruby DSL

Complete API reference for the Ruby-side DSL. All modules and classes are loaded from `assets/mrboto/`.

## Core Module

### Mrboto (module)

```ruby
# Accessors
Mrboto.current_activity         # => Mrboto::Activity or nil
Mrboto.current_activity_id      # => Integer (registry ID of wrapped Activity)
Mrboto._app_context             # => Mrboto::JavaObject (Application context)

# Activity Class Registration
Mrboto.register_activity_class(ClassName)  # Register the Activity class for Kotlin instantiation

# Script Loading & Evaluation
Mrboto.load_script(path)                   # Load and execute a Ruby script from assets
Mrboto.load_script_source(path)            # Get script source without execution
Mrboto.ruby_eval(code)                     # Evaluate a raw Ruby string (requires current_activity)
Mrboto._eval(code)                         # Evaluate Ruby code directly in C (no Activity needed, returns raw mrb_value)

# Callback Registry
Mrboto.register_callback { ... }       # => Integer (unique ID)
Mrboto.dispatch_callback(id, *args)    # Execute registered block
Mrboto.dispatch_text_changed(id, text) # Call text change handler
Mrboto.dispatch_checked(id, is_checked) # Call check change handler

# Native Methods (implemented in C via reflection)
Mrboto._toast(context_id, msg, duration)
Mrboto._start_activity(context_id, cls_name)
Mrboto._get_extra(activity_id, key)
Mrboto._sp_get_string(ctx_id, name, key, default_val)
Mrboto._sp_put_string(ctx_id, name, key, value)
Mrboto._sp_get_int(ctx_id, name, key, default_val)
Mrboto._sp_put_int(ctx_id, name, key, value)
Mrboto._app_context                                   # => JavaObject or nil
Mrboto._dp_to_px(value)                               # => Integer
Mrboto._create_view(ctx_id, class_name, attrs)        # => Integer (view registry ID)
Mrboto._set_content_view(activity_id, view_id)
Mrboto._set_on_click(view_id, callback_id)
Mrboto._set_text_watcher(view_id, callback_id)
Mrboto._java_object_for(id)       # => JavaObject or nil
Mrboto._call_java_method(id, name, *args)  # Calls Java method via reflection
Mrboto._string_res(activity_id, res_id)
Mrboto._run_on_ui_thread(activity_id, callback_id)
Mrboto._register_object(obj)      # Extract registry ID from JavaObject wrapper
Mrboto.package_name               # => String (app package name)
```

### Mrboto::JavaObject

Base class for all Java object wrappers.

```ruby
class MyObject < Mrboto::JavaObject; end

# Class methods
Mrboto::JavaObject.from_registry(id)  # => JavaObject or nil (if id is invalid)

# Instance methods
obj._registry_id          # => Integer (JNI GlobalRef ID)
obj.java_object           # => underlying Java object (via _java_object_for)
obj.call_java_method(name, *args)  # Call Java method via _call_java_method
```

---

## Layout Constants

### Mrboto::LayoutParams

| Constant | Value |
|---|---|
| `MATCH_PARENT` | `-1` |
| `FILL_PARENT` | `-1` |
| `WRAP_CONTENT` | `-2` |

### Top-level constants

| Constant | Value |
|---|---|
| `Mrboto::MATCH_PARENT` | `-1` |
| `Mrboto::FILL_PARENT` | `-1` |
| `Mrboto::WRAP_CONTENT` | `-2` |

### Mrboto::Gravity

| Constant | Value |
|---|---|
| `CENTER` | 17 |
| `CENTER_VERTICAL` | 16 |
| `CENTER_HORIZONTAL` | 1 |
| `TOP` | 48 |
| `BOTTOM` | 80 |
| `LEFT` | 3 |
| `RIGHT` | 5 |

### Mrboto::Orientation

| Constant | Value |
|---|---|
| `VERTICAL` | 1 |
| `HORIZONTAL` | 0 |

### `dp(value)`

Convert density-independent pixels to actual pixels using the device's real display metrics.

```ruby
dp(16)   # => ~24 on a xxhdpi device
dp(100)  # => ~150 on a xhdpi device
```

---

## Activity

### Mrboto::Activity

Inherits from `Mrboto::JavaObject`. The class Ruby developers subclass for their screens.

```ruby
class MyActivity < Mrboto::Activity
  def on_create(bundle)
    super  # sets @bundle
    self.title = "My App"
    self.content_view = linear_layout(orientation: :vertical) {
      text_view(text: "Hello")
    }
  end

  def on_resume
    # restore state
  end

  def on_pause
    # save state
  end
end
Mrboto.register_activity_class(MyActivity)
```

### Lifecycle Methods

| Method | Called when |
|---|---|
| `on_create(bundle)` | Activity.onCreate |
| `on_start` | Activity.onStart |
| `on_resume` | Activity.onResume |
| `on_pause` | Activity.onPause |
| `on_stop` | Activity.onStop |
| `on_destroy` | Activity.onDestroy |
| `on_restart` | Activity.onRestart |
| `on_post_create(bundle)` | After onCreate completes |

### Properties

| Method | Description |
|---|---|
| `content_view` | Returns current content View wrapper |
| `content_view=(view)` | Set content view + call native setContentView |
| `set_content_view(view)` | Same as content_view= |
| `title` | Get Activity title |
| `title=(text)` | Set Activity title |
| `bundle` | The Bundle passed to onCreate |

### Methods

| Method | Description |
|---|---|
| `find_view_by_id(id)` | Find view by Android resource ID, returns Mrboto::View or nil |
| `setViewClickListener(view_id, callback_id)` | Bridge to Kotlin side's click listener setup |
| `setTextWatcher(view_id, callback_id)` | Bridge to Kotlin side's text watcher setup |
| `show_dialog(title, message, buttons = nil)` | Show AlertDialog |
| `show_snackbar(view, message, duration = :short)` | Show Snackbar anchored to a view |
| `show_popup_menu(view, items)` | Show PopupMenu with items array |

---

## Widgets

### View Hierarchy

```
Mrboto::JavaObject
  └── Mrboto::View
        ├── Mrboto::TextView
        │     ├── Mrboto::Button
        │     └── Mrboto::EditText
        ├── Mrboto::ImageView
        └── Mrboto::ViewGroup
              ├── Mrboto::LinearLayout
              ├── Mrboto::ScrollView
              ├── Mrboto::RelativeLayout
              └── Mrboto::FrameLayout
```

### Available Widgets

| DSL Method | Java Class |
|---|---|
| `linear_layout` | `android.widget.LinearLayout` |
| `text_view` | `android.widget.TextView` |
| `button` | `android.widget.Button` |
| `edit_text` | `android.widget.EditText` |
| `image_view` | `android.widget.ImageView` |
| `scroll_view` | `android.widget.ScrollView` |
| `relative_layout` | `android.widget.RelativeLayout` |
| `check_box` | `android.widget.CheckBox` |
| `switch_widget` | `android.widget.Switch` |
| `progress_bar` | `android.widget.ProgressBar` |
| `spinner` | `android.widget.Spinner` |
| `radio_group` | `android.widget.RadioGroup` |
| `web_view` | `android.webkit.WebView` |
| `frame_layout` | `android.widget.FrameLayout` |
| `table_layout` | `android.widget.TableLayout` |
| `seek_bar` | `android.widget.SeekBar` |
| `rating_bar` | `android.widget.RatingBar` |
| `auto_complete_text_view` | `android.widget.AutoCompleteTextView` |
| `search_view` | `android.widget.SearchView` |
| `toolbar` | `androidx.appcompat.widget.Toolbar` |
| `number_picker` | `android.widget.NumberPicker` |
| `date_picker` | `android.widget.DatePicker` |
| `time_picker` | `android.widget.TimePicker` |
| `calendar_view` | `android.widget.CalendarView` |
| `video_view` | `android.widget.VideoView` |
| `chronometer` | `android.widget.Chronometer` |
| `text_clock` | `android.widget.TextClock` |
| `grid_view` | `android.widget.GridView` |
| `list_view` | `android.widget.ListView` |
| `nested_scroll_view` | `androidx.core.widget.NestedScrollView` |
| `horizontal_scroll_view` | `android.widget.HorizontalScrollView` |
| `view_pager` | `androidx.viewpager.widget.ViewPager` |
| `view_pager_2` | `androidx.viewpager2.widget.ViewPager2` |
| `tab_layout` | `com.google.android.material.tabs.TabLayout` |
| `view_switcher` | `android.widget.ViewSwitcher` |
| `floating_action_button` | `com.google.android.material.floatingactionbutton.FloatingActionButton` |
| `material_button` | `com.google.android.material.button.MaterialButton` |
| `card_view` | `com.google.android.material.card.MaterialCardView` |
| `text_input_layout` | `com.google.android.material.textfield.TextInputLayout` |
| `text_input_edit_text` | `com.google.android.material.textfield.TextInputEditText` |
| `bottom_navigation_view` | `com.google.android.material.bottomnavigation.BottomNavigationView` |
| `app_bar_layout` | `com.google.android.material.appbar.AppBarLayout` |
| `drawer_layout` | `androidx.drawerlayout.widget.DrawerLayout` |
| `coordinator_layout` | `androidx.coordinatorlayout.widget.CoordinatorLayout` |
| `navigation_view` | `com.google.android.material.navigation.NavigationView` |

### View Attributes

| Attribute | Type | Available on | Description |
|---|---|---|---|
| `id` | Integer | All Views | View ID |
| `enabled` | Boolean | All Views | Enable/disable |
| `visibility` | `:gone`/`:invisible`/Integer | All Views | Visibility state |
| `background_color` | String (hex) / Integer | All Views | Background color |
| `padding` | Integer (dp) | All Views | Uniform padding in dp |
| `gravity` | Symbol / Integer | All Views | Content gravity |

### TextView-specific Attributes

| Attribute | Type | Description |
|---|---|---|
| `text` | String | Text content |
| `text_size` | Float | Text size in SP |
| `text_color` | String (hex) / Integer | Text color |
| `hint` | String | Hint text |

### ImageView-specific Attributes

| Attribute | Type | Description |
|---|---|---|
| `image_resource` | Integer | Drawable resource ID |

### LinearLayout-specific Attributes

| Attribute | Type | Description |
|---|---|---|
| `orientation` | `:vertical`/`:horizontal`/Integer | Layout direction |
| `weight_sum` | Float | Weight sum for children |

### Widget Creation

```ruby
# Inside Activity or any code that includes the DSL
linear_layout(orientation: :vertical, padding: 16) {
  text_view(text: "Hello", text_size: 20)
  button(text: "Click", text_color: "FF0000") {
    toast("Clicked!")
  }
}

# Non-ViewGroup widgets: block becomes on_click handler
button(text: "Toast") { toast("Hello!") }

# Outside DSL (explicit)
Mrboto::Widgets.create_view('android.widget.TextView', { text: "Hello" })
```

### View Event Methods

| Method | Description |
|---|---|
| `View.on_click { \|view_id\| ... }` | Set click handler |
| `button(...) { ... }` | Block shortcut — automatically becomes on_click handler |
| `EditText.on_text_changed { \|text\| ... }` | Set text change handler |
| `View.on_checked_changed { \|is_checked\| ... }` | Set check change handler |

### View Class Methods

| Method | Description |
|---|---|
| `View.from_registry(id)` | Create View wrapper from registry ID (nil if invalid) |
| `View.from_java(jobject)` | Create View wrapper from Java object |

### View Instance Methods

| Method | Description |
|---|---|
| `fade_in(duration = 300)` | Fade in animation |
| `fade_out(duration = 300)` | Fade out animation |
| `animate_translate(from_x, from_y, to_x, to_y, duration = 300)` | Translate animation |
| `animate_scale(from_x, from_y, to_x, to_y, duration = 300)` | Scale animation |
| `slide_in_bottom(duration = 300)` | Slide in from bottom |
| `pulse(factor = 1.2, duration = 200)` | Pulse scale animation |
| `clear_animation` | Clear current animation |
| `width` | Get view width in pixels |
| `height` | Get view height in pixels |
| `visible?` | Check if view is visible |
| `show` | Make view visible |
| `hide` | Hide view (visibility = :gone) |
| `request_focus` | Request focus |
| `perform_click` | Programmatically trigger click |

---

## Helpers

### Top-level Methods

| Method | Description |
|---|---|
| `toast(message, duration = :short)` | Show toast. Duration: `:short` or `:long` |
| `dialog(title, message, buttons = nil)` | Show AlertDialog |
| `snackbar(view_id, message, duration = :short)` | Show Snackbar by view registry ID |
| `popup_menu(view_id, items)` | Show PopupMenu by view registry ID |
| `start_activity(class_name:, package: nil, extras: nil)` | Launch another Activity with optional extras hash |
| `start_ruby_activity(script_path:)` | Launch another Ruby Activity |
| `get_extra(key)` | Get String Intent extra from current Activity |
| `get_extra_int(key)` | Get Integer Intent extra (returns 0 if missing) |
| `get_extra_bool(key)` | Get Boolean Intent extra (returns false if missing) |
| `get_extra_float(key)` | Get Float Intent extra (returns 0.0 if missing) |
| `get_all_extras` | Get all Intent extras as Hash |
| `shared_preferences(name)` | Get SharedPreferences wrapper |
| `run_on_ui_thread { ... }` | Execute block on UI thread |
| `package_name` | Get application package name |
| `string_resource(res_id)` | Get string resource by ID |
| `load_script(path)` | Load and execute a Ruby script from assets |
| `load_script_source(path)` | Get script source without execution |
| `ruby_eval(code)` | Evaluate a raw Ruby string |

### Clipboard (in-memory)

| Method | Description |
|---|---|
| `clipboard_copy(text)` | Copy text to in-memory clipboard |
| `clipboard_paste` | Paste text from in-memory clipboard |
| `clipboard_has_text?` | Check if in-memory clipboard has content |

```ruby
clipboard_copy("Hello")
clipboard_paste        # => "Hello"
clipboard_has_text?    # => true
```

### Permission

| Method | Description |
|---|---|
| `permission_granted?(permission)` | Check if permission is granted (returns Boolean) |
| `request_permission(permission)` | Check single permission (returns Boolean) |
| `request_permissions(array)` | Check multiple permissions (returns Hash {perm => granted}) |

```ruby
if permission_granted?(Mrboto::Helpers::PERMISSION_CAMERA)
  # Camera is available
end

result = request_permissions([
  Mrboto::Helpers::PERMISSION_CAMERA,
  Mrboto::Helpers::PERMISSION_RECORD_AUDIO
])
# result => { "android.permission.CAMERA" => true, ... }
```

#### Permission Constants

| Constant | Value |
|---|---|
| `PERMISSION_CAMERA` | `android.permission.CAMERA` |
| `PERMISSION_INTERNET` | `android.permission.INTERNET` |
| `PERMISSION_RECORD_AUDIO` | `android.permission.RECORD_AUDIO` |
| `PERMISSION_ACCESS_FINE_LOCATION` | `android.permission.ACCESS_FINE_LOCATION` |
| `PERMISSION_ACCESS_COARSE_LOCATION` | `android.permission.ACCESS_COARSE_LOCATION` |
| `PERMISSION_READ_EXTERNAL_STORAGE` | `android.permission.READ_EXTERNAL_STORAGE` |
| `PERMISSION_WRITE_EXTERNAL_STORAGE` | `android.permission.WRITE_EXTERNAL_STORAGE` |
| `PERMISSION_POST_NOTIFICATIONS` | `android.permission.POST_NOTIFICATIONS` |
| `PERMISSION_READ_CONTACTS` | `android.permission.READ_CONTACTS` |
| `PERMISSION_WRITE_CONTACTS` | `android.permission.WRITE_CONTACTS` |
| `PERMISSION_CALL_PHONE` | `android.permission.CALL_PHONE` |
| `PERMISSION_READ_PHONE_STATE` | `android.permission.READ_PHONE_STATE` |
| `PERMISSION_SEND_SMS` | `android.permission.SEND_SMS` |
| `PERMISSION_RECEIVE_SMS` | `android.permission.RECEIVE_SMS` |
| `PERMISSION_READ_SMS` | `android.permission.READ_SMS` |
| `PERMISSION_BODY_SENSORS` | `android.permission.BODY_SENSORS` |
| `PERMISSION_ACTIVITY_RECOGNITION` | `android.permission.ACTIVITY_RECOGNITION` |

### Notification

| Method | Description |
|---|---|
| `notify(id, title, message, channel: "default")` | Show a simple notification |
| `notify_big(id, title, big_text, channel: "default")` | Show a big-text notification |
| `notify_progress(id, title, message, progress, max, channel: "default")` | Show a progress notification |
| `notify_cancel(id)` | Cancel a notification by ID |

```ruby
notify(1, "Download", "File downloading...")
notify_progress(1, "Download", "Downloading...", 50, 100)
notify_cancel(1)
```

### Network

| Method | Description |
|---|---|
| `http_get(url, headers: nil)` | HTTP GET request, returns response body as String |
| `http_post(url, body, headers: nil)` | HTTP POST request, returns response body as String |
| `http_download(url, filepath)` | Download file to local path, returns Boolean |

```ruby
# Simple GET
response = http_get("https://api.example.com/data")

# GET with headers
response = http_get("https://api.example.com/data", headers: { "Authorization" => "Bearer xxx" })

# POST
response = http_post("https://api.example.com/submit", '{"key":"value"}',
                     headers: { "Content-Type" => "application/json" })

# Download
ok = http_download("https://example.com/file.zip", "/data/file.zip")
```

### File Operations

#### Internal Storage

| Method | Description |
|---|---|
| `FileOps.write(name, content)` | Write to internal file, returns Boolean |
| `FileOps.read(name)` | Read internal file, returns String |
| `FileOps.exists?(name)` | Check if internal file exists, returns Boolean |
| `FileOps.delete(name)` | Delete internal file, returns Boolean |
| `FileOps.list(dir = "")` | List files in internal dir, returns Array |
| `FileOps.size(name)` | Get file size in bytes, returns Integer |

#### External Storage

| Method | Description |
|---|---|
| `FileOps.external_write(name, content)` | Write to external file, returns Boolean |
| `FileOps.external_read(name)` | Read external file, returns String |

#### Cache

| Method | Description |
|---|---|
| `FileOps.cache_write(name, content)` | Write to cache file, returns Boolean |
| `FileOps.cache_read(name)` | Read cache file, returns String |

```ruby
include Mrboto::Helpers

FileOps.write("data.txt", "Hello World")
FileOps.read("data.txt")       # => "Hello World"
FileOps.exists?("data.txt")    # => true
FileOps.size("data.txt")       # => 11
FileOps.list                   # => ["data.txt"]
FileOps.delete("data.txt")

FileOps.cache_write("tmp.dat", "cached")
FileOps.cache_read("tmp.dat")  # => "cached"
```

### SQLite

```ruby
db = sqlite_open("my_database")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")

db.insert("users", { "name" => "Alice", "age" => 30 })
db.insert("users", { "name" => "Bob", "age" => 25 })

rows = db.query("SELECT * FROM users WHERE age > ?", [20])
rows.each { |row| puts row["name"] }

db.update("users", { "age" => 31 }, "name = 'Alice'")
db.delete("users", "age < 25")

db.close
```

#### SQLiteDB Instance Methods

| Method | Description |
|---|---|
| `execute(sql)` | Execute DDL/DML statement, returns Boolean |
| `insert(table, values_hash)` | Insert row, returns last insert ID (Integer) |
| `query(sql)` | Execute SELECT, returns Array of Hashes |
| `raw_query(sql)` | Same as query |
| `update(table, values_hash, where_clause)` | Update rows, returns affected count |
| `delete(table, where_clause)` | Delete rows, returns deleted count |
| `close` | Close database |

### Animation Helpers

| Method | Description |
|---|---|
| `fade(view_id, from, to, duration = 300)` | Fade animation |
| `fade_in(view_id, duration = 300)` | Fade in |
| `fade_out(view_id, duration = 300)` | Fade out |
| `translate(view_id, from_x, from_y, to_x, to_y, duration = 300)` | Translate animation |
| `scale(view_id, from_x, from_y, to_x, to_y, duration = 300)` | Scale animation |
| `slide_in_bottom(view_id, duration = 300)` | Slide in from bottom |
| `pulse(view_id, factor = 1.2, duration = 200)` | Pulse scale animation |

### Mrboto::Helpers (Module Methods)

All top-level methods are also available as module methods:

| Method | Description |
|---|---|
| `Mrboto::Helpers.toast(message, duration)` | Show toast |
| `Mrboto::Helpers.start_activity(...)` | Launch Activity |
| `Mrboto::Helpers.get_extra(key)` | Get Intent extra |
| `Mrboto::Helpers.get_extra_int(key)` | Get Int Intent extra |
| `Mrboto::Helpers.get_extra_bool(key)` | Get Bool Intent extra |
| `Mrboto::Helpers.get_extra_float(key)` | Get Float Intent extra |
| `Mrboto::Helpers.get_all_extras` | Get all extras as Hash |
| `Mrboto::Helpers.shared_preferences(name)` | Get SharedPreferences |
| `Mrboto::Helpers.package_name` | Get package name |
| `Mrboto::Helpers.run_on_ui_thread { ... }` | Run on UI thread |
| `Mrboto::Helpers.string_resource(res_id)` | Get string resource |
| `Mrboto::Helpers.clipboard_copy(text)` | Copy to clipboard |
| `Mrboto::Helpers.clipboard_paste` | Paste from clipboard |
| `Mrboto::Helpers.clipboard_has_text?` | Check clipboard |
| `Mrboto::Helpers.permission_granted?(perm)` | Check permission |
| `Mrboto::Helpers.request_permission(perm)` | Check single permission |
| `Mrboto::Helpers.request_permissions(array)` | Check multiple permissions |
| `Mrboto::Helpers.notify(...)` | Show notification |
| `Mrboto::Helpers.notify_cancel(id)` | Cancel notification |
| `Mrboto::Helpers.sqlite_open(name)` | Open SQLite database |
| `Mrboto::Helpers.http_get(url)` | HTTP GET |
| `Mrboto::Helpers.http_post(url, body)` | HTTP POST |
| `Mrboto::Helpers.http_download(url, path)` | Download file |

### Mrboto::SharedPreferences

```ruby
sp = shared_preferences("my_prefs")
sp.put_string("key", "value")
sp.get_string("key", "default")  # => "value"
sp.put_int("count", 42)
sp.get_int("count", 0)           # => 42
```

| Method | Description |
|---|---|
| `get_string(key, default = nil)` | Get string value |
| `put_string(key, value)` | Set string value, returns `"ok"` |
| `get_int(key, default = 0)` | Get int value |
| `put_int(key, value)` | Set int value, returns `"ok"` |
