# AVA — AI Virtual Avatar 工程训练路径

> 通过构建一个完整的 AI 数字人，系统性掌握当前主流 AI Agent 技术生态。

![](./ark.png)

---

## 文档目录

| 章节 | 文件 | 内容概要 |
|------|------|---------|
| 第一部分 | [总体架构设计](./01-总体架构设计.md) | 五层系统架构、模块职责、关键数据流、核心瓶颈 |
| 第二部分 | [分阶段学习与实现路径](./02-分阶段学习与实现路径.md) | 五个阶段的完整实施计划，含技术选型、代码示例、坑点、验证标准 |
| 第三部分 | [主流生态分析](./03-主流生态分析.md) | Agent 框架、RAG 方案、向量数据库、实时通信、数字人方案、多模型协同 |
| 第四部分 | [原理深挖](./04-原理深挖.md) | Transformer、Token、Embedding、Tool Calling、状态机、WebRTC、TTS、Lip-Sync |
| 第五部分 | [进阶架构设计](./05-进阶架构设计.md) | 可迁移人格、分层记忆、成长机制、成本控制、模型接口层 |

---

## 分阶段学习（独立目录）

| 阶段 | 目录 | 状态 |
|------|------|------|
| 阶段一：纯文本 Agent | [phase-1/](./phase-1/) | 可开始 |
| 阶段二：RAG + 长期记忆 | phase-2/ | 待创建 |
| 阶段三：流式语音 Agent | phase-3/ | 待创建 |
| 阶段四：数字人 + WebRTC | phase-4/ | 待创建 |
| 阶段五：多模型协同 + 生产化 | phase-5/ | 待创建 |

---

## 阶段总览

```
阶段一: 纯文本 Agent (2-3 周)
  → Express/Fastify + Claude API + Tool Calling + 流式输出
  → 掌握 Agent 核心循环

阶段二: RAG + 长期记忆 (3-4 周)
  → Qdrant + Embedding + 混合检索 + 四层记忆
  → 掌握知识增强和记忆系统

阶段三: 流式语音 Agent (3-4 周)
  → ASR + TTS + WebSocket + 流式管道
  → 掌握音频处理和延迟优化

阶段四: 数字人 + WebRTC (4-5 周)
  → MuseTalk/Live2D + WebRTC + Lip-Sync
  → 掌握实时音视频和口型同步

阶段五: 多模型协同 + 生产化 (3-4 周)
  → 模型网关 + 智能路由 + 成本控制 + 可观测性
  → 掌握生产级架构设计
```

总周期: 约 15-20 周（4-5 个月）

---

## 技术栈速查

| 类别 | 选型 |
|------|------|
| 后端 | Node.js + Express/Fastify (TypeScript) |
| 前端 | React + TypeScript |
| LLM | Claude (主) / GPT / DeepSeek (备) |
| Agent 编排 | 裸写 → LangGraph.js |
| 向量数据库 | Chroma (开发) → Qdrant (生产) |
| 关系数据库 | SQLite (开发) → PostgreSQL (生产) |
| ASR | Whisper / Deepgram |
| TTS | Fish Speech / CosyVoice 2 |
| 数字人 | Live2D (轻量) / MuseTalk (逼真) |
| 实时通信 | SSE → WebSocket → WebRTC |
| 模型网关 | LiteLLM / 自建 |
| 可观测性 | Langfuse + Prometheus + Grafana |
| 部署 | Docker Compose → K8s |
