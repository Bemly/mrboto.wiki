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
Mrboto._sp_get_int(ctx_id, name, key, default_val)    # stub, returns nil
Mrboto._sp_put_int(ctx_id, name, key, value)          # stub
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

```ruby
# Dialog
show_dialog("Title", "Message", ["OK", "Cancel"])

# Snackbar
show_snackbar(@my_view, "Snackbar message!", :short)

# PopupMenu
show_popup_menu(@my_button, ["Item 1", "Item 2", "Item 3"])
```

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

```ruby
# Example usage
@my_view.fade_in(500)
@my_view.animate_translate(0.0, 0.0, 100.0, 0.0, 300)
@my_view.pulse(1.3, 200)
@my_view.clear_animation

puts "Size: #{@my_view.width} x #{@my_view.height}"
@my_view.hide
```

---

## Helpers

### Top-level Methods

| Method | Description |
|---|---|
| `toast(message, duration = :short)` | Show toast. Duration: `:short` or `:long` |
| `dialog(title, message, buttons = nil)` | Show AlertDialog |
| `snackbar(view_id, message, duration = :short)` | Show Snackbar by view registry ID |
| `popup_menu(view_id, items)` | Show PopupMenu by view registry ID |
| `start_activity(class_name:, package: nil)` | Launch another Activity |
| `start_ruby_activity(script_path:)` | Launch another Ruby Activity |
| `get_extra(key)` | Get Intent extra from current Activity |
| `shared_preferences(name)` | Get SharedPreferences wrapper |
| `run_on_ui_thread { ... }` | Execute block on UI thread |
| `package_name` | Get application package name |
| `load_script(path)` | Load and execute a Ruby script from assets |
| `load_script_source(path)` | Get script source without execution |
| `ruby_eval(code)` | Evaluate a raw Ruby string |

### Animation Helpers

| Method | Description |
|---|---|
| `fade(view_id, from, to, duration = 300)` | Fade animation |
| `fade_in(view_id, duration = 300)` | Fade in |
| `fade_out(view_id, duration = 300)` | Fade out |
| `translate(view_id, from_x, from_y, to_x, to_y, duration = 300)` | Translate animation |
| `scale(view_id, from_x, from_y, to_x, to_y, duration = 300)` | Scale animation |

### Mrboto::Helpers

| Method | Description |
|---|---|
| `Mrboto::Helpers.toast(message, duration)` | Same as top-level toast |
| `Mrboto::Helpers.start_activity(class_name:, package:)` | Same as top-level |
| `Mrboto::Helpers.get_extra(key)` | Same as top-level |
| `Mrboto::Helpers.shared_preferences(name)` | Same as top-level |
| `Mrboto::Helpers.package_name` | Get application package name |
| `Mrboto::Helpers.run_on_ui_thread { ... }` | Same as top-level |
| `Mrboto::Helpers.string_resource(res_id)` | Get string resource by ID |

### Mrboto::SharedPreferences

```ruby
sp = shared_preferences("my_prefs")
sp.put_string("key", "value")
sp.get_string("key", "default")  # => "value"
sp.put_int("count", 42)
sp.get_int("count", 0)           # => nil (stub)
```

| Method | Description |
|---|---|
| `get_string(key, default = nil)` | Get string value |
| `put_string(key, value)` | Set string value, returns `"ok"` |
| `get_int(key, default = 0)` | Get int value (stub, returns nil or default) |
| `put_int(key, value)` | Set int value (stub, returns `"ok"`) |
