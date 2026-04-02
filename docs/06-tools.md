# 🔧 工具系统

> 66+ 内置工具如何协同工作

## 统一工具接口

所有工具（内置/MCP/插件）共享同一套接口规范：

```mermaid
flowchart LR
    subgraph Tool["Tool 接口"]
        direction TB
        A[name]
        B[isReadOnly]
        C[isConcurrencySafe]
        D[inputSchema]
        E[execute]
    end

    Tool --> B[BashTool]
    Tool --> C[FileEditTool]
    Tool --> D[GrepTool]
    Tool --> E[McpTool]
    Tool --> F[AgentTool]

    style Tool fill:#7c3aed,color:#fff
```

### 关键接口方法

| 方法 | 作用 |
|------|------|
| `isReadOnly()` | 告诉权限系统是否只读 |
| `isConcurrencySafe()` | 是否可与其他工具并行 |
| `shouldDefer` | 是否延迟发送完整 schema |
| `inputSchema` | Zod 验证输入参数 |
| `interruptBehavior()` | 用户中断时的行为 |

## 工具分类

```mermaid
flowchart TB
    subgraph ReadOnly["只读工具"]
        R1[FileRead]
        R2[Grep]
        R3[Glob]
        R4[WebFetch]
    end

    subgraph Write["写操作工具"]
        W1[FileEdit]
        W2[Write]
        W3[Bash]
    end

    subgraph Special["特殊工具"]
        S1[Agent]
        S2[MCP]
        S3[Skill]
    end

    ReadOnly --> |可并行| Parallel[并行执行]
    Write --> |需串行| Serial[串行执行]

    style ReadOnly fill:#10b981,color:#fff
    style Write fill:#f59e0b
    style Special fill:#7c3aed,color:#fff
```

## StreamingToolExecutor 并发机制

```mermaid
sequenceDiagram
    participant API as Claude API
    participant STE as StreamingToolExecutor
    participant R1 as Grep (只读)
    participant R2 as Glob (只读)
    participant W1 as FileEdit (写)

    API-->>STE: tool_use #1 (Grep) 完整
    API-->>STE: tool_use #2 (Glob) 完整
    API-->>STE: tool_use #3 (FileEdit) 完整

    STE->>R1: 并行执行
    STE->>R2: 并行执行
    Note over R1,R2: ~1s 工具延迟被流式覆盖
    R1-->>STE: 结果就绪
    R2-->>STE: 结果就绪

    STE->>W1: 串行执行
    W1-->>STE: 结果就绪

    STE-->>API: getCompletedResults()
```

## 工具执行流程

```mermaid
flowchart TD
    A[tool_use block] --> B[权限检查]
    B --> C{通过?}
    C -->|否| D[返回拒绝]
    C -->|是| E[Zod 输入验证]
    E --> F{有效?}
    F -->|否| G[返回验证错误]
    F -->|是| H[执行工具]
    H --> I[结果格式化]
    I --> J[UI 渲染]

    style H fill:#7c3aed,color:#fff
    style B fill:#f59e0b
```

## MCP 工具桥接

MCP (Model Context Protocol) 允许接入外部工具：

```mermaid
flowchart LR
    subgraph ClaudeCode
        A[MCP Client]
    end

    subgraph External["外部 MCP Server"]
        B[文件系统]
        C[数据库]
        D[API]
    end

    A -->|7 种传输| B
    A -->|stdio/sse/http| C
    A -->|websocket| D

    style External fill:#3b82f6,color:#fff
```

## 工具结果持久化

超过 50K 字符的工具结果自动持久化到磁盘：

```
{sessionId}/tool-results/{tool_use_id}.txt
```

上下文只保留预览：

```xml
<persisted-output>
Output too large (2.3 MB). Full output saved to: ...

Preview (first 2.0 KB):
[前 2000 字节]
...
</persisted-output>
```

---

[← 记忆系统](05-memory.md) | [安全设计 →](07-security.md)
