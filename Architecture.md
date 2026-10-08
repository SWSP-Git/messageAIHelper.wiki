# 技术架构设计 (Architecture Design)

本项目采用 **“事件驱动 + 策略模式”** 的本地化架构。App 在手机本地完成消息捕获、过滤、AI 解析和日历/备忘录写入，保证隐私安全，同时通过接口设计预留了云端与本地模型的扩展能力。

This project adopts a **"Event-Driven + Strategy Pattern"** localized architecture. The app completes message capture, filtering, AI parsing, and calendar/memo writing locally on the phone, ensuring privacy and security while reserving scalability for cloud and local models through interface design.

## 🏗️ 全局架构图 (Global Architecture Diagram)

```mermaid
graph TD
    A[系统通知栏 (System Notifications)] -->|QQ/微信/钉钉| B(NotificationListener 监听层)
    B --> C{白名单与关键词过滤 (Filter)}
    C -->|不通过| D[丢弃消息 (Discard)]
    C -->|通过| E[防抖与去重 (Debounce)]

    E --> F(核心处理引擎 (Core Engine))

    F --> G[AI 处理策略 (AI Strategy)]
    G -->|云端 API| H(OkHttp 网络请求 / HTTP1.1 (Cloud API))
    G -->|本地模型| I(localllm 插件 · MNN 引擎 (Local Model))

    H --> J{AiReplyParser 回复解析层 (Parse Reply)}
    I --> J

    I --> I1[LocalLlmManager 总控]
    I1 --> I2[PluginManager 插件管理]
    I1 --> I3[LocalLlmServer · 127.0.0.1:8090 OpenAI 兼容]
    I1 --> I4[LocalLlmEngine · JNI 桥]
    I4 --> I5[libMNN.so + liblocalllm.so]
    I2 --> I6[(插件 zip: plugin.json + 模型权重)]

    J -->|类型=日程 (Schedule)| K(CalendarContract 写入层)
    J -->|类型=备忘 (Memo)| L[MemoParser 文本解析层 (Memo Parser)]

    L --> M(纯文件存储 (File Storage))
    M --> M1[外部 Download 目录优先 (External-first)]
    M --> M2[私有目录降级 (Private fallback)]

    M1 --> N[App 内备忘列表 (In-App Memo List)]
    M2 --> N

    O[WebhookServer 服务器层 (NanoHTTPD)] --> F
    P[局域网/外部设备 (LAN Devices)] --> O

    K --> Q[手机系统日历 (System Calendar)]

    R[ModelCatalog 模型清单] --> S[ModelDownloader 多线程下载]
    S -->|Range 分段 + SHA-256| T[ModelScope CDN 国内源]
    S --> U[DownloadService 前台服务]
    S --> I2[PluginManager 安装插件]
```

## 🧩 分层说明 (Layered Design)

| 层 (Layer) | 组件 (Components) | 职责 (Responsibility) |
| :--- | :--- | :--- |
| **监听层 (Listener)** | `QQNotificationListener` | 监听系统通知、防抖去重、调度 AI 请求；过滤与定时判断委托给纯逻辑组件 |
| **网络层 (Network)** | OkHttp 4.x（仅 HTTP/1.1） | 调用兼容 OpenAI 格式的 AI 接口；云端 `readTimeout=90s` / `callTimeout=110s`；启用本地模型时放宽至 `readTimeout=300s` / `callTimeout=310s` |
| **解析层 (Parser)** | `AiReplyParser`、`MemoParser` | **纯逻辑、零 Android 依赖**，可 JVM 单元测试；负责把 AI 回复与备忘录文本转为结构化数据 |
| **纯逻辑组件 (Pure Logic)** | `MessageFilter`、`ScheduleWindow` | 关键词过滤（AND / OR）、包名 ↔ 显示名映射、定时窗口判断（含跨零点）；零 Android 依赖，可单测 |
| **存储层 (Storage)** | `StorageHelper`、`DataExporter`、`DataImporter` | 备忘录外部存储优先、失败降级私有；ZIP 备份导出/导入 |
| **服务层 (Service)** | `WebhookServer`、`KeepAliveService`、`PixelWindowManager` | 局域网 HTTP 投递、后台保活、1 像素悬浮窗 |
| **本地模型层 (Local LLM)** | `localllm` 模块：`LocalLlmManager`、`PluginManager`、`LocalLlmServer`、`LocalLlmEngine` | MNN 引擎离线推理；插件化模型分发；**提示词模板可配置**（适配不同模型的对话格式）；在 `127.0.0.1:8090` 暴露 OpenAI 兼容接口 |
| **模型下载层 (Download)** | `ModelCatalog`、`ModelDownloader`、`DownloadService` | 可扩展模型清单（当前 6 个）；多线程 Range 分段下载（1–64 线程、断点续传、SHA-256 校验）；前台服务保活与进度通知；国内源（ModelScope CDN） |
| **UI 层 (UI)** | `HomeActivity`、`MainActivity`、`SettingsActivity`、`MemoListActivity` 等 | 卡片式界面、中英双语、重要性过滤 |

## 🔬 解析层可测性设计 (Testable Parser Design)

v1.1.3 起，核心解析与过滤逻辑从 Android 组件中**抽离为纯 Kotlin 对象**，以获得可测试性：

```
QQNotificationListener (Android 组件)
        │
        ├─► MessageFilter.shouldProcess(sourceApp, text, rules)   // 关键词过滤
        ├─► ScheduleWindow.isWithin(now, start, end)              // 定时窗口
        ├─► AiReplyParser.parse(aiReply) ──► ParsedReply
        │        (发送人/类型/摘要/关键信息/重要性/建议/待办/待办时间)
        │
        └─► 写日历 + 归档备忘（日程类双写）/ 仅归档备忘（备忘类）

MemoListActivity / MemoAdapter (Android 组件)
        │
        └─► MemoParser (splitMemos / extract / extractMultiline / importance / filter)
```

**好处**：解析逻辑可在 JVM 上秒级测试，无需真机或模拟器；改提示词或字段格式时能立即发现回归。

**Benefits**: Parsing logic can be tested on the JVM in seconds without a device or emulator; regressions are caught immediately when prompts or field formats change.

## 🧪 测试策略 (Testing Strategy)

| 测试类 (Test Class) | 用例数 | 覆盖 (Coverage) |
| :--- | :--- | :--- |
| `AiReplyParserTest` | 16 | AI 回复字段提取、默认值回退、时间格式边界、**单行输入边界** |
| `MemoParserTest` | 22 | 备忘录切分、字段提取、**重要性兼容（老数据默认「中」）**、过滤、**多行「原文」完整性**、分类字段 |
| `MessageFilterTest` | 13 | 关键词过滤（AND / OR）、包名映射、格式容错 |
| `ScheduleWindowTest` | 8 | 时间窗口判断，重点覆盖**跨零点区间** |

共 **60 个用例**，全部为纯 JVM 测试，无需真机。测试在 CI（GitHub Actions）中随每次 push / PR 自动运行。

Tests run automatically on every push / PR via GitHub Actions CI.

## 🤖 本地模型插件架构 (Local Model Plugin Architecture)

v1.2.0 起支持**离线本地推理**：模型以 `.zip` 插件形式分发，与主 App 解耦。

Since v1.2.0, **offline local inference** is supported: models are distributed as `.zip` plugins, decoupled from the main app.

### 模块结构 (Module Structure)

```
localllm/ (Gradle library，可整体删除以移除本地模型功能)
├── LocalLlmManager.kt   总控 API（插件查询 / 加载 / 服务生命周期）
├── PluginManager.kt     插件管理（zip 安装 / 列表 / 删除 / 当前选中 / 自动搜寻）
├── LocalLlmServer.kt    127.0.0.1:8090 上的 OpenAI 兼容服务
├── LocalLlmEngine.kt    JNI 桥（load / chat / release）
├── cpp/llm_jni.cpp      MNN LLM 的 JNI 封装
└── jniLibs/arm64-v8a/   libMNN.so / liblocalllm.so / libc++_shared.so
```

### 插件包格式 (Plugin Package Format)

插件是一个 `.zip`，根目录必须含 `plugin.json`（这是"特有标签"，自动搜寻据此识别）：

```
plugin.json            # 清单：id / name / version / abi / engine / entry
model/
  ├── config.json      # MNN 推理配置（由 entry 指向）
  ├── llm.mnn
  ├── llm.mnn.weight
  ├── llm_config.json
  └── tokenizer.txt
```

`plugin.json` 示例：

```json
{
  "id": "qwen2.5-1.5b-mnn",
  "name": "Qwen2.5 1.5B Instruct (MNN 4bit)",
  "version": "1.0.0",
  "abi": "arm64-v8a",
  "engine": "mnn-llm-3.6.1",
  "entry": "model/config.json"
}
```

### 提示词模板可配置 (Configurable Prompt Template)

不同模型的对话格式不同（Qwen 用 `<|im_start|>`、DeepSeek 用 `<｜User｜>` 等）。
为避免 JNI 层硬编码，`model/config.json` 可提供以下**可选**字段：

| 字段 (Field) | 说明 (Description) |
| :--- | :--- |
| `prompt_template` | 含系统提示的模板，占位符 `{system}` / `{user}` |
| `prompt_template_no_system` | 不含系统提示的模板，占位符 `{user}` |
| `eos_token` | 结束标记（默认 `<|im_end|>`） |

**未提供时回退 Qwen2.5 ChatML 格式**，保证旧插件完全兼容。

示例（DeepSeek-R1）：

```json
{
  "prompt_template": "<｜begin▁of▁sentence｜>{system}<｜User｜>{user}<｜Assistant｜>",
  "prompt_template_no_system": "<｜begin▁of▁sentence｜><｜User｜>{user}<｜Assistant｜>",
  "eos_token": "<｜end▁of▁sentence｜>"
}
```

> 💡 因此新增模型**无需改动 App 代码**，只需按模型格式打包插件并声明模板即可。

### 远程模型清单 (Remote Model Manifest)

模型清单支持**远程动态更新**——维护者只需修改仓库根目录的 `models.json`，App 即可获取新模型，**无需发版**。

`ModelCatalog` 采用**三级来源**（优先级从高到低）：

```
① 远程 manifest（models.json）      ← 最新，可随时增删模型
      ↓ 失败 / 超时
② 本地缓存（filesDir/model_manifest.json，TTL 6h）  ← 离线可用
      ↓ 无缓存
③ 内置清单（builtin，编译进 APK）   ← 永远可用的兜底
```

**关键设计**：

- 多候选地址依次尝试：ModelScope 优先 → GitHub 镜像 → GitHub raw 直连
- `refresh(context, force)` 在 IO 线程拉取，**失败静默不抛异常**
- `all()` / `find()` 签名不变，调用方零改动
- 接入点：`AiOptionsActivity.onResume` 后台异步刷新

`models.json` 格式：

```json
{
  "version": 1,
  "models": [
    { "id": "...", "name": "...", "description": "...",
      "url": "...", "sizeBytes": 123, "sha256": "..." }
  ]
}
```

### 工作流程 (Workflow)

1. **获取模型**（三选一）：
   - **应用内下载**（推荐）：点「⬇️ 下载模型」→ 选模型 + 线程数 → `ModelDownloader` 多线程从 ModelScope CDN 分段下载 → SHA-256 校验 → 自动安装
   - **手动导入**：从文件选择器选 zip
   - **自动搜寻**：扫描 Download / Documents 目录
2. **安装**：解压到 `filesDir/plugins/<id>/`
3. **选中**：可安装多个插件，但同一时刻只有一个"当前插件"（受手机内存限制）
4. **加载**：`LocalLlmManager.ensureLoaded()` 懒加载模型进内存（首次较慢）
5. **推理**：`QQNotificationListener` 检测到启用本地模型时，把请求发往 `http://127.0.0.1:8090/v1/chat/completions`（OpenAI 兼容），主流程无需改协议

### 设计要点 (Design Notes)

- **协议零侵入**：本地服务暴露 OpenAI 兼容接口，主 App 只需切换 base URL
- **可干净移除**：删除 `localllm/` + `settings.gradle.kts` 的 `include(":localllm")` 即可
- **安全**：仅监听回环地址 `127.0.0.1`，不暴露局域网
- **仅 arm64-v8a**：本地推理提供该架构预编译库；其他架构会提示不支持

### 模型下载 (Model Download)

- **国内源**：模型托管于 **ModelScope 国内 CDN**（支持 Range、免鉴权），避免 GitHub 跨境瓶颈
- **多线程分段**：`ModelDownloader` 用 N 个（1–64，默认 12）并发 Range 请求分段下载；强制 **HTTP/1.1** 使每个请求独占 TCP 连接（HTTP/2 多路复用会共享带宽，导致加线程无效）
- **断点续传**：各分段进度持久化到 `.part.progress`，重启可续
- **完整性**：下载后计算 **SHA-256** 与清单比对
- **代次隔离**：每次启动下载递增 `generation`，旧协程检测到变化立即退出（修复切换线程数时的数组越界崩溃）
- **前台服务**：`DownloadService` 在通知栏显示进度，避免后台被中断

---

## 🔐 隐私设计 (Privacy by Design)

- 所有消息在本地处理，仅 AI 解析环节将消息文本发送到**用户自配置**的 API
- API Key 等敏感配置仅存于私有 `SharedPreferences`
- 备忘录存储于外部 Download 目录（用户可直接查看），ZIP 备份含敏感信息需妥善保管
- Webhook 默认关闭，仅局域网可访问，需 Token 鉴权

---

*最后更新 / Last Updated: 2026-10-07*


