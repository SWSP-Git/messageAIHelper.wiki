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
    G -->|本地模型| I(MediaPipe / ONNX (Local Model · 规划中))

    H --> J{AiReplyParser 回复解析层 (Parse Reply)}
    I --> J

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
```

## 🧩 分层说明 (Layered Design)

| 层 (Layer) | 组件 (Components) | 职责 (Responsibility) |
| :--- | :--- | :--- |
| **监听层 (Listener)** | `QQNotificationListener` | 监听系统通知、防抖去重、调度 AI 请求；过滤与定时判断委托给纯逻辑组件 |
| **网络层 (Network)** | OkHttp 4.x（仅 HTTP/1.1） | 调用兼容 OpenAI 格式的云端 AI 接口；`readTimeout=90s`、`callTimeout=110s` |
| **解析层 (Parser)** | `AiReplyParser`、`MemoParser` | **纯逻辑、零 Android 依赖**，可 JVM 单元测试；负责把 AI 回复与备忘录文本转为结构化数据 |
| **纯逻辑组件 (Pure Logic)** | `MessageFilter`、`ScheduleWindow` | 关键词过滤（AND / OR）、包名 ↔ 显示名映射、定时窗口判断（含跨零点）；零 Android 依赖，可单测 |
| **存储层 (Storage)** | `StorageHelper`、`DataExporter`、`DataImporter` | 备忘录外部存储优先、失败降级私有；ZIP 备份导出/导入 |
| **服务层 (Service)** | `WebhookServer`、`KeepAliveService`、`PixelWindowManager` | 局域网 HTTP 投递、后台保活、1 像素悬浮窗 |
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
        └─► 写入日历 或 saveMemo()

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
| `MemoParserTest` | 21 | 备忘录切分、字段提取、**重要性兼容（老数据默认「中」）**、过滤、**多行「原文」完整性** |
| `MessageFilterTest` | 13 | 关键词过滤（AND / OR）、包名映射、格式容错 |
| `ScheduleWindowTest` | 8 | 时间窗口判断，重点覆盖**跨零点区间** |

共 **59 个用例**，全部为纯 JVM 测试，无需真机。测试在 CI（GitHub Actions）中随每次 push / PR 自动运行。

Tests run automatically on every push / PR via GitHub Actions CI.

## 🔐 隐私设计 (Privacy by Design)

- 所有消息在本地处理，仅 AI 解析环节将消息文本发送到**用户自配置**的 API
- API Key 等敏感配置仅存于私有 `SharedPreferences`
- 备忘录存储于外部 Download 目录（用户可直接查看），ZIP 备份含敏感信息需妥善保管
- Webhook 默认关闭，仅局域网可访问，需 Token 鉴权

---

*最后更新 / Last Updated: 2026-10-07*

