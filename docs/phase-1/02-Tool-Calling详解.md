# Tool Calling 详解

> Tool Calling 是 Agent 的核心能力。理解它的本质，才能写出可靠的 Agent。

---

## 核心认知

Tool Calling 不是 AI 在"调用函数"，是 AI 在"输出结构化指令"。

```
没有 Tool Calling 时:
  用户: "北京今天多少度？"
  AI:   "抱歉，我无法获取实时天气信息。"

有 Tool Calling 时:
  用户: "北京今天多少度？"
  AI 输出: {
    "tool": "get_weather",
    "arguments": {"city": "北京"}
  }
  ← 这不是 AI 调用了函数，是 AI 输出了一段 JSON

  你的代码: 解析 JSON → 调用真正的天气 API → 拿到结果
  你的代码: 把结果塞回对话 → AI 基于结果生成自然语言回复

  AI:   "北京今天 25°C，晴天，适合出门。"
```

---

## 完整生命周期

```
第 1 步: 你在 API 请求中定义可用工具
  tools = [{
    "name": "get_weather",
    "description": "获取指定城市的天气",
    "parameters": {
      "city": {"type": "string", "description": "城市名"}
    }
  }]

第 2 步: AI 判断是否需要调用工具
  - AI 看到用户问天气 + 可用工具列表中有 get_weather
  - AI 决定: "我应该调用这个工具"
  - AI 输出 stop_reason="tool_use" + 工具调用 JSON

第 3 步: 你的代码执行工具
  result = getWeather("北京")  // → "25°C, 晴"

第 4 步: 你把结果塞回对话
  messages.push(toolResult)

第 5 步: AI 基于工具结果生成最终回复
  "北京今天 25°C，晴天。"
```

---

## AI 是怎么学会调用工具的？

在训练阶段，模型见过大量"工具描述 → 正确调用"的样本。本质上，Tool Calling 是一种受约束的文本生成——模型被训练为在特定条件下输出符合 JSON Schema 的结构化文本，而非自由文本。

---

## 代码实现

### 核心循环

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// 定义工具
const tools: Anthropic.Tool[] = [
  {
    name: "get_weather",
    description: "获取指定城市的实时天气",
    input_schema: {
      type: "object" as const,
      properties: {
        city: { type: "string", description: "城市名称" },
      },
      required: ["city"],
    },
  },
  {
    name: "calculate",
    description: "计算数学表达式",
    input_schema: {
      type: "object" as const,
      properties: {
        expression: { type: "string", description: "数学表达式，如 2+3*4" },
      },
      required: ["expression"],
    },
  },
  {
    name: "get_time",
    description: "获取指定时区的当前时间",
    input_schema: {
      type: "object" as const,
      properties: {
        timezone: { type: "string", description: "时区，如 Asia/Shanghai" },
      },
      required: ["timezone"],
    },
  },
];

// 工具执行器
async function executeTool(name: string, input: Record<string, any>): Promise<string> {
  switch (name) {
    case "get_weather":
      // 实际项目中调用天气 API
      return `${input.city}：25°C，晴天`;
    case "calculate":
      return String(eval(input.expression)); // 生产环境用 mathjs
    case "get_time":
      return new Date().toLocaleString("zh-CN", { timeZone: input.timezone });
    default:
      return `未知工具: ${name}`;
  }
}

// Agent 核心循环
async function agentLoop(userMessage: string, systemPrompt: string) {
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: userMessage },
  ];

  const MAX_TOOL_ROUNDS = 5; // 防止死循环

  for (let round = 0; round < MAX_TOOL_ROUNDS; round++) {
    const response = await client.messages.create({
      model: "claude-sonnet-4-20250514",
      max_tokens: 4096,
      system: systemPrompt,
      tools,
      messages,
    });

    if (response.stop_reason === "tool_use") {
      // 找到工具调用块
      const toolBlock = response.content.find(
        (b): b is Anthropic.ToolUseBlock => b.type === "tool_use"
      )!;

      console.log(`[Tool Call] ${toolBlock.name}(${JSON.stringify(toolBlock.input)})`);

      // 执行工具
      const result = await executeTool(toolBlock.name, toolBlock.input as Record<string, any>);

      // 把 assistant 回复和工具结果都塞回对话
      messages.push({ role: "assistant", content: response.content });
      messages.push({
        role: "user",
        content: [
          { type: "tool_result", tool_use_id: toolBlock.id, content: result },
        ],
      });
    } else {
      // 最终回复
      const textBlock = response.content.find(
        (b): b is Anthropic.TextBlock => b.type === "text"
      );
      return textBlock?.text ?? "";
    }
  }

  return "[达到最大工具调用轮次]";
}
```

### 流式版本（SSE）

```typescript
import { Router, Request, Response } from "express";

const router = Router();

router.get("/chat/stream", async (req: Request, res: Response) => {
  const { message } = req.query;

  // 设置 SSE 头
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: message as string },
  ];

  // 流式调用
  const stream = client.messages.stream({
    model: "claude-sonnet-4-20250514",
    max_tokens: 4096,
    system: "你是一个友好的助手。",
    messages,
  });

  for await (const event of stream) {
    if (
      event.type === "content_block_delta" &&
      event.delta.type === "text_delta"
    ) {
      res.write(`data: ${JSON.stringify({ text: event.delta.text })}\n\n`);
    }
  }

  res.write("data: [DONE]\n\n");
  res.end();
});
```

---

## 常见坑点

| 坑 | 原因 | 解决方案 |
|----|------|---------|
| Tool Calling 死循环 | LLM 反复调用同一工具 | 设置 `MAX_TOOL_ROUNDS` 上限 |
| 工具描述太模糊 | LLM 不知道什么时候该调用 | description 要写清楚触发条件和参数含义 |
| 工具结果太长 | 吃掉大量上下文 | 对工具返回结果做截断或摘要 |
| 多工具并行调用 | Claude 可能一次返回多个 tool_use block | 遍历所有 tool_use block，全部执行后一起返回 |

---

## 关键要点

1. Tool Calling 的本质是"LLM 输出结构化 JSON + 你的代码执行 + 结果回填"
2. 工具描述的质量直接决定调用准确率——把它当 API 文档来写
3. 一定要有最大轮次限制，防止死循环
4. 流式场景下 Tool Calling 需要先收集完整的 tool_use block 再执行
