# 🧠 记忆系统

> 让 Claude Code 从"无状态工具"进化为"跨会话学习的伙伴"

## 核心约束

> **只记忆不可从当前项目状态推导的信息。**

```mermaid
flowchart LR
    A[获取到信息] --> B{可从代码/Git<br/>直接获取?}
    B -->|是| Skip[不保存]
    B -->|否| Save[保存到记忆]

    style Skip fill:#10b981,color:#fff
    style Save fill:#7c3aed,color:#fff
```

**为什么有这个约束？** 防止记忆与现实漂移。代码重构后，记忆中的路径可能误导 Agent。

## 四种记忆类型

```mermaid
flowchart TD
    subgraph Types["四种类型"]
        U[user<br/>用户记忆] 
        F[feedback<br/>反馈记忆]
        P[project<br/>项目记忆]
        R[reference<br/>引用记忆]
    end

    U -->|始终私有| Private[私有]
    F -->|偏向私有| Private
    P -->|偏向团队| Shared[共享]
    R -->|偏向团队| Shared

    style U fill:#3b82f6,color:#fff
    style F fill:#f59e0b
    style P fill:#10b981,color:#fff
    style R fill:#7c3aed,color:#fff
```

| 类型 | 记什么 | 示例 |
|------|--------|------|
| **user** | 用户身份、偏好、知识背景 | "用户是数据科学家" |
| **feedback** | 对 Agent 行为的纠正/肯定 | "不要在响应末尾总结" |
| **project** | 项目进展、决策、截止日期 | "2026-03-05 合并冻结" |
| **reference** | 外部系统位置信息 | "Bug 追踪在 Linear INGEST" |

## 存储架构

```mermaid
flowchart LR
    A[~/.claude/projects/<hash>/memory/] --> B[MEMORY.md<br/>索引文件]
    A --> C[记忆文件们]
    C --> D[*.md<br/>YAML frontmatter]

    B --> E[每次会话<br/>完整加载]
    D --> F[语义召回<br/>按需加载]

    style B fill:#7c3aed,color:#fff
```

### 记忆文件格式

```markdown
---
name: 简洁回复偏好
description: 用户不希望在响应末尾看到总结
type: feedback
---

不要在每次响应末尾总结已完成的操作。

**Why:** 用户明确表示可以自己阅读 diff。
**How to apply:** 所有响应保持简洁，省略尾部总结。
```

**为什么 `description` 很重要？** 语义召回主要依赖它判断相关性。

## 记忆召回流程

```mermaid
flowchart TD
    A[用户查询] --> B[scanMemoryFiles<br/>扫描目录]
    B --> C[formatMemoryManifest<br/>构建清单]
    C --> D[selectRelevantMemories<br/>Sonnet 语义评估]
    D --> E[过滤已展示]
    E --> F[返回 RelevantMemory]

    B --> |最多 200 文件<br/>只读前 30 行| B

    style D fill:#7c3aed,color:#fff
```

### 召回策略

| 策略 | 说明 |
|------|------|
| **语义召回** | 用 Sonnet 模型评估相关性，而非关键词匹配 |
| **时间戳辅助** | ISO 时间戳让模型判断记忆新鲜度 |
| **最多 5 个** | 召回价值和上下文成本的平衡 |
| **异步预取** | ~250ms 延迟被流式窗口覆盖 |

## 后台记忆提取

主 Agent 完成响应后，后台 Agent 自动从对话中提取记忆：

```mermaid
sequenceDiagram
    participant Main as 主 Agent
    participant Hooks as Stop Hooks
    participant Extract as 提取 Agent

    Main->>Main: 生成响应
    Main->>Hooks: 触发 stop hooks
    Hooks->>Hooks: hasMemoryWrites 检查
    alt 主 Agent 未写记忆
        Hooks->>Extract: runForkedAgent()
        Extract->>Extract: Turn 1: 读取已有记忆
        Extract->>Extract: Turn 2: 写入新记忆
        Extract->>Hooks: 完成
        Hooks->>User: "Memory saved: ..."
    end
```

**互斥机制**：主 Agent 已写记忆则跳过提取，避免重复。

## 记忆 vs CLAUDE.md

| 维度 | CLAUDE.md | 记忆系统 |
|------|-----------|---------|
| 性质 | 静态配置文件 | 动态知识库 |
| 维护 | 用户手动编辑 | Agent 自动写入 |
| 作用范围 | 团队共享 | 个人私有 |
| 加载方式 | 每次完整加载 | 索引预加载 + 召回 |

**互补关系**：CLAUDE.md 存"项目是什么"，记忆存"和这个人协作要注意什么"。

## 新鲜度与漂移防御

```mermaid
flowchart LR
    A[记忆文件] --> B[mtime 检测]
    B --> C{超过 1 天?}
    C -->|是| D[注入新鲜度警告]
    C -->|否| E[正常加载]

    D --> F["claims may be outdated..."]

    style D fill:#f59e0b
```

### 信任召回原则

```
记忆说 X 存在 ≠ X 现在存在

规则：记忆中的文件路径 → 用 Glob/Read 验证
```

## 团队记忆

当启用团队记忆时：

```
memory/
├── MEMORY.md          ← 私有索引
├── team/
│   ├── MEMORY.md      ← 团队索引
│   └── *.md          ← 团队记忆
```

| 类型 | 默认作用域 | 原因 |
|------|-----------|------|
| user | 始终私有 | 个人偏好不强制团队 |
| feedback | 偏向私有 | "不要总结"是个人偏好 |
| project | 偏向团队 | 里程碑是共享知识 |
| reference | 偏向团队 | 外部系统位置共享 |

## 什么不该保存

```
❌ 代码模式、约定、架构
❌ Git 历史、谁改了什么
❌ 调试方案（修复在代码里）
❌ CLAUDE.md 已有内容
❌ 临时任务细节
```

## 路径解析优先级

| 优先级 | 来源 | 用途 |
|--------|------|------|
| 1 | `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | SDK 集成 |
| 2 | `autoMemoryDirectory` in settings.json | 用户自定义 |
| 3 | `~/.claude/projects/<hash>/memory/` | 默认 |

---

[← 上下文工程](04-context-engineering.md) | [工具系统 →](06-tools.md)
