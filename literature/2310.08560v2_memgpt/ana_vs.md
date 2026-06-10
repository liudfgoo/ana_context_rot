# 五篇 LLM Agent 记忆管理论文：系统对比分析

## 论文列表

| # | 论文 | 年份/会议 | 代码 |
|---|------|----------|------|
| 1 | **MemGPT**: Towards LLMs as Operating Systems | 2023 / ICML 2024 | [research.memgpt.ai](https://research.memgpt.ai) |
| 2 | **ClawVM**: Harness-Managed Virtual Memory for Stateful Tool-Using LLM Agents | 2026 / EuroMLSys | [github.com/mpi-dsg/clawvm](https://github.com/mpi-dsg/clawvm) |
| 3 | **DMF**: A Deterministic Memory Framework for Conversational AI Agents | 2026 | [github.com/matstech/dmf](https://github.com/matstech/dmf) |
| 4 | **A-Mem**: Agentic Memory for LLM Agents | 2025 / NeurIPS 2025 | [github.com/WujiangXu/AgenticMemory](https://github.com/WujiangXu/AgenticMemory) |
| 5 | **ACC**: AI Agents Need Memory Control Over More Context | 2026 | — |

---

## 一、一句话定位

| 论文 | 一句话 |
|------|--------|
| **MemGPT** | 让 LLM Agent 像 OS 进程管理虚拟内存一样，通过函数调用**自助管理**上下文和外部存储之间的数据换入换出 |
| **ClawVM** | 让 Agent Harness 像 OS 内核一样**强制执行**类型化页面的生命期契约——该驻留的必须驻留，该写回的必须写回，该审计的必须审计 |
| **DMF** | 用一个纯数学公式（POS 标签统计 + 情感值 + 命名实体 + 指数衰减）**完全替代 LLM** 来做记忆管理，零 token 成本 |
| **A-Mem** | 借鉴 Zettelkasten 笔记法，让 LLM 在记忆**写入时**构建富含语义的结构化笔记网络，新记忆还能反向演化旧记忆 |
| **ACC** | 用一个 schema 约束的紧凑认知状态（CCS）**完全替代** transcript replay 和检索注入，状态更新是替换式而非累积式 |

---

## 二、核心问题诊断：五篇论文对"记忆失败"的不同归因

```
问题表象 — 相同:
  └→ 多轮对话/任务中 Agent 忘记约束、重复工作、幻觉增长、漂移

根因诊断 — 不同:
  
  MemGPT:   上下文窗口不够大，装不下所有历史（容量问题）
  ClawVM:   缺少强制执行的生命期契约——关键状态在压实/重置时被静默丢弃（安全问题）
  DMF:      LLM 做记忆管理太贵且不確定——每次摘要消耗数万 token 且同一输入产生不同摘要（效率+确定性问题）
  A-Mem:    记忆缺乏结构化组织和自主演化——被动存储，不会建立跨记忆的语义链接（结构化问题）
  ACC:      根本问题是"控制"——没有区分"检索到的信息"和"已提交的状态"，文本 artifacts 不能替代受控内部状态（治理问题）
```

---

## 三、核心机制对比

### 3.1 控制权：谁来决定记忆的读写？

```
LLM 自主决策 ←────────────────────────────────────→ 外部强制执行

MemGPT              A-Mem              ACC           ClawVM          DMF
   │                   │                 │              │              │
  LLM 全程           LLM 只在           CCM 负责      Harness 层     纯数学公式
  自主决策            写入时参与          压缩提交       强制执行契约    完全不涉及 LLM
   (决策者)            (组织者)           (压缩者)       (执行者)        (计算器)
```

| 论文 | 谁决定驻留 | 谁决定删除/驱逐 | 谁决定检索 |
|------|-----------|---------------|-----------|
| MemGPT | LLM 自己（通过函数调用） | LLM + Queue Manager（70% 预警/100% 强制驱逐） | LLM 自己 |
| ClawVM | Harness 策略引擎（两阶段贪心算法） | Harness（生命期降级 full→ptr） | Harness |
| DMF | 数学公式（Ω 生存分数） | 双层剪枝（hard-kill + budget-pressure） | 向量检索（确定性） |
| A-Mem | LLM（写入时构建笔记，检索时向量搜索） | **未实现**（只有一个 "prune" 标签） | 向量检索 + 链接扩展 |
| ACC | CCM（schema 约束压缩模型） | 替换式——不需要删除 | CCM + 资格门控 |

### 3.2 状态更新模型

```
累积式（需要遗忘机制）:
  MemGPT:   新消息追加到 FIFO → 旧消息被驱逐/摘要
  ClawVM:   新页面添加 → 旧页面降级 full→compressed→structured→ptr
  DMF:      新交互追加 → 旧交互 Ω 衰减 → hard-kill 删除
  A-Mem:    新笔记追加 → 旧笔记的 context/tags 被演化

替换式（不需要遗忘机制）:
  ACC:      CCS_t 完全替代 CCS_{t-1} → 固定大小，永不增长
```

### 3.3 记忆的粒度

| 论文 | 记忆单元 | 是否类型化 | 是否有 schema |
|------|---------|-----------|-------------|
| MemGPT | 非结构化文本块（消息） | 否 | 否 |
| ClawVM | Typed Pages（Bootstrap/Constraint/Plan/Preference/Evidence/Conversation） | ✅ 类型枚举 | ✅ 类型 + 最低保真度 + scope + provenance |
| DMF | 数值分数 + RawLTMRecord | 否（纯数值 + 原始文本） | 否 |
| A-Mem | Memory Note（JSON: content + keywords + tags + context + links + embedding） | ✅ 隐式（LLM 生成的结构） | ✅ JSON 字段 |
| ACC | Compressed Cognitive State（CCS） | ✅ 九字段 typed schema | ✅ 强约束，强制执行解析验证 |

### 3.4 检索与提交的分离

| 论文 | 检索到的信息能否直接进入状态？ | 是否需要资格门控？ |
|------|---------------------------|-----------------|
| MemGPT | ✅ 函数调用结果直接追加到 FIFO | 否（LLM 自主判断） |
| ClawVM | ⚠️ 通过两阶段贪心算法，但无显式门控 | 否（预算约束是唯一限制） |
| DMF | ✅ 检索到的 raw records 直接渲染进 prompt | 否 |
| A-Mem | ✅ 向量检索 + 链接扩展 → 直接作为上下文 | 否 |
| **ACC** | **❌ 检索 ≠ 状态。必须通过 Qualify 门控 + CCM 压缩后才能影响 CCS** | ✅ **这是 ACC 的核心创新** |

---

## 四、成本与开销对比

| 论文 | 记忆管理的 LLM 调用 | Token 开销 | 延迟开销 |
|------|-------------------|-----------|---------|
| MemGPT | **每次函数调用**（检索/写入/摘要在 prompt 内消耗 token） | 高（摘要消耗上下文 token） | 中等 |
| ClawVM | **零**（策略计算 + token 查表） | 零 | **< 50 μs/turn** |
| DMF | **零**（经典 NLP + 线性代数） | 零 | CPU: spaCy + 向量推理 |
| A-Mem | **写时多次**（Note Construction + Link Generation + Memory Evolution × k 条邻居） → 论文**未量化记忆管理的实际 LLM 调用成本** | ⚠️ 仅报告检索 prompt 的 ~1,200 tokens，**未含记忆管理环节** | 每操作 1.1-5.4s |
| ACC | **每轮 1 次 CCM 调用**（建议用微调小模型替代通用 LLM） | 低（CCM 的输入/输出是固定大小 CCS） | 低（如用专用小模型） |

### A-Mem 的成本盲区（特别警示）

A-Mem 论文报告 "85-93% token 减少" 是指**检索注入最终 answerer 的 prompt 大小**（~1,200 vs ~16,900 tokens），**不包含**：

- Note Construction 的 LLM 调用
- Link Generation 的 LLM 调用（分析新笔记 vs k 条邻居）
- Memory Evolution 的 LLM 调用（改写每条邻居）
- 每个演化步骤的**输入 token**（每条邻居的 context/tags 不断膨胀）

最坏情况每轮：1 + 1 + k = **12 次 LLM 调用**（k=10），每次输入上千 tokens。实际 token 消耗可能是报告值的 100-1000 倍。

---

## 五、遗忘 / 衰减 / 缩减机制对比

| 论文 | 记忆消失机制 | 粒度 | 是否可逆 |
|------|------------|------|---------|
| MemGPT | FIFO 驱逐 + 递归摘要压缩 | 消息块（固定比例） | ⚠️ 完整副本在 Recall Storage 中可检索 |
| ClawVM | 四级降级 full→compressed→structured→ptr | 页面级 | ✅ 指针可解析回完整内容 |
| DMF | 指数衰减 + hard-kill (Ω<0.05) + budget-pressure pruning | 交互级 | ❌ 驱逐后归档为 raw record |
| A-Mem | **未实现**（只有 "prune" 动作标签） | — | — |
| ACC | **不需要**——替换式更新使状态保持固定大小 | — | ⚠️ 被覆盖的旧 CCS 不可恢复；raw artifacts 仍在 M 中 |

### 遗忘设计的哲学差异

```
需要遗忘机制（累积式）:
  - MemGPT:   摘要压缩（有损）
  - ClawVM:   表示降级（可控）
  - DMF:      衰减+剪枝（数学化）

不需要遗忘机制（替换式）:
  - ACC:      每次全量替换（信息筛选发生在输入端）

遗忘机制缺失（设计缺陷）:
  - A-Mem:    记忆只增不减 → 记忆库无限膨胀
```

---

## 六、Prefix Cache 命中率（API 层面）

| 论文 | 跨 Turn 前缀稳定性 | 跨 Turn Prompt 大小 | Cache 分析 |
|------|------------------|-------------------|-----------|
| MemGPT | ⚠️ Working Context 偶尔修改触发 miss | ⚠️ 随对话增长 | 驱逐事件（~70%满）→ 递归摘要重写 → cache miss |
| ClawVM | ❌ 每轮选入的页面不同 | ✅ O(budget) | 前缀不定，但 prompt 短 |
| DMF | ❌ 检索结果每轮不同 | ✅ O(budget) | 同 ClawVM |
| A-Mem | ❌ 检索到的 notes + neighbors 每轮不同 | ✅ O(k) | 同 ClawVM |
| ACC | ❌ CCS 每轮完全替换 | ✅ O(1) 最小 | 跨 turn 只有 System Prompt 命中；turn 内 ReAct 循环命中率极高 |

### 核心矛盾

> 如果你想要 "fresh, relevant memory" → 每次注入的内存内容必然不同 → prefix cache 必然变化
> 如果你想要 "stable prefix for caching" → 内存内容必须不变 → 记忆过时
> **你只能选一个。**

---

## 七、生物/认知类比

每篇论文都借鉴了不同的外系统类比来论证其设计的合理性：

| 论文 | 类比源 | 核心映射 |
|------|--------|---------|
| MemGPT | **OS 虚拟内存** | 上下文 = 物理 RAM；外部存储 = 磁盘；函数调用 = 系统调用 |
| ClawVM | **OS 内核** | Harness = 内核；Page Table = 页表；生命周期 = 中断处理 |
| DMF | **Ebbinghaus 遗忘曲线** | Ω = 记忆强度；Δn = 交互计数（非物理时间）；指数衰减 = 遗忘 |
| A-Mem | **Zettelkasten 笔记法** | Memory Note = 索引卡片；Links = 卡片交叉引用；Evolution = 重读旧卡片时更新理解 |
| ACC | **人类工作记忆** | CCS = 工作记忆（容量有限）；episodic trace = 情景缓冲器；constraints = 执行控制 |

---

## 八、实验覆盖

| 论文 | 主要数据集 | 核心指标 | 模型参与 | 最大测试长度 |
|------|----------|---------|---------|------------|
| MemGPT | MSC + NaturalQuestions | 准确率 / ROUGE-L / CSIM | 需要真实 LLM | 5 sessions (~60 msgs) |
| ClawVM | 合成 workload + 12 Claude Code traces | 显式故障数 / Thrash Index | 纯轨迹重放 | 200 turns |
| DMF | LoCoMo + LongMemEval-10 | Accuracy / Token 消耗 | LLM-as-judge | 35 sessions (~9K tokens) |
| A-Mem | LoCoMo + DialSim | F1 / BLEU-1 / ROUGE-L / METEOR | 6 个基础模型 | 35 sessions |
| ACC | 30,000 turns（600 × 50）、4 个领域 | Relevance / 幻觉率 H_t / 漂移率 D_t / Memory 增长 | Agent-Judge 实时 | **50 turns / 场景** |

---

## 九、演化路径

```
2023  MemGPT        提出问题：上下文有限 → 需要分层存储
        │            方案：让 LLM 自己做内存管理（类比 OS 虚拟内存）
        │            遗留问题：不可靠、不可审计、依赖模型能力
        │
2025  A-Mem          批判：现有系统记忆结构太死板
        │            方案：借鉴 Zettelkasten，LLM 写时构建结构化知识网络
        │            遗留问题：只增不减、演化代价高、成本盲区
        │
2026  ┌ ClawVM       批判：缺少强制执行的安全网
        │            方案：Harness 层强制类型页面的驻留和持久化契约
        │            遗留问题：页面如何分类未解决
        │
      ├ DMF          批判：LLM 做记忆管理太贵且不確定
        │            方案：经典 NLP + 数学函数完全替代 LLM
        │            遗留问题：浅层信号无法理解复杂语义
        │
      └ ACC          批判：根本问题是控制——检索到的不等于该持久化的
                     方案：CCM 压缩 → CCS 替换式更新
                     遗留问题：CCS schema 设计、CCM 训练、跨 turn cache 差
```

---

## 十、可组合性：如果取各家之长

这五篇论文的贡献可以分层组合：

```
┌──────────────────────────────────────────────────┐
│  ACC: CCR 的架构分离                              │
│  Recall → Qualify → Commit 的写路径              │
│  + CCS 替换式更新语义                             │
│  + CCM 专用压缩模型                               │
├──────────────────────────────────────────────────┤
│  ClawVM: 安全底线                                 │
│  自动固定关键页面 + 生命期写回 + 故障可观测          │
│  6 类可观测故障模型                               │
├──────────────────────────────────────────────────┤
│  DMF: 零 LLM 信号提取                             │
│  信息密度 + 情感量 + 实体密度 + 语义偏离            │
│  为 CCS 字段提供自动化候选                         │
├──────────────────────────────────────────────────┤
│  A-Mem: 结构化记忆网络                             │
│  链接生成 + 记忆演化                               │
│  为 CCS 的 relational_map 提供实现                 │
├──────────────────────────────────────────────────┤
│  MemGPT: LLM 灵活策略                             │
│  LLM 自主决定检索时机和内容                        │
│  在安全网之上提供语义灵活性                        │
└──────────────────────────────────────────────────┘
```

**核心原则**（来自五篇论文的综合）：
1. **控制权下放**（MemGPT）—— LLM 能做出语义上最优的内存管理决策
2. **但必须兜底**（ClawVM）—— Harness 层强制关键状态不丢失，所有决策可审计
3. **能用规则解决的别用 LLM**（DMF）—— 浅层信号足以处理大量常规的记忆管理
4. **记忆需要结构化组织**（A-Mem）—— 孤立的事实不如相互链接的知识网络有用
5. **根本问题是"状态"和"信息"的混淆**（ACC）—— 检索到的 artifacts ≠ 已提交的状态，需要显式的资格门控和提交过程

---

## 十一、开放问题

1. **记忆管理的端到端语义正确性**：ClawVM 和 DMF（部分 A-Mem）可以保证结构正确，但都不能验证语义正确。LLM 可能生成格式完美但事实错误的记忆内容。这是所有五篇论文共有的盲区。

2. **CCS Schema 的自动化设计**：ACC 的 CCS schema 是手工设计的。能否从任务描述中自动推导出最优 schema？这需要跨领域验证。

3. **A-Mem 的真实成本**：A-Mem 的记忆管理 LLM 调用的完整 token 链从未被正式量化。在工业部署之前必须填补这个空白。

4. **Prefix Cache 优化**：所有使用动态检索/压缩的方法都面临跨 turn prefix cache 变动的成本惩罚。这是记忆管理方法在新 API 定价模型下的新工程挑战。

5. **组合系统的实验验证**：上述第十节的组合想法尚未在任何论文中被实现和评估。

6. **多 Agent 共享记忆**：五篇论文都聚焦单 Agent。多个 Agent 共享记忆时的冲突解决、命名空间隔离、访问控制是未探索的领域。

7. **训练数据中的记忆偏差**：当微调 CCM（ACC）或依赖 LLM 生成记忆（A-Mem/MemGPT）时，训练数据和基础模型中的偏差会被编码入记忆管理的决策路径。

8. **时间推理的准确性**：DMF 的交互计数衰减是确定性的但丢失了物理时间的语义；MemGPT 和 A-Mem 保留时间戳但依赖 LLM 正确理解时间关系。两种方案都没有令人满意的完整解决方案。
