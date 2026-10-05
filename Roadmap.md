# 项目发展路线图 (Project Roadmap)

欢迎来到 `messageAIHelper` 的发展路线图。我们致力于打造一个完全本地化、高可扩展的 AI 消息自动化助手。
Welcome to the development roadmap of `messageAIHelper`. We are committed to building a fully localized, highly extensible AI message automation assistant.

## 📌 核心规划阶段 (Core Phases)

### 🥇 阶段一：增强开发者体验 (Phase 1: Developer Experience)
[已完成 / Completed]
*   **目标**：摆脱电脑依赖，实现纯手机端 Debug。
*   **核心功能**：
    *   **[x] App 内日志查看器**：将 `Logcat` 的输出写入本地文件，并在 App 内增加“日志查看”界面，支持导出/分享日志。
    *   *技术要点*：使用 `Context.getExternalFilesDir()` 存储日志文件，避免频繁的 IO 操作影响主线程。
*   **Goal**: Eliminate PC dependency and achieve pure mobile debugging.
*   **Core Features**:
    *   **In-App Log Viewer**: Write log output to local files and add a "Log Viewer" UI in the app, supporting export/share.
    *   *Tech Note*: Use `Context.getExternalFilesDir()` to store logs, avoiding frequent I/O operations affecting the main thread.

### 🥈 阶段二：拓展 AI 能力边界 (Phase 2: Expanding AI Boundaries)
*   **目标**：从单一日程记录，进化为“全能个人助手”。
*   **核心功能**：
    *   **备忘录写入**：AI 判定消息内容为“纯信息”而非“日程”时，自动归档为备忘录。
    *   *技术要点*：数据库引入 `Room`，在 UI 增加备忘录列表。
*   **Goal**: Evolve from a schedule recorder to an "All-in-One Personal Assistant".
*   **Core Features**:
    *   **Memo Recording**: Automatically archive as memos when AI determines the message is "pure information" rather than a "schedule".
    *   *Tech Note*: Introduce `Room` database and add a memo list in the UI.

### 🥉 阶段三：引入本地小模型 (Phase 3: Local Small Language Model)
*   **目标**：零配置体验，保护隐私，降低使用门槛。
*   **核心功能**：
    *   **离线本地模型**：集成 Qwen2.5-0.5B/1.5B 等量化模型，无需填写 API Key 即可体验基础功能。
    *   *技术要点*：抽象 `AIEngine` 接口（策略模式），无缝切换云端 API 与本地模型；集成 `MediaPipe LLM Inference API` 或 `ONNX Runtime Mobile`。
*   **Goal**: Zero-configuration experience, privacy protection, and lower entry barrier.
*   **Core Features**:
    *   **Offline Local Model**: Integrate quantized models like Qwen2.5-0.5B/1.5B, allowing basic functionality without an API Key.
    *   *Tech Note*: Abstract the `AIEngine` interface (Strategy Pattern) for seamless switching between cloud and local; integrate `MediaPipe LLM Inference API` or `ONNX Runtime Mobile`.

## 🗺️ 发展流程图 (Development Flowchart)

```mermaid
graph TD
    A[当前状态: v1.0.0 基础监听与云端 AI] --> B[阶段一: 手机端日志输出]
    B --> C[阶段二: 备忘录与信息归档]
    C --> D[阶段三: 离线本地小模型支持]
    
    B --> B1[新增 Logger 工具类]
    B --> B2[新增日志查看 UI]
    
    C --> C1[优化 AI 提示词]
    C --> C2[引入 Room 数据库]
    C --> C3[新增备忘录 UI]
    
    D --> D1[抽象 AIEngine 接口]
    D --> D2[集成 MediaPipe / ONNX]
    D --> D3[实现本地 AI 处理器]
    
    B2 --> E[解决开发者痛点]
    C3 --> F[拓展应用边界]
    D3 --> G[降低使用门槛，吸引更多用户]