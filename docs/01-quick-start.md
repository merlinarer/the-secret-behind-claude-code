# 🚀 快速入门

> 5 分钟了解 Claude Code 的核心架构

## 一句话概括

Claude Code 是一个**自主执行多步编程任务的 Agent**，通过"思考→执行→观察"的循环，直到任务完成才停止。

## 核心架构全景

```mermaid
flowchart LR
    User[用户] --> REPL
    REPL --> QE[QueryEngine]
    QE --> query["query() 循环"]
    query --> API[Claude API]
    API --> Decision{决策}
    Decision -->|文本| Output[流式输出]
    Decision -->|工具| Tools[工具执行]
    Tools --> Result[结果回注]
    Result --> query

    style query fill:#7c3aed,color:#fff
    style QE fill:#3b82f6,color:#fff
```

## 三大核心模块

| 模块 | 文件 | 职责 |
|------|------|------|
| **QueryEngine** | `QueryEngine.ts` | 会话生命周期管理 |
| **query()** | `query.ts` | 核心 Agent 循环 |
| **工具系统** | `tools/` | 66+ 内置工具执行 |

## 快速理解：一次完整交互

```
用户输入 "添加用户认证" 
    ↓
QueryEngine.submitMessage() 
    ↓
query() 启动 while(true) 循环
    ↓
┌─────────────────────────────────────┐
│  1. 压缩上下文（按需）                │
│  2. 调用 Claude API                  │
│  3. 解析响应 → 文本 或 工具调用       │
│  4. 执行工具 → 回注结果              │
│  5. 循环继续 或 退出                │
└─────────────────────────────────────┘
    ↓
模型返回 "已完成用户认证功能"
```

## 关键设计亮点

### 1. 流式工具预执行
工具在 API 流式输出的同时就开始执行，不用等待完整响应。

### 2. 渐进式上下文压缩

```mermaid
flowchart TD
    A[Token 增长] --> B{Snip 可用?}
    B -->|是| C[History Snip<br/>零成本]
    B -->|否| D{Microcompact?}
    D -->|是| E[微压缩<br/>近零成本]
    D -->|否| F{Context Collapse?}
    F -->|是| G[上下文折叠<br/>中等成本]
    F -->|否| H[全量压缩<br/>子Agent摘要]
```

### 3. 5层安全防御

```
工具调用 → 权限检查 → Bash AST分析 → 23项验证 → ML分类 → 用户确认
```

## 下一步

- [📋 概述](02-overview.md) - 技术选型与设计原则
- [🔄 主循环](03-main-loop.md) - 深入理解 Agent 循环
- [📝 上下文工程](04-context-engineering.md) - 上下文管理秘诀
