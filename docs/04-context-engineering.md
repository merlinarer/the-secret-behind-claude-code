# 📝 上下文工程

> 如何让模型"看到"正确的信息

## 核心挑战

LLM 有固定的上下文窗口（最大 200K token），但真实编程会话可能产生百万级 token 的信息。

```mermaid
flowchart LR
    A[真实会话] -->|百万 Token| B[超出]
    B --> C{取舍决策}
    C -->|丢弃| D[模型遗忘]
    C -->|保留| E[上下文爆炸]

    style B fill:#ef4444,color:#fff
```

Claude Code 的解决方案：**渐进式压缩 + 智能上下文构建**

## 上下文构建全景

```mermaid
flowchart TB
    subgraph SystemPrompt["系统提示词"]
        A1[归属头] --> SP
        A2[CLI 前缀] --> SP
        A3[工具描述] --> SP
        A4[安全规则] --> SP
    end

    subgraph Context["上下文"]
        B1[Git 状态] --> SysCtx
        B2[CLAUDE.md] --> UserCtx
        B3[当前日期] --> UserCtx
    end

    subgraph Messages["消息历史"]
        C1[用户消息]
        C2[助手响应]
        C3[工具结果]
    end

    SP --> API[API 请求]
    SysCtx --> API
    UserCtx --> API
    Messages --> API
```

## 三大上下文支柱

| 支柱 | 内容 | 更新频率 |
|------|------|---------|
| **系统提示词** | 身份定义、能力边界、行为规则 | 极稳定 |
| **系统/用户上下文** | Git 状态、项目配置、日期 | 每会话一次 |
| **消息历史** | 对话记录、工具调用及结果 | 每轮更新 |

## 4 级压缩流水线

```mermaid
flowchart TD
    Input[消息列表] --> L1[1. Tool Result 预算裁剪]
    L1 --> L2[2. History Snip]
    L2 --> L3[3. Microcompact]
    L3 --> L4[4. Context Collapse]
    L4 --> L5[5. Autocompact]

    L1 -->|零成本| L2
    L2 -->|零成本| L3
    L3 -->|近零成本| L4
    L4 -->|中等成本| L5
    L5 -->|高成本| Done[压缩完成]

    style L1 fill:#10b981,color:#fff
    style L5 fill:#ef4444,color:#fff
```

### 各级详解

#### Level 1: Tool Result 预算裁剪

```mermaid
flowchart LR
    A[工具结果 2.3MB] --> B{超过阈值?}
    B -->|是| C[持久化到磁盘]
    B -->|否| D[保留]
    C --> E[上下文仅保留预览]
    D --> E

    style C fill:#f59e0b
```

超过 50K 字符的工具结果**持久化到磁盘**，上下文只保留 2KB 预览。

#### Level 2: History Snip

直接裁剪历史消息中的冗余部分，释放 Token。纯本地操作，零成本。

#### Level 3: Microcompact

| 场景 | 策略 | 缓存影响 |
|------|------|---------|
| 缓存已冷（用户离开后回来） | 直接修改消息内容 | 无额外影响 |
| 缓存仍热（活跃对话） | 使用 `cache_edits` API 块 | 保持缓存热度 |

#### Level 4: Context Collapse

**投影式折叠**——不修改原始消息，只在发送 API 请求时投影折叠视图。

```mermaid
flowchart LR
    A[原始消息] --> B[折叠视图]
    B --> C[API 请求]

    A -.->|不修改| A
    B -.->|可逆| A
```

#### Level 5: Autocompact

最后手段——fork 子 Agent 生成整个对话摘要。

```mermaid
flowchart TD
    A[触发阈值] --> B[fork 压缩 Agent]
    B --> C[生成分析]
    C --> D[生成摘要]
    D --> E[替换原始历史]

    E --> F[自动恢复机制]
    F --> F1[恢复最近 5 个文件]
    F --> F2[恢复已激活技能]
    F --> F3[重新通告上下文]
```

## Token 估算策略

```mermaid
flowchart LR
    A[消息列表] --> B{有 API usage 数据?}
    B -->|是| C[用 server 报告值<br/>作为锚点]
    B -->|否| D[完全估算]
    C --> E[加上增量估算]
    E --> F[总 Token 数]

    style C fill:#10b981,color:#fff
```

**锚点策略**：用 API 返回的精确 `usage` 数据 + 后续消息的粗略估算，精度 <5%。

## 提示词缓存优化

```mermaid
flowchart LR
    subgraph Static["静态部分 (global 缓存)"]
        A1[归属头]
        A2[核心指令]
        A3[工具描述]
    end

    subgraph Dynamic["动态部分 (不缓存)"]
        B1[MCP 工具]
        B2[语言偏好]
        B3[输出格式]
    end

    Static --> CacheHit[缓存命中]
    Dynamic --> CacheMiss[缓存失效]

    style Static fill:#10b981,color:#fff
    style Dynamic fill:#ef4444,color:#fff
```

**边界标记** `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 将系统提示词分为静态/动态两部分，实现全球共享缓存。

## system-reminder 注入机制

```mermaid
flowchart LR
    A[系统信息] --> B[<system-reminder>]
    B --> C[注入消息]
    C --> D[模型可识别<br/>非用户输入]

    style B fill:#7c3aed,color:#fff
```

用于注入：记忆召回结果、延迟工具列表、技能信息等。

## 压缩后自动恢复

```mermaid
flowchart TD
    A[压缩完成] --> B[恢复最近 5 个文件]
    B --> C[恢复已激活技能]
    C --> D[重新通告上下文]
    D --> E[继续循环]

    style B fill:#3b82f6,color:#fff
    style E fill:#10b981,color:#fff
```

每个恢复文件限 5K Token，技能恢复总预算 25K Token。

## 关键常量

| 常量 | 值 | 用途 |
|------|-----|------|
| AUTOCOMPACT_BUFFER_TOKENS | 13,000 | 触发阈值缓冲 |
| DEFAULT_MAX_RESULT_SIZE | 50,000 chars | 工具结果持久化阈值 |
| POST_COMPACT_MAX_FILES | 5 | 压缩后恢复文件数 |
| MAX_CONSECUTIVE_FAILURES | 3 | 熔断器阈值 |

---

[← 主循环](03-main-loop.md) | [记忆系统 →](05-memory.md)
