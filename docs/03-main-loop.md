# 🔄 主循环

> 理解 Claude Code 的核心决策引擎

## 双层架构

Claude Code 的查询系统分为**两层**，各司其职：

```mermaid
flowchart TB
    subgraph QueryEngine["QueryEngine (会话管理层)"]
        SM[submitMessage] --> PI[processUserInput]
        PI --> QC[query 调用]
    end

    subgraph QueryFn["query() (循环执行层)"]
        direction TB
        Norm[消息规范化] --> Compact[压缩检查]
        Compact --> APICall[API 调用]
        APICall --> ToolExec[工具执行]
        ToolExec --> Continue{继续?}
        Continue -->|是| Compact
        Continue -->|否| Done[返回结果]
    end

    QC --> QueryFn

    style QueryEngine fill:#3b82f6,color:#fff
    style QueryFn fill:#7c3aed,color:#fff
```

| 维度 | QueryEngine | query() |
|------|-------------|---------|
| 作用域 | 对话全生命周期 | 单次循环 |
| 职责 | 消息持久化、预算追踪 | 压缩→API→工具→决策 |
| 状态 | mutableMessages, usage | 循环内 State 对象 |

## query() 循环流程

```mermaid
flowchart TD
    Start[循环入口] --> Budget[工具结果预算裁剪]
    Budget --> Snip[History Snip]
    Snip --> Micro[Microcompact]
    Micro --> Collapse[Context Collapse]
    Collapse --> Auto[Autocompact 检查]
    Auto --> Build[构建 API 请求]
    Build --> Stream[流式调用 API]
    Stream --> Collect[收集响应]
    Collect --> ToolUse{有工具调用?}
    ToolUse -->|是| Exec[执行工具]
    Exec --> Attach[附件注入]
    Attach --> Start
    ToolUse -->|否| Return[返回 Terminal]

    style Start fill:#7c3aed,color:#fff
    style Return fill:#10b981,color:#fff
```

## StreamingToolExecutor：流式预执行

这是 Claude Code 性能的关键——**工具在 API 流式输出的同时就开始执行**：

```mermaid
sequenceDiagram
    participant API as Claude API
    participant STE as StreamingToolExecutor
    participant Tool as 工具执行

    API->>API: 流式输出中...
    API-->>STE: tool_use block 完整
    STE->>Tool: 立即分发执行
    Note over Tool: 工具执行中...
    API->>API: 继续流式输出
    Tool-->>STE: 结果就绪
    STE->>STE: 收集结果
    API-->>STE: 流式结束
    STE-->>STE: getCompletedResults()
```

**时间线对比：**

```
朴素串行：  [====API====][tool1][tool2][tool3]
                        总时间 = API + tool1 + tool2 + tool3

流式并行：  [====API====]
                 [tool1] ← 利用 5-30s 流式窗口
                    [tool2] ← 覆盖 ~1s 工具延迟
                       [tool3]
              [====结果可用====]
                        总时间 ≈ API + max(tool1,tool2,tool3)
```

## 7 个继续点（Continue Sites）

当循环需要继续时，有 7 种精确的恢复策略：

| 继续原因 | 触发条件 | 处理方式 |
|---------|---------|---------|
| `next_turn` | 正常工具调用 | 注入结果，继续 |
| `collapse_drain_retry` | PTL + 有暂存折叠 | 提交折叠，释放 Token |
| `reactive_compact_retry` | PTL + 折叠不足 | 强制全量压缩 |
| `max_output_tokens_escalate` | 输出 Token 不够 | 升级到 64K |
| `max_output_tokens_recovery` | 升级不可用 | 注入续写提示 |
| `stop_hook_blocking` | Stop Hook 阻止 | 继续执行 |
| `token_budget_continuation` | Token 预算续写 | 继续生成 |

### PTL（Prompt-Too-Long）恢复流程

```mermaid
flowchart TD
    A[PTL 错误] --> B[Context Collapse 排水]
    B --> C{释放足够?}
    C -->|是| D[重试 API]
    C -->|否| E[反应式压缩]
    E --> F{压缩成功?}
    F -->|是| D
    F -->|否| G[返回错误]
```

### Max-Output-Tokens 恢复

```mermaid
flowchart TD
    A[MOT 错误] --> B{可升级?}
    B -->|是| C[升级到 64K<br/>直接重试]
    B -->|否| D{重试次数 < 3?}
    D -->|是| E[注入续写提示<br/>重试]
    D -->|否| F[返回错误]
```

## 错误扣留策略

Claude Code 的精妙设计：**可恢复的错误不暴露给用户**。

```mermaid
sequenceDiagram
    participant Q as query()
    participant API as Claude API
    participant QE as QueryEngine

    API-->>Q: MOT 错误
    Q->>Q: 扣留！不 yield
    Q->>Q: 尝试恢复
    alt 恢复成功
        Q->>Q: 重试成功
        Note over Q: 用户完全无感知
    else 恢复失败
        Q-->>QE: yield 错误
        QE-->>User: 显示错误
    end
```

**为什么这样做？**
- SDK 消费者收到 `error` 会终止会话
- 扣留确保前端只看到"干净"的结果流

## 循环终止条件

```
循环退出当且仅当：
  ✓ 模型返回纯文本（无 tool_use）
  ✗ 达到 maxTurns 限制
  ✗ USD 预算超限
  ✗ 用户中断
  ✗ 不可恢复错误
  ✗ 连续 3 次 autocompact 失败（熔断器）
```

## 设计亮点

### 1. 状态 vs 参数的分离

```typescript
// params 不可变
const { systemPrompt, userContext, ... } = params

// state 可变，通过整体赋值更新
let state: State = {
  messages: params.messages,
  toolUseContext: params.toolUseContext,
  turnCount: 0,
}
```

### 2. Feature Flag 条件加载

```typescript
// 编译时消除
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? require('./services/compact/reactiveCompact.js')
  : null

// 使用时检查
if (reactiveCompact) {
  await reactiveCompact.apply(...)
}
```

### 3. using 关键字资源管理

```typescript
// generator 退出时自动清理
using pendingMemoryPrefetch = startRelevantMemoryPrefetch(...)

// 等价于 try-finally
try {
  // 使用资源
} finally {
  pendingMemoryPrefetch[Symbol.dispose]()
}
```

---

[← 概述](02-overview.md) | [上下文工程 →](04-context-engineering.md)
