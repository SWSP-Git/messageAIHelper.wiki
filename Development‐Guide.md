# 开发者指南 (Development Guide)

欢迎参与 `messageAIHelper` 的开发！本指南将帮助您快速搭建本地开发环境并运行项目。
Welcome to `messageAIHelper` development! This guide will help you quickly set up your local environment and run the project.

## 🛠️ 开发环境要求 (Development Environment Requirements)

在开始之前，请确保您的电脑已安装以下工具：
Before starting, please ensure your computer has the following tools installed:

| 工具 (Tool) | 版本要求 (Version) | 说明 (Notes) |
| :--- | :--- | :--- |
| **Android Studio** | 最新稳定版 (Latest Stable) | 推荐使用最新版以获得最佳体验。 (Recommended for the best experience.) |
| **JDK** | 17 或更高 (17 or higher) | Android Studio 自带的 JBR 即可。 (The bundled JBR in Android Studio works.) |
| **Kotlin** | 1.9+ | 项目使用 Kotlin 编写。 (The project is written in Kotlin.) |
| **Gradle** | 8.0+ | 使用 Gradle Kotlin DSL 进行构建。 (Uses Gradle Kotlin DSL for building.) |
| **Android SDK** | API 26+ | 最低支持 Android 8.0。 (Minimum supported Android version is 8.0.) |

## 📥 获取代码与编译 (Get the Code & Build)

1. **Fork** 本仓库到您的 GitHub 账号下。
   **Fork** this repository to your GitHub account.
2. 使用 Android Studio 的 `File -> New -> Project from Version Control`，克隆您 Fork 后的仓库。
   Use Android Studio's `File -> New -> Project from Version Control` to clone your forked repository.
3. 等待 Android Studio 自动执行 **Gradle Sync**。如果卡在下载依赖，建议配置国内镜像源。
   Wait for Android Studio to perform **Gradle Sync**. If it gets stuck downloading dependencies, configuring a mirror source is recommended.
4. 连接您的 Android 手机（需开启 USB 调试），或启动模拟器。
   Connect your Android phone (enable USB debugging) or start an emulator.
5. 点击 Android Studio 顶部的 **绿色三角形 `Run 'app'`** 按钮进行编译安装。
   Click the **green triangle `Run 'app'`** button at the top of Android Studio to compile and install.

## 📂 核心代码结构 (Core Code Structure)

| 文件 (File) | 说明 (Description) |
| :--- | :--- |
| `MainActivity.kt` | 主界面逻辑，处理配置读取、UI 交互与权限申请。 (Main UI logic, handling config loading, UI interaction, and permission requests.) |
| `SettingsActivity.kt` | “更多设置”页面的逻辑（定时开关、Webhook 配置等）。 (Logic for the "More Settings" page: schedule switches, Webhook config, etc.) |
| `QQNotificationListener.kt` | **核心服务**：负责监听系统通知、调用 AI 接口、解析结果并写入日历。 (Core Service: Responsible for listening to notifications, calling AI APIs, parsing results, and writing to the calendar.) |
| `WebhookServer.kt` | 内置的 NanoHTTPD 服务器，用于接收局域网内的 HTTP 指令。 (Built-in NanoHTTPD server for receiving HTTP commands from the LAN.) |

## 🧪 本地调试与测试 (Local Debugging & Testing)

1. **授予权限**：首次运行 App 时，务必授予 **日历权限** 和 **通知使用权**。如果不授予通知使用权，服务将无法捕获任何消息。
   **Grant Permissions**: When running the App for the first time, be sure to grant **Calendar Permission** and **Notification Access**. Without Notification Access, the service cannot capture any messages.
2. **配置 API**：在 App 主界面填入您自己的 **API Key** 和 **模型名称** 才能进行云端 AI 测试。
   **Configure API**: Fill in your own **API Key** and **Model Name** in the main UI to test cloud AI.
3. **查看日志**：使用 Android Studio 底部的 **`Logcat`** 面板，过滤关键词 `QQ_AI_HELPER` 可以查看应用运行状态和网络请求结果。
   **View Logs**: Use the **`Logcat`** panel at the bottom of Android Studio. Filter by `QQ_AI_HELPER` to view the app's running status and network request results.
4. **测试 Webhook**：在 App 内开启 Webhook 服务后，可以使用 Postman 或 curl 在局域网内发送测试请求：
   **Test Webhook**: After enabling the Webhook service in the App, you can use Postman or curl to send test requests within the LAN:
   ```bash
   curl "http://<手机IP>:8080/?token=<您的Token>&msg=明天下午3点开会"
💡 开发建议与注意事项 (Tips & Notes)

· ⚠️ 隐私安全：绝对不要将包含真实 API Key、个人邮箱授权码的代码提交到 GitHub。建议在提交前全局搜索 apiKey 或 sk- 进行排查。
  ⚠️ Privacy & Security: NEVER commit code containing real API Keys or personal email authorization codes to GitHub. It is recommended to search globally for apiKey or sk- before committing.
· 代码风格：请遵循 Kotlin 官方的代码风格，保持命名规范，并在复杂的逻辑处添加清晰的注释。
  Code Style: Please follow the official Kotlin code style, maintain naming conventions, and add clear comments in complex logic areas.
· 提交前检查：在发起 Pull Request 前，请确保项目可以正常编译运行，且没有明显的红色报错。
  Pre-commit Check: Before submitting a Pull Request, ensure the project compiles and runs correctly without obvious red errors.