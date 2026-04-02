# ⚡ 性能优化

> 为什么 Claude Code 用起来"感觉很快"

## 三大性能优化策略

### 1. 全链路流式输出

```mermaid
sequenceDiagram
    participant API as Claude API
    participant UI as 用户界面

    API-->>UI: Token 1
    API-->>UI: Token 2
    API-->>UI: Token 3
    Note over UI: 用户立即看到文字出现

    loop 完整响应
        API-->>UI: ...
    end
```

不是等模型全部想完再显示，而是**每生成一个 token 就立刻展示**。

### 2. 工具预执行

```mermaid
sequenceDiagram
    participant API as Claude API
    participant STE as StreamingToolExecutor

    API->>API: 模型生成工具调用
    Note over API: 5-30 秒流式窗口
    API-->>STE: tool_use block 完整
    STE->>STE: 开始执行工具
    API->>API: 继续生成
    STE-->>STE: 工具完成 (~1s)

    Note over STE: ~1s 延迟被隐藏
```

### 3. 9 阶段并行启动

```mermaid
flowchart TD
    P1[Phase 1<br/>模块求值] --> P2[Phase 2<br/>模块加载 + 并行预取]
    P2 --> P3[Phase 3<br/>CLI 解析]
    P3 --> P4[Phase 4<br/>Commander 设置]
    P4 --> P5[Phase 5<br/>await MDM + Keychain]
    P5 --> P6[Phase 6<br/>init 14 步]
    P6 --> P7[Phase 7<br/>启动 REPL]
    P7 --> P8[Phase 8<br/>延迟预取]
    P8 --> P9[Phase 9<br/>懒加载遥测]

    style P2 fill:#10b981,color:#fff
    style P8 fill:#3b82f6,color:#fff
```

**关键路径仅 ~235ms**

## 提示词缓存

```mermaid
flowchart LR
    A[首次请求] --> B[50-100K token<br/>完整上传]
    B --> C[缓存前缀]

    D[后续请求] --> E[仅新增部分]
    E --> C
    C --> F[命中缓存<br/>节省 50-100K token]

    style B fill:#f59e0b
    style F fill:#10b981,color:#fff
```

### 缓存优化策略

| 策略 | 说明 |
|------|------|
| 静态/动态分割 | `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` |
| Beta header 粘性锁存 | 防止中途变更导致缓存失效 |
| 工具断点 | 最后工具标记 cache_control |

## 异步预取

```mermaid
flowchart LR
    A[模型生成中...] --> B[记忆预取]
    B --> C[Sonnet 语义评估]
    C --> D[返回相关记忆]

    A --> E[继续流式输出]
    D --> F[结果就绪]

    Note over B,C: ~250ms 延迟被隐藏
```

## 内存映射优化

单次遍历扫描文件：

```
朴素方法：stat → sort → read (N + 200 次 syscall)
优化方法：read → sort (N 次 syscall)
```

---

[← 安全设计](07-security.md)
