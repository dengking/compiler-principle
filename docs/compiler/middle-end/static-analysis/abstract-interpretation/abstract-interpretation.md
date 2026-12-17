# 抽象解释（Abstract Interpretation）

## 核心直觉（core intuition）

**不必逐一盯着程序运行时出现的每一种具体状态，而是给这些状态集合贴“粗粒度标签”（比如正数、负数、零）。只要保证每一步贴标签的规则都不撒谎，整套静态分析算出来的结果就一定覆盖得住真实情况。**

它之所以能把“全局证明”降成“局部证明”，靠的不是魔法，而是**不动点（fixed point，迭代算到收敛）的保序传递（order-preserving propagation）**：每一步都“不撒谎”，迭代到收敛时也就不会撒谎。

> ⚠ “每一步”的范围比直觉上更宽：除了每条指令的规则，汇合点的合并（join）、循环处的加宽（widening）、初始状态也都算“一步”。完整清单见 §3.4。

---

抽象解释（abstract interpretation）是**静态分析**(static analysis)的统一理论框架，由 Patrick Cousot 与 Radhia Cousot 于 1977 年提出。它并不只是一项“技术”；它规定了一套**如何系统构造正确近似**的方法：具体域、抽象域、抽象与具体化映射、抽象 transfer 函数、不动点迭代、加宽。它提供的是“所有这类分析共用的那套形式化语言与定理”，而数据流分析、区间分析、指针分析乃至类型系统，都是它的**实例**或特例。

---

## 1. 它要解决的问题

### 1.1 精确答案不可得

任意程序的所有非平凡语义性质都不可判定（undecidable，Rice 定理 (Rice's theorem)）。测试与有界模型检查（bounded model checking）只覆盖有限条路径或有限深度。于是只有两条路：

- 放弃“对所有程序都终止”（符号执行 (symbolic execution) 会路径爆炸 (path explosion)，SMT 会不判定）；
- 放弃“对所有输入都精确”（抽象解释的选择）。

### 1.2 两种错误的方向完全不对称

| | 抽象说“不可能” | 抽象说“可能” |
|---|---|---|
| 实际不可能 | ✅ 正确 | ⚠ 假阳性 (false positive)，即误报 |
| 实际可能 | ❌ **假阴性 (false negative)，即漏报** | ✅ 正确 |

抽象解释的承诺是：**绝不出现假阴性**。这就是**可靠性** (soundness，亦称健全性)。剩下的假阳性有多少，属于**精度** (precision) 问题，可以调优、可以花钱买。

> 术语提醒：可靠 (sound) 与完备 (complete) 是两个**独立**性质，不是“好/坏”两级。满足完备性的分析通常不可判定，因此完备性只适合作为比较基准，不适合作为工程目标。

### 1.3 为什么说它是一门“受控近似”的科学

因为近似有两种错法，而两者的代价完全不对等：说大了只是浪费，说小了就是事故。**所以分析器被要求永远往“说大了”那一侧错** —— 把误差严格限制在一个方向上，而不是随便糊一下。

一句话概括四者的关系：

> **可靠性是一条不能越的线，精度是线内能拿到多少；误报是精度不够的副产品，漏报是越线的后果。**

---

## 2. 核心结构：两个域、两个映射

### 2.1 具体域 (concrete domain)

把程序状态定义为 $\Sigma$（含程序计数器 (program counter)），则“所有可能状态的集合”是它的幂集：

$$C = (\wp(\Sigma), \subseteq), \qquad \text{程序语义 } F_c: C\to C, \qquad \text{可达状态} = \mathrm{lfp}(F_c)$$

$F_c$ 是把每条指令、分支、调用、返回组合起来的单调函数；$\mathrm{lfp}$（最小不动点，least fixed point）是它的最小解。

### 2.2 抽象域 (abstract domain)

抽象域 $L = (L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ 是一个格 (lattice)。每个抽象元素是“一组具体状态的标签”。

| 原型 (prototype) | 元素 | 例 |
|---|---|---|
| 数值域 (numeric domain) | 区间、同余、多面体 | `[0,100]`、`与 4 同余` |
| 集合域 (set-based domain) | 语法实体集合 | 到达定值 (reaching definitions)、活跃变量 (live variables) |
| 图域 (graph-based domain) | 指向关系、堆图 | 指向集 (points-to set) |
| 自动机 / 协议域 (automaton domain) | 状态集 | typestate、锁序 (lock order) |
| 逻辑 / 语法域 (logical domain) | 谓词、公式、类型 | 谓词抽象 (predicate abstraction)、精化类型 (refinement types) |

方向必须记住：**越靠上（越大）越保守，越靠下（越小）越精确**。

### 2.3 两个映射：α 与 γ

$$\alpha: C \to L \quad(\text{抽象化，打标签}), \qquad \gamma: L \to C \quad(\text{具体化，摊开标签})$$

**先看例子。** 设具体域是“程序在某点可能取到的整数集合”，抽象域是符号域 (sign domain) $\{\bot, \text{负}, \text{零}, \text{正}, \top\}$。

| 操作 | 含义 | 例子 |
|---|---|---|
| $\alpha$：抽象化 (abstraction) | 把一堆具体值压成**最贴切**的标签 | $\alpha(\{5, 12\}) = \text{正}$；$\alpha(\{-3, 0, 5\}) = \top$ |
| $\gamma$：具体化 (concretization) | 把标签翻译回它覆盖的**所有**具体值 | $\gamma(\text{正}) = \{1, 2, 3, \dots\}$；$\gamma(\text{零}) = \{0\}$ |

注意第一行第二个例子：$\{-3, 0, 5\}$ 横跨三种符号，符号域里没有比 $\top$ 更紧的标签能把它装下。**标签越粗，丢的信息越多，但绝不会装不下。**

**再看契约。** Galois 连接 (Galois connection)

$$\alpha(c) \sqsubseteq a \iff c \subseteq \gamma(a)$$

是一份 **“标签对齐契约”**：你给具体集合 $c$ 挑的标签 $a$ 够不够格，等价于“$c$ 是不是稳稳落在 $a$ 还原出来的范围 $\gamma(a)$ 里”。**别丢东西，也别乱连线。**

◆ 验证一次：$c = \{5, 12\}$，$a = \top$。左边 $\alpha(c) = \text{正} \sqsubseteq \top$ 成立；右边 $\{5,12\} \subseteq \gamma(\top) = \mathbb{Z}$ 也成立。换成 $a = \text{负}$，两边同时不成立。**两边总是同真同假**，这就是“⟺”的意思。

✅ **另一个角度（行李安检 / 储物柜）**：具体状态是行李，标签是标准柜号。$\gamma(a)$ 是 $a$ 号柜能装下的所有行李，$\alpha(c)$ 是能装下 $c$ 的最小柜号。契约说的是：“能装进 $a$ 号柜”和“最小柜号不超过 $a$”是同一句话。一旦认可这一点，**逐个检查具体状态就变成了比较两个标签** —— 整套理论省事就省在这里。

推论（写证明时直接用）：

- $\alpha,\gamma$ 都单调 (monotone)，即保序；
- $c \subseteq \gamma(\alpha(c))$：抽象只会放宽，不会丢掉真实状态（$\{5,12\} \subseteq \gamma(\text{正})$）；
- $\alpha(\gamma(a)) \sqsubseteq a$：具体化再抽象，只会更紧或持平。

### 2.4 强形式与弱形式

- **强形式（Galois 连接）**：$\alpha(c)\sqsubseteq a \iff c\subseteq\gamma(a)$，即 $\alpha$ 与 $\gamma$ 互为伴随 (adjunction)。它给出**最佳抽象** (best abstraction)：每个具体集合有唯一最紧的抽象，每个具体函数有最佳抽象转移函数 (best abstract transformer) $\alpha \circ f \circ \gamma$。
- **弱形式**：只要求 $\gamma$ 单调，transfer 直接给出并通过局部可靠性验证，不要求存在 $\alpha$。**绝大多数工业实现属于此类**：它们未必有“最紧的柜子”，但照样可靠。

差别一句话：**强形式能说“这就是域里能给出的最好答案”，弱形式只能说“这个答案没撒谎”。**

### 2.5 “最佳”在哪儿断掉

即使有 Galois 连接，也只保证最佳抽象**存在**，不保证它能按语法组合地算出来。

例：区间域 (interval domain) 下 `x = x * x`，且 $x \in [-2,2]$。

- 真实范围是 $[0,4]$（平方非负），$\alpha\circ f\circ\gamma$ 给出的最佳抽象正是 $[0,4]$；
- 但按“每个子表达式独立求值”的合成规则做乘法：$[-2,2]\times[-2,2]=[-4,4]$。

差的来源不是域太小，而是**组合规则丢掉了“两次出现是同一个变量”这个相关性**。这就是**非关系域** (non-relational domain) 的代价。同样的现象在 $x-x$ 上：真值恒为 0，区间域给出 $[-4,4]$。

### 2.6 对 join 封闭：域的第一条纪律

格最重要的操作是 join (合并)：$a_1\sqcup a_2$ 必须**同时**是 $a_1$ 与 $a_2$ 的上界 (upper bound)。这就是“合并不丢状态”的代数表达：

$$a_1 \sqsubseteq a_1\sqcup a_2, \qquad a_2 \sqsubseteq a_1\sqcup a_2$$

- 若用**交集** (intersection) 当“合并”，就会丢状态，立刻不再可靠；
- 若域对 join 不封闭（例如 $\{-,0,+\}$ 不含 $\top$），就必须补一个更粗的元素（$\top$），或承认它根本不是格。

### 2.7 一个贯穿全篇的小例子

```c
int i = 0;             // (1)
while (i < 100) {      // (2)
  i = i + 1;           // (3)
}                      // (4)
```

- **符号域** $\{\bot, \text{负}, \text{零}, \text{正}, \top\}$：初始 $i=\{0\}$；循环体 $i=0+1$ 得 `正`；循环头合并 $\{0\}\sqcup\{+\}=\top$。迭代立刻卡在 $\top$，无法证明 (4) 处 $i=100$。
- **区间域**：$[0,0]\to[0,1]\to\cdots\to[0,100]$，约 101 轮收敛，能推出 (4) 处 $i\in[100,100]$。
- 若把 100 换成未知的 $n$：区间会 $[0,1],[0,2],\dots$ 无限爬升，**必须加宽** (widening)，得到 $[0,+\infty]$，于是“最终等于 100”的信息没了。

这三行给出了后面的全部动机：**域的选择决定能推出什么，高度决定要几步，加宽决定要不要为了终止而放弃信息。**

---

## 3. 可靠性：从“每条指令对”推出“整个程序对”

### 3.0 先用大白话走一遍

把程序分析想成在控制流图 (control flow graph, CFG) 上不断推演：

- **具体语义 $F_c$**：真实执行一步后，可达状态集合怎么变；
- **抽象语义 $F^\sharp$**：在抽象域上走一步（transfer function），标签怎么变；
- **局部条件**：**先走真实的一步再打标签**，结果不会比**先打标签再走抽象的一步**更“紧”。也就是说，抽象 transfer 没有漏掉任何真实转移。

**直觉链条：**

1. **第 0 步**：初始状态被初始标签罩住。
2. **每走一步**：只要这一步的抽象规则满足局部条件，真实状态就不会被甩出标签的范围。
3. **跑到收敛**：循环跑完、标签不再变化时，抽象不动点 $\mathrm{lfp}(F^\sharp)$ 依然罩得住真实不动点 $\mathrm{lfp}(F_c)$。

所以编译器后端**不需要人工证明“整张 CFG 在所有输入下都对”**：单条指令的 transfer 写对、证对，不动点机制会自动拼出全局的可靠性。

下面三节（3.1–3.3）是这三步的形式化版本：3.1 对应“局部条件”，3.2 对应第 1、2 步的归纳，3.3 对应第 3 步的取极限。

### 3.1 局部条件 (local soundness condition)

对每一类指令给出抽象版本 $f^\sharp$，要求：

$$\boxed{\;\alpha\circ F_c \;\sqsubseteq\; F^\sharp\circ\alpha\;} \qquad\Longleftrightarrow\qquad F_c\circ\gamma \;\subseteq\; \gamma\circ F^\sharp$$

直观读法：**先走一步真程序再打标签**得到的结果，不高于（不更精确）于**先打标签再走一步抽象 transfer**。也就是说，抽象 transfer 可以更保守（更大），绝不能更乐观（更小）。

### 3.2 归纳链条 (induction)

1. **第 0 步**：初值满足 $c_0 \subseteq \gamma(a_0)$。
2. **归纳**：若 $c_n \subseteq \gamma(a_n)$，则
   $$c_{n+1} = F_c(c_n) \subseteq F_c(\gamma(a_n)) \subseteq \gamma(F^\sharp(a_n)) \subseteq \gamma(a_{n+1})$$
   第一步用单调性，第二步用局部条件，第三步用 $a_{n+1}=F^\sharp(a_n)$。
3. **取极限**：迭代稳定后，抽象不动点仍罩住具体不动点。

### 3.3 不动点转移定理 (fixpoint transfer theorem)

> 设 $(C,\subseteq)$、$(L,\sqsubseteq)$ 为完全格 (complete lattice) 或完备偏序集 (complete partial order, CPO)，$\alpha,\gamma$ 单调，且 $\alpha$ 保链上确界（连续 (continuous)）。若 $\alpha\circ F_c \sqsubseteq F^\sharp\circ\alpha$ 且 $\alpha(\bot)\sqsubseteq\bot^\sharp$，则
> $$\alpha\big(\mathrm{lfp}(F_c)\big)\;\sqsubseteq\;\mathrm{lfp}(F^\sharp), \qquad\text{等价地}\qquad \mathrm{lfp}(F_c)\subseteq \gamma\big(\mathrm{lfp}(F^\sharp)\big).$$

**证明骨架**（三段）：

1. 由 $F_c^n(\bot)\sqsubseteq \gamma((F^\sharp)^n(\bot^\sharp))$ 得 $\alpha(F_c^n(\bot)) \sqsubseteq (F^\sharp)^n(\bot^\sharp)$（对 $n$ 归纳）；
2. 对 $n$ 取上确界 (supremum)：$\alpha\big(\bigsqcup_n F_c^n(\bot)\big) = \bigsqcup_n \alpha(F_c^n(\bot)) \sqsubseteq \bigsqcup_n (F^\sharp)^n(\bot^\sharp)$；
3. 由 Kleene 定理，两边都是相应函数的最小不动点，即得。

（若没有连续性与完全格，可用超限归纳做同样的事，结论不变。）

### 3.4 “局部契约”的完整清单

可靠性不是“每条指令都可靠”一句话就完的。完整的局部契约有五项 —— **缺一项，全局定理就不成立**：

| 编号 | 契约 | 保什么 |
|---|---|---|
| ① | 初值 $c_0 \subseteq \gamma(a_0)$ | 起点可靠 (sound) |
| ② | 每条指令 $\alpha\circ f_k \sqsubseteq f^\sharp_k\circ\alpha$ | 每步可靠 |
| ③ | 合并 $a_1\sqsubseteq a_1\sqcup a_2,\ a_2\sqsubseteq a_1\sqcup a_2$ | 汇合不丢状态 |
| ④ | 加宽 $x\sqsubseteq x\nabla y$ | 外推仍在上界内 |
| ⑤ | 上下文建模（别名、越界、异常、未定义行为） | 局部前提本身成立 |

### 3.5 一个反例：若合并取交集

```c
if (c) x = 1; else x = 2;
```

真实可达：$x\in\{1,2\}$。正确的 join 是 $\{1\}\sqcup\{2\}=[1,2]$（上界）。若“合并”错写成交集，得到 $\varnothing$，之后讨论 $x$ 的任何性质都会把真实情况挡在门外 → **漏报**。这就是 join 必须是上界、而不是“精化”的原因。

---

## 4. 终止性 (termination)：迭代为什么停得下来

### 4.1 三条路

| 条件 | 保证 | 代价 |
|---|---|---|
| 有限高 (finite height) / 升链条件 (ascending chain condition, ACC) | Kleene 迭代必然有限步收敛 | 域的表达力受限 |
| 加宽 (widening) $\nabla$ | 任何递增链经外推后稳定 | 主动丢失精度 |
| 阈值加宽 (threshold widening) | 保留常量级阈值 | 需要选阈值集 |

### 4.2 加宽与收窄

**加宽** $\nabla: L\times L\to L$ 满足两个条件：

$$(a)\ x\sqsubseteq x\nabla y\ (\text{且通常也要求 } y\sqsubseteq x\nabla y), \qquad (b)\ \text{任何递增链经 }\nabla\text{ 外推后必稳定。}$$

- (a) 保**可靠性**（加宽结果始终是上界）；
- (b) 保**终止**。

直觉：**发现你在往上爬，就直接跳到顶端。** 区间域上：$[0,0]\nabla[0,1]=[0,+\infty]$。

**收窄** (narrowing) $\triangle$ 与之对偶：$x\triangle y\sqsubseteq x$，用于在加宽之后把过粗的上界再调回来一些（精度回收），不改变可靠性。

> ⚠ 两条条件不能混为一谈：只满足 (a) 的实现是一个“永远在追高的分析师” —— 眼下的每句话都不算错，但永远给不出结论。

### 4.3 迭代策略：不要重新发明

- **工作列表算法 (worklist algorithm) / 混沌迭代 (chaotic iteration)**：只重新处理“输入变了”的节点，而不是每轮扫全图。
- **弱拓扑序 (weak topological order, WTO，Bourdoncle 1993)**：先求 CFG 的强连通分量 (strongly connected component, SCC)，按拓扑序递归处理；在循环头（SCC 入口）插入加宽。
  - SCC 之间的凝聚图是 DAG，一遍即可；SCC 内部才需要迭代到不动点。
  - 这正是“把环局部化”这条工程直觉的形式化。

工业工具（Astrée 一类）的迭代引擎，本质就是 **SCC 分解 + 加宽 + 收窄**。

### 4.4 复杂度

总迭代代价 ≈ $O(\text{边数} \times \text{格高})$。**格高 (lattice height) 就是“要爬的台阶数”**：抬高格就是加长楼梯。这也解释了为什么实用工具拼命把无限高域压成“有限高 + 加宽”。

---

## 5. 精度 (precision)：损失发生在哪里

### 5.1 理想 vs 现实

- **理想**：$\alpha(\mathrm{lfp}(F_c))$，即真实不动点的一个抽象。
- **现实**：$\mathrm{lfp}(F^\sharp)$（或加宽后得到的后不动点 (post-fixpoint)）。
- **差距**：

$$\alpha\big(\mathrm{lfp}(F_c)\big)\;\sqsubseteq\;\mathrm{lfp}(F^\sharp)$$

两者差多少取决于几处独立的损失。数据流分析里著名的“MFP 严格大于 MOP”（最大不动点 (maximal fixed point, MFP) 与路径理想 (path ideal, MOP) 的差距），就是其中一处（非分配性 (non-distributivity)）的形态。

### 5.2 损失的来源

| 来源 | 例子 | 说明 |
|---|---|---|
| 域表达力 | $x-x$ 在区间域得 $[-4,4]$ | 非关系域丢掉变量间相关性 |
| 合并丢失路径 | `if (c) x=1 else x=2` 后 $x=\top$ | $\sqcup$ 不保留“哪条路” |
| 不可行路径 (infeasible path) | 两条互斥分支条件被合并 | 路径不敏感 (path-insensitive) |
| 上下文合并 | 多个调用点合并成同一摘要 (summary) | k-CFA、对象敏感 (object sensitivity) |
| 堆抽象 (heap abstraction) | 同一分配点合并 | 对象身份丢失 |

### 5.3 放回“四道闸门”

把抽象解释放回总论的四道闸门，可以立刻分层诊断：

| 闸门 | 在抽象解释中 | 打开它的手段 |
|---|---|---|
| ① 语义 / 可观测性 | 你从什么集合 $C$ 开始抽象 | 关系语义 / 超属性 (hyperproperty) / 自组合 (self-composition) |
| ② 抽象域表达力 | $L$ 能表达什么 | 关系域 (relational domain)、归约积 (reduced product)、对象敏感 |
| ③ 流 / 路径 / 上下文 | 汇合与调用中的合并 | 路径敏感、上下文敏感 (context sensitivity)、trace partitioning |
| ④ 不动点可达性 | 非分配 ⇒ MFP ≠ MOP | 换表述（IFDS、路径条件 (path condition)、CHC） |

**四道闸门不能互相替代**：你不能用“更强的域”去弥补“选错了语义”，也不能用“更深的上下文”去弥补“非分配性”。

### 5.4 调精度的旋钮与价格

| 旋钮 | 作用 | 价格 |
|---|---|---|
| 关系域（八边形 (octagon)、多面体 (polyhedron)） | 保留变量间约束 | 元素变复杂、代价高 |
| 归约积 | 多个域互相对账 | 归约算子 (reduction operator) 成本 |
| 析取完备化 (disjunctive completion) / 路径敏感 | 不合并，分路保存 | 状态爆炸 |
| 上下文敏感 | 不同调用分开 | 摘要数爆炸 |
| 延迟加宽 (delayed widening) / 收窄 | 少丢一些精度 | 迭代次数上升 |
| 阈值加宽 | 保留关键常量 | 需要选阈值 |

---

## 6. 为什么它是“后端规模化”的根本原因

### 6.1 三件被拆开的事

1. **正确性可以模块化**：新增一条指令、一个优化 pass，只需对那条指令的 transfer 做局部可靠证明（甚至可用 SMT/Alive2 自动证），不用重证整个程序。
2. **求解器可以复用**：不动点迭代引擎（worklist / WTO / 加宽）与具体域无关；换域不换引擎。
3. **精度可以按需调**：同一框架下，符号、区间、八边形、多面体、points-to，按算力预算切换。

一句话概括：**抽象解释把“证明整个程序”拆成了“证明每条指令 + 一个通用的不动点引擎”。** 这是它能规模化的原因，也是编译器后端反复重写它而不是重新发明它的原因。

### 6.2 工业实例

- **Astrée**：对一个完整飞控程序做到零误报 (zero false alarm) 的验证，靠的是十余个定制域的归约积 + trace partitioning + 精细的加宽策略。
- **Infer / Pulse**（Facebook）：组合式 (compositional)、以摘要与分离逻辑 (separation logic) 为域的工业级分析。
- **IKOS**（NASA）：基于 LLVM 的抽象解释框架。
- **Polyspace**、**Frama-C**、**Sparrow** 等。

### 6.3 soundiness

2015 年 Livshits 等人在 CACM 提出 **soundiness**：工业工具常常**故意**对某些语言特性不建模（unsound），以换取可扩展性与低误报。一个只讲“完全可靠”的框架解释不了这个领域的绝大部分实践；要正确理解工业工具，必须把“局部健全 + 有意的盲区”作为一等公民。

---

## 7. 类型系统就是抽象解释

### 7.1 定理

Cousot（1997）证明：**类型系统 (type system) 是抽象解释的一个实例。**

```
具体域：程序执行轨迹 / 值的集合
抽象域：类型（γ(τ) = 该类型的所有值）
类型规则：抽象 transfer 函数
类型可靠性（progress + preservation）= 抽象解释的可靠性定理
```

有一个关键的结构差异值得强调：**HM 类型系统存在主类型 (principal type)**，即“最精确的抽象”存在，这对应抽象解释里的“完备抽象 (complete abstraction) 存在”。这就是为什么类型推断不需要加宽、不需要精化循环 (refinement loop)，精度也不依赖闸门④。**统一化 (unification) 恰好是那种能让最佳抽象存在的特殊代数结构** —— 代价是表达力受限于该结构。

### 7.2 对照表

| | 类型检查 (type checking) | 抽象解释 |
|---|---|---|
| 抽象域 | 类型 | 区间 / 多面体 / 指向集 |
| 可靠性 | progress + preservation | $\alpha\circ F_c \sqsubseteq F_a\circ\alpha$ |
| 精度不足时 | 需要类型标注 / 断言 | 需要加宽提示 / 断言 |
| 提升精度 | 依赖类型 (dependent types)、精化类型、多态 (polymorphism)、流敏感定型 (flow-sensitive typing) | 关系域、路径敏感、上下文敏感 |
| 保证终止 | 类型语法有限、秩限制 (rank restriction) | 加宽、k-limiting |
| **合流** | **精化类型 = 类型 + 抽象解释求解器** | |

### 7.3 为什么“类型系统 vs 静态分析”是个伪问题

```
类型系统：抽象域由语言语法固定，需要程序员标注，可组合（模块化），错误信息好
静态分析：抽象域由分析器选择，全自动，通常不模块化，错误信息差（“可能有问题”）
```

这不是本质区别，只是工程侧重不同。现代趋势是融合：精化类型（Liquid Haskell、Flux）、渐进类型 (gradual typing)、Rust 的借用检查器 (borrow checker，**一个内置于类型系统中的数据流分析**)、效应系统 (effect systems)。

---

## 8. 常见理解误区

| 误区 | 纠正 |
|---|---|
| 把“可靠”当成“精确” | 可靠只保证“真实发生的都在里面”；不保证“算出来的都会发生” |
| 忽略单调性 / 格的结构 | 没有 join / 加宽，迭代可能不收敛；不单调，Tarski 失效 |
| 把 γ 当可计算的逆映射 | γ 通常是证明工具；运行时只有抽象值和 transfer |
| 只证“每条指令可靠”就完事 | 还要：初值、join 的上界性、加宽的膨胀性 (extensivity)、上下文建模 |
| Galois 连接总是存在 | 强形式才保证“最佳抽象”存在；多数实用分析只有弱形式 |
| 抽象域是“随便一个集合” | 必须是格（至少对 join 封闭），否则迭代与定义都不成立 |
| 抽象解释就是数据流分析 | 数据流是它的特例（单调框架 (monotone framework)）；关系域、析取完备化需要 AI 的一般框架 |
| 加宽只是工程细节 | 它是理论上的设计选择：决定哪一部分精度被丢弃 |
| 抽象解释只能做数值 | 抽象域可以是任意格：类型、自动机、正则语言、图形状、指向…… |
| 迭代不收敛 = 实现 bug | 常常是域高无限，或忘了加宽 |
| 抽象解释只用于编译优化 | 它同样是验证工具（Astrée）、安全分析工具（Infer）的理论框架 |

---

## 9. 一页速查

| 要保证 | 需要的条件 | 依据 |
|---|---|---|
| 可靠性（不漏） | γ 单调 + 每个 transfer 可靠 + join 是上界 + 初值可靠 | 不动点转移定理 |
| 终止 | 有限高，或加宽 | Kleene / widening |
| 精度（少误报） | 更有表达力的域 / 敏感度 | 闸门 ②③④ |
| 精确等于理想 | 完备抽象 | 罕见；HM 是特例 |

**符号表**

| 符号 | 含义 |
|---|---|
| $\Sigma$ | 具体状态集合（含 PC） |
| $C=\wp(\Sigma)$ | 具体域 |
| $L$ | 抽象域 |
| $\alpha,\gamma$ | 抽象化 / 具体化 |
| $F_c, F^\sharp$ | 具体 / 抽象一步语义 |
| $\sqcup,\nabla,\triangle$ | join / 加宽 / 收窄 |
| $\mathrm{lfp}$ | 最小不动点 |

**三种最常写错的公式（自查用）**

1. 局部条件的次序写反：必须是 $F_c\circ\gamma \subseteq \gamma\circ F^\sharp$ —— “先把抽象翻成具体，算一步，仍在抽象翻译的范围内”。
2. 加宽只写一半：漏掉 $y\sqsubseteq x\nabla y$（以及稳定化条件）。
3. join 写成 meet：$a_1\sqcup a_2$ 是**上界**，不是交集。

---

## 参考文献（经典）

- P. Cousot, R. Cousot. *Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints.* POPL 1977.
- P. Cousot, R. Cousot. *Systematic design of program analysis frameworks.* POPL 1979.
- P. Cousot, N. Halbwachs. *Automatic discovery of linear restraints among variables of a program.* POPL 1978.
- F. Bourdoncle. *Efficient chaotic iteration strategies with widenings.* 1993.
- P. Cousot. *Types as abstract interpretations.* POPL 1997.
- A. Miné. *The octagon abstract domain.* 2006.
- B. Livshits et al. *In defense of soundiness: a manifesto.* CACM 2015.
- X. Rival, K. Yi. *Introduction to Static Analysis.* MIT Press 2020.

