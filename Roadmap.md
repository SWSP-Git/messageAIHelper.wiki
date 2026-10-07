# 项目发展路线图 (Project Roadmap)

欢迎来到 `messageAIHelper` 的发展路线图。我们致力于打造一个完全本地化、高可扩展的 AI 消息自动化助手。

Welcome to the development roadmap of `messageAIHelper`. We are committed to building a fully localized, highly extensible AI message automation assistant.

---

## ✅ 已发布版本 (Released Versions)

| 版本 (Version) | 状态 (Status) | 主要内容 (Highlights) |
| :--- | :--- | :--- |
| **v1.0.0** | ✅ 已发布 / Released | 基础通知监听 + 云端 AI 解析 + 静默写日历 (Base notification listening + cloud AI parsing + silent calendar write) |
| **v1.0.1** | ✅ 已发布 / Released | 应用内日志查看器，摆脱电脑依赖，纯手机端 Debug (In-app log viewer, PC-free debugging) |
| **v1.1.0** | ✅ 已发布 / Released | UI 重构、代码质量提升、三档日程结合模式、Webhook、后台保活 (UI refactor, code quality, 3 schedule modes, Webhook, keep-alive) |
| **v1.1.1** | ✅ 已发布 / Released | 深色主题 UI、未保存更改保护、动效升级 (Dark theme UI, unsaved-changes guard, animation upgrade) |
| **v1.1.2** | ✅ 已发布 / Released | 外部存储持久化 + ZIP 备份、中英双语、重要性分级、网络超时修复 (External storage persistence + ZIP backup, bilingual, importance levels, network timeout fix) |
| **v1.1.3** | ✅ 已发布 / Released | 修复备忘录原文残缺与 AI 字段污染、发送人解析、单元测试 1→59、CI 接入 (Fixed memo content truncation & AI field pollution, sender parsing, 59 unit tests, CI) |
| **v1.2.0** | ✅ 已发布 / Released | **本地小模型插件化（MNN 离线推理）**、自动搜寻安装、模型来源二选一、日程双写、备忘卡片折叠与多选删除 (Local model plugin (MNN offline inference), auto-scan install, cloud/local switch, schedule dual-write, memo card collapse & multi-select) |
| **v1.2.1** | ✅ 已发布 / Released | 修复保活设置无法保存/开关状态矛盾、自动搜寻可取消、本地模型专属提示词、签名打包支持 (Fixed keep-alive settings & switch state, cancellable scan, local-model prompt, signing config) |
| **v1.2.2** | ✅ 最新 / Latest | **应用内下载模型（国内源 ModelScope + 多线程 + 断点续传 + SHA-256）**、下载前台服务、备忘卡片折叠限行、下载崩溃修复 (In-app model download (ModelScope CDN, multi-thread, resumable, SHA-256), download foreground service, memo card line-limit, download crash fix) |

---

## 📌 核心规划阶段 (Core Phases)

### 🥇 阶段一：增强开发者体验 (Phase 1: Developer Experience) — ✅ 已完成 / Completed
*   **目标**：摆脱电脑依赖，实现纯手机端 Debug。
*   **核心功能**：
    *   **[x] App 内日志查看器**：将 `Logcat` 的输出写入本地文件，并在 App 内增加“日志查看”界面，支持导出/分享日志。
    *   *技术要点*：使用 `Context.getExternalFilesDir()` 存储日志文件，避免频繁的 IO 操作影响主线程。
*   **Goal**: Eliminate PC dependency and achieve pure mobile debugging.
*   **Core Features**:
    *   **In-App Log Viewer**: Write log output to local files and add a "Log Viewer" UI in the app, supporting export/share.
    *   *Tech Note*: Use `Context.getExternalFilesDir()` to store logs, avoiding frequent I/O operations affecting the main thread.

### 🥈 阶段二：拓展 AI 能力边界 (Phase 2: Expanding AI Boundaries) — ✅ 已完成 / Completed
*   **目标**：从单一日程记录，进化为“全能个人助手”。
*   **核心功能**：
    *   **[x] 备忘录写入**：AI 判定消息内容为“纯信息”而非“日程”时，自动归档为备忘录。
    *   **[x] 重要性分级**：高 / 中 / 低三档，默认过滤低重要性条目。
    *   **[x] 数据持久化**：外部 Download 目录优先，失败降级私有目录；支持 ZIP 备份导出 / 导入。
    *   *技术要点*：**放弃 Room / KSP / kapt 等复杂依赖**，改用纯文件存储（`StorageHelper`），降低构建复杂度并避免卸载丢数据。
*   **Goal**: Evolve from a schedule recorder to an "All-in-One Personal Assistant".
*   **Core Features**:
    *   **[x] Memo Recording**: Automatically archive as memos when AI determines the message is "pure information" rather than a "schedule".
    *   **[x] Importance Levels**: High / Medium / Low, low-importance entries filtered by default.
    *   **[x] Data Persistence**: External Download directory preferred, falls back to private dir; ZIP backup export/import.
    *   *Tech Note*: **Abandoned Room / KSP / kapt** in favor of pure file storage (`StorageHelper`), reducing build complexity and surviving uninstall.

### 🥉 阶段三：引入本地小模型 (Phase 3: Local Small Language Model) — ✅ 已完成 / Completed (v1.2.0)
*   **目标**：零配置体验，保护隐私，降低使用门槛。
*   **核心功能**：
    *   **[x] 本地/云端可切换**：在「AI 与日程设置」中二选一，本地模型无需 API Key 即可离线推理。
    *   **[x] 离线本地模型**：基于 **MNN 引擎**运行 Qwen2.5-1.5B（4bit）等量化模型。
    *   **[x] 插件化分发**：模型以 `.zip` 插件导入（含 `plugin.json` 清单），支持自动搜寻、多插件安装与切换。
    *   *技术要点*：新增 `localllm` 独立模块；在 `127.0.0.1:8090` 暴露 **OpenAI 兼容接口**，主 App 无需改协议即可切换；本地模型仅支持“不结合日程”与“代码侧冲突检测”两档模式。
*   **Goal**: Zero-configuration experience, privacy protection, and lower entry barrier.
*   **Core Features**:
    *   **[x] Cloud/Local Switch**: Choose in "AI & Schedule"; local model works offline without an API Key.
    *   **[x] Offline Local Model**: Runs quantized models like Qwen2.5-1.5B (4bit) via the **MNN engine**.
    *   **[x] Plugin Distribution**: Models imported as `.zip` plugins (with `plugin.json`), supporting auto-scan, multi-install, and switching.
    *   *Tech Note*: New `localllm` module; exposes an **OpenAI-compatible API** at `127.0.0.1:8090` so the main app needs no protocol change; local models support only modes 1 & 2.

---

## 🗺️ 发展流程图 (Development Flowchart)

```mermaid
graph TD
    A[v1.0.0 基础监听与云端 AI ✅] --> B[阶段一: 手机端日志输出 ✅]
    B --> C[阶段二: 备忘录与信息归档 ✅]
    C --> D[阶段三: 离线本地小模型支持 ✅]

    B --> B1[v1.0.1 日志查看器 + 分享 ✅]

    C --> C1[v1.1.0 UI 重构 / 三档模式 / Webhook / 保活 ✅]
    C --> C2[v1.1.1 深色主题 / 未保存保护 ✅]
    C --> C3[v1.1.2 外部存储持久化 + ZIP 备份 + 中英双语 ✅]
    C --> C4[v1.1.3 原文/字段污染修复 + 发送人 + 59 单测 ✅]
    D --> D0[v1.2.0 本地小模型插件化 + 自动搜寻 ✅]
    C --> C5[v1.2.1 保活修复 + 扫描可取消 ✅]
    D --> D1[v1.2.2 应用内下载模型（国内源）+ 前台服务 ✅]

    B1 --> E[解决开发者痛点 ✅]
    C5 --> F[拓展应用边界，数据零丢失 ✅]
    D1 --> G[降低使用门槛，吸引更多用户 ✅]
```

---

*最后更新 / Last Updated: 2026-10-08*
