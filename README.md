# AVA — AI Virtual Avatar

> 从零构建一个具备实时语音/视频交互能力的 AI 数字人系统，系统性掌握当前主流 AI Agent 技术生态。

## 项目简介

AVA 是一个以学习为导向的全栈 AI Agent 工程训练项目。通过五个递进阶段，从纯文本对话 Agent 逐步演进到具备实时音视频交互的数字人系统，覆盖 LLM 应用开发的完整技术栈。

## 学习路径

```
阶段一: 纯文本 Agent          → Agent 核心循环、Tool Calling、流式输出
阶段二: RAG + 长期记忆        → 向量检索、Embedding、四层记忆系统
阶段三: 流式语音 Agent        → ASR/TTS、WebSocket、音频流式管道
阶段四: 数字人 + WebRTC       → 实时音视频、口型同步、数字人渲染
阶段五: 多模型协同 + 生产化   → 模型网关、智能路由、成本控制、可观测性
```

## 技术栈

| 类别 | 选型 |
|------|------|
| 后端 | Node.js + Express/Fastify (TypeScript) |
| 前端 | React + TypeScript |
| LLM | Claude (主) / GPT / DeepSeek (备) |
| Agent 编排 | 裸写 → LangGraph.js |
| 向量数据库 | Chroma (开发) → Qdrant (生产) |
| ASR | Whisper / Deepgram |
| TTS | Fish Speech / CosyVoice 2 |
| 数字人 | Live2D (轻量) / MuseTalk (逼真) |
| 实时通信 | SSE → WebSocket → WebRTC |
| 部署 | Docker Compose → K8s |

## 项目结构

```
ava/
├── docs/                          # 架构设计文档
│   ├── 01-总体架构设计.md          # 五层系统架构、模块职责、数据流
│   ├── 02-分阶段学习与实现路径.md   # 五阶段实施计划与技术选型
│   ├── 03-主流生态分析.md          # Agent 框架、RAG、向量库等生态对比
│   ├── 04-原理深挖.md             # Transformer、Embedding、WebRTC 等原理
│   ├── 05-进阶架构设计.md          # 人格迁移、分层记忆、成长机制
│   └── phase-1/                   # 阶段一实践目录
└── CLAUDE.md                      # AI 辅助开发配置
```

## 当前进度

- [x] 架构设计与技术文档
- [ ] 阶段一：纯文本 Agent（进行中）
- [ ] 阶段二：RAG + 长期记忆
- [ ] 阶段三：流式语音 Agent
- [ ] 阶段四：数字人 + WebRTC
- [ ] 阶段五：多模型协同 + 生产化

## 文档

详细的架构设计和学习路径请参阅 [docs/README.md](./docs/README.md)。
