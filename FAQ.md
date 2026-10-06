# 常见问题解答 (FAQ)

本页汇总使用 `messageAIHelper` 过程中最常见的问题。

This page answers the most frequently asked questions about `messageAIHelper`.

---

## 📱 权限相关 (Permissions)

### Q1：为什么必须授予「通知使用权」？
**A**：App 依靠 Android 的 `NotificationListenerService` 捕获 QQ / 微信 / 钉钉等应用的通知内容。未授予时服务无法收到任何消息。

- 路径：**系统设置 → 通知 → 通知使用权（或"通知访问"）→ 找到 messageAIHelper → 开启**
- 部分 ROM（MIUI / ColorOS / EMUI）在"应用管理 → 特殊权限"里

### Q2：为什么要「所有文件访问权限」？
**A**：为了让备忘录写入 `/sdcard/Download/messageAIHelper/`，从而在卸载 / 重装后**数据不丢失**。

- 未授予时会自动降级到 App 私有目录（红色警告），此时卸载会丢数据
- 路径：**更多设置 → 📁 存储位置 → 若显示红色，点击「🔓 授予存储权限」**
- Android 11+ 为"所有文件访问权限"，Android 10 及以下为 `WRITE_EXTERNAL_STORAGE`

### Q3：日历权限可以不给吗？
**A**：可以，但**日程类消息将无法写入系统日历**，备忘归档不受影响。冲突检测与"交给 AI 分析"模式也依赖读取日历权限。

---

## 🤖 AI 配置 (AI Configuration)

### Q4：支持哪些 AI 服务？
**A**：任何**兼容 OpenAI 格式**的 `/chat/completions` 接口均可，例如：
- [硅基流动 SiliconFlow](https://siliconflow.cn/)（推荐）
- DeepSeek
- 其他兼容服务

只需在「配置中心」填入 **API URL / API Key / 模型名**。

### Q5：为什么 AI 请求会超时？
**A**：v1.1.2 已优化网络策略：
- 禁用 HTTP/2（仅 HTTP/1.1），避免 OkHttp 对 HTTP/2 流的 10 秒短超时
- `readTimeout = 90s`、`callTimeout = 110s`

若仍超时，请检查：
1. API URL 是否可访问（是否需代理）
2. 若使用 `http://` 明文接口，确认服务端正常
3. 查看「运行日志」中的异常堆栈（含 URL / 模型名 / 响应码）

### Q6：API Key 保存在哪里？安全吗？
**A**：仅保存在 App 的**私有 `SharedPreferences`**（`app_settings`），不会被上传。导出的 ZIP 备份含 Key，请妥善保管。

---

## 📝 备忘录 (Memo)

### Q7：备忘录存在哪个文件？
**A**：默认 `/sdcard/Download/messageAIHelper/memo_list.txt`（外部存储优先）。授权失败时降级到 App 私有目录。可在「更多设置 → 📁 存储位置」查看当前实际路径。

### Q8：为什么有些备忘"不见了"？
**A**：默认**只显示「高」「中」重要性**，低重要性被隐藏。点击底部「📂 显示全部备忘」即可查看全部，再点变回「🔍 仅显示重要备忘」。

> 💡 **老数据兼容**：升级前没有「重要性」字段的备忘会被视为「中」，**不会消失**。

### Q9：升级 / 重装会丢数据吗？
**A**：
- 已授予存储权限：备忘录在 Download 目录，**卸载重装不丢**
- 未授予：数据在私有目录，卸载会丢
- 建议定期使用「💾 数据备份」导出 ZIP

---

## 🔋 后台保活 (Keep-Alive)

### Q10：App 被系统杀掉了怎么办？
**A**：本项目提供多重保活：
1. **前台常驻服务** — 通知栏显示"已处理消息: N 条"
2. **1 像素透明悬浮窗** — 提升进程优先级
3. **开机自启**

若仍被杀，请手动加入电池优化白名单：**更多设置 → 去优化 → 一键跳转系统设置**。

> ⚠️ MIUI / ColorOS / EMUI 等定制 ROM 杀后台较激进，需额外在"应用管理"中允许自启动、后台运行。

### Q11：定时开关是什么？
**A**：「更多设置 → 定时开关」可设定一个时间段（如 08:00–22:00），**仅在此时段内处理消息**，避免夜间打扰或节省 AI 额度。跨零点区间（如 22:00–06:00）也支持。

---

## 🌐 语言与界面 (Language & UI)

### Q12：如何切换语言？
**A**：「更多设置 → 🌐 语言 / Language」→ 选择 **中文 / English / 跟随系统**，**切换即时生效**，无需重启。

### Q13：为什么主页是浅色，其他页是深色？
**A**：这是设计选择——主页作为仪表盘用浅色更清爽，设置/列表类页面用深色背景 + 白色卡片提升内容对比度。

### Q14：系统开了夜间模式，界面会变吗？
**A**：不会。主题强制为 `Theme.Material3.Light.NoActionBar` 并设置了 `forceDarkAllowed="false"`，避免国产 ROM 强制深色导致文字看不清。

---

## 🔌 Webhook

### Q15：Webhook 怎么用？
**A**：
1. 「更多设置 → Webhook 配置」→ 开启并设置 **端口**（默认 8080）与 **Token**
2. 局域网设备发送请求：

```bash
curl "http://<手机IP>:8080/?token=<您的Token>&msg=明天下午3点开会"
```

成功返回 `✅ 消息已成功交给 App 处理`。

> ⚠️ Webhook **默认关闭**，仅局域网可访问。请设置强 Token，勿在公网暴露端口。

---

## 🤖 三档日程模式

### Q16：三种模式有什么区别？

| 模式 | 说明 | 可用范围 |
| :--- | :--- | :--- |
| **① 不结合日程** | AI 只生成行动建议，不检查冲突 | 本地 / 云端 |
| **② 代码侧冲突检测** | 写入前查询 ±30 分钟，有冲突则追加警告 | 本地 / 云端 |
| **③ 交给 AI 分析** | 把未来 N 天日程塞进 prompt，AI 自行判断 | **仅云端** |

第 3 档需要把日程列表发给 AI，**本地模型不可用**（打开本地模型开关时会自动置灰并回退到第 2 档）。

---

## 🧪 开发与测试 (Development)

### Q17：如何运行单元测试？
**A**：
```bash
gradlew testDebugUnitTest
```

测试覆盖 `AiReplyParser`（AI 回复解析）与 `MemoParser`（备忘录解析 / 重要性兼容），均为纯 JVM 测试，**无需真机**。CI（GitHub Actions）中也会自动运行。

### Q18：如何参与贡献？
**A**：请阅读 [贡献指南](https://github.com/SWSP-Git/messageAIHelper/blob/master/CONTRIBUTING.md) 与 [开发者指南](Development-Guide)，并通过 Issue / PR 反馈。

---

## 🚀 其他 (Others)

### Q19：支持本地小模型吗？
**A**：**规划中（v1.2.0）**。目标是抽象 `AIEngine` 接口，集成 MediaPipe LLM Inference 或 ONNX Runtime Mobile，实现零配置、离线推理。详见 [Roadmap](Roadmap)。

### Q20：遇到问题如何反馈？
**A**：请到 [Issues](https://github.com/SWSP-Git/messageAIHelper/issues) 提交，建议附上：
- 手机型号 / Android 版本 / App 版本
- 「运行日志」中的相关片段（可一键分享为 .txt）
- 复现步骤

---

*最后更新 / Last Updated: 2026-10-07*

