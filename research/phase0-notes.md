# Phase 0: 研究笔记

## 核心问题定义

**问题**：AI Agent 缺少运行在"潜意识层"的世界模型，无法自动维护环境状态并随时间演化。

**表现**：Agent 能记住"User 说要去上班"，但不会自动推断"一小时后 User 应该已经到了"。

**类比**：人脑不需要主动推理就知道"出门一小时→应该到了"。这是 System 1（快思考）自动完成的，不是 System 2（慢思考）的产物。

---

## 一、AI / Agent 方向的 World Model

### 1.1 World Models (Ha & Schmidhuber, 2018)
- **论文**: "World Models" (2018)
- **核心**: Agent 在内部构建环境的紧凑表示，在这个表示上做规划和决策，而不是直接在原始观测上操作
- **局限**: 主要用于强化学习环境（像素输入→隐状态→预测），不是自然语言场景
- **对我们的启示**: "内部表示"和"在内部表示上做规划"这个范式是对的，但需要迁移到自然语言领域

### 1.2 Yann LeCun's World Model Proposal (2022)
- **论文**: "A Path Towards Autonomous Machine Intelligence" (2022)
- **核心**: LMM (世界模型) 应该能做：
  - 对当前状态的压缩表示
  - 逆向模型（动作→状态变化）
  - 正向模型（当前状态 + 动作→未来状态）
  - 对象和关系图
  - 规划
- **局限**: 仍然是理论框架，没有实际实现
- **对我们的启示**: "正向模型"就是我们要的——给定"User 在去公司的路上" + "时间过了1小时" → 推断"User 到了公司"

### 1.3 CoEx - Co-evolving World-model and Exploration (2025)
- **arXiv**: 2507.22281
- **核心**: 现代 LLM Agent 依赖预训练中的世界模型，但无法有效吸收新观测来更新内部世界模型
- **启示**: 这正是我们的问题——Agent 有预训练的世界知识（知道"上班"需要时间），但没有**运行时更新的、个性化的世界状态**

### 1.4 对话状态跟踪 (Dialogue State Tracking)
- **领域**: 语音助手/客服机器人
- **核心**: 维护对话中的用户意图、槽位填充、上下文状态
- **局限**: 通常是单轮对话内的，不跨 session、不考虑时间流逝
- **对我们的启示**: DST 的"状态"概念可以参考，但需要扩展到跨 session 的时间感知版本

### 1.5 BDI Agent Architecture (Belief-Desire-Intention)
- **核心**: 
  - **Belief**: Agent 对世界的认知（我们的世界模型）
  - **Desire**: Agent 的目标
  - **Intention**: Agent 正在执行的计划
- **对我们的启示**: Belief 层就是我们要构建的东西。BDI 框架中 Belief 是**可更新的**，当 Agent 获取新信息或时间流逝时，Belief 应该更新

---

## 二、认知科学方向

### 2.1 双重加工理论 (Kahneman)
- **System 1**: 快速、直觉、自动（潜意识层）
- **System 2**: 缓慢、理性、费力（意识层）
- **对我们的启示**: 世界模型应该运行在 System 1 层——对 LLM 透明地注入已更新的状态

### 2.2 Predictive Processing / Free Energy Principle (Friston, Clark)
- **核心**: 大脑是一个预测机器，不断生成对世界的预测，然后用实际输入来修正
- **对我们的启示**: Agent 也应该有"预测"——根据上次对话时间和内容，预测当前状态应该是什么

### 2.3 Situation Models (Zwaan & Radvansky)
- **核心**: 人在阅读/对话时，大脑会构建情境模型（谁在哪在做什么），这个模型是动态更新的
- **对我们的启示**: Agent 也需要为每个关键实体维护一个情境模型

### 2.4 Mental Time Travel
- **核心**: 人能回到过去回忆，也能跳到未来模拟
- **对我们的启示**: Agent 需要能"回放"事件历史并推断"如果现在问，状态应该是什么"

---

## 三、逻辑与推理方向

### 3.1 Event Calculus (Murray Shanahan)
- **核心**: 用一阶逻辑描述事件如何随时间改变 fluents（状态变量）
- **关键概念**:
  - `initiates(E, F, T)` — 事件 E 在时间 T 启动 fluent F
  - `terminates(E, F, T)` — 事件 E 在时间 T 终止 fluent F
  - `holdsAt(F, T)` — fluent F 在时间 T 成立
- **对我们的启示**: 可以用类似的方式定义规则——`initiates("User说去上班", "User在路上", T)` + `terminates_after("User在路上", T+1h)`

### 3.2 Frame Problem
- **核心**: 如何描述"什么东西没变"？每说一个动作，不需要列出所有没变的东西
- **对我们的启示**: 世界模型不需要维护所有状态，只需要维护"活跃"的状态（User 在哪、月华状态、容器状态）

### 3.3 Commonsense Reasoning (Cyc, ConceptNet)
- **核心**: 编码人类常识（出门上班需要时间，睡觉需要时间）
- **对我们的启示**: 我们需要一个"常识规则库"——简单但可配置的

---

## 四、现有系统分析

### 4.1 MemOS (当前记忆系统)
- **有**: trace 记录、policy 抽象、world models 存储概念
- **缺**: 没有自动演化机制，没有时间感知，world models 是静态存储
- **结论**: 可以在现有架构上扩展，不是推倒重来

### 4.2 其他 Agent 框架
- **LangChain**: 有 memory 概念（BufferMemory, ConversationSummaryMemory），但没有世界模型
- **CrewAI**: 有角色和任务，但没有持久化世界状态
- **AutoGPT**: 有反思循环，但没有时间感知

**结论**: 目前没有主流框架解决这个问题

---

## 五、关键设计问题（待回答）

1. **世界模型应该存储在哪里？** — MemOS 已有 world models 概念，还是独立组件？
2. **演化引擎用什么语言？** — Python 脚本？规则引擎？还是让 LLM 自己推理？
3. **粒度是多少？** — 只跟踪人，还是也跟踪任务、系统状态？
4. **更新频率？** — 每次对话前？还是定时运行？
5. **多 Agent 共享？** — 星野和月华的世界模型应该是同一个还是各自独立？

---

## 参考文献

### 关键论文
- Ha & Schmidhuber (2018) "World Models"
- LeCun (2022) "A Path Towards Autonomous Machine Intelligence"
- Shanahan (1997) "Event Calculus"
- Friston (2010) "The Free-Energy Principle"
- Clark (2013) "Whatever next?" (Predictive Processing)
- Kahneman (2011) "Thinking, Fast and Slow"
- Zwaan & Radvansky (1998) "Situation Models in the Comprehension of Text"
- Rao & Georgeff (1995) "BDI Agents: From Theory to Practice"

### 相关项目
- CoEx (2025) - arXiv:2507.22281
- Cosmos-Reason1 (2025) - arXiv:2503.15558
- VECSR (2025) - arXiv:2505.02144
- MACI (2025) - arXiv:2501.16689
- E-mem (2026) - arXiv:2601.21714
- Episodic Memory in AI Agents (2025) - arXiv:2501.11739
