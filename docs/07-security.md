# 🛡️ 安全设计

> 5 层纵深防御确保 AI 执行操作的安全性

## 为什么需要 5 层防御？

Claude Code 在**用户的真实机器上**执行代码。模型不是完美的——可能因上下文混淆生成错误命令，或被恶意 README 中的 prompt injection 误导。

```mermaid
flowchart TD
    A["rm -rf /"] --> B[单层防御]
    B --> C{绕过?}
    C -->|是| D[灾难发生]
    C -->|否| E[阻止]

    A --> F[5 层防御]
    F --> G1[权限规则]
    G1 --> G2[Bash AST]
    G2 --> G3[23项验证]
    G3 --> G4[ML 分类]
    G4 --> G5[用户确认]
    G5 --> H[阻止]

    style D fill:#ef4444,color:#fff
    style H fill:#10b981,color:#fff
```

## 5 层防御详解

```mermaid
flowchart TD
    L1[1. 权限规则匹配] --> L2[2. Bash AST 分析]
    L2 --> L3[3. 23项安全验证]
    L3 --> L4[4. ML 分类器]
    L4 --> L5[5. 用户确认]
    L5 --> E[执行]

    L1 --> |跳过| E
    L2 --> |绕过| E

    style L1 fill:#3b82f6,color:#fff
    style L2 fill:#7c3aed,color:#fff
    style L3 fill:#f59e0b
    style L4 fill:#ef4444
    style L5 fill:#10b981,color:#fff
```

### 第 1 层：权限规则匹配

基于 CLAUDE.md 的 `allowedTools` 或 `--allowedTools` 标志：

```markdown
# CLAUDE.md
allowedTools:
  - Read
  - Glob
  - Grep
  - Bash: ["npm test", "npm run build"]
```

### 第 2 层：Bash AST 分析

使用 **tree-sitter** 解析 Bash 命令为语法树，而非正则匹配：

```mermaid
flowchart LR
    A["rm -rf /"] --> B[正则匹配]
    B --> C[可绕过]

    A --> D[tree-sitter AST]
    D --> E[识别: rm -rf /]
    E --> F[阻止]

    style C fill:#ef4444,color:#fff
    style F fill:#10b981,color:#fff
```

**可检测的变形：**
- `r"m" -rf /`
- `$(echo rm) -rf /`
- `eval "rm -rf /"`

### 第 3 层：23 项安全验证

硬编码的已知危险模式：

| 类别 | 检查项 |
|------|--------|
| 文件系统 | 写入 `/etc/`, `~/.ssh/`, 系统目录 |
| 网络 | 可疑的 curl/wget 下载 |
| 凭证 | 硬编码密码、环境变量泄露 |
| Shell | 命令注入、变量展开 |

### 第 4 层：ML 分类器

语义上下文判断，`yoloClassifier` 捕获静态规则覆盖不到的新型危险模式。

### 第 5 层：用户确认

```mermaid
flowchart LR
    A[危险操作] --> B[确认对话框]
    B --> C{用户响应}
    C -->|确认| D[执行]
    C -->|拒绝| E[阻止]

    style B fill:#7c3aed,color:#fff
```

有 **200ms 防抖保护**，防止键盘连击导致误确认。

## 关键设计原则

### 纵深防御

> 各层使用**完全不同技术**：规则匹配、语法解析、机器学习、人类判断

单一类别的 bug 无法同时绕过所有层。

### 最小权限原则

```mermaid
flowchart LR
    A[提取 Agent] --> B[只读工具<br/>Read/Grep/Glob]
    A --> C[Bash<br/>仅 ls/find/grep]
    A --> D[Edit/Write<br/>仅记忆目录]

    style B fill:#10b981,color:#fff
    style D fill:#f59e0b
```

### 隔离执行

子 Agent 使用 **Git Worktree** 获得独立代码副本，防止多 Agent 同时修改同一文件。

---

[← 工具系统](06-tools.md) | [性能优化 →](08-performance.md)
