# Claude Code 推理框架分析及与 LangGraph 的对比

## Claude Code 推理框架

Claude Code 的核心推理框架是 **模型驱动的 ReAct 循环**（Reasoning + Acting），而非预定义的图结构。其关键组件：

### 1. 隐式推理循环（Implicit Reasoning Loop）

```
观察 → 思考(thinking) → 决策 → 工具调用 → 观察 → ...
```

- **thinking 块**：模型在产生工具调用前，先进行内部推理（你可看到 `thinking` 标记）
- 循环没有显式的图定义——模型自己决定何时停止、何时调用工具、何时回复用户
- 通过 system prompt 中的指令约束行为边界，而非通过图结构约束流程

### 2. 核心机制

| 组件 | 作用 |
|------|------|
| System Prompt | 定义角色、工具集、行为规范（如安全策略、代码风格） |
| Tool Definitions | 每个工具有 name/description/parameters，模型自主选择调用 |
| Context Window | 所有状态（对话历史、工具结果、文件内容）都在上下文窗口中流转 |
| Task/Plan System | 通过 `TaskCreate`、`EnterPlanMode` 等工具提供结构化的工作管理 |
| Memory | 基于文件的持久化记忆系统，分 user/feedback/project/reference 四类 |
| Cron/Scheduling | 支持定时任务和后台执行 |

### 3. 推理特点

- **模型自主决策**：流程由模型推理涌现，无硬编码状态机
- **单一上下文**：所有信息在同一个 context window 中，不需要外部状态序列化
- **灵活性高**：可以处理开放式任务，不需要预定义每条路径

---

## 与 LangGraph 的关键差别

### 1. 流程控制哲学

| 维度 | Claude Code | LangGraph |
|------|------------|-----------|
| **控制方式** | 模型涌现（emergent） | 显式图定义（explicit） |
| **执行模型** | 模型推理 → 自主选工具 | `StateGraph` 节点 + 条件边 |
| **流程定义** | 在 prompt 中用自然语言描述 | 用代码定义 `StateGraph` / `add_node` / `add_edge` |
| **循环机制** | 模型自主决定何时终止 | 程序员定义 `END` 或循环条件 |

### 2. 状态管理

| 维度 | Claude Code | LangGraph |
|------|------------|-----------|
| **状态载体** | Context window（对话历史）| 显式 `TypedDict` / `Pydantic` State |
| **状态持久化** | 服务端对话压缩 + Memory 文件 | `Checkpointer`（如 `SqliteSaver`） |
| **状态可见性** | 隐式，依赖模型对上下文的理解 | 显式，可编程读写 |
| **人工介入** | 用户在对话中直接干预 | `interrupt` / `Command` 暂停图执行 |

### 3. 工具/节点抽象

```
Claude Code 模型：
  模型 ←→ 工具（所有工具平等，由模型选择调用）

LangGraph 模型：
  Node A → Node B → [条件判断] → Node C 或 Node D
  每个节点是确定性函数，边定义流转规则
```

- Claude Code 中工具是**被模型调用的能力**，调用时机由模型判断
- LangGraph 中节点是**图执行的一个步骤**，何时执行由图的边决定

### 4. 关键差异总结

```
Claude Code：
  智能体 = 大模型 + 工具集 + System Prompt
  流程   = 模型的推理链条
  优势   = 灵活性、适应开放式任务、少代码
  劣势   = 不确定性、难以精确控制流程

LangGraph：
  智能体 = StateGraph(节点, 边, 条件路由) + Checkpointer
  流程   = 预定义的图执行路径
  优势   = 精确控制、可测试、可复现、支持复杂分支
  劣势   = 需要预先设计所有路径、代码量大
```

### 5. 可以类比的关系

如果把构建 AI Agent 比作编程范式：

- **Claude Code** ≈ 动态语言（Python/JS）——运行时决定行为，灵活但不易静态分析
- **LangGraph** ≈ 静态类型 + 状态机（Rust/状态图）——编译期定义结构，确定性高但需要更多设计

两者并非对立——LangGraph 也可以在节点内部使用 LLM 进行推理（如 `ChatAnthropic` 节点），区别在于**外层控制流是由代码定义还是由模型涌现**。
