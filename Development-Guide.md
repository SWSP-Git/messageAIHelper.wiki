# 开发者指南 (Development Guide)

欢迎参与 `messageAIHelper` 的开发！本指南将帮助您快速搭建本地开发环境并运行项目。

Welcome to `messageAIHelper` development! This guide will help you quickly set up your local environment and run the project.

## 🛠️ 开发环境要求 (Development Environment Requirements)

在开始之前，请确保您的电脑已安装以下工具：

Before starting, please ensure your computer has the following tools installed:

| 工具 (Tool) | 版本要求 (Version) | 说明 (Notes) |
| :--- | :--- | :--- |
| **Android Studio** | 最新稳定版 (Latest Stable) | 推荐使用最新版以获得最佳体验。 (Recommended for the best experience.) |
| **JDK** | **17 或更高（推荐 21）** | AGP 9.x 要求 JDK 17+；Android Studio 自带的 JBR 即可。 (AGP 9.x requires JDK 17+; the bundled JBR works.) |
| **Kotlin** | 2.0+ | 项目使用 Kotlin 编写。 (The project is written in Kotlin.) |
| **Gradle** | **9.6.0**（Wrapper 已内置） | 使用 Gradle Kotlin DSL + 版本目录 (Version Catalog)。 (Uses Gradle Kotlin DSL + Version Catalog.) |
| **Android SDK** | **compileSdk 37 / minSdk 26** | 最低支持 Android 8.0。 (Minimum supported Android version is 8.0.) |

> ⚠️ **Windows 用户注意**：若系统用户名包含**非 ASCII 字符（如中文）**，Gradle 运行单元测试时可能报
> `ClassNotFoundException: worker.org.gradle.process.internal.worker.GradleWorkerMain`。
> 解决办法是把 Gradle 用户目录指向纯英文路径：
> ```bat
> setx GRADLE_USER_HOME "D:\gradle-cache"
> ```
> 并（可选）把原 `%USERPROFILE%\.gradle` 下的 `wrapper` 与 `caches` 复制过去，避免重新下载。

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

### 命令行编译 (Command-Line Build)

```bat
:: Windows（JDK 路径按实际调整）
cd /d D:\APP
set "JAVA_HOME=C:\Program Files1\jbr"
gradlew.bat assembleDebug
```

```bash
# macOS / Linux
./gradlew assembleDebug
```

产物位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 📂 核心代码结构 (Core Code Structure)

包名：`com.example.qqaihelper`

### 界面层 (UI)

| 文件 (File) | 说明 (Description) |
| :--- | :--- |
| `HomeActivity.kt` | 主页仪表盘（卡片式入口）。 (Home dashboard with card entries.) |
| `MainActivity.kt` | 配置中心：API、白名单、过滤规则。 (Config Center: API, whitelist, filters.) |
| `SettingsActivity.kt` | 更多设置：保活、定时、Webhook、语言、备份、存储位置。 (More Settings.) |
| `AiOptionsActivity.kt` | AI 与日程设置（三档模式）。 (AI & schedule settings.) |
| `MemoListActivity.kt` | 备忘录列表（重要性过滤）。 (Memo list with importance filter.) |
| `LogViewerActivity.kt` | 应用内日志查看器。 (In-app log viewer.) |
| `BaseActivity.kt` | Activity 基类，统一页面切换动画。 (Base Activity with transitions.) |

### 核心逻辑 (Core Logic)

| 文件 (File) | 说明 (Description) |
| :--- | :--- |
| `QQNotificationListener.kt` | **核心服务**：监听通知 → 过滤 → 调用 AI → 分发写入。 (Core Service.) |
| `AiReplyParser.kt` | **纯逻辑**：解析 AI 回复为结构化字段（可单测）。 (Pure parser for AI reply.) |
| `MemoParser.kt` | **纯逻辑**：备忘录文本切分 / 字段提取（含多行「原文」）/ 重要性过滤（可单测）。 (Pure parser for memos.) |
| `MessageFilter.kt` | **纯逻辑**：关键词过滤（AND / OR）与包名映射（可单测）。 (Pure keyword filter.) |
| `ScheduleWindow.kt` | **纯逻辑**：定时开关时间窗口判断（含跨零点，可单测）。 (Pure schedule window.) |
| `localllm/` (模块) | **本地模型插件**：MNN 离线推理 + 插件管理 + 本地 OpenAI 兼容服务。 (Local model plugin module.) |
| `ModelCatalog.kt` | **纯逻辑**：可下载模型清单（可扩展，未来可换远程 manifest）。 (Downloadable model catalog.) |
| `ModelDownloader.kt` | **多线程下载**：Range 分段 + 断点续传 + SHA-256 校验 + 代次隔离。 (Multi-thread downloader.) |
| `DownloadService.kt` | 下载前台服务：通知栏实时进度，避免后台中断。 (Download foreground service.) |
| `StorageHelper.kt` | 存储路径管理（外部优先，私有降级）。 (Storage path manager.) |
| `DataExporter.kt` / `DataImporter.kt` | ZIP 备份导出 / 导入。 (ZIP backup export/import.) |
| `WebhookServer.kt` | 内置 NanoHTTPD 服务器（局域网 HTTP 投递）。 (Built-in NanoHTTPD server.) |
| `KeepAliveService.kt` / `PixelWindowManager.kt` / `BootReceiver.kt` | 后台保活三件套。 (Keep-alive trio.) |
| `AppLogger.kt` | 全局日志工具。 (Global logger.) |
| `LocaleHelper.kt` | 语言管理。 (Language management.) |

> 🧩 **架构分层**详见 [Architecture](Architecture)。解析与过滤组件（`AiReplyParser` / `MemoParser` / `MessageFilter` / `ScheduleWindow`）刻意保持**零 Android 依赖**，以便 JVM 单元测试。

## 🧪 本地调试与测试 (Local Debugging & Testing)

### 1. 授予权限 (Grant Permissions)

首次运行 App 时，务必授予 **日历权限** 和 **通知使用权**。如果不授予通知使用权，服务将无法捕获任何消息。

When running the App for the first time, be sure to grant **Calendar Permission** and **Notification Access**. Without Notification Access, the service cannot capture any messages.

### 2. 配置 API (Configure API)

在 App 主界面填入您自己的 **API Key** 和 **模型名称** 才能进行云端 AI 测试。

Fill in your own **API Key** and **Model Name** in the main UI to test cloud AI.

### 3. 查看日志 (View Logs)

两种方式：

- **App 内**：「主页 → 运行日志」，无需电脑，支持一键分享为 .txt
- **Android Studio**：`Logcat` 面板过滤关键词 `QQ_AI_HELPER`

### 4. 运行单元测试 (Run Unit Tests)

```bat
gradlew.bat testDebugUnitTest
```

当前覆盖：

| 测试类 (Test Class) | 用例数 | 覆盖 (Coverage) |
| :--- | :--- | :--- |
| `AiReplyParserTest` | 16 | AI 回复字段提取、默认值回退、时间格式边界、单行输入边界 |
| `MemoParserTest` | 22 | 备忘录切分、字段提取、重要性兼容、过滤、多行「原文」完整性、分类字段 |
| `MessageFilterTest` | 13 | 关键词过滤（AND / OR）、包名映射、格式容错 |
| `ScheduleWindowTest` | 8 | 时间窗口判断，含跨零点区间 |

共 **60 个用例**，均为**纯 JVM 测试**，无需真机或模拟器，秒级完成。测试报告位于 `app/build/reports/tests/testDebugUnitTest/index.html`。

CI（GitHub Actions）在每次 push / PR 时会自动运行测试与编译。

### 5. 测试 Webhook (Test Webhook)

在 App 内开启 Webhook 服务后，可以使用 Postman 或 curl 在局域网内发送测试请求：

```bash
curl "http://<手机IP>:8080/?token=<您的Token>&msg=明天下午3点开会"
```

### 6. 本地模型模块 (Local Model Module)

本地推理由独立的 `localllm` 模块提供（Gradle library），基于 MNN 引擎。

- **入口 API**：`LocalLlmManager`（插件查询 / 加载 / 服务生命周期）
- **插件管理**：`PluginManager`（zip 安装 / 列表 / 删除 / 自动搜寻）
- **本地服务**：`LocalLlmServer`（`127.0.0.1:8090` 上的 OpenAI 兼容接口）
- **JNI 桥**：`LocalLlmEngine` + `cpp/llm_jni.cpp`；原生库为预编译产物（`jniLibs/arm64-v8a/`）
- **提示词模板可配置**：`llm_jni.cpp` 从插件 `model/config.json` 读取可选字段 `prompt_template` / `prompt_template_no_system` / `eos_token`，未提供则回退 Qwen2.5 ChatML 格式。**新增不同对话格式的模型无需改代码**，只需在插件中声明模板。

> 🔧 **重新编译原生库**（仅在修改 `llm_jni.cpp` 时需要，平时用仓库内预编译 `.so`）：
> 需 Android **NDK** + **cmake** + **ninja** + **MNN 源码**（含 `include/` 与 `transformers/llm/engine/include/`）。
> ```bat
> cmake -S localllm/src/main/cpp -B build-ll ^
>   -G Ninja ^
>   -DCMAKE_TOOLCHAIN_FILE=<NDK>/build/cmake/android.toolchain.cmake ^
>   -DCMAKE_BUILD_TYPE=Release -DANDROID_ABI=arm64-v8a -DANDROID_PLATFORM=android-26 ^
>   -DANDROID_STL=c++_shared ^
>   -DMNN_ROOT=<MNN源码根> -DMNN_LIB_DIR=localllm/src/main/jniLibs/arm64-v8a
> cmake --build build-ll
> ```
> 产物 `liblocalllm.so` 拷入 `localllm/src/main/jniLibs/arm64-v8a/` 覆盖即可。

> 🗑️ **移除本地模型功能**：删除 `localllm/` 目录 + `settings.gradle.kts` 的 `include(":localllm")` + `app/build.gradle.kts` 的 `implementation(project(":localllm"))`。

### 7. 模型下载模块 (Model Download Module)

应用内下载模型（无需手动导入），核心在 app 模块的 3 个文件：

- **`ModelCatalog.kt`**：可下载模型清单。**三级来源**：远程 manifest（仓库根 `models.json`）→ 本地缓存（TTL 6h）→ 内置兜底。`refresh(context, force)` 拉取，`all()` 读取（签名不变）。**新增模型无需发版**，改 `models.json` 即可。
- **`ModelDownloader.kt`**：多线程下载引擎。
  - 用 N 个（1–64，默认 12）并发 `Range` 请求分段下载
  - **强制 HTTP/1.1**（`.protocols(listOf(HTTP_1_1))`）——HTTP/2 多路复用会共享带宽，加线程无效
  - **代次隔离**（`generation`）：每次 start 递增，旧协程立即退出，避免切换线程数时数组越界
  - **断点续传**：各段进度持久化到 `.part.progress`
  - **SHA-256 校验** + 下载完成自动安装
- **`DownloadService.kt`**：前台服务，通知栏实时进度，避免后台中断。

> ⚠️ **下载源**：当前使用 **ModelScope 国内 CDN**（`modelscope.cn/.../resolve/master/...`）。
> 该源支持 `Range`（返回 206）且免鉴权，但**对空 User-Agent 返回 403**，因此代码中带浏览器 UA。
> 更换模型时，只需更新 `ModelCatalog` 中的 `url` 与 `sha256`。

## 💡 开发建议与注意事项 (Tips & Notes)

- ⚠️ **隐私安全**：绝对不要将包含真实 API Key、个人邮箱授权码的代码提交到 GitHub。建议在提交前全局搜索 `apiKey` 或 `sk-` 进行排查。
  ⚠️ **Privacy & Security**: NEVER commit code containing real API Keys or personal email authorization codes to GitHub. It is recommended to search globally for `apiKey` or `sk-` before committing.
- 📐 **代码风格**：请遵循 Kotlin 官方代码风格，保持命名规范，并在复杂逻辑处添加清晰的中文注释。
  **Code Style**: Follow the official Kotlin code style, maintain naming conventions, and add clear Chinese comments in complex logic.
- ✅ **提交前检查**：确保项目**零警告零错误**编译通过，且新增逻辑有对应的单元测试。
  **Pre-commit Check**: Ensure the project compiles with **zero warnings and errors**, and new logic has corresponding unit tests.
- 🧪 **可测性优先**：新增纯逻辑（解析、过滤、计算）时，优先抽离为**不依赖 Android API** 的对象，便于单测。

---

*最后更新 / Last Updated: 2026-10-07*

