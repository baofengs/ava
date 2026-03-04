# 阶段一：纯文本 Agent

> 目标：构建一个有人格、能使用工具、支持多轮对话的文本 Agent（2-3 周）

---

## 学习路线

```
Week 1: 理解原理 + 最小可用
  ├── 阅读 01-原理篇 (Transformer / Token / Tool Calling)
  ├── 搭建项目骨架 (Node.js + TypeScript)
  ├── 实现最简对话接口 (单轮问答)
  └── 实现流式输出 (SSE)

Week 2: Tool Calling + 上下文管理
  ├── 阅读 02-Tool-Calling 详解
  ├── 实现 Tool Calling 循环 (至少 3 个工具)
  ├── 实现多轮对话上下文管理 (滑动窗口)
  └── 实现人格系统 (system prompt 设计)

Week 3: 持久化 + 前端 + 打磨
  ├── 对话历史持久化 (SQLite)
  ├── 简单前端聊天界面 (React + 流式渲染)
  └── 阅读 03-架构概览，理解本阶段在全局中的位置
```

---

## 文档目录

| 文件 | 内容 |
|------|------|
| [01-原理篇.md](./01-原理篇.md) | Transformer、Token、上下文窗口、成本计算 |
| [02-Tool-Calling详解.md](./02-Tool-Calling详解.md) | Tool Calling 原理、完整生命周期、代码实现 |
| [03-架构概览.md](./03-架构概览.md) | 本阶段涉及的架构层、数据流、与后续阶段的关系 |
| [04-实现指南.md](./04-实现指南.md) | 技术栈、功能清单、代码示例、坑点、验证标准 |

---

## 技术栈

| 组件 | 选型 |
|------|------|
| 后端 | Node.js + Express/Fastify (TypeScript) |
| LLM | Claude API (`@anthropic-ai/sdk`) |
| 前端 | React + TypeScript |
| 数据库 | SQLite (`better-sqlite3`) |
| 流式传输 | SSE (Server-Sent Events) |

---

## 验证标准

完成本阶段后，你应该能：

- [ ] 能流式输出完整对话
- [ ] 能正确调用工具并基于工具结果回答
- [ ] 连续 20 轮对话不丢失上下文
- [ ] 能清晰解释 Tool Calling 的完整生命周期
- [ ] 能手动计算一次对话消耗的 token 数
- [ ] 能说清楚 Transformer 的自注意力机制在做什么
