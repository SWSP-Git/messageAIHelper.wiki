# 技术架构设计 (Architecture Design)

本项目采用 **“事件驱动 + 策略模式”** 的本地化架构。App 在手机本地完成消息捕获、过滤、AI 解析和日历写入，保证隐私安全，同时通过接口设计预留了云端与本地模型的扩展能力。
This project adopts a **"Event-Driven + Strategy Pattern"** localized architecture. The app completes message capture, filtering, AI parsing, and calendar writing locally on the phone, ensuring privacy and security while reserving scalability for cloud and local models through interface design.

## 🏗️ 全局架构图 (Global Architecture Diagram)

```mermaid
graph TD
    A[系统通知栏 (System Notifications)] -->|QQ/微信/钉钉| B(NotificationListener 监听层)
    B --> C{白名单与关键词过滤 (Filter)}
    C -->|不通过| D[丢弃消息 (Discard)]
    C -->|通过| E[防抖与去重 (Debounce)]
    
    E --> F(核心处理引擎 (Core Engine))
    
    F --> G[AI 处理策略 (AI Strategy)]
    G -->|云端 API| H(OkHttp 网络请求 (Cloud API))
    G -->|本地模型| I(MediaPipe / ONNX (Local Model))
    
    H --> J{解析与意图识别 (Parse Intent)}
    I --> J
    
    J -->|日程 (Schedule)| K(CalendarContract 写入层)
    J -->|备忘 (Memo)| L(Room 数据库 (Memo DB))
    J -->|外部触发 (Webhook)| M(NanoHTTPD 服务器层)
    
    K --> N[手机系统日历 (System Calendar)]
    L --> O[App 内备忘列表 (In-App Memo List)]
    M --> P[局域网/外部设备 (LAN Devices)]