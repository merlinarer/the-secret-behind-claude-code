# 📋 概述

> Claude Code 的技术选型与核心设计原则

## 解决什么问题

Claude Code 是 **AI 编程 Agent** 的生产级实现。它不只是生成代码片段，而是：

```mermaid
graph LR
    A[用户目标] --> B["Claude Code<br/>自主 Agent"]
    B --> C[搜索代码库]
    B --> D[读取配置]
    B --> E[编写代码]
    B --> F[执行测试]
    B --> G[修复错误]
    B --> H[提交代码]

    style B fill:#7c3aed,color:#fff
```

**对比三级范式：**

| 级别 | 产品 | 能力 | 局限性 |
|------|------|------|--------|
| 代码补全 | Copilot | 预测下一行 | 单点预测 |
| IDE 聊天 | Cursor Chat | 生成代码片段 | 不执行操作 |
| 自主 Agent | Claude Code | 多步自主执行 | 需要安全控制 |

## 技术栈

| 层次 | 技术 | 说明 |
|------|------|------|
| 运行时 | Bun | 高性能 + Feature Flag 编译消除 |
| 语言 | TypeScript | 1,884 文件，512K+ 行 |
| UI | React + Ink | 自研终端渲染器 |
| 布局 | Yoga | Facebook Flexbox |
| 验证 | Zod | 运行时类型校验 |

## 6 条核心设计原则

### 1. Generator-based 流式架构

```mermaid
sequenceDiagram
    participant U as 用户
    participant Q as query()
    participant API as Claude API
    participant STE as StreamingToolExecutor

    U->>Q: 输入
    Q->>API: 流式调用
    API-->>STE: tool_use block 完整
    STE->>STE: 立即执行工具
    API-->>Q: 流式 Token
    Q-->>U: 实时显示
    STE-->>Q: 工具结果
    Q->>Q: 循环
```

**为什么用 Generator？**
- 天然流式语义，`yield` 产出每个 Token
- `generator.return()` 自动级联清理整个调用链
- 背压控制：消费端处理完才继续

### 2. 防御性分层安全

```mermaid
flowchart TD
    A[工具调用请求] --> B[权限规则匹配]
    B --> C[Bash AST 分析]
    C --> D[23项安全验证]
    D --> E[ML 分类器]
    E --> F[用户确认]
    F --> G[执行]

    style B fill:#10b981,color:#fff
    style C fill:#3b82f6,color:#fff
    style D fill:#f59e0b
    style E fill:#ef4444
    style F fill:#7c3aed,color:#fff
```

每层使用**不同技术**，单一 bug 无法绕过所有层。

### 3. 编译时 Feature Gate

```typescript
// 编译时被消除，外部构建完全移除
const reactiveCompact = feature('REACTIVE_COMPACT')
  ? require('./services/compact/reactiveCompact.js')
  : null
```

### 4. 状态集中 + 不可变更新

```mermaid
flowchart LR
    A[状态存储] --> B[getAppState]
    A --> C[setAppState]
    C --> D[Immutable Update]
    D --> A

    style A fill:#7c3aed,color:#fff
```

所有共享状态通过 `bootstrap/state.ts` 的 getter/setter 访问，打破 import 循环。

### 5. 渐进式压缩

| 级别 | 方式 | 成本 | 说明 |
|------|------|------|------|
| Snip | 直接裁剪 | 零 | 历史消息剪裁 |
| Microcompact | 工具结果压缩 | 近零 | 缓存感知编辑 |
| Collapse | 折叠投影 | 中 | 读时投影，可逆 |
| Autocompact | 子Agent摘要 | 高 | 最后手段 |

### 6. 工具即扩展点

所有工具（内置/MCP/插件）共享同一接口：

```typescript
interface Tool {
  name: string
  isReadOnly(): boolean
  isConcurrencySafe(): boolean
  inputSchema: ZodSchema
  execute(): Promise<ToolResult>
}
```

## 源码目录结构

```
src/
├── query.ts              # 核心循环 (1,728 行)
├── QueryEngine.ts        # 会话管理 (1,155 行)
├── Tool.ts               # 工具接口
├── tools/                # 66+ 工具
├── services/
│   ├── compact/          # 压缩系统
│   ├── mcp/             # MCP 协议
│   └── api/              # API 客户端
├── memdir/               # 记忆系统
├── hooks/                # Hook 系统
├── ink/                  # 终端渲染器 (251KB)
└── bootstrap/state.ts   # 状态管理
```

## 架构总览图

```mermaid
graph TB
    User[用户终端] --> CLI[CLI 入口]
    CLI --> REPL[REPL 模式]
    CLI --> Print["-p 单次查询"]
    CLI --> SDK[SDK 模式]

    REPL --> QE[QueryEngine]
    Print --> QE
    SDK --> QE

    QE --> Query["query() 循环"]
    Query --> Context[上下文工程]
    Query --> Tools[工具系统]
    Query --> API[API 服务]

    Context --> SysPrompt[系统提示词]
    Context --> ClaudeMd[CLAUDE.md]
    Context --> Compact[压缩流水线]

    Tools --> Bash[BashTool]
    Tools --> File[文件工具]
    Tools --> Agent[AgentTool]
    Tools --> MCP[MCP 桥接]

    API --> Stream[流式响应]
    API --> Retry[重试降级]
    API --> Cache[提示词缓存]

    style Query fill:#7c3aed,color:#fff
    style QE fill:#3b82f6,color:#fff
```

## 关键数据

| 指标 | 数值 |
|------|------|
| TypeScript 文件 | ~1,884 |
| 源码总行数 | 512,000+ |
| 内置工具数 | 66+ |
| 压缩流水线级数 | 4 级 |
| 安全防御层数 | 5 层 |
| 启动关键路径 | ~235ms |

---

[← 快速入门](01-quick-start.md) | [主循环 →](03-main-loop.md)
