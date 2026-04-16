# mrboto

将 [mruby 3.4.0](https://mruby.org/) 嵌入 Android 应用的轻量级框架，支持 100% Ruby 开发。

[English Version](Home)

## 截图

![mrboto Demo](https://github.com/Bemly/mrboto/raw/master/screenshot/1.jpg)

## 架构

三层架构：

| 层级 | 语言 | 职责 |
|---|---|---|
| C JNI 桥接 | C | 嵌入 mruby，将 Ruby 调用桥接到 Android Java API |
| Kotlin 封装 | Kotlin | 管理 mruby VM 生命周期、Java 对象注册表、事件监听器 |
| Ruby DSL | Ruby | 面向用户的 DSL：UI、生命周期、辅助函数 |

详见 [架构](Architecture-zh)。

## Maven 坐标

```
moe.bemly.mrboto:mrboto:26.4.17
```

## 快速开始

### 1. 添加依赖

```kotlin
// build.gradle.kts
dependencies {
    implementation("moe.bemly.mrboto:mrboto:26.4.17")
}
```

### 2. 配置 Application

```xml
<!-- AndroidManifest.xml -->
<application
    android:name="moe.bemly.mrboto.MrbotoApplication"
    ...>
```

### 3. 创建 Activity

```kotlin
class MainActivity : MrbotoActivityBase() {
    override fun getScriptPath() = "main_activity.rb"
}
```

### 4. 编写 Ruby UI

```ruby
# src/main/assets/main_activity.rb
class MainActivity < Mrboto::Activity
  def on_create(bundle)
    super
    self.title = "Hello mrboto"
    self.content_view = linear_layout(orientation: :vertical, padding: 16) {
      text_view(text: "你好", text_size: 20)
      button(text: "点击我") {
        toast("来自 mruby 的问候！")
      }
    }
  end
end
Mrboto.register_activity_class(MainActivity)
```

## API 参考

| 文档 | 内容 |
|---|---|
| [Kotlin API](Kotlin-API-zh) | `MRuby`、`MrbotoApplication`、`MrbotoActivityBase` |
| [Ruby DSL](Ruby-DSL-zh) | 所有 Ruby 类、模块、顶层方法 |
| [C 桥接](C-Bridge-zh) | 原生方法签名、注册表 |
| [架构](Architecture-zh) | 三层架构概述 |

### Ruby DSL 亮点

45 种控件、SQLite CRUD、HTTP 客户端、文件操作、剪贴板、通知、权限、动画、Shell 命令、Intent/URL Scheme、协程/定时器、文件编码/目录、无障碍服务、截屏/录屏、手势、悬浮窗、找色、图片处理、事件监听、设备控制（音量/亮度/震动）、传感器（陀螺仪/加速度计/距离）、摄像头、界面信息、多线程/原子操作等。详见 [Ruby DSL](Ruby-DSL-zh)。 |

## 技术栈

| 组件 | 版本 |
|---|---|
| mruby | 3.4.0 |
| Android NDK | r29 |
| minSdk | API 33 |
| targetSdk | API 36 |
| AGP | 9.1.0 |
| CMake | 4.1.2 |
