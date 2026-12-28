# 编译器的"万能锤"

> **摘要**
>
> 编译器前端有一把公认的万能锤：**NFA → DFA 确定化**。后端有一把近似的主锤：**格上的单调不动点迭代（fixed-point iteration）**。而这两把其实是同一把——子集构造（subset construction）就是在幂集格（powerset lattice）$(2^Q, \subseteq)$ 上求最小不动点（least fixed point），`worklist` 循环、"直到不再变化"、ε-闭包的传递闭包，全是 Kleene 迭代。前端用它**消除不确定性**（判定问题），后端用它**在不确定中求最强的可靠断言**（近似问题）。
>
> 但编译器的工作远不止"前端识别 + 后端优化"。类型系统、中间表示设计、控制流降级、增量编译（incremental compilation）、正确性保证、语言运行时，各自都有反复使用的锤子。本文把这些锤子放到同一张桌子上，按**五种基本机制**重新编排：
>
> **I. 归纳结构上的计算（折叠 ⟷ 不动点）**、**II. 等价性管理**、**III. 表示变换**、**IV. 特化与摊销**、**V. 归约与分层**。
>
> 每把锤子都按同一结构展开：**骨架 → 钉子表 → 深层洞察 → 连线**。最后归并为**三条元原则**，并诚实说明每把锤子**什么时候是错的工具**。

---

## 目录

**开篇**

- [0. 什么算一把"万能锤"](#0-什么算一把万能锤)

**机制 I · 归纳结构上的计算**

- [1. 折叠：无环时的一遍计算](#1-折叠无环时的一遍计算)
- [2. 不动点：有环时的迭代](#2-不动点有环时的迭代)
- [3. SCC 分解：把环隔离出来](#3-scc-分解把环隔离出来)

**机制 II · 等价性管理**

- [4. 判定等价：合一与约束求解](#4-判定等价合一与约束求解)
- [5. 合并与精化：等价类的两个方向](#5-合并与精化等价类的两个方向)
- [6. 拒绝提前承诺：e-graph 与 equality saturation](#6-拒绝提前承诺e-graph-与-equality-saturation)
- [7. 表示等价：hash-consing 与记忆化](#7-表示等价hash-consing-与记忆化)
- [8. 证明等价：模拟关系](#8-证明等价模拟关系)

**机制 III · 表示变换**

- [9. SSA 与支配关系：后端的坐标系](#9-ssa-与支配关系后端的坐标系)
- [10. 弦图：把 NP-hard 搬进易解类](#10-弦图把-np-hard-搬进易解类)
- [11. 控制流即数据：CPS 与状态机](#11-控制流即数据cps-与状态机)
- [12. 判定树与分派](#12-判定树与分派)
- [13. 多面体模型：循环变换的统一代数](#13-多面体模型循环变换的统一代数)
- [14. 多层表示：拒绝过早降级](#14-多层表示拒绝过早降级)

**机制 IV · 特化与摊销**

- [15. 偏求值与 Futamura 投影](#15-偏求值与-futamura-投影)
- [16. 最优子结构上的动态规划](#16-最优子结构上的动态规划)
- [17. 惰性、记忆化与查询式架构](#17-惰性记忆化与查询式架构)
- [18. 运行期特化：把决策推到最后一刻](#18-运行期特化把决策推到最后一刻)

**机制 V · 归约与分层**

- [19. 归约：把问题翻译成已解决的问题](#19-归约把问题翻译成已解决的问题)
- [20. 归约到图问题 + 启发式](#20-归约到图问题--启发式)
- [21. 代价模型 + 搜索](#21-代价模型--搜索)
- [22. 分层：nanopass 与渐进降级](#22-分层nanopass-与渐进降级)

**收拢**

- [23. 小锤集](#23-小锤集)
- [24. 前后端横向对照：22 个母题](#24-前后端横向对照22-个母题)
- [25. 全局归并：五机制、一张图、三条元原则](#25-全局归并五机制一张图三条元原则)
- [26. 锤子的反面：什么时候该放下它](#26-锤子的反面什么时候该放下它)
- [27. 自检、学习路径与文献](#27-自检学习路径与文献)

---

## 0. 什么算一把"万能锤"

在动锤子之前先立标准，否则"万能锤"很容易退化为一份技术清单。

### 0.1 三条判据

> **判据一：跨领域复现。** 至少在三个互不相邻的子领域中独立出现，例如类型系统、优化、运行时。
>
> **判据二：有统一的数学骨架。** 不能只是"手法相似"，而要能写出一段**参数化的代码**或**一条定理**，各处应用只是它的不同实例化。
>
> **判据三：解释力与预测力。** 能**事后解释**为什么某些看似无关的技术其实是同一个东西，并能**预测**新技术会长成什么样。

按这三条筛，下面这些**不算**万能锤：

| 候选 | 未通过的判据 | 原因 |
| --- | --- | --- |
| 位向量优化 | 判据二 | 只是编码技巧，没有统一骨架 |
| 内联 | 判据一 | 单个变换，不跨领域 |
| "用哈希表加速" | 判据三 | 没有解释力 |
| 启发式 + 调参 | —— | 这是**放弃**使用锤子之后的兜底方案，本身不是锤子 |

### 0.2 前端判定，后端优化

后端之所以不可能只有一把锤子，不是工程上的偶然，而是**问题性质的根本差异**。

| | 前端（词法 / 语法分析） | 后端（优化 / 代码生成） |
| --- | --- | --- |
| 问题类型 | **判定**：这串输入合法吗？该走哪条分支？ | **优化**：哪个等价程序最快 / 最小？ |
| 正确答案 | **唯一**（由文法定义） | **不唯一**（等价程序有无穷多个） |
| 评价标准 | 对 / 错 | 需要**代价模型（cost model）**，而模型本身是近似的 |
| 复杂度 | 多项式（甚至线性） | 核心子问题多为 **NP-hard 或不可判定** |
| 可组合性 | 阶段之间干净分层 | **phase ordering**：变换顺序影响结果 |

后端的每一个核心任务都能归约到一个 NP-hard 问题：

| 任务                                | 归约到           | 复杂度                       |
| --------------------------------- | ------------- | ------------------------- |
| 寄存器分配                             | 图着色           | NP-complete（Chaitin 1981） |
| 指令调度（基本块 basic block 内、有资源约束）     | 资源约束调度        | NP-complete               |
| DAG 上的指令选择（instruction selection） | 最小代价 DAG 覆盖   | NP-complete               |
| 代码放置 / 基本块排序                      | 线性排列 / TSP 变体 | NP-hard                   |
| "这两段代码等价吗"                        | 程序等价性         | **不可判定**                  |
| "这个优化有收益吗"                        | 依赖精确性能预测      | 不可计算（真实硬件）                |

**所以后端必然是"一族锤子"**：安全性用不动点分析保证，收益性用代价模型和搜索处理——这是两件本质不同的事。

### 0.3 三层框架：合法性、等价性、收益性

尽管如此，仍可给出一个统一描述：

```
后端优化 = 在"语义等价的程序空间"中搜索代价最小的点

     ┌────────────────────────────────────────────┐
     │  合法性（Safety）       ← 机制 I：不动点分析  │
     │    "这个变换保持语义吗？"                     │
     │    活跃?  别名?  依赖?  溢出?  异常?          │
     ├────────────────────────────────────────────┤
     │  等价性（Equivalence）  ← 机制 II：等价类     │
     │    "这两个表达式是同一个值吗？"               │
     ├────────────────────────────────────────────┤
     │  收益性（Profitability）← 机制 IV / V         │
     │    "变换后更快吗？" → DP / 图算法 / 搜索       │
     └────────────────────────────────────────────┘
```

**记住这个三层结构**：后文每把锤子都能定位到其中一层，每个优化都能被拆成"合法性 + 等价性 + 收益性"三个子问题。

### 0.4 全文地图

| 机制              | 统一的动作               | 本文的锤子                                                                                           |
| --------------- | ------------------- | ----------------------------------------------------------------------------------------------- |
| **I. 归纳结构上的计算** | 无环则折叠；有环则迭代到不动点 | 属性文法、数据流分析（data-flow analysis）、抽象解释、类型检查、FIRST/FOLLOW、支配关系、IFDS、SCC 加速 |
| **II. 等价性管理**   | 判定等价、表示等价、证明等价      | 合一、Union-Find、划分精化（partition refinement）、同余闭包（congruence closure）、e-graph、hash-consing、模拟关系     |
| **III. 表示变换**   | 换一个表示，消灭一整类分析       | NFA→DFA、SSA、弦图（chordal graph）、CPS/状态机、判定树（decision tree）、多面体、多层 dialect                         |
| **IV. 特化与摊销**   | 把已知信息烧进程序，只为用到的部分付费 | 偏求值（partial evaluation）、单态化（monomorphization）、DP、惰性 + 记忆化、查询式架构、JIT                             |
| **V. 归约与分层**    | 不直接解决问题，翻译成已解决的问题   | 图着色、最小割（minimum cut）、ILP/SMT、代价模型 + 搜索、nanopass                                                 |

---

# 机制 I · 归纳结构(recursive structure)上的计算

> **一句话**：程序是归纳定义(recursive definition)的，所以一切关于程序的计算都是折叠；当依赖图出现环，折叠就升级为不动点。而**环从哪里来**，是编译器设计中最重要的诊断问题之一。

## 1. 折叠：无环时的一遍计算

### 1.1 骨架

程序（AST、类型、IR）都是**归纳定义**的，因此一切关于程序的计算，都可以看作在其归纳结构上的**折叠**（范畴论中称 catamorphism）：

$$\mathrm{fold} : (F\,A \to A) \to \mu F \to A$$

其中 $\mu F$ 是函子的最小不动点（即归纳数据类型本身），"代数"（F-Algebra）规定了每种构造子如何组合子结果。

编译器里最常见的具体形式是**属性文法（attribute grammar）**（Knuth 1968）：

```
综合属性（Synthesized Attribute）：  自下而上 —— 子节点 → 父节点
继承属性（Inherited Attribute）：    自上而下 —— 父节点 / 兄弟节点 → 子节点
```

| 属性文法种类 | 遍历方式 | 与解析的关系 |
| --- | --- | --- |
| **S-属性文法**（只有综合属性） | 一遍自底向上 | 可在 **LR 规约动作**中直接求值 |
| **L-属性文法**（继承属性只依赖左兄弟和父节点） | 一遍从左到右深度优先 | 可在 **LL 递归下降**中直接求值 |
| **一般属性文法** | 多遍，或按依赖排序 | 需要拓扑序 |
| **循环属性文法（circular attribute grammar）** | **需要不动点迭代** | 关键，见 §2 |

### 1.2 钉子表

| 应用                                              | 综合属性                  | 继承属性                                          |
| ----------------------------------------------- | --------------------- | --------------------------------------------- |
| **类型检查**                                        | 表达式的类型                | 期望类型（双向定型（bidirectional typing）的 checking 模式） |
| **常量折叠**                                        | 子表达式的常量值              | ——                                            |
| **代码生成**                                        | 生成的指令序列、结果寄存器         | 目标寄存器、跳转标签                                    |
| **Sethi–Ullman 编号**                             | 所需寄存器数                | ——                                            |
| **短路布尔表达式翻译**                                   | ——                    | `trueLabel` / `falseLabel`（经典 L-属性）           |
| **作用域 / 符号表**                                   | 声明的符号                 | 当前环境                                          |
| **nullable / firstpos / followpos**（正则直接构造 DFA） | 全部是综合属性               | ——                                            |
| **FIRST 集合**                                    | 综合                    | ——                                            |
| **FOLLOW 集合**                                   | ——                    | 继承（**有环 ⇒ 需要迭代**）                             |
| **树模式匹配 / BURS 标号**                             | `cost[nt]`            | 选中的规则（第二遍自顶向下）                                |
| **MLIR / LLVM 的模式重写**                           | ——                    | 折叠 + 重写的组合                                    |
| **recursion schemes**（Haskell）                  | cata                  | ana / para / histo                            |
| **JastAdd / Silver / Kiama**                    | 引用属性文法（RAG），属性可指向其他节点 | 支持循环属性                                        |

> **一行关键**：`nullable / firstpos / followpos` 全在正则式的**语法树**上算，所以是纯折叠；而 `FIRST` 允许左递归（left recursion）、`FOLLOW` 天然有环，于是必须迭代。**同一本龙书，相隔两章，从折叠跳到不动点——差别只在于依赖图有没有环。**

### 1.3 深层洞察一：树上的折叠 = 图上的不动点

> **这是全文最重要的结构观察，它解释了为什么后端主锤必然出现。**

```
结构是树（无环）      ⇒  依赖关系是偏序  ⇒  一遍拓扑序遍历即可求值 = 折叠
结构是 DAG          ⇒  依赖仍是偏序    ⇒  拓扑序 + 记忆化      = 折叠 + hash-consing
结构有环（CFG / 递归）⇒  依赖有环       ⇒  拓扑序不存在
                                         ⇒  必须迭代到不动点 = 后端主锤
```
"拓扑序不存在"是对的，但它是**症状**，不是原因。真正让单遍法失效的是**良基性断裂**：

> 归纳（fold）沿**数据**下降，因此需要依赖关系良基；不动点（iterative fixpoint）沿**函数**上升，因此只需要函数单调。环使依赖关系从[偏序](https://en.wikipedia.org/wiki/Partially_ordered_set)(partial order)退化为[预序](https://en.wikipedia.org/wiki/Preorder)(preorder)，良基性(well-foundedness)消失，于是"沿数据下降"这条路被堵死，只能改走"沿函数上升"。

这个改写的收益：它解释了为什么不动点那一条**必须**附带"单调 + 有限高/widening"这些条件——那不是在补丁，而是在**用格论条件替代良基性**。三行于是不再是三档并列，而是同一件事的三个退化情形。

tips: 良基性(well-foundedness)、良基关系(well-founded relation)、良基归纳(well-founded induction)、良基递归(well-founded recursion) 

下面是使用table和mermaid graph对上述推导的展示: 

| 依赖关系         | 序论性质        | 良基?   | 求值形态                              | 依据                          | tips |
| ------------ | ----------- | ----- | --------------------------------- | --------------------------- | ---- |
| 树            | 偏序（每个节点唯一父） | 是     | 单遍后序遍历 = **折叠** (fold)            | 结构归纳 (structural induction) |      |
| DAG          | 偏序          | 是     | 拓扑序 + 记忆化 = **折叠 + hash-consing** | 结构归纳 + 去重                   |      |
| 有环（CFG / 递归） | 预序（**非**偏序） | **否** | **迭代至不动点** (+ 加宽 (widening))      | Kleene / Tarski：单调 + 有限高或外推 | 后端主锤 |


```mermaid
graph TD
    A["依赖关系"] --> B{"是否良基<br/>（无环）"}
    B -- 是 --> C{"子结构是否共享"}
    B -- "否（有环）" --> F["迭代至不动点<br/>Kleene / Tarski<br/>需单调 + 有限高或 widening"]
    C -- 否 --> D["单遍遍历 = fold<br/>结构归纳"]
    C -- 是 --> E["拓扑序 + 记忆化<br/>fold + hash-consing"]
```


**证据链**：

| 计算                              | 结构              | 方法                |
| ------------------------------- | --------------- | ----------------- |
| nullable / firstpos / followpos | 正则式的语法树（无环）     | **一遍折叠** ✔        |
| 类型检查（非递归类型）                     | AST（树）          | **一遍折叠** ✔        |
| Sethi–Ullman 编号                 | 表达式树            | **一遍折叠** ✔        |
| BURS 标号                         | 表达式树            | **一遍折叠** ✔        |
| FIRST 集                         | 文法依赖图（左递归造成环）   | 迭代到不动点            |
| FOLLOW 集                        | 有环              | 迭代到不动点            |
| ε-closure                       | NFA 的 ε 转移图（有环） | 迭代到不动点（工作栈）       |
| 类型检查（递归类型 / 递归函数组）              | 依赖图（有环）         | **在 SCC 内迭代**（§3） |
| 数据流分析                           | CFG（有环）         | 迭代到不动点            |
| 支配关系                            | CFG（有环）         | 迭代到不动点            |
| e-graph 提取                      | e-graph（**有环**） | 迭代到不动点，或专用算法      |

> **结论**：**折叠**与**不动点迭代**不是两把锤子，而是同一把锤子在"无环"与"有环"两种结构上的两种形态。
>
> - $\mathrm{fold}$：良基结构上的不动点计算，**恰好一遍收敛**；
> - $\mathrm{lfp}$：非良基结构上的折叠，**需要多遍才收敛**。
>
> 由此得到一条极其实用的**设计诊断法**：
>
> **当你的分析"需要迭代"时，先问依赖图里的环是从哪里来的。** 如果能通过换表示消除环（SSA 把变量间的环变成 φ 节点的显式边；SCC 分解把环局部化；查询式架构把循环查询显式化为 SCC 迭代），迭代就退化为一遍折叠。

tips: **SCC = 强连通分量 (strongly connected component)**

这条诊断法在真实语言演进中有一次著名演出：

```
旧借用检查：生命周期 = 词法作用域      ⇒ 折叠（在 AST 上一遍）   ⇒ 过于保守
NLL：      生命周期 = CFG 上的活跃范围  ⇒ 不动点（数据流分析）    ⇒ 精确得多
```

这是Rust的借用检查，NLL指的是 **（Non-Lexical Lifetimes，非词法生命周期）**，它是 Rust 借用检查器的一种扩展，**它是"从树上折叠升级到图上不动点"的一次真实体现**，也预示了为什么现代编译器的核心分析几乎都长成**不动点迭代**的样子。

### 1.4 深层洞察二：双向定型 = 重新发现"综合属性 + 继承属性"

| 判断 | 读法 | 类型信息的流向 | 属性文法对应 |
|---|---|---|---|
| $\Gamma \vdash e \Rightarrow \tau$ | 由 $e$ **算出** $\tau$（synthesis，推断 / 综合模式） | **自下而上**：由子表达式决定 | **综合属性** (synthesized attribute) |
| $\Gamma \vdash e \Leftarrow \tau$ | 在期望类型 $\tau$ 下**检查** $e$（checking，检查模式） | **自上而下**：由父节点决定 | **继承属性** (inherited attribute) |
两判断共享同一上下文 $\Gamma$（变量到类型方案的映射），区别只在**模式**。


**双向定型(bidirectional typing)** 之所以能处理 [HM](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system)(Hindley-Milner 类型系统) 处理不了的东西（高阶多态、[GADT](https://en.wikipedia.org/wiki/Generalized_algebraic_data_type)(generalized algebraic data type)、字面量重载），正是因为它**引入了继承属性**，让期望类型自上而下流动。而"哪种语法构造该用哪种模式"的设计原则，本质上是在设计一个 **L-属性文法**，以保证一遍从左到右即可求值。

反过来，**HM 之所以只需要综合属性**，是因为它把所有"自上而下的信息"都推迟成了合一变量（§4），也就是**用约束求解（constraint solving）替代继承属性**：

```
HM：       全部综合属性 + 合一变量 + 全局求解   → 推断能力强，错误信息差
双向定型： 综合 + 继承属性，局部即时检查        → 推断能力受限，错误信息好，易扩展
```

**这是两条不同的设计路线，而不是一好一坏。** 它们的分歧点在于"把不确定性推迟到**全局求解**"还是"用**局部期望**消灭它"——正是 §25 那条"何时承诺"光谱上的一格。

### 1.5 连线

```
折叠 ↔ 不动点                → §2（同一把锤子的两种结构形态）
L-属性 ↔ LL、S-属性 ↔ LR      → 前端（属性求值策略与解析策略相匹配）
双向定型 ↔ 继承 / 综合属性     → §4（约束求解是另一条路线）
循环属性文法                  → §2 + §3（SCC）
折叠 + 记忆化                 → §7（DAG 上的折叠）
```

---

## 2. 不动点：有环时的迭代

这是后端最接近"万能锤"的东西。所有**程序性质推导**——无论叫数据流分析、抽象解释、类型推导、指向分析（points-to analysis）、别名分析（alias analysis）、逃逸分析、区间分析（interval analysis）——都是同一个数学结构的实例。

### 2.1 数学骨架

```
给定：
  • 完全格 (L, ⊑, ⊔, ⊓, ⊥, ⊤)      —— 抽象性质的空间
  • 单调函数 F : L → L               —— 由程序结构诱导

求：  lfp(F)  (最小不动点)  或  gfp(F)  (最大不动点)

Tarski 不动点定理：完全格上的单调函数必有最小 / 最大不动点。
Kleene 迭代：⊥ ⊑ F(⊥) ⊑ F²(⊥) ⊑ ... ⊑ lfp(F)
             若格高度有限，则有限步收敛。
```

**这与子集构造完全同构**。对照一下：

| 子集构造 | 数据流分析 |
| --- | --- |
| 格 = $(2^Q, \subseteq)$（NFA 状态的幂集） | 格 = 抽象性质的格 |
| $F(S) = \varepsilon\text{-closure}(\mathrm{move}(S,a))$ | $F(x) = \bigsqcup_{p \in pred(x)} \mathrm{transfer}_p(x_p)$ |
| "重复直到集合不再增长" | "重复直到不动点" |
| worklist：新状态入队 | worklist：值变化的节点入队 |
| 收敛保证：$2^{\lvert Q \rvert}$ 有限 | 收敛保证：格高度有限 |

### 2.2 四要素与 worklist 骨架

任何数据流分析都由四个参数确定：

```
(1) 方向        forward / backward
(2) 格          抽象值的集合 + 偏序
(3) transfer    每条指令 / 基本块对抽象值的作用
(4) meet/join   汇合点如何合并多条路径的信息
```

统一的 worklist 骨架——**注意它和子集构造的骨架完全一致**：

```python
def dataflow(cfg, direction, bottom, transfer, join):
    IN  = {b: bottom for b in cfg.blocks}
    OUT = {b: bottom for b in cfg.blocks}
    worklist = list(cfg.blocks)

    while worklist:
        b = worklist.pop()
        # ① 汇合：合并所有前驱（或后继）的信息
        preds = cfg.preds(b) if direction == FORWARD else cfg.succs(b)
        IN[b] = join(*[OUT[p] for p in preds]) if preds else boundary

        # ② 传递：应用 transfer 函数
        new_out = transfer(b, IN[b])

        # ③ 若变化则把邻居重新入队（这就是 Kleene 迭代）
        if new_out != OUT[b]:
            OUT[b] = new_out
            worklist.extend(cfg.succs(b) if direction == FORWARD
                            else cfg.preds(b))
    return IN, OUT
```

### 2.3 一把锤子打的所有钉子

| 分析 | 方向 | 格 | meet | 用途 |
| --- | --- | --- | --- | --- |
| **活跃变量**（liveness） | 后向 | $2^{\mathrm{Var}}, \subseteq$ | $\cup$ | 寄存器分配、死代码消除 |
| **到达定义（reaching definitions）** | 前向 | $2^{\mathrm{Def}}, \subseteq$ | $\cup$ | 构造 use-def 链 |
| **可用表达式（available expressions）** | 前向 | $2^{\mathrm{Expr}}, \supseteq$ | $\cap$ | CSE |
| **忙表达式（very busy expressions）** | 后向 | $2^{\mathrm{Expr}}, \supseteq$ | $\cap$ | 代码提升 |
| **常量传播（constant propagation）** | 前向 | $\top \sqsupseteq \text{常量} \sqsupseteq \bot$ | 逐点 $\sqcap$ | 常量折叠 |
| **区间 / 值域分析** | 前向 | $[a,b]$ 区间格（**无限高度！**） | 区间并 | 边界检查消除、溢出检测 |
| **符号 / 奇偶 / 同余** | 前向 | 有限抽象域（abstract domain） | 域上 $\sqcup$ | 强度削减、对齐推断 |
| **别名 / 指向分析** | 前向 | $2^{\mathrm{Var} \times \mathrm{Loc}}$ | $\cup$ | 内存优化的前提 |
| **逃逸分析（escape analysis）** | 前向 | 逃逸格 | $\sqcup$ | 栈分配、锁消除、标量替换 |
| **支配关系（dominance）** | 前向 | $2^{\mathrm{Block}}, \supseteq$ | $\cap$ | SSA 构造（§9） |
| **anticipability / partial redundancy** | 双向 | $2^{\mathrm{Expr}}$ | 混合 | PRE / lazy code motion（§20.4） |
| **稀疏条件常量传播 SCCP** | 前向 | 值格 × CFG 边可达性格 | —— | 常量折叠 + 不可达消除 |
| **绑定时间分析 BTA** | 前向 | $\{\text{static}, \text{dynamic}\}$ | 取 dynamic | 偏求值的前提（§15） |
| **循环不变量** | —— | 由到达定义导出 | | LICM |
| **依赖分析（dependence analysis）**（后端） | —— | 距离 / 方向向量格 | | 向量化（vectorization）、调度（§13） |
| **Typestate / 资源检查** | 前向 | **DFA 状态的幂集**（← 就是子集构造！） | $\cup$ | 缺陷检测 |

> **注意最后一行**：Typestate 分析的抽象值恰好是"DFA 状态的集合"。如果不预先做 NFA→DFA，就必须在分析过程中**在线做子集构造**。这是前端锤和后端锤在同一个问题上重合的地方。

### 2.4 MOP vs MFP：近似阶梯的第一格


有两种"正确答案"：

```
MOP (Meet Over all Paths)：  ⊔_{所有可执行路径 p} f_p(boundary)
                              ← 理想答案，一般不可计算（路径无穷多）
MFP (Maximal Fixed Point)：   worklist 算法算出的不动点
                              ← 实际答案
```

**定理**：

- 若 transfer 函数**单调**：MFP 不比 MOP 精确（保守，安全）；
- 若 transfer 函数**分配**（$f(x \sqcup y) = f(x) \sqcup f(y)$）：MFP = MOP。

| 分析                          | 分配性         | 后果              |
| --------------------------- | ----------- | --------------- |
| 活跃变量、可用表达式、到达定义（gen/kill 型） | **分配**      | 迭代解就是最优解        |
| **常量传播**                    | **仅单调，非分配** | 迭代解**严格弱于** MOP |

常量传播的经典反例：

```c
if (c) { x = 1; y = 2; } else { x = 2; y = 1; }
z = x + y;     // MOP 知道 z == 3；MFP 只知道 x=⊤, y=⊤ ⇒ z=⊤
```

> **这与 SLR 用 `FOLLOW` 近似 LR(1) 前看是同一类损失**：合并了本该分开的信息。MOP 保留了"路径关联"，MFP 把路径压成了"格元素"——**投影近似**。

关于"近似阶梯的第一格"的详细解释，参见 [[compilers/compiler/silver-bullet/approximation-ladder/approximation-ladder]] 
### 2.5 无限高度格：Widening / Narrowing

区间分析的格 $[a,b]$ 高度无限，Kleene 迭代可能不终止：

```c
for (i = 0; i < n; i++) { ... }
// 迭代：i ∈ [0,0] → [0,1] → [0,2] → [0,3] → ...  永不收敛
```

**Widening（外扩）$\nabla$**：主动跳到上界，牺牲精度换终止。

$$[0,0] \;\nabla\; [0,1] = [0, +\infty]$$

**Narrowing（收缩 narrowing）$\Delta$**：从粗糙的不动点向下收回一些精度。

$$[0,+\infty] \;\cap\; (i < n) \;\Rightarrow\; [0, n-1]$$

> **这是"近似阶梯"母题在后端的化身**：和 SLR → LALR → LR(1)、近似前看 → 全前看、SLL → LL 一样，都是"先用便宜的粗近似，必要时再付精确的代价"。
>
> 而且它在别处有**精确同构**：偏求值的**泛化**（把 static 参数主动降级为 dynamic，§15.3）、LL(∗) 的前看 DFA 用自环抽象 `b*`、`k`-CFA 的截断——都是同一个动作：**主动丢弃精度以保证终止**。

### 2.6 抽象解释：把"证明正确"从全局降为局部

Cousot & Cousot（1977）给出完整框架：

```
具体语义            抽象语义
(2^State, ⊆)  ←γ─   (L, ⊑)          α: 抽象化   γ: 具体化
              ─α→
要求 (Galois 连接):   α(c) ⊑ a   ⟺   c ⊆ γ(a)

可靠性定理: 若 α ∘ F_concrete ⊑ F_abstract ∘ α ，
           则 lfp(F_abstract) 是 lfp(F_concrete) 的可靠近似。
```

意义：**只要证明每条指令的抽象 transfer 是可靠的，整个分析的可靠性自动成立**。这把"证明一个优化正确"从全局论证降为局部论证——**这是后端可以规模化的根本原因**。

工业实例：Astrée（航天软件零误报验证）、Facebook Infer、IKOS、Sparrow、Polyspace。

### 2.7 洞察：类型系统就是抽象解释

Cousot（1997）证明：**类型系统是抽象解释的一个实例。**

```
具体域：程序执行轨迹的集合
抽象域：类型（一个类型表示一组值 γ(τ)）
类型规则      = 抽象传递函数
类型可靠性     = 抽象解释的可靠性定理
```

|          | 类型检查                                 | 抽象解释                                            |
| -------- | ------------------------------------ | ----------------------------------------------- |
| 抽象域      | 类型                                   | 区间 / 多面体 / 指向集（points-to set）                   |
| 可靠性      | progress + preservation              | $\alpha \circ F_c \sqsubseteq F_a \circ \alpha$ |
| 精度不足时    | 需要类型标注、类型断言                          | 需要加宽（widening）提示、断言                             |
| 提升精度的手段  | 依赖类型、精化类型（refinement types）、多态、流敏感定型 | 关系域、路径敏感、上下文敏感（context-sensitive）               |
| 保证终止的手段  | 类型语法有限、秩限制                           | 加宽、`k`-limiting                                 |
| **两者合流** | **精化类型 = 类型 + 抽象解释求解器**              |                                                 |

> **这解释了那个常见困惑**："类型系统和静态分析有什么区别？"——**没有本质区别，只是工程侧重不同。**
>
> ```
> 类型系统：抽象域由语言语法固定，需要程序员标注，可组合（模块化），错误信息好
> 静态分析：抽象域由分析器选择，全自动，通常不模块化，错误信息差（"可能有问题"）
> ```
>
> 现代趋势是两者融合：精化类型（Liquid Haskell、Flux）、渐进类型（gradual typing）、Rust 的借用检查器（**一个内置于类型系统中的数据流分析**）、效应系统（effect systems）。

### 2.8 IFDS/IDE：过程间分析的归约

Reps–Horwitz–Sagiv 把一大类过程间数据流分析归约为**超图可达性（hypergraph reachability）**：

```
IFDS: 分布式（distributive）+ 有限子集问题 → 图可达性，O(E·D³)
IDE:  推广到"环境变换"（如常量传播的映射）
核心机制: summary edge —— 把过程的输入输出关系缓存下来
```

> **这与 ANTLR 4 的 ALL(∗) 是同一类计算**：都是求解**下推系统的可达性**（状态 + 调用栈），都用"缓存已算过的上下文"来摊销成本（summary edge ≈ ALL(∗) 的 DFA 缓存）。

参见 [[compilers/compiler/middle-end/interprocedural-analysis/IFDS/IFDS|IFDS]] 
### 2.9 连线

```
不动点          → 子集构造 / LR 项目集（前端主锤的同一骨架）
                → §3（SCC 把环局部化，其余退化为折叠）
                → §4（合一：等价格上的最小不动点，Union-Find 实现）
                → §5（划分精化：最大不动点）
                → §7（+ hash-consing ⇒ 终止性保证）
                → §8（可靠性定理 = 模拟关系的格版本）
MFP 弱于 MOP       → SLR 用 FOLLOW 近似（同一类投影近似）
Widening        → 偏求值的泛化 / LL(*) 的 DFA 自环 / k-CFA 截断（同一动作）
类型检查        → 抽象解释的一个实例
```

关于"§4（合一：等价格上的最小不动点，Union-Find 实现）"，参见 [[compilers/compiler/middle-end/equality/unification/unification-equivalence-lattice-least-fixed-point]] 

---

## 3. SCC 分解：把环隔离出来

前置机制已经出现两次：**结构无环就是折叠，有环就得迭代**。SCC 分解是这条分岔的通用优化器——它把"需要迭代"的部分从整张图缩进单个强连通分量，让环外全部退化为折叠。

### 3.1 骨架

**Tarjan 算法**（1972）以 $O(V+E)$ 时间、一遍 DFS 求出所有强连通分量（SCC），并且**输出顺序恰好是逆拓扑序（reverse topological order）**：

```python
def solve_by_scc(graph, transfer, join):
    sccs = tarjan_scc(graph)                  # 按逆拓扑序输出
    result = {}
    for comp in reversed(sccs):               # 按拓扑序处理
        if len(comp) == 1 and not self_loop(comp[0]):
            result[comp[0]] = transfer(comp[0], result)        # ★ 一遍即可
        else:
            iterate_to_fixpoint(comp, transfer, join, result)  # ★ 仅在环内迭代
    return result
```

> **核心价值**：对典型程序而言绝大多数依赖是无环的，于是迭代次数从 $O(\text{图直径})$ 降到 $O(\text{最大 SCC 直径})$。**这是"从折叠升级为不动点"之后的第一层优化：把不动点关进笼子。**


数据流分析（Dataflow Analysis）中经典的 **“基于 SCC 的拓扑序迭代优化”**（也称 Bourdoncle 迭代策略的简化版）。在静态分析（如类型推导、活性分析、指针分析）中，控制流图（CFG）或依赖图往往包含成千上万个节点： 
* **朴素工作表算法（Worklist）的痛点**：即使只有局部一个小循环，如果调度顺序不好，信息在无环的直线代码段上也可能被反复刷新、传播多次（退化为 $O(V \cdot \text{高度})$）。 
* **“关进笼子”后的效果**： 
	* **无环区域（DAG 骨架）**：占代码的 80%~90%，直接退化为**单遍线性扫描（1-pass）**，与普通的树形折叠（Fold）开销完全一致。 
	* **有环区域（SCC 笼子）**：只有真正的循环体（或相互递归的函数组）才会启动`iterate_to_fixpoint`。一旦笼子内部达到不动点，结果就会作为常量锁死，向后续节点单向传播，**绝不会引发全局震荡**。
进阶思考：笼子里面还能怎么优化？ 
既然已经把不动点“关进笼子”了，在工业级编译器（如 LLVM、GCC 或 Rust 编译器）中，针对 `iterate_to_fixpoint` 内部通常还有两层微调： 
1. **笼内拓扑排序（Weak Topological Ordering, WTO）**：对于嵌套循环（大环套小环），笼子内部并不是扁平的。通过递归使用 Tarjan 算法构建 **Bourdoncle 层次结构**，可以让内层循环先收敛，再向外层传播，避免外层每迭代一次就盲目重算整个内层。 
2. **局部工作表（Local Worklist）**：在 SCC 内部不要每次全量遍历 `comp` 中的所有节点，而是只在 SCC 内部维护一个小型的 Worklist，仅当某个节点的 `transfer` 输出真正发生变化（`new_val != old_val`）时，才把它的**同 SCC 后继**加入队列。
### 3.2 钉子表

| 应用                                                           | 图是什么          | SCC 意味着什么                                                      |
| ------------------------------------------------------------ | ------------- | -------------------------------------------------------------- |
| 模块 / 编译单元顺序                                                  | import 图      | 循环依赖（报错或特殊处理）                                                  |
| 链接顺序 / 静态库                                                   | 符号依赖图         | 循环依赖（需要 `--start-group`）                                       |
| 构建系统（make / ninja / Bazel）                                   | 文件依赖图         | 循环依赖即错误                                                        |
| **递归绑定组（recursive binding group）**（ML / Haskell 的 `let rec`） | 变量引用图         | **必须一起做类型推导**；组内不泛化、组间才泛化                                      |
| 递归类型 / 类层次                                                   | 类型引用图         | 递归类型；循环继承即错误                                                   |
| 静态初始化顺序                                                      | 初始化依赖图        | C++ 的静态初始化顺序问题                                                 |
| **自然循环（natural loop）识别**                                     | CFG           | **循环 = SCC**（不可归约流图 irreducible control-flow graph 只能靠 SCC 识别） |
| 循环嵌套（loop nest）森林                                            | CFG           | 递归 SCC 分解（Havlak / Ramalingam）                                 |
| **过程间分析（interprocedural analysis）顺序**                        | 调用图           | 自底向上分析非递归部分（每函数一遍生成 summary），只在递归 SCC 内迭代                      |
| Datalog 求值                                                   | 谓词依赖图         | **分层**；否定必须跨层                                                  |
| 数据流分析的迭代顺序                                                   | CFG           | RPO 序 + SCC ⇒ 迭代次数最优                                           |
| **Andersen 指向分析加速**                                          | 约束图（**动态变化**） | **在线 SCC 检测** + **环折叠（cycle collapsing）**是它能扩展到大规模程序的关键        |
| 循环查询（查询式编译器）                                                 | 查询 DAG        | 循环查询 = SCC 内迭代（§17.3）                                          |

### 3.3 洞察一：SCC 是"迭代次数"这个独立维度的通用答案

后端的效率困境通常被归为两类："状态爆炸（state explosion）"与"NP 难"。**迭代次数(iteration count)是第三个独立维度**:

| 措施                           | 效果                      |
| ---------------------------- | ----------------------- |
| 朴素 worklist                  | 迭代次数取决于访问顺序，可能很糟        |
| **RPO 序**（逆后序）               | 对正向分析，迭代次数约等于循环嵌套深度 + 2 |
| **SCC 分解 + 组内迭代**            | 迭代被局部化；SCC 之间零迭代        |
| **优先级 worklist**（按 RPO 编号排序） | 实践中最快；LLVM 与 GCC 都这么做   |

> **一条实用结论**：如果数据流分析很慢，**先检查迭代顺序**。这通常比优化 transfer 函数收益大得多。


格论（lattice）高度、transfer 函数成本和 CFG 结构决定了一轮算得有多贵、总轮数上限是多少；但在**单调算子 + 有限格**的前提下，不动点理论保证“一定会收敛”，却不保证“几轮收敛”。在大型 IR（几万个基本块、深层嵌套循环、不可归约控制流）里，常数因子和轮数差几个数量级，体感就是“秒出”和“卡死”。

表格里几条措施的关键细节:
* **朴素 worklist**：FIFO/LIFO 或随机出队时，回边上的信息要等下一轮才传过去；如果存在“长链条 + 嵌套回边”，很容易退化成 $O(V \cdot E)$ 甚至更差。 
* **RPO 序（逆后序）**：对正向分析，先算支配/上游块再算下游块，能顺着控制流把信息推过去；“嵌套深度 + 2”是经典经验界（含非循环传播与回边收尾），但遇到**不可归约循环（irreducible loop）** 或反向分析（需用后向图上的 RPO，也就是 PO 视角）时，界会变差。 
* **SCC 分解 + 组内迭代**：按 Tarjan/Kosaraju 把 CFG 缩点成 DAG（SCC 图），拓扑序遍历时**跨 SCC 零回退**；只有真正有环的强连通分量才在内部迭代，对稀疏更新或大函数特别稳。 
* **优先级 worklist（按 RPO 编号排序）**：把“谁更早该被算”编码进优先队列，既保留了 RPO 的推进效率，又只在真正有变化时唤醒下游；实践中通常比静态整轮扫描省掉大量冗余求值。
### 3.4 洞察二：环折叠（cycle collapsing）—— 在可证明等价处，精确方法借用近似方法的技巧

Andersen 用包含约束（inclusion constraint） $\mathrm{pts}(p) \supseteq \mathrm{pts}(q)$，比 Steensgaard 精确但更慢。但若约束图中 $p$ 与 $q$ 处在同一个 SCC（互相包含），则 $\mathrm{pts}(p) = \mathrm{pts}(q)$ 必然成立——可以把它们**折叠成一个节点**，也就是合一——**不损失任何精度**，却大幅缩小图。

> **这是"精确方法借用近似方法的技巧而不损失精度"的漂亮例子**：包含约束 + SCC 折叠在环上退化为合一，但**只在可证明等价的地方退化**。
>
> 前端有对应物：**Pager 的弱兼容合并**（Menhir 使用）只在**可证明不会产生新冲突**时才合并 LR(1) 状态，从而得到"接近 LALR 的状态数 + LR(1) 的识别能力"。**两者是同一种策略：只在无损处合并。**

### 3.5 洞察三：递归绑定组的语法，是算法结构的外化

ML 的 `let rec f … and g …` 为什么必须显式写 `and`？Haskell 为什么不需要？

```
ML：                     要求程序员显式给出绑定组 ⇒ 编译器不必求 SCC
Haskell / Rust / OCaml：  编译器自动求 SCC           ⇒ 程序员可任意顺序书写
```

而 HM 的关键规则"组内不泛化、组间才泛化"，直接对应"按 SCC 拓扑序处理，组件内迭代到不动点之后再泛化"。

> **语言的语法规则，往往是算法结构的外化。** 这条观察在 §19 和 §22 还会各出现一次。

### 3.6 连线

```
SCC → §2（不动点的加速器：迭代局部化）
    → §1（有环 ⇒ 需迭代；SCC 把环隔离出来，其余部分退化为折叠）
    → §4（环折叠 = 在可证明等价处退化为合一）
    → Pager 弱兼容合并（只在无损处合并，同一策略）
    → §13（自然循环 / 循环嵌套森林是多面体模型的前提）
```

---

# 机制 II · 等价性管理

> **一句话**：编译器的这一半工作全在回答"这两个东西是不是同一个"。三个层次——**判定等价**（合一、精化、同余闭包）、**表示等价**（hash-consing、e-graph）、**证明等价**（模拟关系）。前两者决定它**算得快不快**，后者决定它**算得对不对**。

## 4. 判定等价：合一与约束求解

### 4.1 骨架

**合一（unification）**：给定两个含变量的项 $t_1$ 和 $t_2$，求一个**最一般合一子（most general unifier, MGU）**——代换 $\sigma$ 使得 $\sigma(t_1) = \sigma(t_2)$。

工业实现通常结合**并查集**（Union-Find）：

```python
def unify(a, b, subst, uf):
    a, b = uf.find(resolve(a, subst)), uf.find(resolve(b, subst))
    if a is b: return
    if is_var(a):
        occurs_check(a, b)            # ← 出现检查：防止 α = α → α 这种循环
        uf.union(a, b); return
    if is_var(b): return unify(b, a, subst, uf)
    if a.ctor != b.ctor or a.arity != b.arity:
        raise TypeError("cannot unify")
    uf.union(a, b)                    # ★ 先合并再递归：打断循环 + 记忆化
    for x, y in zip(a.args, b.args):  # 同余规则：结构相同则逐个合一
        unify(x, y, subst, uf)
```

**注意 `uf.union` 出现在递归之前。** 同样的技巧还出现在 §6 的 e-graph rebuilding、§7 的 hash-consing、以及 Braun 等人惰性 SSA 构造中"先写入占位 φ 节点、再递归填充操作数"的做法里。共同点是：**先承诺假设，再验证，以此处理环**——逻辑上对应**协归纳（coinduction，§23.4）**。

关于上面这段话的理解，参见 [[compilers/compiler/silver-bullet/induction&coinduction/induction&coinduction]]

**约束求解**是合一的推广：不只解等式 $t_1 = t_2$，还解包含约束 $t_1 \subseteq t_2$、子类型约束（subtyping constraint） $t_1 <: t_2$、谓词约束（predicate constraint） $C(t_1,\dots,t_n)$（类型类 / trait）。

### 4.2 钉子表

| 应用 | 约束形式 | 求解器 |
| --- | --- | --- |
| **Hindley–Milner 类型推导** | $\tau_1 = \tau_2$ | 合一 + Union-Find；泛化 / 实例化 |
| **重载决议 / C++ 模板实参推导** | $\tau = f(?)$，带偏序 | 合一 + 偏特化排序 |
| **Rust trait 求解 / Haskell 类型类** | $C\,\tau_1 \dots \tau_n$ | **Prolog 式 SLD 消解** + 一致性检查 |
| **局部类型推断**（Java / C# / Scala / TS） | $\tau_1 <: \tau_2$ | 双向定型 + 约束图 + 变型求解 |
| **GADT / 局部等式假设**（OutsideIn(X)） | 分层：先解简单约束，困难的推迟 | 约束生成与求解**分离** |
| **区域推断（region inference）**（MLKit、早期 Rust） | $\rho_1 \subseteq \rho_2$ | 包含约束的传递闭包 |
| **借用检查**（NLL） | 生命周期约束 $'a : 'b$ | CFG 上的约束图 + 可达性 |
| **模式匹配** | **单向合一（one-way unification）**（只有一侧有变量） | 匹配，线性时间 |
| **项重写（term rewriting） / 指令选择** | 左部匹配 | 判别网络、e-matching |
| **e-graph 的 e-matching** | 模式 → e-class | 关系式查询，编译成 join 计划 |
| **Steensgaard 指向分析** | **等式** | **合一**，$O(n\,\alpha(n))$ |
| **Andersen 指向分析** | **包含** | 约束图上的传递闭包，$O(n^3)$ |
| **SMT 的 EUF 理论** | 等式 + 同余 | 同余闭包（§5.3） |
| **多面体调度** | 仿射不等式 | Farkas 引理 + ILP（§13） |

### 4.3 洞察一：合一是"最快但最粗"的等价推导

| | 合一（等式） | 包含（子集） |
| --- | --- | --- |
| 指向分析 | **Steensgaard** $O(n\,\alpha(n))$ | **Andersen** $O(n^3)$ |
| 类型系统 | HM（无子类型） | 带子类型的推断（$<:$） |
| 精度损失 | $p = q$ 强行**合并**两侧，方向信息丢失 | 保留方向 |
| 前端对应物 | **SLR 用全局 FOLLOW 集**（合并所有上下文） | **LR(1)** 的精确前看上下文 |

> 这与 `SLR → LALR → LR(1)`、`线性近似前看 → 完整前看`、`SLL → LL`、`MFP → MOP`、`上下文不敏感（context-insensitive） → k-CFA` 是**同一条近似阶梯的又一次出现**。
>
> **合一就是把"有向的包含关系"塌缩成"无向的等价关系"。** 这正是"把笛卡尔积压扁成投影"这一手法在**关系方向**维度上的版本(投影近似)。

### 4.4 洞察二：约束生成与约束求解分离，是一次架构革命

传统 HM（Algorithm W）在遍历 AST 的同时做合一。问题：错误信息糟糕（错误常在离真实原因很远的地方报出）、无法处理 GADT 与局部等式、难以扩展。

OutsideIn(X)（GHC）、Rust 新 trait solver、Scala 3 定型器都改成两阶段：

```
① 遍历 AST，只生成约束（不求解），并记录每条约束的来源位置（provenance）
② 把约束集合整体交给求解器，按难度分层求解
```

**收益**：错误可归因（blame assignment）、约束可推迟、求解器可插拔、可与其他分析共享同一求解器。

> 这与 **SCCP**（稀疏条件常量传播）体现的原则相同：SCCP 把"常量"与"可达性"合并为一个 **积格（product lattice）** 联合求解，效果优于两者顺序组合。也就是说——**耦合的决策应当交给一个统一求解器，而不是按顺序各自贪心。**

### 4.5 洞察三：出现检查就是在检测非良基环

关掉出现检查（occurs check），得到的就是**递归类型**（更准确说是等价递归类型）。而判定递归类型是否相等，又需要**互模拟（bisimulation，§8）**，或者"Union-Find + 先假设后验证"。**同一批工具再次出现。**

### 4.6 连线

```
合一的数据结构 = Union-Find = §5 的悲观合并方向
合一的同余规则 = §5.3 的同余闭包
合一处理环的技巧（先 union 再递归）= Braun 惰性 SSA = e-graph rebuilding
Steensgaard vs Andersen = 又一次"近似阶梯"
约束生成 / 求解分离 = SCCP 的"联合求解优于顺序组合"
模式匹配（单向合一）→ 编译成判定树 = §12
```

---

## 5. 合并与精化：等价类(equivalence class)的两个方向

判断"这两个东西是同一个"，然后合并。这个动作在后端出现的次数几乎和不动点一样多。而它有**两个方向**，恰好构成一对完美的对偶。

### 5.1 对偶结构

```
悲观 (pessimistic)                         乐观 (optimistic)
从"全部不等价"开始 ────合并───>  ...  <───分裂──── 从"全部等价"开始
数据结构：Union-Find                       数据结构：Partition Refinement
从格的 ⊥ 向上爬                            从格的 ⊤ 向下降
不动点是"最小的"                            不动点是"最大的"
不能发现循环中的等价  ✘                      能发现循环中的等价  ✔
```

|      | 悲观（合并 / Union-Find）     | 乐观（精化 / Partition Refinement）         |
| ---- | ----------------------- | ------------------------------------- |
| 编译器  | **Hash-based GVN**、同余闭包 | **AWZ 算法**（Alpern–Wegman–Zadeck 1988） |
| 自动机  | ——                      | **Hopcroft DFA 最小化**                  |
| 常量传播 | 从 $\bot$ 起（保守）          | **SCCP 从 $\top$ 起**（能折叠循环变量）          |
| 类型推导 | Union-Find 合一           | ——                                    |
| 复杂度  | $O(E\,\alpha(E))$       | $O(E \log n)$                         |

> **关键洞察：Hopcroft 的 DFA 最小化和乐观 GVN 是同一个算法。**
> AWZ 论文明确说明其算法改编自 Hopcroft 的划分精化。两者都是：
>
> ```
> 初始：把所有节点放进一个（或按标签分的少数几个）块
> 重复：若同一块内的两个节点，其"后继 / 操作数"落在不同的块 ⇒ 分裂
> 直到：不再能分裂（不动点）
> ```
>
> 只是自动机上比较"转移目标"，GVN 上比较"操作数所属类 + 操作码"。

### 5.2 为什么"乐观"更强：循环中的等价

```c
// 循环变量的等价
i1 = 0;  j1 = 0;
loop:
  i2 = φ(i1, i3);  j2 = φ(j1, j3);
  i3 = i2 + 1;     j3 = j2 + 1;
  goto loop;
```

`i` 和 `j` 在所有迭代中始终相等。但：

- **悲观 GVN**：处理 `i2 = φ(i1,i3)` 时 `i3` 还未算出，只能保守认为 `i2 ≢ j2` ⇒ **发现不了**；
- **乐观 GVN**：先假设六个值全在一个类里，再尝试分裂——发现分裂不成立（自洽），最终保留等价 ⇒ **成功发现 `i ≡ j`**。

这正是"乐观分析"的本质：**先假设最强的结论，只在被证据推翻时才削弱**。它求**最大不动点（greatest fixed point, gfp）**，悲观分析求**最小不动点（least fixed point, lfp）**。

> **前端对应物**：这与 **DFA 最小化必须从"接受态 / 非接受态"这个粗划分开始向下精化**、而不能从"每个状态自成一类"向上合并，是完全同一件事。若从最细划分开始合并，就无法处理自动机中的环——正如悲观 GVN 无法处理循环中的 φ。

### 5.3 同余闭包：等价合并的完整形态

判断"两个表达式树是否等价"要考虑**函数应用的同余性**：

```
自反、对称、传递（等价关系的基本要求）
+ 同余规则：  a₁ ≡ b₁, ..., aₙ ≡ bₙ  ⟹  f(a₁..aₙ) ≡ f(b₁..bₙ)
```

标准算法（Downey–Sethi–Tarjan 1980）：**Union-Find + 签名哈希表 + 父节点重哈希**

```python
def congruence_closure(dag, equalities):
    uf = UnionFind()
    sig = {}                                    # 签名 → 代表元
    def canon(n): return uf.find(n)
    def signature(n):
        return (n.op, tuple(canon(c) for c in n.children))

    worklist = list(equalities)
    while worklist:
        a, b = worklist.pop()
        ra, rb = canon(a), canon(b)
        if ra == rb: continue
        parents = uf.parents_of(ra) + uf.parents_of(rb)   # 合并前收集受影响的父节点
        uf.union(ra, rb)
        # ★ 重哈希：合并后签名可能撞上，撞上就是新的等价
        for p in parents:
            s = signature(p)
            if s in sig and canon(sig[s]) != canon(p):
                worklist.append((sig[s], p))    # 发现新等价，继续传播
            else:
                sig[s] = p
    return uf
```

**这个"重哈希后发现新等价 ⇒ 继续传播"的循环，又是一次 worklist 不动点迭代。** 主锤无处不在。

**用途**：GVN / CSE、SMT 求解器的 EUF 理论、e-graph 的底层机制、类型合一。

### 5.4 一个重要的反面：为什么"合并"会毁掉精度

Steensgaard 之所以快，正是因为它**无差别地合并**；Andersen 之所以准，正是因为它**保留方向**。而当你想两者兼得时，唯一不损失精度的做法是 §3.4 的**环折叠**：只在可证明等价处退化。

> **推论**：任何"合并"操作都该问一句——*我合并的这两个东西，真的可证明等价吗？* 这与 §26 的"用分析把丢掉的信息猜回来"是同一个错误的两面。

---

## 6. 拒绝提前承诺：e-graph 与 equality saturation

### 6.1 问题：重写是破坏性的

```
(a * 2) / 2

方案 A：先强度削减 →  (a << 1) / 2  →  卡住，无法约掉
方案 B：先代数化简 →  a             →  最优
```

**一旦重写，原形式就消失了**，后续 pass 再也看不到它。这就是 **phase ordering** 问题在最微观层面的表现。

### 6.2 解法：只加不删

```
e-class：一组语义等价的 e-node（等价类）
e-node ：操作符 + 若干 e-class 作为孩子   ← 关键：指向类而非具体节点

⇒ 一个 e-graph 能紧凑地表示指数多个等价程序
```

**Equality Saturation 流程**：

```
① 把初始程序插入 e-graph
② repeat:
     对每条重写规则 l → r：
       e-matching 找出 l 在 e-graph 中的所有实例
       把 r 加入 e-graph，并 union(class(l), class(r))    ← 只加不删！
   until 饱和（无新等价）或超出迭代 / 节点预算
③ 提取（extraction）：按代价模型从 e-graph 中选出最优程序
     - 自底向上贪心 DP（代价可加时最优）  ← §16
     - 或 ILP（处理共享带来的非可加代价）
```

**关键性质**：`union` 只加不删 ⇒ **重写顺序不再影响结果**。phase ordering 问题在"重写"这一层被消除了。

### 6.3 洞察：E-graph 就是后端的 SPPF

这是前后端最精确的一处对应：

| | 前端（解析） | 后端（优化） |
| --- | --- | --- |
| 贪心、提前承诺 | **PEG / packrat** 的有序选择 | **贪心 peephole / 固定 pass 顺序** |
| 病理 | `A ← a / ab` 中 `ab` **永远匹配不到** | **phase ordering**、陷入局部最优 |
| 拒绝承诺的方案 | **GLR / GLL / Earley** | **Equality Saturation** |
| 共享打包表示 | **SPPF** / **GSS** | **E-graph** |
| 保留了什么 | 所有合法**解析树** | 所有等价**程序** |
| 最后要做什么 | **消歧**：从森林选一棵树 | **提取**：从 e-graph 选一个程序 |
| 选择依据 | 规则顺序 / 优先级 / 结合性 | **代价模型** |
| 风险 | 森林可能指数大 | e-graph 可能不饱和 / 爆炸 |
| 折中方案 | **ALL(∗)**：看足够远再决定 + 缓存 | **aegraph**（Cranelift）：即时合并 + 有界重写 + 无环 |

> **两者是同一思想在两端的镜像：把"何时承诺"从算法内部提升为显式的设计选择。**

**工程现实**：`x + y = y + x` 这类规则会导致组合爆炸，完全饱和常常不可行。所以 **egg** 引入 e-matching 优化、延迟 rebuilding、迭代 / 节点预算；**Cranelift 的 aegraph** 进一步牺牲完备性换取可预测的编译时间——这与"用 SLL 近似替代完整 LL"是同一类工程判断。

工业 / 研究实例：egg、Cranelift aegraph、TENSAT（张量图优化）、Herbie（浮点表达式重写）、Ruler（自动发现重写规则）。

### 6.4 超优化：让求解器代替人写规则

```
Souper 的工作流：
① 从 LLVM IR 中抽取一小段（切片）
② 枚举候选的更短 / 更快指令序列
③ 用 SMT 求解器（Z3 / Alive2）证明等价
④ 若等价且更优 ⇒ 自动生成一条新的 peephole 规则
```

- **Alive2**：形式化验证 LLVM 现有优化是否正确，已在真实代码中发现数百个 bug；
- **STOKE**：随机搜索 + 验证，能找出人类想不到的位运算技巧。

> **这把"人工编写重写规则"替换为"求解器自动发现"——规则库本身成了被优化的对象。**

### 6.5 连线

```
e-graph      → §5（同余闭包是它的底层；乐观方向）
             → §7（hash-consing 是它的不变式）
             → §8（提取出的程序为什么等价于原程序，靠模拟关系 / SMT）
             → 前端：GLR + SPPF（同一思想）
超优化        → §21（代价模型 + 搜索）、§8（用 SMT 证明等价）
```

---

## 7. 表示等价：hash-consing 与记忆化

### 7.1 骨架

**Hash-consing**（得名于 Lisp 的 `cons`，也称驻留 interning、唯一化 uniquing）的实现非常简短：

```python
class HashCons:
    def __init__(self): self.table = {}          # 结构 → 唯一实例
    def mk(self, op, *args):                     # args 已经是唯一实例（指针）
        key = (op, tuple(id(a) for a in args))   # ★ 用指针而非结构做 key
        if key not in self.table:
            self.table[key] = Node(op, args)
        return self.table[key]                   # 结构相同 ⇒ 返回同一个对象
```

**不变式**：结构相等 ⟺ 指针相等。

由于子节点已经唯一化，构造 key 只需常数时间，不必递归比较结构。由此自动获得三个好处：

1. **相等判定从 $O(n)$ 降到 $O(1)$**；
2. **表示从树变成 DAG**：共享子结构后，指数大小的项可能只占多项式空间；
	1. tips: 树的大小是指数化的
3. **记忆化的天然键**：可以直接用指针做缓存表的 key。
	1. 参见 [[compilers/compiler/middle-end/equality/hash-consing&memoization/hash-consing&memoization|hash-consing&memoization]]

### 7.2 钉子表

| 应用                                              | 被唯一化的对象                  | 收益                            | 参考                                                                                                                      |
| ----------------------------------------------- | ------------------------ | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **字符串驻留（String Interning） / 符号表（Symbol Table）** | 标识符                      | 名字比较 $O(1)$                   | [[compilers/compiler/middle-end/equality/hash-consing&memoization/string-interning&symbol-table\|string-interning&symbol-table]]  |
| **类型内部化**（LLVM `Type`、rustc `Ty<'tcx>`、GHC）     | 类型                       | **类型相等 $O(1)$**，对泛型密集代码至关重要   | [[compilers/compiler/middle-end/equality/hash-consing&memoization/type-interning\|type-interning]]                                |
| **常量池 / `ConstantExpr`**                        | 常量                       | 去重 + $O(1)$ 比较                | [[compilers/compiler/middle-end/equality/hash-consing&memoization/constant-pool&ConstantExpr\|constant-pool&ConstantExpr]]]       |
| **CSE / GVN**                                   | 值                        | 本质上就是对值做 hash-consing         | [[compilers/compiler/middle-end/equality/value-numbering/global-value-numbering/global-value-numbering\|global-value-numbering]]] |
| **BDD / ZDD**                                   | 判定图节点                    | 布尔函数的规范形式；$O(1)$ 判定等价         | [[compilers/compiler/middle-end/BDD&ZDD/BDD&ZDD\|BDD&ZDD]]                                                                        |
| **E-graph**                                     | e-node（在 e-class 意义下唯一化） | `rebuild` 就是在维护 hash-cons 不变式 | [[compilers/compiler/middle-end/equality/e-graph/e-graph\|e-graph]]                                                               |
| **DFA 状态去重**（子集构造中的 `if T not in index`）        | NFA 状态子集                 | **这就是 hash-consing**          |                                                                                                                         |
| **LR 项目集去重**                                    | 项目集                      | 同上                            |                                                                                                                         |
| **GSS / SPPF**                                  | 栈节点 / 解析森林节点             | 把指数多的栈或树压成 DAG                |                                                                                                                         |
| **Packrat 备忘表**                                 | (规则, 位置)                 | 线性时间的 PEG 解析                  |                                                                                                                         |
| **动态规划（dynamic programming）表**                  | 子问题                      | §16 的所有 DP                    |                                                                                                                         |
| **增量编译**（Salsa / rustc）                         | 查询结果                     | §17                           |                                                                                                                         |
| **AST 去重 / 代码克隆检测**                             | 子树                       | 后缀自动机也是一种最小 DFA               |                                                                                                                         |
| **ICF**（相同代码折叠，lld / gold）                      | 函数体                      | 减小二进制体积                       |                                                                                                                         |

### 7.3 洞察一：子集构造里的"状态去重"就是 hash-consing

回看子集构造：

```python
T = frozenset(eps_closure(move(S, a)))
if T not in index:                    # ← hash-cons 查表
    index[T] = len(dfa_states)        # ← 分配唯一 id
    dfa_states.append(T)
delta[(index[S], a)] = index[T]       # ← 之后只使用 id（相当于指针）
```

**"DFA 状态 = NFA 状态子集"这句话之所以成立，完全依赖 hash-consing 保证"同一个子集只对应一个状态"。** 否则 DFA 会无限增长，因为每次重新算出同一个子集都会新建一个状态。

同理：LR 项目集规范族构造中的 `if GOTO(I,X) ∉ C` 是 hash-consing；ANTLR 4 的 `dfa.addState(D)`（已存在则复用）是 hash-consing；e-graph 的 `hashcons` 表是 hash-consing；GSS 的节点共享是 hash-consing。

> **结论：凡是"以状态集合作为状态"的构造，都必须配一张 hash-cons 表。** 这是判据三（解释力）的一个好例子：它解释了这些算法为什么长得这么像。

### 7.4 洞察二：hash-consing + 不动点 = 终止性保证

```
不动点迭代要终止，需要"格高度有限"
hash-consing 保证"结构相同的对象只有一个"
⇒ 状态空间从"无限多的结构"降为"有限多的唯一实例"
⇒ 只要唯一实例数有上界，迭代就必然终止
```

这一组合被反复使用：e-graph 中 `rebuild` 维护同余不变式，使 e-class 数量单调有界；Datalog 对元组去重，在有限论域下必然终止；合一中 Union-Find 的等价类数量单调递减。

### 7.5 洞察三：代价是"全局表 + 弱局部性 + 难以并行"

| 代价 | 后果 | 应对 |
| --- | --- | --- |
| 全局哈希表 | 并行编译时成为争用点 | 分片；每线程 arena + 合并；rustc 的 `Sharded<T>` |
| 缓存不友好 | 指针追逐 | arena 分配 + 索引化（用 `u32` 索引代替指针） |
| 无法原地修改 | 数据必须是持久化的 | 与函数式 IR 天然契合，与可变 IR 冲突 |
| 表本身占内存 | 长生命周期进程（IDE 后台）不断累积 | GC、分代驱逐、`clearDFA()` 式清理 |

> **这解释了为什么 LLVM 只对 `Type` 和 `Constant`（不可变、体积小、比较频繁）做唯一化，而对 `Instruction` 不做。** 判断标准是：**"相等判定的频率 × 结构比较的代价"是否超过"维护全局表的代价"。**

### 7.6 连线

```
hash-consing → 前端主锤的必要组件（状态去重）
             → §5（GVN = 对值做 hash-cons；e-graph = 模等价意义下的 hash-cons）
             → §1（DAG 上的折叠 = 折叠 + 记忆化）
             → §17（增量编译 = 记忆化 + 失效）
             → 与不动点组合 ⇒ 终止性保证
```

---

## 8. 证明等价：模拟关系

前面所有的锤子都在回答"怎么做"，这一把回答"**做对了吗**"——而它同样是万能的。

### 8.1 骨架

要证明一个变换 $C : \mathrm{Src} \to \mathrm{Tgt}$ 是正确的，就构造一个**模拟关系（simulation relation）** $\approx \;\subseteq \mathrm{State}_{Src} \times \mathrm{State}_{Tgt}$，并证明**图表交换**：

```
前向模拟（forward simulation）：

   s₁  ──────→  s₂          （源程序走一步）
   ≈            ≈
   t₁  ─ ─ ─→  t₂          （目标程序走 0 步、1 步或多步）

即：  s₁ ≈ t₁  ∧  s₁ → s₂   ⟹   ∃ t₂. t₁ →* t₂ ∧ s₂ ≈ t₂
```

| 变体 | 条件 | 用途 |
| --- | --- | --- |
| **同步模拟** | 源一步 ↔ 目标一步 | 简单的一对一变换 |
| **Plus / Star 模拟** | 源一步 ↔ 目标一步以上 / 零步以上 | 内联、指令选择（一条 IR → 多条机器指令） |
| **带度量的 Star 模拟** | 目标走零步时需一个严格递减的度量 | 死代码消除、常量折叠 |
| **后向模拟（backward simulation）** | 方向相反 | 目标可能比源更确定 |
| **互模拟** | 双向 | 证明两个程序完全等价 |
| **细化** | 目标行为 ⊆ 源行为 | 允许目标"更确定"（如把 UB 具体化） |

**关键定理**：若目标语言确定、源程序能安全执行，则**前向模拟 ⟹ 语义保持**（因为前向模拟可"翻转"为后向模拟）。若目标语言本身有不确定性，则需直接证后向模拟或加条件——这是 CompCert 中反复讨论的技术点。

### 8.2 洞察一：正确性证明本身就是一个模拟关系

回到最开始的子集构造正确性证明：

```
定理：L(D) = L(N)
证明的核心引理：
    δ_D*(s₀, w) = ε-closure( δ_N*(q₀, w) )
    即：DFA 读完 w 后所处的"子集状态"，恰好等于 NFA 读完 w 后所有可能所处状态的集合
```

**这就是一个模拟关系**：

```
关系 ≈ ：  S ≈ Q   ⟺   S = Q    （DFA 状态 S 恰好就是 NFA 的可达状态集 Q）

图表：  Q  ──a──→  Q' = ε-clos(move(Q,a))     （NFA 一步）
        ≈                ≈
        S  ──a──→  S' = δ_D(S, a)             （DFA 一步）
        且 S' = Q'  ✔ 同步前向模拟
```

> **因此，在整个编译原理中，"证明正确"这件事从头到尾只用一把锤子。** 从子集构造的 $L(D)=L(N)$，到 LR 分析器的正确性（栈内容 ≈ 右句型 right sentential form 的可行前缀 viable prefix），到 CompCert 的约 20 个 pass，再到 Alive2 的窥孔优化验证，**全都是构造模拟关系**。

### 8.3 钉子表

| 应用 | 关系 $\approx$ 是什么 | 工具 / 项目 |
| --- | --- | --- |
| **子集构造正确性** | DFA 状态 = NFA 可达集 | 教科书 |
| **LR 分析器正确性** | 栈内容 ≈ 右句型的可行前缀 | Knuth 1965 |
| **CompCert 的每个 pass** | 各自定义（内存注入 memory injection、寄存器映射等） | **CompCert**（Coq，端到端验证的 C 编译器） |
| **CakeML** | 类似 | CakeML（HOL4，验证的 ML 编译器） |
| **翻译验证（translation validation）** | 自动推断（不必预先给出） | Necula 2000；事后验证，无需修改编译器 |
| **Alive / Alive2** | 位精确的 SMT 编码（含 UB、poison、undef） | 验证 LLVM 窥孔优化；发现数百个真实 bug |
| **超级优化器的等价检查** | SMT | STOKE、Souper |
| **重写规则的正确性** | 项重写的合流性（confluence） + 语义保持 | egg 的规则验证、Ruler |
| **数据流分析的可靠性** | **Galois 连接 + $\alpha \circ F_c \sqsubseteq F_a \circ \alpha$** | 抽象解释可靠性定理 |
| **类型系统的可靠性** | **进展 + 保持** | 类型系统的标准证明范式 |
| **差分测试（differential testing） / 模糊测试** | 观测行为一致（实用近似） | Csmith、EMI、YARPGen |
| **递归类型相等判定** | **互模拟**（协归纳） | 等价递归类型系统 |

### 8.4 洞察二：抽象解释的可靠性定理是模拟关系的格版本

```
模拟关系：   s ≈ t  ∧  s → s'  ⟹  ∃t'. t →* t' ∧ s' ≈ t'
抽象解释：   α(c) ⊑ a  ∧  c' = F_c(c)  ⟹  α(c') ⊑ F_a(a)
             即：α ∘ F_c  ⊑  F_a ∘ α
```

**两者结构完全相同**：$\approx$ 变成 $\alpha(\cdot) \sqsubseteq \cdot$，"存在一条目标路径"变成"抽象值更大（更保守）"。

> **这解释了为什么"局部可靠 ⟹ 全局可靠"在两个场景都成立**：
>
> - 抽象解释：只要每条指令的传递函数可靠，$\mathrm{lfp}(F_a)$ 自动是可靠近似；
> - 编译器验证：只要每个 pass 都有模拟关系，而模拟关系**可组合**（$\approx_1 \circ \approx_2$ 仍是模拟关系），整个流水线自动正确。
>
> **模拟关系的可组合性，正是 CompCert 能够规模化的根本原因**，也是 nanopass 架构（§22）在正确性上的理论依据：小 pass 更容易证明，而且证明可以拼接。

### 8.5 洞察三：undef / poison / UB 要求"细化"而非"等价"

LLVM 的 `undef` 和 `poison` 让"等价"变成了单向的：

```
优化可以把不确定的行为变得更确定（细化），但不能反过来。

  x + 0                  →  x      ✔ 合法
  freeze(undef)          →  0      ✔ 合法（细化）
  0                      →  freeze(undef)   ✘ 非法（引入了不确定性）
```

**这就是 Alive2 必须用"细化"而非"等价"作为验证条件的原因**，也是历史上大量 LLVM bug 的来源：把细化关系当作等价关系使用，于是在某个方向上用错了。

> **教学价值**：说明"正确性"这把锤子中**关系的方向**必须精确，它与 §4.3 的"合一（无向）vs 包含（有向）"属于同一类问题。**把有向关系误当作无向关系，是编译器 bug 的一大类根源。**

### 8.6 连线

```
模拟关系 → 前端主锤的正确性证明（L(D)=L(N)）
        → §2.6（抽象解释可靠性定理 = 同一结构的格版本）
        → 类型系统的 progress + preservation
        → §22（模拟关系可组合 ⇒ nanopass 可验证）
        → §4.3（有向关系与无向关系的区分）
差分测试 → 模拟关系的工程近似版（不证明，只测试）
```

---

# 机制 III · 表示变换

> **一句话**：最有效的优化往往不是"把算法做快"，而是"**改变问题的提法**"。同一件事换一个表示，一整类分析就消失了，或者难度被隔离进一个可控的子问题。
>
> 这是本文反复出现的最强母题。它的代价也恒定：**新表示之外的程序完全无法处理**，于是每次换表示都需要一条 fallback。

表示变换是贯穿编译器的统一母题、系统设计哲学：

- **前端（语法分析）**：任意上下文无关文法（CFG）分析是 $O(n^3)$ 的（CYK/Earley）；通过改写文法结构为 **LL(k) / LR(k)**，分析复杂度降至 **$O(n)$ 确定性下推自动机**。

- **中端（数据流分析）**：一般数据流方程需要迭代求不动点；通过转换为 **SSA 形式**，定义-使用链（Def-Use Chain）稀疏化，分析复杂度大幅降低。

- **后端（寄存器分配）**：一般干扰图着色是 **NP-complete**；通过保持 **严格 SSA 性质**，干扰图退化为**弦图**，染色本身变为 **$O(V+E)$ 多项式最优**。

> **一句话点睛**：好表示（Representation）的本质，是把问题的“约束条件”直接编码进“数据结构”的几何/拓扑性质里，从而让算法在执行时无需再做昂贵的全局搜索。

## 9. SSA 与支配关系：后端的坐标系

如果不动点是"算法"，SSA 就是"**表示**"。它不解决某个具体问题，而是**改变问题的坐标系**，让不动点变得高效。

### 9.1 SSA 解决了什么

```c
// 非 SSA：变量 x 是一个"存储位置"，多个定义混在一起
x = 1;
x = x + 2;      // 哪个 x？必须靠数据流分析回答
if (c) x = 5;
y = x;          // x 可能来自两处，需要到达定义分析

// SSA：每个变量恰好被定义一次，名字 = 定义点
x1 = 1;
x2 = x1 + 2;
if (c) x3 = 5;
x4 = φ(x2, x3);  // φ 显式表达"控制流汇合"
y1 = x4;         // use-def 关系直接可读，无需分析
```

**核心收益**：把**到达定义分析的结果直接编码进程序表示**。原本需要迭代求解的信息变成了 IR 中的一条边。

### 9.2 稠密 → 稀疏

这是 SSA 最重要的价值：

| | 稠密分析 | 稀疏分析（SSA 上） |
| --- | --- | --- |
| 状态存储 | 每个**程序点** × 每个变量 | 每个 **SSA 名字**一个值 |
| 空间 | $O(\text{程序点} \times \text{变量})$ | $O(\text{SSA 名字数})$ |
| 信息传播 | 沿 **CFG 边**（包括不相关的指令） | 沿 **use-def 边**（只走真正相关的） |
| worklist 内容 | 基本块 | SSA 值 |

```python
# SSA 上的稀疏常量传播（对比 §2.2 的稠密版）
def sparse_ccp(ssa_func):
    val = {v: TOP for v in ssa_func.values}
    worklist = list(ssa_func.values)
    while worklist:
        v = worklist.pop()
        new = evaluate(v, val)             # 只看 v 的操作数
        if new != val[v]:
            val[v] = new
            worklist.extend(v.users)       # ← 只唤醒真正的使用者！
    return val
```

对一个有 $10^4$ 个基本块、$10^5$ 个变量的函数，稠密版要维护 $10^9$ 个格元素，稀疏版只要 $10^5$。**这是 LLVM / GCC 能在大函数上跑几十个 pass 的前提。**

> **注意骨架完全没变**：仍是 worklist + transfer + "变化则入队"。变的只是"位置"的定义——从"程序点"变成"SSA 名字"。**这就是表示变换的本质：不动点算法一字不改，只是它作用的格变小了、边变少了。**

### 9.3 支配关系：SSA 的几何基础

```
定义：d dom n  ⟺  从入口到 n 的每条路径都经过 d
     idom(n)  = n 的直接支配者（支配树的父节点）
     DF(n)    = 支配边界 = { y | n 支配 y 的某个前驱，但 n 不严格支配 y }
```

**SSA 的核心不变式**：每个 use 都被其对应的 def 支配。

这个不变式带来一连串好处：

| 好处      | 说明                                                                 |
| ------- | ------------------------------------------------------------------ |
| φ 函数放哪里 | **放在支配边界（dominance frontier）上**（Cytron et al. 1991）                |
| 变量在哪活跃  | 活跃范围（live range）是支配树上的一个子树片段 ⇒ **干扰图（interference graph）是弦图**（§10） |
| 代码提升到哪  | 提升到"支配所有 use 的最深位置"                                                |
| 支配树遍历   | 许多优化（GVN、值域传播）沿支配树 DFS 一遍就够，无需迭代                                   |

**支配关系本身就是不动点计算**（回到机制 I）：

```
DOM(entry) = {entry}
DOM(n)     = {n} ∪ ( ⋂_{p ∈ pred(n)} DOM(p) )     ← 格 = (2^Block, ⊇), meet = ∩
```

| 算法 | 复杂度 | 实践 |
| --- | --- | --- |
| 朴素迭代 | $O(n^2)$ 位向量 | 简单 |
| **Cooper–Harvey–Kennedy** | 迭代 + RPO 序 | **实践中最快**，LLVM 早期用 |
| **Lengauer–Tarjan** | $O(E\,\alpha(E))$ / $O(E \log E)$ | 理论最优 |
| **Semi-NCA** | 接近 LT 但更简单 | LLVM 现用 |

### 9.4 SSA 家族的扩展

SSA 的思想是"把某类信息显式化"，可以继续推广：

| 变体 | 显式化了什么 | 用途 |
| --- | --- | --- |
| **MemorySSA** | 内存的 def-use（`MemoryDef` / `MemoryUse` / `MemoryPhi`） | 让 load / store 优化也能稀疏化 |
| **Extended SSA (e-SSA)** | 分支条件带来的值域约束（在分支后重命名） | 值域传播、边界检查消除 |
| **Predicated SSA / ψ-SSA** | 谓词执行 | if-conversion 后的优化 |
| **Gated SSA (GSA)** | φ 的**控制条件**（γ / μ / η 函数） | 把控制依赖变成数据依赖 |
| **PDG** | 数据依赖 + 控制依赖 | 切片、并行化 |
| **Sea of Nodes**（HotSpot C2） | 控制流也是节点，只保留必要顺序 | 激进的全局代码移动 |
| **CPS / ANF** | 续延显式化 | 函数式语言后端（SSA 与 CPS 本质等价，§11.2） |

> **共同模式**：**用"改变表示"来消灭"需要分析"**。这与 ANTLR 4"把分析移到运行期"是同一层次的突破——**不是把算法做快，而是改变问题的提法**。

### 9.5 代价：出 SSA（out-of-SSA）

φ 函数不是真实指令，最终必须消除。天真做法是"在每个前驱块末尾插入拷贝"，但会遇到：

| 问题 | 说明 | 解法 |
| --- | --- | --- |
| **lost copy** | 关键边上插拷贝会改变语义 | 分裂关键边 |
| **swap problem** | `a=φ(b), b=φ(a)` 需要并行拷贝语义 | 并行拷贝顺序化（临时寄存器 / xor 交换） |
| 拷贝过多 | 影响性能 | **coalescing**（与寄存器分配合并考虑，§10、§20.2） |

Sreedhar et al.（1999）与 Boissinot et al.（2009）给出了正确且高效的出 SSA 算法。

> **注意这条代价链**：SSA 消灭了到达定义分析，却生出了一个新问题（φ 消除 + coalescing），而且这个新问题是 **NP-hard** 的。这是机制 III 的通用形态——**难度不是消失了，是被搬家了**。§10 会把这个"搬家"讲到底。

### 9.6 连线

```
SSA          → §2（把不动点稀疏化：格从"点×变量"降到"SSA 名字"）
             → §10（干扰图是弦图 ⇒ 多项式最优着色）
             → §11（SSA ≡ CPS，同一表示的两种语法）
             → §7（Braun 惰性 SSA 构造 = 记忆化 + 先假设后验证）
支配关系      → §2（本身是 (2^Block, ⊇) 上的不动点）
出 SSA       → §10、§20（coalescing 是 NP-hard，难度被搬家）
```

---

## 10. 弦图：把 NP-hard 搬进易解类

### 10.1 母题：改变表示，落入易解类

这是本节最深刻的一处，也是与前端最漂亮的一处呼应。

**经典结论（Chaitin 1981）**：任意图都可以是某个程序的干扰图 ⇒ 寄存器分配 = 一般图着色 = **NP-complete**。

**SSA 时代的翻转（Hack 2005；Pereira–Palsberg 2005；Bouchez et al.）**：

> **严格 SSA 形式程序的干扰图是弦图（chordal graph）。**

**为什么**：SSA 中每个值的活跃范围对应**支配树上的一个连通子树**（因为 def 支配所有 use），而**子树的交图恰是弦图**。

弦图的好处是决定性的：

| 性质 | 内容 |
| --- | --- |
| **完美消除序（perfect elimination order, PEO）** | 可由 MCS（最大势搜索）在 $O(V+E)$ 求出 |
| **贪心即最优** | 沿 PEO 逆序贪心着色 ⇒ **最优着色** |
| **色数可计算** | $\chi(G) = \omega(G) = \mathrm{MAXLIVE}$（任一程序点的最大同时活跃值数） |
| **判定容易** | "k 个寄存器够不够" 等价于 "$\mathrm{MAXLIVE} \le k$"，可局部检查 |

于是整个格局被改写：

```
一般程序 → 干扰图任意     → 着色 NP-complete
   ↓ 转成 SSA
SSA 程序 → 干扰图是弦图   → 着色多项式最优
```

### 10.2 精确对应：SSA/弦图 ≡ "活前缀是正则语言"

| | 前端（LR 理论） | 后端（SSA 寄存器分配） |
| --- | --- | --- |
| 表面难题 | 识别 CFL，似乎需要无限栈 | 图着色，NP-complete |
| **关键结构定理** | **栈的合法内容（活前缀 viable prefix）构成正则语言（regular language）** | **SSA 干扰图是弦图** |
| 于是可以 | 用**有限自动机**看栈顶做决策 | 用**多项式贪心**最优着色 |
| 难度被隔离到 | **显式的栈**（parser 自己维护） | **φ 消除 / coalescing**（仍 NP-hard） |
| 残留的现实困难 | 冲突消解、错误恢复、歧义 | 寄存器别名、成对约束、调用约定 |

> **两者是同一个方法论**：**不要试图直接攻克难问题，而是寻找一个使问题落入易解子类的表示，把剩余难度隔离进一个单独的、可控的子问题。**

这两条定理值得当作"编译原理最美结论"记住：

```
活前缀集合是正则语言        ⇒ LR 分析可行（CFL 的难度被隔离进显式栈）
严格 SSA 的干扰图是弦图      ⇒ 寄存器分配最优着色可行（难度被隔离进 coalescing）
```

tips: 这两条确实是编译原理里“用结构性质把 NP 难/不可判定问题降维”的代表作
### 10.3 残留的难度：必须诚实面对

1. **φ 消除 + coalescing 仍是 NP-hard**（Bouchez et al. 2007）——难度只是被搬家了，没有消失；
2. 若 $\mathrm{MAXLIVE} > k$，仍需**溢出**，溢出位置选择 NP-hard；
3. 真实 ISA 有**寄存器别名**（x86 的 `AL/AH/AX/EAX/RAX`）、**成对 / 对齐约束**（ARM 的 `LDRD`）、**调用约定**、**固定寄存器指令**（x86 除法的 `EDX:EAX`）——这些**破坏纯弦图模型**。

所以 LLVM 的 `greedy` 分配器最终仍是启发式：优先级队列 + **活跃区间（live interval）分裂**（live range splitting）+ **逐出**（eviction）+ 有界回溯。

> **理论给出方向，工程处理现实。** 这句话适用于整个后端。

### 10.4 一个可推广的判别法

碰到一个 NP-hard 问题时，问三个问题：

1. **是否存在一个受限表示，使它在数学上落入易解类？**（弦图、树、链、区间图、完美图、子模函数）
2. **把程序转成那个表示的代价是多少？**（SSA 需要 φ，出 SSA 需要 coalescing）
3. **剩下的难度被隔离到哪个子问题？它是可接受的还是不可接受的？**

> 后端的三个"可最优求解的岛"全都是这个判别法的产物：**SSA 干扰图（弦图）、PRE / 溢出放置（最小割）、树上指令选择（树 DP）**。

### 10.5 连线

```
弦图         → §9（活跃范围是支配树上的连通子树）
             → 前端：活前缀是正则语言（同一方法论）
             → §3.4（同样的"只在可证明等价处退化"精神）
残留难度      → §20（溢出、coalescing 的 NP-hard 全家桶）
其他岛屿      → §16（树 DP）、§20.4（最小割）
```

---

## 11. 控制流即数据：CPS 与状态机

### 11.1 骨架

> **任何控制结构都可以被转换为"显式的状态数据 + 一个分派循环"。**

这句话有三种形态：

| 形态 | 把什么变成数据 |
| --- | --- |
| **CPS 转换** | 把"接下来做什么"变成一个函数值，即续延（continuation） |
| **去函数化** | 把"函数值"变成标签加数据（tag + payload），函数调用变成 `switch` |
| **状态机化（state-machine lowering）** | 把"当前执行到哪里"变成一个整数状态变量，控制流变成 `loop { match state { … } }` |

三者是同一条流水线的三个阶段：

```
高阶控制流  ──CPS──>  续延作为一等函数  ──去函数化──>  标签 + 数据 + 分派循环
                                                         ↑
                                                    这就是一台状态机
```

### 11.2 钉子表

| 应用 | 用到的阶段 | 备注 |
| --- | --- | --- |
| **CPS 转换**（SML/NJ、Orbit） | CPS | 尾调用与 `call/cc` 几乎免费获得 |
| **ANF / 一元中间语言** | CPS 的"命名化"部分 | 所有操作数都变为原子 |
| **SSA ≡ CPS**（Appel 1998；Kelsey 1995） | —— | φ ≡ 续延的参数；支配树 ≡ 词法作用域嵌套 |
| **闭包转换（closure conversion）** | 去函数化的前半部分 | 把自由变量打包成环境记录 |
| **去函数化**（Reynolds 1972） | 去函数化 | 高阶 → 一阶；也是偏求值的常见搭档 |
| **异常** | CPS（双续延：正常 + 异常） | 也可降级为表驱动的栈展开（`.gcc_except_table` 就是又一张判定表，§12） |
| **生成器 / 迭代器**（Python `yield`、C# `yield return`） | 状态机化 | 每个 `yield` 点对应一个状态 |
| **async/await**（C#、Rust、Kotlin、JS） | 状态机化 | 每个 `await` 点对应一个状态 |
| **C++20 协程** | 状态机化 | `coroutine_handle` + `resume` |
| **Kotlin 挂起函数** | CPS + 状态机化 | 额外的 `Continuation` 参数 + 状态字段 |
| **蹦床**（trampolining） | 去函数化 + 分派循环 | 在没有 TCO 的平台上实现深递归 |
| **线索代码 / 计算 goto** | 分派循环 | 把 `switch` 换成间接跳转，改善分支预测 |
| **效应处理器**（OCaml 5、Eff） | 分段 CPS | 一等续延的受限形式 |

### 11.3 深层洞察：async/await 降级就是手写的 NFA → DFA

**这是全文最强的连线之一。** 考虑下面这个 Rust 异步函数：

```rust
async fn f(x: u32) -> u32 {
    let a = g(x).await;          // 挂起点 1
    let b = h(a).await;          // 挂起点 2
    a + b
}
```

编译器生成的代码（简化后）大致如下：

```rust
enum FState {
    Start { x: u32 },                     // 状态 0
    AwaitG { fut: GFut },                 // 状态 1：等待 g
    AwaitH { a: u32, fut: HFut },         // 状态 2：等待 h，需额外保存 a ★
    Done,
}

impl Future for F {
    fn poll(&mut self, cx: &mut Context) -> Poll<u32> {
        loop {                                     // ← 分派循环
            match &mut self.state {                // ← 状态转移表
                Start { x } => {
                    let fut = g(*x);
                    self.state = AwaitG { fut };   // δ(0, ·) = 1
                }
                AwaitG { fut } => match fut.poll(cx) {
                    Poll::Pending  => return Poll::Pending,   // 让出：状态被保存
                    Poll::Ready(a) => {
                        let fut = h(a);
                        self.state = AwaitH { a, fut };       // δ(1, ready) = 2
                    }
                },
                AwaitH { a, fut } => match fut.poll(cx) {
                    Poll::Pending  => return Poll::Pending,
                    Poll::Ready(b) => { let r = *a + b;
                                        self.state = Done;
                                        return Poll::Ready(r); }  // 接受态
                },
                Done => panic!("polled after completion"),
            }
        }
    }
}
```

**逐项对照**：

| NFA → DFA / DFA 词法分析（lexical analysis）器 | async/await 降级 |
| --- | --- |
| DFA 状态 | `enum FState` 的一个变体 |
| 转移表 $\delta[\text{state}][\text{char}]$ | `match state { … }` 分派 |
| 主循环 `while (c = next()) { state = δ[state][c]; }` | `loop { match &mut self.state { … } }` |
| 输入符号 | 一次 `poll` 调用（外部事件） |
| 接受态 | `Poll::Ready` |
| **DFA 状态携带的附加信息**（token 标签、优先级） | **状态变体携带的活跃变量**（`a` 必须存进 `AwaitH`） |
| 状态可保存为一个整数（增量词法分析可跨行续扫） | 状态机可保存在堆上（协程可跨线程恢复） |

> **关键问题**："状态变体里要存哪些变量？"答案是**在该挂起点（suspension point）处活跃的变量集合**。也就是说：
>
> ```
> async/await 降级 = 状态机化（机制 III）
>                  + 每个挂起点的活跃变量分析（机制 I：数据流分析）
>                  + 状态布局 / 联合体优化（按状态求最大同时活跃集，类似 MAXLIVE，§10）
> ```
>
> **三把锤子在同一个语言特性上组合。** 这也解释了两个现象：一是 Rust 的 `Future` 大小等于各挂起点活跃集的"并集式布局"（各变体共用存储，类似 union）；二是"在跨越 `.await` 的位置持有大对象"会让 Future 变大。后者其实就是**寄存器分配中的溢出问题在协程状态布局上的重演**。

> **洞察二：去函数化就是把高阶控制流"确定化（determinization）"。**
>
> ```
> 高阶函数值 = "接下来可能做的事"，是一个不确定的集合
> 去函数化   = 枚举程序中所有可能的续延形态，编号，用 switch 分派
>            = 把"不确定的间接跳转"变成"有限、可枚举的多路分支"
> ```
>
> **这与子集构造做的是同一件事**：都把"运行时的不确定选择"换成"编译期枚举 + 表驱动分派"。代价也相同，即**控制流爆炸**：去函数化后的 `switch` 可能非常大，而且失去模块性，因为需要**全程序**信息才能枚举所有续延，就像子集构造需要完整的 NFA 才能确定化。
>
> 反方向的选择同样存在：**保留间接调用（不去函数化）对应直接模拟 NFA**；用 **PIC** 在运行期按需特化，则对应 **lazy DFA**（§18）。

### 11.4 连线

```
CPS ≡ SSA              → §9（同一表示的两种语法）
状态机化 ≡ NFA → DFA    → 前端主锤
去函数化 ≡ 确定化        → 前端主锤；其反面（PIC）≡ lazy DFA
挂起点活跃变量           → §2（数据流分析）
状态布局                → §10、§20（与寄存器分配同构的问题）
异常表 / unwind 表       → §12（判定表）
```

---

## 12. 判定树与分派

### 12.1 骨架

**问题**：给定一个"值"和一组"候选"，尽快确定命中哪一个候选。

**通用解法**：构造一棵**判定树**，或者它的表格化形式。每个内部节点测试一个"位置"，边按测试结果分叉。

**通用权衡**（本节的核心）：

```
        判定树 / 完全展开的表            回溯自动机 / 部分表
        ─────────────────────            ──────────────────
时间     每个位置最多测一次，O(depth)      可能重复测试，最坏 O(候选数 × depth)
空间     可能指数爆炸                      与候选总大小成线性
对应     DFA                              NFA 模拟
实例     Maranget 判定树 / flex -Cf       Le Fessant–Maranget 回溯自动机 / flex 默认压缩表
```

### 12.2 深层洞察：模式匹配编译 ≡ 子集构造

**这是本文第二强的连线。** ML / Haskell / Rust 的模式匹配编译算法（Maranget 2008）如下：

```
输入：子句矩阵 P（每行是一个子句的模式向量），
      以及每一列对应的"位置"（即被匹配值中的访问路径）

① 若 P 没有行            ⇒ 匹配失败（编译期发出"非穷尽"警告）
② 若第一行全是通配符      ⇒ 成功，选择该子句                ← 第一匹配语义
③ 否则：选择一列 i（启发式）
     对列 i 中出现的每个构造子 c：
         构造特化矩阵 S(c, P)：保留列 i 能匹配 c 的行，并把 c 的子模式展开为新列
         递归
     构造默认矩阵 D(P)：保留列 i 为通配符的行，删除列 i
         递归（处理未列出的构造子）
```

**与子集构造逐项对照**：

| 子集构造 / 词法分析器 | 模式匹配编译 |
| --- | --- |
| DFA 状态 = **仍然可行的 NFA 状态集合** | 判定树节点 = **仍然可行的子句集合**（矩阵的行集） |
| `move(S, a)`：所有候选沿符号 `a` 推进一步 | **`S(c, P)`：所有候选沿构造子 `c` 特化一步** |
| ε-closure：展开可省略的中间步骤 | 子模式展开为新列 |
| "其他字符"的转移 | **默认矩阵 `D(P)`** |
| 接受态（子集包含某条规则的接受态） | 第一行全为通配符（该子句命中） |
| **规则优先：取子集中序号最小者** | **第一匹配语义：取矩阵中最上面的行** ✔ 完全一致 |
| DFA 状态去重（hash-consing） | 判定树节点共享（DAG 化）⇒ 代码体积可控 |
| **完全展开的表 vs 压缩表 + 失败链（failure chain）** | **判定树 vs 回溯自动机（backtracking automaton）** |
| 状态爆炸 $2^n$ | **判定树体积爆炸**（同一列被多次测试） |
| —— | **列选择顺序影响树的大小，最优选择是 NP 难的** |

> **两个补充知识点**：
>
> 1. **"最优列选择是 NP 难的"与"BDD 最优变量顺序是 NP 难的"是同一个问题。** Maranget 给出一组启发式（needed prefix、small default、arity 等），与 BDD 的 sifting 启发式思路一致。
> 2. **穷尽性检查与冗余检查是同一个算法的副产品**：矩阵 `P` 为空但仍有构造子未覆盖 ⇒ 非穷尽；某一行永远不会被选中 ⇒ 冗余（不可达模式）。
>    这与词法分析器中"某条规则永远匹配不到"的诊断（flex 的 `rule cannot be matched` 警告）是同一种诊断，含义都是：**该候选在所有判定路径上都被更早的候选遮蔽了。**

### 12.3 钉子表

| 应用 | 测试什么 | 表格化形式 | 权衡 |
| --- | --- | --- | --- |
| **模式匹配编译** | 构造子标签 | 判定树 / 回溯自动机 | 代码体积 vs 重复测试 |
| **`switch` 降级** | 整数值 | 跳转表 / 二分树 / 位测试 / 完美哈希 | LLVM 按密度自动选择 |
| **词法分析** | 字符 | DFA 表 | flex `-Cf` vs 压缩表 |
| **指令选择匹配** | 树形状 | BURG 表 / LLVM `MatcherTable` 字节码 | §16.1 |
| **虚方法分派（virtual dispatch）** | 对象的类 | vtable（单继承 $O(1)$） | 多继承 / 接口需要 itable 或搜索 |
| **接口分派** | 类 × 接口 | itable / 二维稀疏表 / 哈希 | Go 的 itab 缓存、JVM `invokeinterface` |
| **PIC（多态内联缓存，polymorphic inline cache）** | 类 | **运行期逐步增长的小判定树** | **它是 lazy DFA 的对应物** |
| **类型测试 / `instanceof`** | 类层次 | 区间编码、位集 | 层次编码使判定为 $O(1)$ |
| **异常表栈展开** | PC 范围 | `.gcc_except_table` / `.eh_frame` | 零成本 EH：正常路径无开销 |
| **安全点（safepoint） / GC 栈图（stack map）** | PC | 每个安全点的活跃指针位图 | 表大小 vs 精度 |
| **调试信息行号映射** | PC | DWARF 行号程序（**它本身就是一个字节码解释器**） | 极致压缩 |
| **CPU 分支预测器** | 分支历史 | —— | 同一权衡的硬件版本 |

**`switch` 降级的具体决策**（LLVM `SwitchLoweringUtils`）是"表 vs 树"权衡的教科书实例：

```
case 值集合的密度 = case 数 / (max - min + 1)

密度高（约 ≥ 40%）且 case 数 ≥ 4  ⇒ 跳转表：O(1)，但有间接跳转（预测差）
所有 case 值能放进一个机器字       ⇒ 位测试：O(1)，无间接跳转 ★
case 数少 / 分布稀疏              ⇒ 二分搜索树：O(log n)，分支可预测
case 集中包含大段连续区间          ⇒ 区间比较
某个 case 极热（有 profile 数据）  ⇒ 提到最前面做一次单独比较（PGO）
```

> **注意最后一条**：这是偏求值 / JIT 母题在 `switch` 上的微型版本，即**用运行时频率信息把最可能命中的候选提前**。而 PIC 是它的完全动态版本。

### 12.4 连线

```
模式匹配编译 ≡ 子集构造         → 前端主锤（第一匹配语义 ≡ 规则优先）
穷尽性 / 冗余检查 ≡ flex 的规则遮蔽警告
判定树 vs 回溯自动机 ≡ DFA vs NFA 模拟 ≡ 完全表 vs 失败链
列选择 NP 难 ≡ BDD 变量顺序 NP 难
PIC ≡ lazy DFA                  → §18（在线特化）
异常表 / GC 栈图 / DWARF        → 都是"用表换取正常路径零开销"
switch 的 PGO 重排               → §21
判定树节点共享                   → §7（hash-consing）
```

---

## 13. 多面体模型：循环变换的统一代数

前面的锤子处理"指令级"和"数据流级"。但**循环嵌套变换**（交换、倾斜、分块、融合、分布、并行化）自成一个世界，且拥有**自己的统一代数**。

### 13.1 表示：三个仿射对象

```c
for (i = 0; i < N; i++)
  for (j = 0; j < N; j++)
    A[i][j] = A[i][j-1] + B[i+j];
```

| 对象 | 形式 | 本例 |
| --- | --- | --- |
| **迭代域（iteration domain）** | 整数点集 = 仿射不等式定义的多面体 | $D = \{(i,j) \in \mathbb{Z}^2 : 0 \le i < N,\ 0 \le j < N\}$ |
| **访存函数（access function）** | 迭代向量 → 数组下标的仿射映射 | $f_A(i,j) = (i,j)$、$f_A'(i,j) = (i,j-1)$、$f_B(i,j) = (i+j)$ |
| **调度** | 迭代向量 → 逻辑时间的仿射映射 | 原始 $\theta(i,j) = (i,j)$（字典序执行） |

**核心洞见**：**所有经典循环变换 = 给调度左乘一个矩阵。**

| 变换 | 调度矩阵 | 效果 |
| --- | --- | --- |
| 恒等 | $\begin{pmatrix}1&0\\0&1\end{pmatrix}$ | $(i,j)$ |
| **交换** | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | $(j,i)$ |
| **倾斜**（skewing） | $\begin{pmatrix}1&0\\1&1\end{pmatrix}$ | $(i, i+j)$ — 使 wavefront 并行 |
| **反转** | $\begin{pmatrix}-1&0\\0&1\end{pmatrix}$ | $(-i, j)$ |
| **分块**（tiling） | 引入额外维度 $(i/T, j/T, i \bmod T, j \bmod T)$ | 提升局部性 |
| **融合 / 分布** | 调整语句间调度维度（$\theta_{S_1}$ 与 $\theta_{S_2}$ 的公共前缀） | 合并 / 拆分循环 |

> **这与前端的哪个成就同构？**
>
> **Terence Parr 的 "Lexing = Parsing = Tree Parsing"**——把三件事统一到同一套 LL(k) 机制下。
>
> 多面体模型（polyhedral model）做的是同一件事：把**十几种各自有独立实现、独立合法性条件的 ad-hoc 循环变换，统一为"仿射调度矩阵的选择"这一个问题**。
>
> 收益完全相同：**一次证明合法性条件，所有变换共享；一次实现代码生成，所有变换共享。**

### 13.2 依赖分析：归约到整数线性规划

两次访存 $f_1(\vec{x})$、$f_2(\vec{y})$ 存在依赖 ⟺ 下列系统有整数解：

```
x⃗ ∈ D₁ ,  y⃗ ∈ D₂                    (都在迭代域内)
f₁(x⃗) = f₂(y⃗)                         (访问同一内存位置)
θ(x⃗) ≺ θ(y⃗)                          (存在执行顺序，字典序在前)
```

这是一个**参数化整数线性规划**（PIP）。

| 方法 | 精度 | 复杂度 |
| --- | --- | --- |
| GCD 测试 | 弱（只判无解） | $O(1)$ |
| Banerjee 不等式 | 中 | 多项式 |
| Omega 测试（Pugh） | 精确（Presburger） | 指数最坏，实践可用 |
| **Feautrier 的精确依赖**（PIP） | 精确 + 给出**依赖多面体（dependence polyhedron）** | 指数最坏 |
| isl（Verdoolaege） | 精确，工业级 | —— |

**合法性判据**：调度 $\theta$ 合法 ⟺ **所有依赖都被保持**，即对每条依赖 $(\vec{x} \to \vec{y})$ 有 $\theta(\vec{x}) \prec \theta(\vec{y})$。

由 **Farkas 引理**，这个"对所有依赖点成立"的约束可以转化为**调度系数上的线性约束**——于是"寻找合法调度"变成一个 ILP。

### 13.3 自动调度：Feautrier 与 Pluto

| 方法 | 目标函数 | 特点 |
| --- | --- | --- |
| **Feautrier**（1992） | 最小化调度延迟（最大并行度） | 理论优美；但**不考虑局部性**，常产生 cache 不友好的代码 |
| **Pluto**（Bondhugula 2008） | **最小化依赖距离** + 可分块性 | **同时优化局部性与并行性**；工业化的关键突破 |
| **Pluto+ / PolyMage / Tiramisu** | 加入更多目标（向量化、多层 tiling） | —— |

**代码生成**（从多面体回到循环）：**CLooG**（Bastoul）/ isl AST generator——扫描多面体，生成带守卫的循环嵌套。

**工业落地**：LLVM **Polly**、GCC **Graphite**、**PPCG**（CUDA 生成）、**PolyMage**、**Tiramisu**、MLIR 的 `affine` dialect。

### 13.4 局限：为什么多面体模型没有一统天下

| 局限 | 说明 |
| --- | --- |
| **仿射性要求** | 下标 `A[B[i]]`（间接寻址）、`while` 循环、数据相关控制流 ⇒ 模型不适用 |
| **ILP 指数复杂度** | 大规模循环嵌套编译时间爆炸 |
| **代价模型仍是启发式** | "最小化依赖距离"只是**代理目标（proxy objective）**，不是真实性能 |
| **tile 尺寸选择** | 仿射框架**不能**决定 tile 大小（那不是仿射问题）⇒ 交给搜索（§21） |
| **控制流开销** | 生成的守卫条件可能很复杂，抵消收益 |

> **这是"改变表示"策略的固有代价**：新表示让一大类问题变得优雅可解，但**表示之外的程序完全无法处理**。
>
> 前端的对应物：**LL(∗) 的前看 DFA 让"无界公共前缀"变得优雅可解，但前看语言非正则的文法完全无法处理**。两者都需要一个 fallback（多面体 → 传统循环优化；LL(∗) → 回溯 / ALL(∗)）。

### 13.5 连线

```
多面体      → §2（依赖分析本身是不动点 / 数据流）
           → §20（归约到 ILP 是"归约到图问题"的一种）
           → §21（tile 尺寸无法仿射决定 ⇒ 只能搜索）
           → 前端：Lexing = Parsing = Tree Parsing（同一类"统一 ad-hoc 机制"的成就）
           → §14（MLIR affine dialect 是多面体在多层表示中的位置）
```

---

## 14. 多层表示：拒绝过早降级

### 14.1 骨架

> **不要直接在最低层解决问题。为每一类问题保留一个它需要的表示层次。**

```
高级语言特性  ──降级──>  中级构造  ──降级──>  低级构造  ──降级──>  机器指令
     ↑                                                              ↑
表达力强、便于人书写                                    表达力弱、便于机器执行
信息多                                                            信息少
```

每次降级都在**丢弃信息**，而丢弃的信息**事后几乎不可能无损恢复**。

### 14.2 钉子表：语言特性的降级谱系

| 高级特性 | 降级到 | 丢失了什么 |
| --- | --- | --- |
| **`for` / `while` / `foreach`** | 条件跳转 + 标签（CFG） | 循环结构（需要 `llvm.loop` 元数据，或重新识别自然循环） |
| **`switch`** | 判定树 / 跳转表（§12） | case 集合的整体结构 |
| **模式匹配** | 判定树（§12） | 穷尽性信息 |
| **异常** | CPS 双续延 / 表驱动栈展开（§11、§12） | 异常边（需用 `invoke` / `landingpad` 保留） |
| **async/await、生成器** | 状态机（§11） | "这是一个协程"（调试器难以还原逻辑调用栈） |
| **闭包 / lambda** | 结构体 + 函数指针（§11） | 词法作用域关系 |
| **高阶函数** | 去函数化 + `switch`（§11），或保留间接调用 | —— |
| **对象 / 方法** | 记录 + 函数 + vtable（§12） | 类层次（需保留以做 CHA） |
| **泛型 / 类型类** | **单态化**（§15）**或**字典传递（dictionary passing） | 单态化：代码膨胀；字典：运行时开销 |
| **trait 对象 / 接口** | vtable / itable（§12） | 具体类型（需 PIC 或投机优化恢复） |
| **多重继承** | 多个 vptr + this 指针调整（thunk） | —— |
| **`defer` / RAII / 析构** | 显式清理代码 + 异常路径 | 作用域结构 |
| **`unsafe` / UB** | 语义上的"细化关系"（§8.5） | 是 bug 的一大来源 |
| **GC** | 写屏障 + 安全点 + 栈图（§12） | —— |
| **原子操作 / 内存序** | 屏障指令 + 优化限制 | 优化必须尊重的 fence |
| **`inline asm`** | 优化屏障（黑盒） | 编译器基本放弃优化 |
| **向量化 / SIMD 内建函数** | 目标指令 | 可移植性 |
| **多面体循环变换** | 带守卫的循环嵌套（CLooG 代码生成） | 仿射结构（之后无法再做多面体变换） |

### 14.3 深层洞察一：归约的代价永远是信息丢失，而现代编译器的主要演进方向是"推迟丢失"

```
1970s–2000s： 尽早降到一个通用的低层 IR（如 LLVM IR），所有优化都在那里做
              优点：一个后端服务所有语言
              缺点：语言特有的高层信息被过早丢弃

2010s 至今：  保留高层 IR，在高层做语言特有的优化，然后逐层降级
              Rust:   HIR → THIR → MIR → LLVM IR
                      （借用检查、Drop 精化必须在 MIR 上做，LLVM IR 上信息已丢失）
              Swift:  AST → SIL → LLVM IR
                      （ARC 优化、独占性检查在 SIL 上做）
              MLIR:   任意多个 dialect，渐进降级
                      （linalg → affine → scf → vector → llvm）
              Java:   保留字节码 + 运行期类型 profile
```

**MLIR 是这条洞察的制度化**：它不预设一个"正确的抽象层次"，而是提供**基础设施，让你自由定义任意多层**，并把"在哪一层做什么优化"变成一个显式的设计决策。

前端也有对应的演进：

```
前端：AST 丢弃 trivia ⇒ 无法格式化 / 重构
      ⇒ 现代方案：无损 CST → AST（两层）
后端：过早降级 ⇒ 丢失高层信息
      ⇒ 现代方案：多层 dialect 渐进降级
```

> **这是同一条演进路线：从"一个正确的表示"走向"多层表示 + 显式的降级点"。**

### 14.4 深层洞察二：一条通用的诊断法

> **如果你发现自己在"用一个分析把之前某个变换丢掉的信息猜回来"，说明归约做得太早了。**

经典实例：

- 从 CFG 重新识别自然循环（因为 `for` 结构被过早降级）→ 解法：`llvm.loop` 元数据、在 MIR 中保留循环；
- 从指令序列识别 `memcpy` 模式（因为循环被过早展开）→ 解法：惯用法识别，或者不要过早展开；
- 从 LLVM IR 反推借用关系（**不可能做到**）→ 解法：在 MIR 上做借用检查；
- 从 AST 反推原始格式（**不可能做到**）→ 解法：无损 CST。

> **这是"何时承诺"母题的第三种表现形式**：不仅是"何时做决定"，还包括"**何时丢弃信息**"。

### 14.5 连线

```
多层表示    → §19（归约的元锤子：层数就是归约的深度）
             → §22（nanopass / MLIR 是同一思想的两个尺度）
             → §8（模拟关系可组合 ⇒ 分层可验证）
             → §17（无损 CST + 查询式架构 = IDE 时代的前端形态）
           → 反面：§26（归约太早的症状）
```

---

# 机制 IV · 特化与摊销

> **一句话**：编译器的一半收益来自"**把已知的东西烧进程序，把未知的东西推迟、缓存或按需计算**"。这条路上永恒的三个难题是：**终止性**、**缓存管理**、**猜错时的退路**。

## 15. 偏求值与 Futamura 投影

### 15.1 骨架

**偏求值器**（传统上记作 `mix`）的定义：

```
mix(p, s) = p_s        使得   ∀d.  p_s(d) = p(s, d)
                              ↑ 把已知的输入 s "烧进"程序里
```

其中 $p_s$ 称为**残余程序（residual program）**，$s$ 是静态输入，$d$ 是动态输入。

**Futamura 三投影**（1971）：

```
第一投影：  mix(interp, prog)  =  target        —— 编译！
           对解释器做偏求值 = 编译该程序

第二投影：  mix(mix, interp)   =  compiler      —— 编译器生成器！
           对 mix 自身做偏求值 = 从解释器自动得到编译器

第三投影：  mix(mix, mix)      =  cogen         —— 编译器生成器的生成器
```

> **这是编译原理中最深刻的定理之一**：它说明**编译器不是一个独立的东西，而是"解释器 + 偏求值"的自动产物**。GraalVM / Truffle 就是这条定理的工业实现：用户只写 AST 解释器，Graal 通过偏求值得到编译后的机器码。

### 15.2 钉子表：这些"不同的优化"是同一个操作

| 优化 | 被"烧进"程序的已知输入 |
| --- | --- |
| **常量折叠** | 操作数的值 |
| **常量传播** | 变量在此处的值 |
| **内联** | 调用点的实参，尤其是常量实参和函数实参 |
| **循环展开（loop unrolling）** | 循环计数器的具体值 |
| **循环剥离** | 前几次迭代的索引 |
| **单态化**（Rust / C++ 模板） | **类型参数** |
| **字典传递的特化** | 类型类实例 |
| **宏展开 / `constexpr` / `comptime`** | 编译期已知的一切（Zig 的 `comptime` 是显式的偏求值） |
| **模板实例化** | 模板实参 |
| **去虚化（devirtualization） + 内联** | 接收者的具体类型 |
| **JIT 值特化** | 运行时观测到的实参值 |
| **追踪 JIT** | 一整条已观测的执行路径（把分支结果烧进去，并加守卫） |
| **Truffle / Graal** | AST 解释器 + 用户程序 ⇒ 编译后代码（字面意义上的第一投影） |
| **Halide / TVM 的调度应用** | 调度参数（tile 大小、展开因子） |
| **`printf` 格式串特化** | 格式字符串 |
| **正则表达式编译** | **正则式本身**（对 `match(regex, text)` 关于 `regex` 做偏求值 = 生成 DFA） |
| **数据库查询编译** | SQL 语句 |
| **simdjson / 结构索引** | 输入的结构特征 |

> **注意"正则表达式编译"这一行**：正则匹配本身就是一个解释器 `interp(regex, text)`。对 `regex` 做偏求值，就得到一个专用的匹配程序，而这**正是 NFA→DFA + 代码生成**。
>
> 换句话说，**前端的万能锤是偏求值这把锤子的一个实例。** 词法分析器生成器相当于对"正则解释器"做第二投影；语法分析器生成器相当于对"通用 CFG 解析器（Earley / GLL）"做第二投影。这解释了为什么"生成器"（flex、bison、ANTLR、BURG）这种形态在编译器领域如此普遍。

### 15.3 深层洞察一：BTA 是数据流分析，泛化是加宽

> **绑定时间分析（BTA）就是一种数据流分析。**
>
> 偏求值的第一步是判断每个表达式是 **static**（编译期可计算）还是 **dynamic**（必须留到运行时）。这是在一个两点格上的正向单调不动点计算，是主锤的直接实例：
>
> ```
> BTA 的格：  {static, dynamic}，static ⊑ dynamic
> 传递函数：  一个操作是 static ⟺ 它的所有操作数都是 static
> 汇合：      join = 取 dynamic（只要有一个 dynamic，整体就是 dynamic）
> ```
>
> 它与常量传播的格 $\top \sqsupseteq \text{const} \sqsupseteq \bot$ 结构相同。事实上，**BTA 是常量传播的"是否已知"投影**：丢掉具体值，只保留"知不知道"。这又是一次投影近似。

> **洞察二：偏求值的核心难题是终止性，其解法与加宽完全同构。**
>
> ```
> 偏求值的爆炸： 展开递归函数时，若参数始终是 static，可能无限展开
> 数据流的爆炸： 区间格高度无限，Kleene 迭代不收敛
> ```
>
> | 偏求值 | 数据流分析 | 共同动作 |
> | --- | --- | --- |
> | **泛化**：把某个 static 参数**主动降级为 dynamic** | **加宽 $\nabla$**：把区间**主动扩到 $\pm\infty$** | 主动丢弃精度以保证终止 |
> | 展开预算 / 内联深度阈值 | `k`-limiting / `k`-CFA 截断 | 有界化 |
> | Truffle 的 `@ExplodeLoop` 与 `@TruffleBoundary` | 手动指定加宽点 | 人工标注在哪里停止 |
>
> §2.5 提到的 **LL(∗) 用 DFA 自环来抽象 `b*`**，也是同一个动作。**这是"有界化 / 加速收敛"母题的第四次出现。**

> **洞察三：JIT 就是以运行时值为 static 输入的在线偏求值，再加上守卫。**
>
> ```
> 静态偏求值： static 输入必须在编译期已知 ⇒ 能特化的东西很少
> JIT：       把"运行期观测到的值 / 类型"当作 static ⇒ 能特化的东西极多
>             代价：观测可能失效 ⇒ 必须加守卫 + 去优化
> ```
>
> **ANTLR 4 的 ALL(∗) 就是这件事在解析器上的实现**：它把"眼前这串 token 和当前具体的调用栈"当作 static 输入，在线特化出一个前看 DFA 并缓存起来。
>
> 因此，"JIT ≡ ALL(∗)"更准确的表述是：**两者都是"以运行时信息为 static 输入的在线偏求值 + 记忆化 + 可检测失败的退路"。**

### 15.4 连线

```
BTA                    → §2（数据流分析）
泛化 / 展开预算          → §2.5 加宽 / k-limiting（有界化母题）
第二投影                → 解释了"生成器"（flex / bison / ANTLR / BURG）这种形态
对 regex 偏求值          → 前端主锤（NFA→DFA + 代码生成）
JIT = 在线偏求值         → §18 + ALL(∗)
记忆化（避免重复特化）    → §7、§17
单态化                  → §14（泛型的降级路径之一）
```

---

## 16. 最优子结构上的动态规划

当问题具有**最优子结构（optimal substructure）**时，DP 给出**多项式时间的最优解**。这是后端唯一能"真正最优"的一类问题，因此格外珍贵。

### 16.1 指令选择：树上的最优覆盖

**问题**：用目标机的指令模式（树模式）覆盖 IR 表达式树，代价最小。

```
;; 指令模式（树文法），带代价
reg  → PLUS(reg, reg)              ; ADD    cost 1
reg  → PLUS(reg, CONST)            ; ADDI   cost 1
reg  → LOAD(reg)                   ; LDR    cost 3
reg  → LOAD(PLUS(reg, CONST))      ; LDR#   cost 3   ← 一条指令干两件事
reg  → CONST                       ; MOV    cost 1
```

**Aho–Johnson DP**（1976）：树上一遍自底向上

```python
def label(node):                                   # 自底向上
    for child in node.children: label(child)
    node.cost = {}                                 # 非终结符 → (代价, 规则)
    for rule in rules_matching(node):
        c = rule.cost + sum(child.cost[nt]
                            for child, nt in zip(node.children, rule.rhs_nts))
        nt = rule.lhs
        if nt not in node.cost or c < node.cost[nt][0]:
            node.cost[nt] = (c, rule)              # 保留最优
```

**定理**：树上的最小代价覆盖，DP 给出**最优解**，时间 $O(\text{树大小} \times \text{规则数})$。

**两种实现路线**——这里又回到了前端的锤子：

| 路线 | 做法 | 是否确定化 | 代表工具 |
| --- | --- | --- | --- |
| **预计算树自动机（tree automaton）** | 把"哪些子模式能匹配到这里"的**集合**离线编号，生成多维转移表 $\delta_{op}(s_1,\dots,s_k) \to s$ | ✔ **树 NFA → 树 DFA**（Hoffmann–O'Donnell 子集构造的树版本） | **BURG**、Twig（部分） |
| **运行时 DP** | 不预计算，每次匹配时自底向上现算 `cost[nt]` | ✘ 直接"模拟树 NFA" | **iburg / lburg**、LLVM ISel 的 MatcherTable 解释 |

```
树上的模式匹配 = 树自动机识别
    状态       = 子模式位置的集合（match set）
    确定化     = 子集构造（多维！表大小 O(|Q|^arity)）
    ⇒ BURG 付预计算代价换取匹配时 O(1)
    ⇒ iburg 拒绝确定化，用 DP 换取"代码量小一个数量级"
```

> **iburg 论文的论证值得完整记住**，因为它是"**主动不确定化**"最清晰的工程论据：
>
> 树自动机的转移表是**多维的**（$\lvert Q \rvert^{\mathrm{arity}}$），预计算的空间与实现复杂度都过高；iburg 只比 burg 慢一个常数因子，但代码量小一个数量级、易调试、易维护、支持**动态代价**（代价可依赖上下文，而预计算表要求代价静态已知）。
>
> 这与 **GLR / GLL 选择"直接模拟 PDA 而不确定化"**、**Thompson NFA 模拟优于建 DFA（一次性匹配场景）** 是同一个判断：**当确定化的预计算成本摊销不回来，或状态空间维度过高时，不确定化是更优工程选择。**

### 16.2 DP 在后端的其他战场

| 问题 | DP 形态 | 最优性 | 备注 |
| --- | --- | --- | --- |
| **指令选择（树上）** | 自底向上 `cost[节点][非终结符]` | ✔ **最优** | Aho–Johnson；BURG / iburg |
| **Sethi–Ullman 编号** | 自底向上算"求值该子树所需最少寄存器" | ✔ **最优**（无 CSE 的表达式树、齐次寄存器） | 决定先算左还是先算右 |
| **Ershov 数** | 同上的推广 | ✔ | 与 Sethi–Ullman 等价 |
| **树上的调度（单位延迟）** | Hu 算法 / 层次标号 | ✔ **最优** | 一般 DAG 上则 NP-hard |
| **两处理器上的 DAG 调度** | Coffman–Graham | ✔ **最优** | 三处理器起就 NP-hard |
| **e-graph 提取** | 自底向上 `cost[e-class]` | ✔ 最优**当代价可加** | 有共享时需 ILP |
| **循环 tiling 尺寸选择** | 在有限候选集上 DP / 穷举 | 受限最优 | 一般情况转入搜索（§21） |
| **超级块 / trace 形成** | 路径上的 DP | 依赖 profile | 需要频率信息 |
| **最优溢出放置（受限）** | 树 / 链上 DP 或最小割 | ✔（受限模型） | 一般图上 NP-hard |
| **表达式重结合** | 类似 Huffman / 最优括号化 | 受限最优 | 缩短关键路径（critical path） |

**共同前提**：**最优子结构 + 无重叠依赖**。一旦子问题之间开始"共享资源"或"互相影响"，DP 就失效。

### 16.3 DP 的边界：从树到 DAG，最优性崩塌

```c
t = a + b;
x = t * 2;
y = t * 3;      // t 被复用 ⇒ 表达式是 DAG，不是树
```

**为什么 DP 在 DAG 上失效**：

```
树：  子树的最优解互不影响 ⇒ 可独立求解后拼接      ✔ 最优子结构
DAG： 一个节点被多处使用 ⇒ 它该"生成到寄存器一次复用"
      还是"在每个使用点重算"？
      这个决定影响所有使用者，且使用者之间互相耦合  ✘ 最优子结构被破坏
```

**定理**：DAG 上的最小代价指令选择是 **NP-complete**（Proebsting 1998；Koes–Goldstein 2008 给出更细刻画）。

**工程应对**（又是熟悉的几种手段）：

| 手段 | 做法 | 代表 |
| --- | --- | --- |
| **切成树**（近似） | 在多用途节点处切断 DAG，各棵树独立做 DP | 传统 LLVM SelectionDAG |
| **贪心 + 局部回溯** | 沿 DAG 拓扑序贪心，允许有限回溯 | GCC 的 `recog` |
| **归约到已有求解器** | 建模为 **PBQP** 或 ILP | Eckstein et al.；LLVM 的 PBQP 分配器 |
| **近似最优 + 启发式** | NOLTIS：先树 DP，再迭代改进跨树决策 | Koes–Goldstein 2008 |
| **换表示** | GlobalISel 用 `MachineIR` + 逐步 legalize / combine，放弃"一次性最优覆盖" | LLVM GlobalISel |

> **这是后端的典型剧本，值得反复对照**：
>
> ```
> 问题在受限结构上（树 / 链 / 弦图 / 仿射空间）多项式最优
>          ↓ 放到真实结构上（DAG / 一般图 / 任意控制流）
> NP-hard
>          ↓
> 三条出路：① 切割成受限结构（损失最优性）
>          ② 归约到通用求解器（ILP / PBQP / SMT，损失编译时间）
>          ③ 启发式 + 代价模型（损失可证明性）
> ```
>
> 与前端的对照：前端遇到"LL(∗) 的前看语言非正则"时，出路是 ① 限制为正则（损失能力）② 回溯（损失时间）③ **移到运行期**（损失静态可预测性）。**三条出路的性质完全对应。**

### 16.4 连线

```
树 DP        → 前端树自动机 / 子集构造（§16.1 的两种路线）
             → §6（e-graph 提取就是 e-class 上的 DP）
             → §10（受限结构给出多项式最优，同一母题）
DAG 的 NP-hard → §20（NP-hard 全家桶）、§21（启发式 / 搜索）
受限结构最优    → §10.4 的三问判别法
```

---

## 17. 惰性、记忆化与查询式架构

### 17.1 骨架：把编译器从 push 改成 pull

```
传统架构（push / pass pipeline）：
    parse → typecheck → optimize₁ → … → optimizeₙ → codegen
    每个阶段处理"整个程序"，顺序固定，变更后全量重算

查询式架构（pull / query DAG）：
    codegen("f") ──需要──> mir("f") ──需要──> typeck("f") ──需要──> hir("f")
                                   └─需要──> type_of("g")  ──需要──> …
    只计算被需要的东西；每个查询都记忆化；输入变化时按依赖关系失效
```

**三个必要组件**：

```
① 查询函数     query(key) → value          必须是纯函数
② 记忆化表     key → (value, 依赖集合, 版本号)
③ 失效机制     输入变化 ⇒ 沿依赖图把下游标记为 dirty
```

**关键优化：红绿算法（red-green algorithm） / 提前截断（early cutoff）**：

```
被标记为 dirty 的查询重新求值后，若结果与旧值相同 ⇒ 不再向下游传播 dirty
⇒ "改一行注释"不会导致整个 crate 重新做代码生成
```

### 17.2 钉子表

| 系统 | 领域 | 备注 |
| --- | --- | --- |
| **rustc queries** | 整个 rustc（HIR 之后） | Rust 编译器的核心架构 |
| **Salsa** | 通用框架（rust-analyzer 使用） | 由 rustc 思路抽象出的独立库 |
| **Roslyn** | C# / VB | 增量 + IDE 优先的设计 |
| **Sorbet** | Ruby 类型检查 | —— |
| **Adapton / 自调整计算** | 理论基础（Acar 等） | 变化传播的复杂度理论 |
| **Tree-sitter** | 增量解析 | 编辑一处，只重新解析受影响的子树 |
| **增量词法分析** | —— | **DFA 状态可保存在行末** ⇒ 只需重扫受影响的行 |
| **按需别名 / 值域查询** | LLVM `LazyValueInfo`、需求驱动指向分析 | 只回答被问到的查询 |
| **IFDS 摘要边** | 过程间分析 | 缓存"过程的输入输出关系" |
| **ANTLR 4 的 DFA 缓存** | 解析 | 同一机制的微型版本 |
| **Braun 惰性 SSA 构造** | SSA | 同上 |
| **RE2 lazy DFA** | 正则匹配 | 同上 |
| **构建系统**（make / ninja / Bazel / Buck） | 项目级 | 同一把锤子用在**文件粒度**上 |
| **Nix / 内容寻址存储** | 包级 | 用内容哈希做 key，相当于在文件上做 §7 的 hash-consing |

> **注意最后两行**：**构建系统就是"粒度粗到文件级的查询式编译器"。** Bazel 的 action graph 对应查询 DAG；内容哈希对应 hash-consing 的 key；远程缓存对应共享的记忆化表。这是判据一（跨领域）的极佳例证：同一把锤子从"DFA 状态"一直用到"整个 CI 流水线"。

### 17.3 深层洞察一：查询式架构的两大难点是纯性与循环

| 难点 | 表现 | 应对 |
| --- | --- | --- |
| **纯性** | 查询必须是 `key → value` 的纯函数；任何隐藏可变状态（全局符号表、可变 IR）都会破坏记忆化 | 强制不可变 IR + 驻留器 interner（§7）；rustc 使用 `TyCtxt<'tcx>` 的 arena |
| **循环查询** | `type_of(a)` 需要 `type_of(b)`，而后者又需要前者 | ① 检测并报错 ② **在 SCC 内迭代到不动点**（§3）③ 按协归纳处理 |
| **key 的粒度** | 太粗 ⇒ 失效范围大；太细 ⇒ 表开销大 | 依靠经验调优；rustc 花了多年调整查询边界 |
| **诊断信息的归属** | 一个查询产生的警告该归给谁？重跑会不会重复报告？ | 把诊断作为查询结果的一部分 |

> **注意"循环查询在 SCC 内迭代"**：这正是 §3 的 SCC 锤子在**架构层面**的重现。递归类型或递归函数组的类型推导，在查询式编译器中表现为**循环查询**，其解法与 ML 处理递归绑定组完全相同。

### 17.4 深层洞察二：查询式架构是"何时承诺"在架构层面的答案

回顾那条时间轴：

```
编译期静态决定 → 惰性/按需 → 推迟到运行期 → 永不承诺
```

**查询式架构就是把"惰性 / 按需"从单个算法提升为整个编译器的架构原则。** 它的收益与代价与单点惰性一一对应：

| | 单点惰性（lazy DFA / 惰性 SSA） | 架构级惰性（查询式） |
| --- | --- | --- |
| 收益 | 只为用到的部分付费 | 只为用到的部分付费；**在 IDE 场景下收益巨大** |
| 缓存管理 | `clearDFA()` | LRU 驱逐、磁盘持久化、增量数据库 |
| 首次访问慢 | 冷启动时做完整模拟 | 冷编译不比传统架构快（甚至更慢） |
| 前提条件 | 状态可去重 | 查询纯 + IR 不可变 |

> 两者都**以 §7 为前提**。这并非巧合：**记忆化需要可靠的 key，而可靠的 key 需要唯一化。**

### 17.5 深层洞察三：IDE 的需求正在反向重塑编译器设计

传统编译器的优化目标是"批量编译整个程序的吞吐量"。IDE 的目标则是"**改一个字符后，在 100ms 内给出该文件的诊断**"。这是一个完全不同的目标函数：

| 传统设计 | IDE 驱动的设计 |
| --- | --- |
| 全量 pass 流水线 | 查询 DAG + 增量 |
| 遇错即停 / panic | **错误恢复 + 部分结果**（错误节点、ErrorType） |
| 可变 IR（节省内存） | 不可变 + 持久化数据结构 |
| AST 丢弃细节（空白、注释） | **无损语法树（lossless syntax tree）**（Roslyn、rust-analyzer、tree-sitter） |
| 单线程 | 可取消（cancellation）+ 并行查询 |

> **无损语法树值得单独一提**：它要求解析器保留所有 trivia（空白、注释，甚至错误 token），以支持格式化、重构和代码操作。这与"编译用的 AST 只保留语义相关信息"是彼此冲突的目标。现代方案是**两层表示**（CST → AST）——这又是一次"换表示"（§14）。

### 17.6 连线

```
查询式架构 → §7（记忆化必须有可靠的 key ⇒ 需要 hash-consing）
          → §3（循环查询 = SCC，组内迭代）
          → §18（架构级惰性，与 JIT 同属"何时承诺"的一张谱）
          → ALL(∗) / lazy DFA / 惰性 SSA（同一机制的不同粒度）
          → 构建系统（同一机制的更粗粒度）
          → §14（无损 CST 是"推迟信息丢失"的又一实例）
```

---

## 18. 运行期特化：把决策推到最后一刻

### 18.1 为什么必须有这一步

前面所有"静态"手段都依赖一个假设：**我们知道什么更快**。但现代硬件让这个假设崩塌：

| 因素 | 后果 |
| --- | --- |
| 乱序执行、寄存器重命名 | 静态指令数与实际周期数弱相关 |
| 多级 cache、预取器 | 访存代价相差 100× 且难以静态预测 |
| 分支预测器 | 分支代价取决于历史模式 |
| SMT / 多核竞争 | 代价依赖其他线程 |
| 微码、端口冲突、解码限制 | 官方手册都不完整 |
| **输入数据分布** | 最优代码依赖运行时数据（分支概率、循环次数、类型分布） |

**结论**：不存在可靠的静态代价模型。而更根本的限制来自理论：

```c
void f(Shape s) { s.area(); }
// 静态分析：s 可能是任何 Shape 子类 ⇒ 无法去虚化、无法内联
// 运行时观测：99.9% 是 Circle ⇒ 内联 Circle::area + 类型守卫
```

**由 Rice 定理，静态分析永远无法精确回答这类问题。唯一出路：去看真实执行。**

### 18.2 洞察：这与 ANTLR 4 的 ALL(∗) 是同一个突破

回想 ALL(∗) 的论证：

> *"The critical innovation is to move grammar analysis to parse-time."*

因为前看语言非正则，静态子集构造根本不收敛；而在运行期，**栈是一个具体值而非一个集合**，不确定性大幅降低。

**JIT 编译是同一论证在后端的完整展开**：

| 维度 | ANTLR 4 的 ALL(∗) | JIT / 投机优化 |
| --- | --- | --- |
| 静态方案的死穴 | 前看语言非正则，DFA 不收敛 | **Rice 定理**：值 / 类型 / 分支不可静态判定 |
| 转向运行期获得了什么 | 真实输入 + **真实调用栈** | 真实值 + **真实类型** + 真实执行频率 |
| 决策依据由"所有可能"变为 | "眼前这串 token" | "实际观测到的类型 / 值 / 路径" |
| 缓存机制 | **DFA 状态缓存**（增量） | **编译代码缓存 + 内联缓存（IC / PIC）** |
| 成本摊销 | 越"热"越接近纯 DFA 查表 | 越"热"越接近静态最优码 |
| **猜错时的退路** | SLL 失败 → **回退到完整 LL 重解析** | 守卫失败 → **去优化（deopt）回解释器** |
| 分层策略 | SLL（快，近似）→ LL（慢，精确） | Tier-0 解释 → Tier-1 快速 JIT → Tier-N 优化 JIT |
| 内存管理 | `clearDFA()` | 代码缓存驱逐 / deopt 后丢弃机器码 |
| 代价 | 首次决策慢（预热） | **warmup** 期性能差 |
| 风险 | 反复 SLL 失败 ⇒ 每句双遍解析 | **去优化风暴**：反复猜错 ⇒ 性能崩塌 |

> **"两阶段解析（SLL + Bail → LL）"和"分层编译（tiered compilation） + 去优化"是同一个模式，三个必要组件：**
>
> **① 便宜的乐观假设；② 可检测的失败信号；③ 精确但昂贵的退路。**

### 18.3 运行期化手段全表

| 手段 | 替代了哪个静态近似 |
| --- | --- |
| **PGO / FDO**（离线 profile） | 分支概率、调用频率、热冷划分 |
| **内联缓存 / 多态内联缓存**（IC / PIC） | 虚调用目标（替代 CHA） |
| **去虚化 + 类型守卫** | 接收者类型（替代指向分析） |
| **值投机 / 常量提升** | 参数值（替代常量传播的 $\top$） |
| **Trace JIT**（LuaJIT、TraceMonkey） | 整条执行路径（替代路径不敏感分析） |
| **循环 trip count 投机** | 循环次数（替代 SCEV 的符号上界） |
| **自适应重编译 + OSR** | 全部（观测足够久再决定优化强度） |
| **Truffle / 部分求值** | 解释器的 dispatch 开销（用运行期特化消除） |

### 18.4 连线

```
JIT / 投机 / PGO → §15（在线偏求值 + 守卫）
                 → §17（同一张"何时承诺"谱上的不同位置）
                 → §21（代价模型不可知 ⇒ 只能测量 / 搜索）
                 → ALL(∗) + SLL/LL 两阶段（同一模式）
```

---

# 机制 V · 归约与分层

> **一句话**：**不要直接解决问题，把它翻译成一个你已经解决过的问题。** 这是编译器领域使用频率最高、也最容易被忽视的技术——因为它显得太理所当然了。
>
> 而"什么算已解决的问题"取决于时代，这一节因此也有了预测力。

## 19. 归约(reduction)：把问题翻译成已解决的问题

### 19.1 骨架

```
高级语言特性  ──降级──>  中级构造  ──降级──>  低级构造  ──降级──>  机器指令
     ↑                                                              ↑
表达力强、便于人书写                                    表达力弱、便于机器执行
信息多                                                            信息少
```

### 19.2 归约到已解决的组合问题

这些是后端的骨干：

```
寄存器分配 ──归约──> 图着色（已有大量启发式）
指令调度   ──归约──> 资源约束调度（已有表调度）
指令选择   ──归约──> 树覆盖 DP / PBQP / ILP
PRE        ──归约──> 数据流 + 最小割
循环变换   ──归约──> 仿射 ILP
等价性     ──归约──> SMT
指向分析   ──归约──> Datalog / CFL-可达性
```

### 19.3 深层洞察一：归约有方向性，什么算"已解决"取决于时代

```
1960s： "已解决" = 能用汇编手写          ⇒ 归约到汇编模板
1980s： "已解决" = 图着色、动态规划       ⇒ 归约到组合优化
2000s： "已解决" = ILP、SAT/SMT          ⇒ 归约到求解器
2010s： "已解决" = 大规模搜索、Datalog    ⇒ 归约到搜索 / 声明式规则
2020s： "已解决" = 神经网络能拟合的问题   ⇒ 归约到学习型代价模型（MLGO、Ithemal）
```

> **每一代编译器的"归约目标"，就是那一代最强的通用求解技术。** 这是判据三（预测力）的直接应用：**下一代编译器会把更多问题归约到 LLM / 学习系统上**——这已经在发生：学习型内联策略、学习型调度、LLM 辅助的优化规则发现。
>
> 而按 §18 的模式，每一个这样的归约都**必须配一个可检测的失败信号**，否则就会掉进 §26 的坑里。

### 19.4 深层洞察二：归约的目标是"让剩余难度可接受"

上一节（§14）讲的是**归约的代价是信息丢失**。这里补上另一半：**归约同时也是"选择把难度留在哪里"**。

| 归约 | 难度留下了什么 |
| --- | --- |
| 循环 → CFG | 循环结构没了 ⇒ 需要重新识别 |
| 泛型 → 单态化 | 代码膨胀 |
| 泛型 → 字典传递 | 运行时开销 |
| 模式匹配 → 判定树 | 穷尽性信息没了 ⇒ 需单独检查 |
| 异常 → 表驱动展开 | 异常边需用 `invoke` 保留 |
| 协程 → 状态机 | 逻辑调用栈没了 ⇒ 调试困难 |

> **一句可操作的原则**：做任何降级之前，先问"**降级之后，有没有哪个优化会需要我把这个信息猜回来？**" 如果有，就为它保留一个显式的载体（元数据、高层 IR、无损 CST），而不是让它变成事后的模式识别。

### 19.5 连线

```
归约 → 所有其他锤子的"元锤子"（决定用哪把锤子 = 决定归约到什么）
     → §14（多层表示：拒绝过早丢失信息）
     → §8（模拟关系可组合 ⇒ nanopass 可验证）
     → §15（单态化 = 归约到偏求值）
     → §11（异常 / 协程 = 归约到状态机）
     → §12（模式匹配 / switch = 归约到判定树）
     → §22（MLIR 把"归约的层数"变成用户可配置的东西）
     → phase ordering（归约顺序的选择）
```

---

## 20. 归约到图问题 + 启发式

分析完了要**变换**，而变换的核心是**有限资源的分配**：寄存器、功能单元、发射槽、缓存行、指令空间。这类问题的共同签名是：**建模优雅，求解 NP-hard**。

### 20.1 NP-hard 全家桶

| 优化问题 | 图 / 组合模型 | 复杂度 | 实践算法 |
| --- | --- | --- | --- |
| **寄存器分配** | 干扰图 $k$-着色 | NP-complete（Chaitin 1981） | Chaitin–Briggs；线性扫描（linear scan）；**SSA / 弦图**；PBQP；LLVM greedy |
| **指令调度**（有资源约束） | DAG + 资源约束调度 | NP-complete | 表调度（list scheduling）+ 关键路径优先 |
| **调度 ⊗ 分配（联合）** | —— | NP-hard 且**目标冲突** | 分阶段 + 寄存器压力（register pressure）感知调度 |
| **软件流水** | 模调度（modulo scheduling） | NP-hard | IMS（Rau）、SMS |
| **基本块 / 函数布局** | 加权线性排列、类 TSP | NP-hard | Pettis–Hansen 链式；**ext-TSP**（BOLT） |
| **内联决策** | 类背包 / 调用图上的选择 | NP-hard | 代价模型 + 阈值 + 遍历顺序启发式 |
| **DAG 指令选择** | 最小代价 DAG 覆盖 | NP-complete | §16.3 |
| **溢出代码放置** | **最小割 / 网络流** | **多项式**（固定其余变量时） | 循环深度加权代价模型 |
| **PRE / 代码移动** | 数据流 + **最小割** | **多项式** | LCM；Optimal PRE via min-cut |
| **寄存器合并（coalescing）** | 图上的边合并 | NP-hard（Bouchez et al. 2007） | 保守 / 迭代 / 乐观 coalescing |

### 20.2 寄存器分配：完整的图着色剧本

```
① 构造干扰图     ← 需要活跃分析（§2，主锤！）
   节点 = 活跃区间 / SSA 值
   边   = 两者同时活跃（不能共享寄存器）

② Simplify：反复移除度数 < k 的节点，压入栈
   （度数 < k ⇒ 无论邻居怎么着色，总有颜色可用）

③ Spill：若所有剩余节点度数 ≥ k
   ⇒ 按"溢出代价 / 度数"最小启发式选一个节点溢出
   （Chaitin：真溢出；Briggs：乐观着色——先压栈，也许还有救）

④ Select：出栈并逐个着色

⑤ Coalesce：消除冗余 move（若 src/dst 不干扰，合并两节点）
   ⚠ 合并会提高度数 ⇒ 可能引入新的溢出
   ⇒ 保守 coalescing（Briggs：只在合并后度数 < k 时才合并）
```

**关键张力**：`coalescing`（减少 move）与 `spilling`（减少内存访问）**互相拮抗**。Briggs 的"保守合并"、George–Appel 的"迭代合并"都是在这条张力线上的取舍。

> **这是 §10 的完整闭环**：SSA 让干扰图成为弦图，理论上多项式最优；但真实 ISA 的约束把模型打回启发式。**"理论给出方向，工程处理现实"** 在这里有了具体的样子。

### 20.3 指令调度：表调度与相位耦合

```python
def list_schedule(dag, machine):
    ready = [n for n in dag if not n.preds]
    cycle, sched = 0, {}
    while ready or pending:
        # 启发式优先级：关键路径长度 / 后继数 / 寄存器压力 / 是否在关键资源上
        ready.sort(key=lambda n: -priority(n))
        for n in ready[:]:
            if machine.can_issue(n, cycle):        # 资源约束
                sched[n] = cycle
                machine.reserve(n, cycle)
                release_successors(n)              # 延迟满足后进 ready
                ready.remove(n)
        cycle += 1
    return sched
```

**优先级函数就是启发式的全部**。常用：关键路径高度、后继数、`slack`、寄存器压力增量。

**相位耦合（phase coupling）的经典冲突**：

| A | B | 冲突 |
| --- | --- | --- |
| 调度（提高 ILP） | 寄存器分配 | 调度拉开 def-use 距离 ⇒ 活跃区间变长 ⇒ **MAXLIVE 上升 ⇒ 溢出** |
| CSE | 寄存器压力 | 复用减少计算，但延长活跃区间，**可能净损失** |
| 内联 | 代码大小 / I-cache | 消除调用开销，但可能爆炸代码、拖垮 I-cache |
| 循环展开 | 向量化 | 展开量取决于向量宽度，而向量化决策又依赖展开后的形态 |

**部分解法**：

- **寄存器压力感知调度**（在优先级中加入压力项）；
- **联合建模**：用 ILP / PBQP 同时求解调度与分配（编译时间昂贵，用于 DSP / 嵌入式）；
- **迭代**：调度 → 分配 → 若溢出严重则重调度。

### 20.4 最小割：NP-hard 汪洋中的一座岛

**PRE / Lazy Code Motion** 是"机制 I 与机制 V 完美配合"的典范。

```c
if (c) { ... }
else   { x = a + b; }     // a+b 只在一条路径上算过
y = a + b;                // 部分冗余
```

**Knoop–Rüthing–Steffen 的 Lazy Code Motion** 用**四轮数据流分析**（全是主锤）求解：

| 轮 | 分析 | 方向 / 汇合 | 含义 |
| --- | --- | --- | --- |
| 1 | Anticipated（预期） | 后向 $\cap$ | 此后所有路径都会求值 |
| 2 | Available（可用） | 前向 $\cap$ | 所有前驱路径已算过 |
| 3 | Earliest / Postponable | —— | 最早可放点，然后尽量往后推 |
| 4 | Latest / Used | —— | 最晚放点（**缩短活跃区间**） |

设计目标：**在不增加任何路径上计算次数的前提下最大化冗余消除，并把计算尽量放晚以降低寄存器压力**——"Lazy" 即此意。

**更强的视角（Cai & Xue, CGO 2003）**：把"在哪插入计算"建模为**图的最小割**——割边 = 插入点，容量 = 按执行频率加权的插入代价。**最小割 = 最优插入方案，多项式可解。**

> **这是 NP-hard 汪洋中的一座岛**。后端研究的核心追求之一，就是**找出哪些问题隐藏着网络流 / 子模 / 弦结构**，从而逃离 NP-hard。同类岛屿：SSA 干扰图（§10）、溢出放置（受限模型）、if-conversion 选择（某些情形）、trace 选择（链上 DP）、树上的指令选择（§16）。

### 20.5 连线

```
图着色      → §2（干扰图需要活跃分析）
           → §10（SSA/弦图是这条谱上的"多项式岛"）
           → §16（同样的问题在树上是 DP 最优）
表调度      → phase ordering（§20.3）
最小割      → §2（PRE 的四轮数据流）+ §20.4
归约        → §19（归约目标是"那一代最强求解技术"）
```

---

## 21. 代价模型 + 搜索

当解析手段不够用时，只剩最后一招：**放弃解析求解，直接测量或搜索。**

### 21.1 四条路线

```
① 用近似代价模型 + 启发式        ← 传统编译器（-O2）
② 用搜索 + 真实测量替代代价模型   ← autotuning
③ 用学习到的代价模型            ← ML 引导
④ 把决策推迟到运行期            ← PGO / JIT / 投机（§18）★ 最彻底
```

### 21.2 自动调优（Autotuning）

```
搜索空间：tile 尺寸 × 展开因子 × 向量化策略 × 循环顺序 × 数据布局 × ...
          （典型规模 10⁶ – 10¹⁵）
搜索策略：随机 / 遗传 / 模拟退火 / 贝叶斯优化 / 强化学习 / 代价模型引导
评价方式：真机执行时间（ground truth）
```

| 系统 | 领域 | 方法 |
| --- | --- | --- |
| **ATLAS** | BLAS | 安装时穷举关键参数 |
| **FFTW** | FFT | "planner" 在运行时搜索并缓存最优计划 |
| **Halide** | 图像流水线 | **算法与调度分离** + autoscheduler |
| **TVM AutoTVM / Ansor** | 深度学习算子 | 模板 / 无模板搜索 + 学习代价模型 |
| **OpenTuner** | 通用 | 多臂老虎机集成多种搜索器 |
| **Milepost GCC** | 通用 pass 顺序 | ML 预测 + 迭代编译 |

> **Halide 的"算法 / 调度分离"是一个独立的重大思想**：把"计算什么"（算法，程序员写）与"怎么计算"（调度，可搜索）解耦。这使得**搜索空间成为一等公民**。MLIR、TVM、Tiramisu 都继承了这个设计。
>
> 注意这与 §14 的"多层表示"是同一条思路的两个面：**把"决策"从代码里剥出来，才能对它搜索。**

### 21.3 超优化与 ML 引导

| 方法 | 做法 | 代表 |
| --- | --- | --- |
| **穷举超优化** | 枚举短指令序列 + 形式验证等价 | Massalin 1987、Souper、peepmatic |
| **随机搜索超优化** | MCMC 在指令空间随机游走 + 验证 | **STOKE** |
| **学习代价模型** | 用真机数据训练"基本块 → 周期数"模型 | **Ithemal**、llvm-mca（解析式） |
| **RL 做编译决策** | 把 pass 决策建模为 MDP | **MLGO**（内联 / 寄存器逐出策略） |
| **验证工具** | 检查现有优化是否正确 | **Alive2** |

### 21.4 为什么必须诚实：代价模型的三种失效

| 失效 | 表现 | 应对 |
| --- | --- | --- |
| 模型本身错 | 静态周期估计与实际相差 2–10× | 测量（autotuning）、学习模型 |
| 模型对但输入分布错 | 编译时假设的分支概率在真实负载下相反 | PGO、投机 + deopt |
| 模型与目标函数不匹配 | 优化吞吐量，但用户要的是延迟 / 代码体积 / 能耗 | 显式多目标；不要用一个标量代价糊过去 |

> **这是 §0.2 那行表在实践中的回响**：前端的评价标准是"对 / 错"，后端的评价标准是"需要代价模型，而模型本身是近似的"。**承认这一点，才可能诚实地设计后端。**

### 21.5 连线

```
代价模型 + 搜索 → §18（运行期化是最彻底的一招）
               → §14 / §21.2（Halide 的算法-调度分离：把决策从代码里剥出来）
               → §6.2（e-graph 提取也需要代价模型）
               → §26（什么时候搜索是错的工具：需要可解释 / 可复现时）
```

---

## 22. 分层：nanopass 与渐进降级

### 22.1 骨架

```
Nanopass（Sarkar–Waddell–Dybvig 2004）：
  把编译器分解为几十个"每个只做一件很小的事"的 pass
  每个 pass 都有自己精确定义的输入 / 输出语言（用 DSL 声明）
  ⇒ 每个 pass 都很容易理解、测试、验证
  ⇒ 但 pass 数量多，且 phase ordering 问题依然存在
```

### 22.2 为什么这可行：模拟关系可组合

**因为 §8 的模拟关系可组合**：$\approx_1 \circ \approx_2$ 仍是模拟关系。所以"每个小 pass 正确 ⟹ 整体正确"自动成立。CompCert 采用的正是这种架构（约 20 个 pass，每个单独证明）。

**代价**：pass 之间的接口开销、编译时间，以及**归约顺序的选择**（这是 phase ordering 问题的另一副面孔）。

### 22.3 洞察：分层是"归约的层数"这个设计变量

```
1970s：一个 pass 做很多事（难验证、难调试）
2000s：nanopass —— 一个 pass 只做一件事，用语言定义接口
2010s：MLIR —— 层数本身成为用户可配置的基础设施
```

**MLIR 的本质**：它不预设"正确的抽象层次"，而是提供**基础设施让你自由定义任意多层**，并把"在哪一层做什么优化"变成显式的设计决策。

> 这与前端的演进对偶：**AST → 无损 CST**（保留所有 trivia）和 **LLVM IR → 多层 dialect**（保留高层语义），都是"承认一次性降级会丢信息，于是改为分层"。**这是 §14 的洞察在架构层面的制度化。**

### 22.4 连线

```
nanopass   → §8（模拟关系可组合是它的理论依据）
           → §14（多层表示的工程形态）
           → §19（归约：每层只做一次归约）
MLIR       → 把"归约的层数"变成可配置项
```

---

# 收拢

## 23. 小锤集

以下四把没有完全达到"万能锤"标准（各差一条判据），但足够重要，并且与前面的锤子有很强的连线。

### 23.1 位并行：NFA 模拟的第三条路

面对 NFA 有两条路：**确定化**（DFA，速度快但可能爆炸）或**直接模拟**（$O(nm)$）。其实还有**第三条**：

> **把整个 NFA 状态集合装进一个机器字，用位运算一次并行推进 $w$ 个状态。**

```c
// Shift-Or：在 O(n·⌈m/w⌉) 时间内做精确字符串匹配
// D 的第 j 位 = 0 表示"模式的前 j+1 个字符恰好匹配到当前位置"（即 NFA 状态 j 活跃）
uint64_t D = ~0ULL;                       // 初始：所有状态都不活跃
for (int i = 0; i < n; i++) {
    D = (D << 1) | B[text[i]];            // ★ 一条指令推进全部 64 个 NFA 状态
    if (!(D & (1ULL << (m-1)))) report(i - m + 1);
}
```

其中 `B[c]` 是预计算的字符掩码：模式第 `j` 位是字符 `c` 时，`B[c]` 的第 `j` 位为 0。

| 算法 | 用途 |
| --- | --- |
| **Shift-Or / Shift-And** | 精确匹配 |
| **BNDM / BOM** | 带跳跃的匹配 |
| **位并行（bit-parallelism）编辑距离**（Myers 1999） | 近似匹配、`diff` |
| **Glushkov 位并行正则匹配** | 小正则式的极速匹配 |
| **Hyperscan** | Intel 的多正则引擎：SIMD + 位并行 + 分解为小自动机 |
| **simdjson / SIMD 结构索引** | 一次处理 64 字节，对引号、括号、空白做结构化索引 |
| **数据流分析的位向量** | 一个机器字并行处理 64 个变量的 meet |
| **BDD 表示指向集** | 指向集的紧凑表示（bddbddb） |

> **洞察**：这给出了处理 NFA 的完整图景：
>
> ```
> ① 确定化 → DFA          ：时间 O(n)，空间可能达 2^m            【前端主锤】
> ② 直接模拟状态集合       ：时间 O(nm)，空间 O(m)              【GLR / iburg 的选择】
> ③ 位并行模拟状态集合     ：时间 O(n⌈m/w⌉)，空间 O(m)          【Shift-Or】
> ④ 惰性确定化             ：摊销 O(n)，空间有界                【lazy DFA / ALL(*)】
> ```
>
> **①②③④ 是同一个权衡空间的四个角落。** ③ 的存在说明：**"状态集合"这个抽象如果编码得足够紧凑，"不做确定化"的代价可以小到可以忽略。**

### 23.2 区域与所有权：把内存管理变成类型 / 数据流问题

| 技术 | 归约到 |
| --- | --- |
| **区域推断**（Tofte–Talpin、MLKit） | 包含约束求解（§4） |
| **逃逸分析** | 数据流分析（§2） |
| **Rust 的借用检查（NLL）** | **CFG 上的数据流 + 约束图可达性**（§2 + §4） |
| **Rust Polonius** | **Datalog**（§2 + §4 + §19） |
| **线性 / 仿射类型** | 类型系统（§2.7） |
| **ARC 优化**（Swift） | 数据流分析 + 引用计数（reference counting）配对消除 |
| **Cyclone 的区域** | 区域多态 + 约束 |

> **洞察**：**"内存安全"这个看起来完全不同的问题，被归约成了本文已有的锤子**——约束求解 + 数据流分析 + Datalog。
>
> NLL 的历史尤其有教学价值：
>
> ```
> 旧借用检查：生命周期 = 词法作用域       ⇒ 折叠（§1，在 AST 上一遍）  ⇒ 过于保守
> NLL：      生命周期 = CFG 上的活跃范围  ⇒ 不动点（§2）              ⇒ 精确得多
> ```
>
> **这是 §1.3 那条"从树上折叠升级到图上不动点"在真实语言演进中的完整体现。**

### 23.3 类型即抽象解释

§2.7 已经给出结论；这里补上它作为"万能锤"候选时的完整论证——它恰好**差一条判据**（判据一：它主要活在类型系统这一个子领域里）。

```
具体域：程序执行轨迹的集合
抽象域：类型（一个类型表示一组值 γ(τ)，γ 为具体化函数）
类型规则                = 抽象传递函数
类型可靠性（soundness）  = 抽象解释的可靠性定理
```

| | 类型检查 | 抽象解释 |
| --- | --- | --- |
| 抽象域 | 类型 | 区间 / 多面体 / 指向集 |
| 可靠性 | progress + preservation | $\alpha \circ F_c \sqsubseteq F_a \circ \alpha$ |
| 精度不足时 | 需要类型标注、类型断言 | 需要加宽提示、断言 |
| 提升精度的手段 | 依赖类型、精化类型、多态、流敏感（flow-sensitive）定型 | 关系域、路径敏感（path-sensitive）、上下文敏感 |
| 保证终止的手段 | 类型语法有限、秩限制 | 加宽、`k`-limiting |
| **两者合流** | **精化类型 = 类型 + 抽象解释求解器** | |

> **这解释了那个常见困惑**："类型系统和静态分析有什么区别？"
>
> ```
> 类型系统：抽象域由语言语法固定，需要程序员标注，可组合（模块化），错误信息好
> 静态分析：抽象域由分析器选择，全自动，通常不模块化，错误信息差（"可能有问题"）
> ```
>
> 现代趋势是两者融合：精化类型（Liquid Haskell、Flux）、渐进类型、Rust 的借用检查器（**一个内置于类型系统中的数据流分析**，§23.2）、效应系统。而融合的方向总是同一个：**让抽象域更强，同时保住模块化与错误信息。**

### 23.4 归纳与协归纳的对偶

| 归纳 | 协归纳 |
| --- | --- |
| 最小不动点 $\mathrm{lfp}$ | 最大不动点 $\mathrm{gfp}$ |
| 有限数据（列表、树、AST） | 无限数据（流、递归类型、无限执行） |
| 折叠（cata）、递归 | 展开（ana）、余递归 |
| 悲观合并的 Union-Find（§4、§5） | **乐观的划分精化**（Hopcroft、AWZ GVN） |
| 子集构造（可达子集组成的最小集合） | **DFA 最小化**（最粗的一致划分） |
| 终止性证明（递减度量） | **安全性 / 不变式证明**（互模拟） |
| 类型推导的通常情形 | **递归类型的相等判定** |
| Datalog 的最小模型 | Büchi 自动机的接受条件（ω-正则语言） |

> **洞察**：§5 的"最小 / 最大不动点对偶"，完整名称就是**归纳与协归纳的对偶**。
>
> **一个实用的判别法**：
>
> - 要证明"某件坏事**不会**发生"（安全性）⇒ 找不变式 ⇒ **最大不动点 / 协归纳**；
> - 要证明"某件好事**会**发生"（活性 / 终止）⇒ 找递减度量 ⇒ **最小不动点 / 归纳**。
>
> 这也解释了 Büchi 自动机为什么不能用子集构造确定化：**它的接受条件是 ω-条件（协归纳的），而子集构造只保留了可达性（归纳的）信息。**

---

## 24. 前后端横向对照：22 个母题

这是全文的核心收获。**编译器从字符流到机器码，反复使用的算法骨架其实只有两个：不动点迭代，和划分精化。**

| #   | 母题                              | 前端形态                                                                 | 后端形态                                                             |
| --- | ------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| 1   | **worklist 不动点迭代**              | 子集构造 NFA→DFA；LR(0) 项目集规范族                                            | 全部数据流分析；SSA 构造；指向分析；重写到不动点；同余闭包                                  |
| 2   | **闭包计算**                        | ε-闭包、`CLOSURE(I)`                                                    | 支配边界 $DF^+$、传递闭包、CFL-可达性、同余闭包                                    |
| 3   | **划分精化（最大不动点）**                 | **Hopcroft DFA 最小化**                                                 | **AWZ 乐观 GVN**（论文明说改编自 Hopcroft）、SCCP 从 $\top$ 起                 |
| 4   | **Union-Find 合并（最小不动点）**        | ——                                                                   | 悲观 GVN、类型合一、e-graph 底层                                           |
| 5   | **"集合"作为抽象值**                   | DFA 状态 = NFA 状态子集；LR 项目集                                             | 抽象域元素 = 具体值集合（Galois 连接的 $\alpha$）；Typestate = DFA 状态集           |
| 6   | **投影近似（笛卡尔积压扁）**                | 线性近似前看（$T^k \to k$ 个集合）；SLR 用全局 FOLLOW                               | **MFP vs MOP**（路径关联丢失）；上下文 / 流 / 域不敏感分析                          |
| 7   | **有界化 / 加速收敛**                  | 限制前看深度 $k$；LL(∗) 用 DFA 自环抽象 `b*`                                     | **Widening $\nabla$**（区间跳到 $\pm\infty$）；`k`-CFA 截断；有界循环展开；偏求值的泛化 |
| 8   | **改变表示落入易解类**                   | **活前缀是正则语言** ⇒ DFA + 显式栈                                             | **SSA 干扰图是弦图** ⇒ 贪心最优着色；**多面体模型** ⇒ ILP 可解                       |
| 9   | **统一多个 ad-hoc 机制**              | **Lexing = Parsing = Tree Parsing**                                  | **多面体模型统一所有循环变换**为仿射矩阵选择                                         |
| 10  | **规范化 / 取代表元**                  | DFA 最小化取等价类代表                                                        | InstCombine 规范化；GVN 取值代表元；LoopSimplify；ANF / CPS                 |
| 11  | **惰性 + 记忆化**                    | ANTLR 4 lazy DFA；RE2 lazy DFA                                        | **Braun 按需 SSA 构造**；按需支配树；`LazyValueInfo`；IFDS summary edge      |
| 12  | **两级策略：近似 → 失败则精确**             | 近似前看 → 全前看；**SLL → LL**                                              | CHA → PIC；快速别名测试 → 精确指向分析；**Tier-1 → Tier-N JIT**                |
| 13  | **推迟决策到运行期**                    | **ALL(∗)**：解析期做文法分析                                                  | **JIT / 投机 / PGO / deopt**                                       |
| 14  | **拒绝提前承诺 + 共享打包**               | **GLR / GLL + SPPF / GSS**                                           | **Equality Saturation + E-graph**                                |
| 15  | **贪心承诺的病理**                     | PEG 有序选择（`a / ab` 陷阱）                                                | **phase ordering**、陷入局部最优                                        |
| 16  | **积格 / 联合求解 > 顺序组合**            | 谓词解析（语法 × 语义联合决策）                                                    | **SCCP**（常量 × 可达性联合不动点）                                          |
| 17  | **主动不确定化**                      | GLR / GLL 直接模拟 PDA；Thompson NFA 模拟                                   | **iburg 运行时 DP**（同一个例子！）；LLVM `MatcherTable` 解释                  |
| 18  | **表压缩（table compression） / 编码** | flex 等价字符类、`next/check/default`                                      | Yacc 表压缩；TableGen `MatcherTable`；`SparseBitVector`；BDD 表示指向集     |
| 19  | **CFG 机制的复用**                   | 解析上下文无关语言                                                            | **CFL-可达性**做过程间分析（Dyck 语言匹配调用 / 返回）                              |
| 20  | **树上 DP 求最优**                   | 树文法匹配                                                                | **BURS 指令选择**（树上最优覆盖）；e-graph 提取                                 |
| 21  | **最坏指数但实践线性**                   | ALL(∗) 最坏 $O(n^4)$，实践近线性                                             | 指向分析、区间分析最坏指数，实践可用                                               |
| 22  | **理论边界迫使换路**                    | $\mathrm{DPDA} \subsetneq \mathrm{PDA}$ ⇒ 必须显式栈；Büchi 不可子集构造 ⇒ Safra | **Rice 定理** ⇒ 必须保守近似；**NP-hard** ⇒ 必须启发式                         |

> **如果只记三行，记第 3、8、13 行**：
>
> - **Hopcroft 最小化 ≡ AWZ 乐观 GVN**：同一个算法，两本教科书；
> - **活前缀是正则语言 ≡ SSA 干扰图是弦图**：同一条"换表示以隔离难度"的方法论；
> - **ALL(∗) ≡ JIT + deopt**：同一个"推迟到运行期"的论证。
---

## 25. 全局归并：五机制、一张图、三条元原则

### 25.1 五种机制的分工

| 机制 | 它回答的问题 | 判据 | 典型失效 |
| --- | --- | --- | --- |
| **I. 归纳结构上的计算** | "这个程序点上的性质是什么？" | 合法性 | 依赖图是一个巨大 SCC；或用来回答收益性问题 |
| **II. 等价性管理** | "这两个东西是不是同一个？" | 合法性 + 收益性 | 需要方向的场合强行合并；表争用 |
| **III. 表示变换** | "换个说法，问题会不会变简单？" | 收益性（结构性） | 表示之外的程序无法处理 |
| **IV. 特化与摊销** | "哪些信息现在就知道？哪些可以等？" | 收益性 | 终止性失控、缓存爆炸、猜错无退路 |
| **V. 归约与分层** | "这个问题能翻译成什么已解决的问题？" | 收益性 | 归约太早，信息丢了 |

### 25.2 一张收束图

```
                          ┌──────────────────────┐
                          │       五种机制        │
                          └──────────┬───────────┘
        ┌──────────┬──────────┬──────┴─────┬──────────┐
        │          │          │            │          │
   I.归纳/不动点  II.等价性  III.表示变换  IV.特化摊销  V.归约分层
        │          │          │            │          │
   前端主锤       判定等价    SSA / 弦图    偏求值      图归约
   后端主锤       表示等价    CPS/状态机    DP          最小割
   折叠 / SCC     证明等价    判定树       惰性/查询    ILP/SMT
   IFDS / 抽象解释  e-graph    多面体       运行期特化   搜索 / nanopass
        │          │          │            │          │
        └──────────┴──────────┴────────────┴──────────┘
                              │
              ┌───────────────┴────────────────┐
              │      贯穿全部的三条元原则         │
              │  ① 迭代到不动点                   │
              │  ② 换一个使问题变简单的表示        │
              │  ③ 决定何时承诺、何时丢弃信息，     │
              │     并为承诺错误准备可检测的退路    │
              └────────────────────────────────┘
```

### 25.3 元原则一：迭代到不动点

```
子集构造            = 幂集格上的最小不动点
LR 项目集规范族      = 同上
数据流分析           = 抽象域上的最小 / 最大不动点
SSA 构造（φ 插入）   = 支配边界的迭代闭包
同余闭包             = 签名重哈希的不动点
重写到不动点          = 程序项格上的不动点
指向分析             = Datalog 的半朴素求值 = worklist 不动点
Typestate            = DFA 状态集格上的不动点
借用检查（NLL）      = CFG 活跃范围上的不动点
```

**统一签名**（工作表算法）：

```python
while worklist:
    x = worklist.pop()
    new = transfer(join(inputs(x)))
    if new != current[x]:
        current[x] = new
        worklist.extend(dependents(x))
```

**两个方向**（对偶，都很重要）：

| | 最小不动点 $\mathrm{lfp}$ | 最大不动点 $\mathrm{gfp}$ |
| --- | --- | --- |
| 起点 | $\bot$（最保守 / 最不等价） | $\top$（最乐观 / 最等价） |
| 动作 | 向上**合并**、加信息 | 向下**分裂**、削弱假设 |
| 数据结构 | Union-Find | Partition Refinement |
| 前端 | 子集构造（可达子集的最小集合） | **Hopcroft 最小化** |
| 后端 | 悲观 GVN、活跃分析 | **AWZ 乐观 GVN**、SCCP |
| 能否处理环 | ✘ 循环中的等价发现不了 | ✔ **能** |

### 25.4 元原则二：改变表示胜过改进算法

| 表示 | 消灭了什么 | 换来了什么 | 代价 |
| --- | --- | --- | --- |
| **DFA**（vs NFA） | 运行时的不确定性 | $O(1)$ 转移 | $2^n$ 状态风险 |
| **LR 自动机** | "识别 CFL 需要无限栈"的困难 | DFA 看栈顶 + 显式栈 | 冲突需人工消解 |
| **SSA** | 到达定义分析 | 稀疏分析 + **弦图** | 出 SSA / coalescing 的复杂性 |
| **MemorySSA** | 密集的内存别名查询 | 内存优化也能稀疏化 | 构造与维护成本 |
| **CPS / 状态机** | 隐式控制流 | 统一处理协程、异常、尾调用 | 状态爆炸、调试困难 |
| **去函数化** | 高阶间接调用 | 一阶、可枚举 | 需要全程序信息、switch 巨大 |
| **判定树** | 多路选择中的重复测试 | 一遍分派 | 代码体积爆炸 |
| **多面体模型** | 十几种 ad-hoc 循环变换的独立实现 | 统一的仿射代数 | 只适用于仿射程序 |
| **E-graph** | phase ordering（重写层） | 保留所有等价程序 | 可能不饱和 / 爆炸 |
| **弦图**（SSA 干扰图） | 图着色的 NP 难 | 多项式最优着色 | 难度转移到 coalescing |
| **无损 CST + AST** | "格式化 vs 编译"的冲突 | 重构、格式化、增量 | 两层的维护成本 |
| **多层 dialect**（MLIR） | 过早的信息丢失 | 每层做该层的事 | 层数管理复杂 |
| **规范化** | 模式的组合爆炸 | 模式数从指数降到线性 | 需要设计规范形式 |

**两处最漂亮的结构定理**：

```
活前缀集合是正则语言        ⇒ LR 分析可行（CFL 的难度被隔离进显式栈）
严格 SSA 的干扰图是弦图      ⇒ 寄存器分配最优着色可行（难度被隔离进 coalescing）
```

**共同方法论**：**不要正面攻克难问题；寻找一个使问题落入易解子类的表示，把剩余难度隔离进一个单独的、可控的子问题。**

### 25.5 元原则三：何时承诺 —— 编译器设计的核心自由度

几乎每个设计争议，本质上都是"**在什么时候做出不可逆的决定**"。

```
最早 ←────────────────────────────────────────────────→ 最晚

编译期静态决定        惰性 / 按需        推迟到运行期        永不承诺
     │                  │                  │                │
前端 │ LL(1)/LALR(1)    │ Bison 按需       │ ALL(*)          │ GLR/GLL
     │ LL(*) 前看 DFA   │ LALR 前看        │ (解析期分析)     │ + SPPF/GSS
     │                  │ RE2 lazy DFA     │                 │
     │                  │                  │                 │
后端 │ 固定 -O2 pipeline│ Braun 按需 SSA   │ JIT / PGO       │ Equality
     │ 贪心 peephole    │ LazyValueInfo    │ 投机 + deopt    │ Saturation
     │ AOT 编译         │ IFDS summary     │ 自适应重编译     │ + E-graph
     │                  │ 查询式架构        │                 │
病理 │ PEG 陷阱         │ 缓存管理复杂     │ warmup / 去优化  │ 不饱和 / 爆炸
     │ phase ordering   │ 首次访问慢       │ 风暴 / 不可复现  │ 提取需 ILP
     │ 局部最优         │                  │                 │ 编译时间不可控
```

**并且，"承诺得早"必须配一个可检测的失败信号。** 这是全文最实用的一条工程原则：

| 近似方案 | 失败信号 | 退路 | 评价 |
| --- | --- | --- | --- |
| SLR 用全局 FOLLOW | shift/reduce 冲突报告 | 改用 LALR / LR(1) | ✔ 信号清晰 |
| 线性近似前看 | 虚报冲突 | 对该决策做全前看 | ✔ |
| ANTLR 4 的 SLL | `requiresFullContext` | 完整 LL 重解析 | ✔ |
| PEG 有序选择 | **无信号**（静默失败） | 无 | ✘ 危险 |
| CHA 去虚化 | 类加载时失效 | 撤销优化 | ✔ |
| JIT 类型投机 | 守卫失败 | deopt 回解释器 | ✔ |
| **上下文不敏感指向分析** | **无信号** | 无 | ✘ 你无法知道"这次近似够不够" |
| **贪心 peephole** | **无信号** | 无 | ✘ phase ordering 的根源 |
| 偏求值 | 展开预算耗尽 | 泛化（降级为 dynamic） | ✔ 但需显式设置 |
| e-graph 饱和 | 节点 / 迭代预算 | 提取当前最优 | ✔ 但结果是"当前最好"而非"最优" |
| 学习型代价模型 | 预测与实测偏差 | 回退到解析式模型 | 取决于是否监控 |

> **好的近似必须可检测地失败。**
> SLR 的冲突报告、ANTLR 的 `requiresFullContext`、JIT 的守卫——它们都做对了。
> 而**上下文不敏感指向分析**和**贪心 peephole** 之所以更难用，恰恰因为它们**没有**这个信号。
>
> 这条原则的适用范围远超编译器：缓存一致性、乐观并发控制（OCC）、事务内存、投机执行、CDN 缓存、分布式共识的快速路径——**全都是"乐观假设 + 可检测失败 + 昂贵退路"的三段结构。**

---

## 26. 锤子的反面：什么时候该放下它

万能锤的危险在于"手里拿着锤子，看什么都像钉子"。每把锤子都有明确的失效域，下面如实列出。

| 锤子 | 什么时候是错误的工具 | 症状 | 该换成什么 |
| --- | --- | --- | --- |
| **不动点 / 抽象解释** | 用来回答**收益性**问题（"这个优化能让程序更快吗"） | 分析结果全是 $\top$；或分析很精确但不知道拿它做什么 | 代价模型 + 搜索 + PGO（§21、§18） |
| **不动点** | 整个依赖图是一个巨大的 SCC | 迭代次数 ≈ 图直径，慢到不可用 | 换表示以打破环（SSA、SCC 折叠）；或改用需求驱动（§17） |
| **合一** | 需要子类型或方向性时 | 强行把 $p <: q$ 当作 $p = q$，精度崩塌（Steensgaard 的困境） | 包含约束 / 双向定型 |
| **子集构造 / 确定化** | 只用一次、状态空间维度很高，或理论上无法确定化 | 表爆炸；或构造成本摊销不回来 | NFA 模拟、位并行（§23.1）、惰性确定化、GLR |
| **偏求值** | 缺乏终止控制 | 编译时间 / 代码体积爆炸（模板元编程的经典病） | 泛化、展开预算、显式分阶段 |
| **状态机化** | 状态数随程序结构指数增长；或需要良好可调试性 | Future 体积巨大；调用栈无法还原 | 保留一等续延、分段栈、绿色线程 |
| **hash-consing** | 对象需要频繁修改、生命周期短，或需要并行 | 全局表争用、缓存不友好 | arena + 可变 IR + 局部 CSE |
| **判定树** | 候选极多且分布均匀 | 代码体积爆炸 | 表驱动 / 回溯自动机 / 哈希 / 运行期 PIC |
| **E-graph** | 规则集含交换律、结合律且无预算控制 | 无法饱和、内存爆炸、提取需要 ILP | 有界重写（aegraph）、精选规则集 |
| **多面体模型** | 非仿射程序（间接寻址、依赖数据的控制流） | 模型直接不适用 | 传统循环优化 + 运行时检查 |
| **查询式架构** | 只做批量 AOT 编译，没有 IDE 需求 | 冷编译更慢，架构复杂度得不偿失 | 传统 pass 流水线 |
| **形式验证** | 语言语义本身尚未稳定或尚未形式化 | 证明的工作量远超编译器本身 | 差分 / 模糊测试（Csmith）+ 翻译验证 |
| **多层表示** | 层数过多且没有明确的降级理由 | 每层都在维护同一份信息的多个副本，接口开销压倒收益 | 合并相邻层；用元数据代替降级 |
| **搜索 / 机器学习** | 需要可解释性、可复现性，或编译时间受限 | 结果不可复现、无法调试、CI 时间爆炸 | 解析式代价模型 + 人工启发式 |

### 26.1 一条通用诊断法

> **如果你发现自己在"用一个分析把之前某个变换丢掉的信息猜回来"，说明归约做得太早了。**

经典实例与它们各自的"正确做法"：

| 症状 | 现代解法 |
| --- | --- |
| 从 CFG 重新识别自然循环？（`for` 结构被过早降级） | `llvm.loop` 元数据；在 MIR 中保留循环 |
| 从指令序列识别 `memcpy`？ | 惯用法识别，或不要过早展开 |
| 从 LLVM IR 反推借用关系？ | **不可能**。在 MIR 上做借用检查 |
| 从 AST 反推原始格式？ | **不可能**。用无损 CST |
| 从 DAG 反推表达式树的边界？ | 保留用途信息，或用 GlobalISel 式的逐步合法化 |

> **这是"何时承诺"母题的第三种表现形式**：不仅是"何时做决定"，还包括"**何时丢弃信息**"。

### 26.2 三条自检问句

1. **我在用锤子回答它不该回答的问题吗？**（用不动点回答收益性；用确定化回答"只用一次"的场景）
2. **我的近似有失败信号吗？** 如果没有，它就是 PEG 陷阱的同类——**失败时你无从知晓**。
3. **我是否在把丢掉的信息猜回来？** 如果是，考虑把决策或降级点往后推一层。

---

## 27. 自检、学习路径与文献

### 27.1 自检问题

**跨机制连线（最重要）**

1. 把子集构造填进"格、图、transfer、汇合"四个格子，说明它为什么是数据流分析的特例。它求的是最小还是最大不动点？
2. **MFP vs MOP** 与**精确 LL(k) vs 线性近似前看**的共同点是什么？各自丢失了什么信息？举出常量传播的非分配反例。
3. **widening** 与**LL(∗) 前看 DFA 中的循环自环**、**偏求值的泛化**在做同一件事——是哪件事？为什么它是**必需的**而非可选的优化？
4. 为什么**悲观 GVN 发现不了循环中 `i ≡ j`，而乐观 GVN 能**？这与"DFA 最小化必须从粗划分向下精化而不能从细划分向上合并"是同一件事吗？
5. "活前缀是正则语言"和"SSA 干扰图是弦图"为什么是同一类结论？在这两个故事里，"剩余的难度"分别被隔离到了哪里？
6. **iburg 为什么故意不做确定化**？举出前端的两个同类判断。
7. 为什么 **DP 在树上最优、在 DAG 上 NP-hard**？"最优子结构"具体是被什么破坏的？
8. 为什么 **phase ordering 是 PEG 有序选择陷阱的后端版本**？E-graph 与 SPPF 各自解决了什么、留下了什么？
9. **SCCP** 严格强于"先跑可达性再跑常量传播"。为什么？这体现了什么原则？前端有对应物吗？
10. **两阶段解析（SLL→LL）**和**分层 JIT + deopt** 是同一个模式。三个必要组件是什么？举一个**缺少第二个组件**的反面例子。
11. 前端的敌人是状态爆炸，后端的敌人是什么？为什么后端可以"大胆近似"而前端不行？
12. 多面体模型"统一所有循环变换"与 Parr 的 "Lexing = Parsing = Tree Parsing" 是同一类成就吗？两者的固有代价分别是什么？
13. 为什么"树上的折叠"与"图上的不动点"是同一把锤子？举出两个从前者升级到后者的真实演进案例。
14. `正则匹配 = interp(regex, text)`。对 `regex` 做偏求值会得到什么？这说明前端主锤与哪一把锤子是什么关系？flex 是第几投影的产物？
15. Steensgaard vs Andersen、SLR vs LR(1)、MFP vs MOP、SLL vs LL、合一 vs 包含约束：用一句话概括这五组的共同点。

**单锤深度**

16. 合一算法中的 `uf.union(a,b)` 为什么必须放在递归**之前**？指出另外两个用同样技巧处理环的算法。
17. HM 只用综合属性，双向定型引入继承属性。为什么这两条路线在能力上限和错误信息质量上呈现相反趋势？
18. 为什么"循环 = SCC"比"循环 = 支配关系定义的回边"更通用？给出一个后者失效的例子。
19. ML 的 `let rec … and …` 语法为什么存在？它把哪一把锤子的工作推给了程序员？
20. LLVM 为什么对 `Type` 和 `Constant` 做 hash-consing，而对 `Instruction` 不做？判断标准是什么？
21. Alive2 为什么必须用"细化"而非"等价"作为验证条件？这与"合一 vs 包含"是同一类问题吗？
22. 查询式架构的两大难点是纯性和循环查询。循环查询的解法用到了哪把锤子？
23. Maranget 的模式匹配编译与子集构造可逐项对应。请给出：`S(c,P)` ↔ ?、`D(P)` ↔ ?、第一匹配语义 ↔ ?、判定树 vs 回溯自动机 ↔ ?
24. 子集构造代码中的 `if T not in index` 是哪把锤子？去掉它会发生什么？再举三个"以状态集合为状态"的算法，指出同一行代码在哪里。

**元层面**

25. "当你在用分析把之前变换丢掉的信息猜回来时，说明归约做早了。"举出三个真实实例及其现代解法。
26. 用 §25.1 的五种机制给下列技术分类：PIC、GVN、去函数化、Polonius、Hopcroft 最小化、MLIR 渐进降级（progressive lowering）、Shift-Or、tree-sitter 增量解析。
27. "好的近似必须配备一个可检测的失败信号。"本文的锤子中，哪几把有这样的信号？哪几把没有？没有的该如何补救？
28. 用 §19.3 的洞察预测：下一代编译器最可能把哪三类问题归约到 LLM / 学习系统上？各自需要什么样的"可检测失败信号"？
29. 给出一把**本文没有收录**的锤子，并检查它是否通过三条判据。如果通过，它属于五种机制中的哪一种？

### 27.2 学习路径

```
第一阶段：机制 I —— 折叠 ⟷ 不动点
① 属性文法：S-属性 / L-属性，以及它们与 LR / LL 的匹配关系
② 亲手实现：nullable / firstpos / followpos（纯折叠）→ FIRST / FOLLOW（需要迭代）
   └─ 关键：亲身体会"环从哪里来"
③ 经典数据流四件套（Liveness / Reaching Defs / Available / Very Busy）
   └─ 关键：把你的 worklist 代码与子集构造代码并排放，逐行对照
④ MFP vs MOP + 分配性；抽象解释框架（Galois 连接、区间域、widening / narrowing）
   └─ 关键：亲手构造常量传播的非分配反例；理解 widening ≡ 限制 k
⑤ Tarjan SCC + RPO 序，用它加速你已有的数据流分析
   └─ 关键：测量迭代次数的变化

第二阶段：机制 II —— 等价性
⑥ 合一→ 实现一个 HM 类型推导器
⑦ 同余闭包（Downey–Sethi–Tarjan）→ 与 GVN、e-graph 对照
⑧ GVN 两条路线（悲观 Union-Find vs 乐观 AWZ）
   └─ 关键：把 AWZ 与 Hopcroft 最小化并排读，确认是同一个算法
⑨ 分别实现 Steensgaard 与 Andersen，比较精度与速度
   └─ 关键：确认"合一 = 把有向关系塌缩成无向关系"
⑩ hash-consing：给你的 AST / 类型加上唯一化，测量相等判定的加速效果

第三阶段：机制 III —— 表示变换
⑪ SSA 构造（支配关系 → 支配边界 → φ 插入 → 出 SSA）
   └─ 关键：理解 SSA 是"改变表示"而非"新算法"
⑫ 寄存器分配（Chaitin-Briggs → 线性扫描 → SSA/弦图 → LLVM greedy）
   └─ 关键：追踪"NP-hard → 换表示 → 多项式最优 → 但工程又打回启发式"这条完整弧线
⑬ CPS 转换 + 闭包转换 + 去函数化，各写一遍
⑭ 手写一次 async/await 降级（选一个小语言），亲手做活跃变量分析来决定状态字段
   └─ 关键：这一步同时用上机制 I、机制 III 和前端主锤
⑮ Maranget 模式匹配编译（含穷尽性 / 冗余检查）
   └─ 关键：与你写的子集构造代码逐行对照

第四阶段：机制 IV —— 特化与摊销
⑯ 指令选择（Aho-Johnson 树 DP → BURG 树自动机 → iburg → DAG 的 NP-hard）
   └─ 关键：回到 NFA→DFA，看清"确定化 vs 不确定化"的工程权衡
⑰ 阅读 Futamura 1971，以及 Jones–Gomard–Sestoft 偏求值专著的前三章
⑱ 写一个玩具偏求值器（含 BTA），观察泛化如何保证终止
⑲ 用 Salsa 搭建一个最小的增量编译器（3～4 个查询即可）
   └─ 关键：亲自遇到一次"循环查询"，然后用 SCC 解决它

第五阶段：机制 V 与前沿
⑳ PRE / Lazy Code Motion（四轮数据流 + 最小割视角）
   └─ 关键：这是 NP-hard 汪洋中的一座岛，看清什么结构让它可最优求解
㉑ 指令调度 + 相位耦合（表调度、模调度、寄存器压力感知）
㉒ 多面体模型（迭代域 / 访存函数 / 调度 → Feautrier → Pluto → CLooG / isl）
㉓ E-graph / Equality Saturation（egg → Cranelift aegraph）
   └─ 关键：与 GLR / SPPF 对照阅读
㉔ JIT / 投机 / PGO（HotSpot C2、V8 TurboFan、LuaJIT trace、Truffle）
   └─ 关键：与 ALL(∗) 论文对照阅读，看"推迟决策"的完整论证
㉕ 搜索与学习（Halide / TVM autoscheduler、STOKE、Alive2、MLGO）
㉖ 手写 L(D)=L(N) 的模拟关系证明，再读 CompCert 中一个 pass 的证明，对照两者结构
㉗ 浏览 MLIR 的 dialect 列表与 nanopass 论文
   └─ 关键：理解"层数是一个设计决策"

第六阶段：理论边界与反面
㉘ Rice 定理；Chaitin 的 NP-hard 归约；k-CFA 的 EXPTIME 结论；DAG 覆盖 NP-hard；程序等价性不可判定
   └─ 关键：理解"哪些墙撞不破"，从而理解每把锤子为什么必须存在
㉙ 为每把锤子找出一个它失效的真实案例（§26 的表格是起点）
   └─ 关键：能说出"什么时候不该用"，才算真正掌握
```

### 27.3 文献

#### 机制 I：折叠、不动点与抽象解释

1. **Kildall, G.** *A Unified Approach to Global Program Optimization.* POPL 1973.
2. **Kam & Ullman.** *Monotone Data Flow Analysis Frameworks.* Acta Informatica 7, 1977.（MFP / MOP、分配性）
3. **Cousot, P. & Cousot, R.** *Abstract Interpretation: A Unified Lattice Model for Static Analysis…* POPL 1977.
4. **Cousot & Halbwachs.** *Automatic Discovery of Linear Restraints Among Variables of a Program.* POPL 1978.（多面体域、widening）
5. **Cousot, P.** *Types as Abstract Interpretations.* POPL 1997.
6. **Nielson, Nielson, Hankin.** *Principles of Program Analysis.* Springer, 1999.
7. **Knuth, D.** *Semantics of Context-Free Languages.* Math. Systems Theory 2(2), 1968.（属性文法）
8. **Magnusson & Hedin.** *Circular Reference Attributed Grammars — Their Evaluation and Applications.* SCP 68(1), 2007.（循环属性 = 不动点）
9. **Meijer, Fokkinga, Paterson.** *Functional Programming with Bananas, Lenses, Envelopes and Barbed Wire.* FPCA 1991.（recursion schemes）
10. **Van Wyk et al.** *Silver: An Extensible Attribute Grammar System.* SCP 75(1), 2010.
11. **Reps, Horwitz, Sagiv.** *Precise Interprocedural Dataflow Analysis via Graph Reachability.* POPL 1995.（IFDS）
12. **Sagiv, Reps, Horwitz.** *Precise Interprocedural Dataflow Analysis with Applications to Constant Propagation.* TCS 1996.（IDE）
13. **Blanchet et al.** *A Static Analyzer for Large Safety-Critical Software.* PLDI 2003.（Astrée）
14. **Tarjan, R.** *Depth-First Search and Linear Graph Algorithms.* SIAM J. Comput. 1(2), 1972.
15. **Bourdoncle, F.** *Efficient Chaotic Iteration Strategies with Widenings.* FMPA 1993.（WTO）
16. **Havlak, P.** *Nesting of Reducible and Irreducible Loops.* TOPLAS 19(4), 1997.
17. **Ramalingam, G.** *On Loops, Dominators, and Dominance Frontiers.* TOPLAS 24(5), 2002.
18. **Horwitz, Demers, Teitelbaum.** *An Efficient General Iterative Algorithm for Dataflow Analysis.* Acta Informatica 24, 1987.

#### 机制 II：等价性管理

19. **Robinson, J. A.** *A Machine-Oriented Logic Based on the Resolution Principle.* JACM 12(1), 1965.
20. **Damas & Milner.** *Principal Type-Schemes for Functional Programs.* POPL 1982.
21. **Pottier & Rémy.** *The Essence of ML Type Inference.* In *Advanced Topics in Types and Programming Languages*, 2005.
22. **Vytiniotis, Peyton Jones, Schrijvers, Sulzmann.** *OutsideIn(X): Modular Type Inference with Local Assumptions.* JFP 21, 2011.
23. **Dunfield & Krishnaswami.** *Bidirectional Typing.* ACM CSUR 54(5), 2021.
24. **Steensgaard, B.** *Points-to Analysis in Almost Linear Time.* POPL 1996.
25. **Andersen, L. O.** *Program Analysis and Specialization for the C Programming Language.* PhD Thesis, DIKU, 1994.
26. **Hardekopf & Lin.** *The Ant and the Grasshopper: Fast and Accurate Pointer Analysis for Millions of Lines of Code.* PLDI 2007.（在线环折叠）
27. **Pearce, Kelly, Hankin.** *Online Cycle Detection and Difference Propagation for Pointer Analysis.* SCAM 2003.
28. **Alpern, Wegman, Zadeck.** *Detecting Equality of Variables in Programs.* POPL 1988.（**乐观 GVN = 划分精化**）
29. **Downey, Sethi, Tarjan.** *Variations on the Common Subexpression Problem.* JACM 27(4), 1980.（同余闭包）
30. **Rosen, Wegman, Zadeck.** *Global Value Numbers and Redundant Computations.* POPL 1988.
31. **Hopcroft, J.** *An n log n Algorithm for Minimizing States in a Finite Automaton.* 1971.（与 AWZ 对照阅读）
32. **Tate et al.** *Equality Saturation: A New Approach to Optimization.* POPL 2009.
33. **Willsey et al.** *egg: Fast and Extensible Equality Saturation.* POPL 2021.
34. **Fallin, C.** *Cranelift's ægraph: Acyclic E-graphs for Efficient Optimization.* 2023.
35. **Goto, E.** *Monocopy and Associative Algorithms in an Extended Lisp.* 1974.（hash-consing 命名来源）
36. **Filliâtre & Conchon.** *Type-Safe Modular Hash-Consing.* ML Workshop 2006.
37. **Bryant, R.** *Graph-Based Algorithms for Boolean Function Manipulation.* IEEE TC 35(8), 1986.（BDD）
38. **Leroy, X.** *Formal Verification of a Realistic Compiler.* CACM 52(7), 2009.
39. **Leroy, X.** *A Formally Verified Compiler Back-end.* JAR 43, 2009.（**模拟关系的完整技术处理**）
40. **Necula, G.** *Translation Validation for an Optimizing Compiler.* PLDI 2000.
41. **Lopes et al.** *Alive2: Bounded Translation Validation for LLVM.* PLDI 2021.
42. **Lee et al.** *Taming Undefined Behavior in LLVM.* PLDI 2017.（为什么必须用细化而非等价）
43. **Yang et al.** *Finding and Understanding Bugs in C Compilers.* PLDI 2011.（Csmith）
44. **Kumar et al.** *CakeML: A Verified Implementation of ML.* POPL 2014.
45. **Sangiorgi, D.** *Introduction to Bisimulation and Coinduction.* Cambridge, 2011.

#### 机制 III：表示变换

46. **Cytron et al.** *Efficiently Computing Static Single Assignment Form and the Control Dependence Graph.* TOPLAS 13(4), 1991.
47. **Braun et al.** *Simple and Efficient Construction of Static Single Assignment Form.* CC 2013.（惰性 SSA）
48. **Wegman & Zadeck.** *Constant Propagation with Conditional Branches.* TOPLAS 13(2), 1991.（SCCP）
49. **Cooper, Harvey, Kennedy.** *A Simple, Fast Dominance Algorithm.* 2001.
50. **Lengauer & Tarjan.** *A Fast Algorithm for Finding Dominators in a Flowgraph.* TOPLAS 1(1), 1979.
51. **Sreedhar et al.** *Translating Out of Static Single Assignment Form.* SAS 1999.
52. **Boissinot et al.** *Revisiting Out-of-SSA Translation for Correctness, Code Quality, and Efficiency.* CGO 2009.
53. **Hack, S.** *Register Allocation for Programs in SSA Form.* PhD Thesis, Karlsruhe, 2007.（弦图结论）
54. **Pereira & Palsberg.** *Register Allocation via Coloring of Chordal Graphs.* APLAS 2005.
55. **Rastello & Bouchez Tichadou (eds.).** *SSA-based Compiler Design.* Springer, 2022.（免费在线；SSA 百科全书）
56. **Reynolds, J.** *Definitional Interpreters for Higher-Order Programming Languages.* 1972.（去函数化出处）
57. **Appel, A.** *Compiling with Continuations.* Cambridge, 1992.
58. **Appel, A.** *SSA is Functional Programming.* SIGPLAN Notices 33(4), 1998.
59. **Kelsey, R.** *A Correspondence between Continuation Passing Style and Static Single Assignment Form.* IR Workshop 1995.
60. **Danvy & Nielsen.** *Defunctionalization at Work.* PPDP 2001.
61. **Flanagan et al.** *The Essence of Compiling with Continuations.* PLDI 1993.（ANF）
62. **Maranget, L.** *Compiling Pattern Matching to Good Decision Trees.* ML Workshop 2008.（**必读；与子集构造对照**）
63. **Maranget, L.** *Warnings for Pattern Matching.* JFP 17(3), 2007.
64. **Le Fessant & Maranget.** *Optimizing Pattern Matching.* ICFP 2001.（回溯自动机 vs 判定树）
65. **Augustsson, L.** *Compiling Pattern Matching.* FPCA 1985.
66. **Cohen, N.** *Type-Extension Type Tests Can Be Performed in Constant Time.* TOPLAS 13(4), 1991.
67. **Alpern, Cocchi, Grove et al.** *Efficient Implementation of Java Interfaces: Invokeinterface Considered Harmless.* OOPSLA 2001.
68. **Feautrier, P.** *Dataflow Analysis of Array and Scalar References.* IJPP 20(1), 1991.
69. **Feautrier, P.** *Some Efficient Solutions to the Affine Scheduling Problem.* IJPP 21, 1992.
70. **Bondhugula et al.** *A Practical Automatic Polyhedral Parallelizer and Locality Optimizer.* PLDI 2008.（Pluto）
71. **Bastoul, C.** *Code Generation in the Polyhedral Model Is Easier Than You Think.* PACT 2004.（CLooG）
72. **Verdoolaege, S.** *isl: An Integer Set Library for the Polyhedral Model.* ICMS 2010.
73. **Grosser, Groesslinger, Lengauer.** *Polly — Performing Polyhedral Optimizations on a Low-Level Intermediate Representation.* PPL 22(4), 2012.
74. **Lattner et al.** *MLIR: Scaling Compiler Infrastructure for Domain Specific Computation.* CGO 2021.
75. **Matsakis, N.** *Introducing MIR.* Rust Blog, 2016.（为什么借用检查必须在 MIR 而非 LLVM IR 上做）
76. **Groff & Lattner.** *Swift's High-Level IR (SIL).* LLVM Developers' Meeting 2015.
77. **Allen & Kennedy.** *Optimizing Compilers for Modern Architectures.* Morgan Kaufmann, 2001.

#### 机制 IV：特化与摊销

78. **Futamura, Y.** *Partial Evaluation of Computation Process — An Approach to a Compiler-Compiler.* 1971.
79. **Jones, Gomard, Sestoft.** *Partial Evaluation and Automatic Program Generation.* Prentice Hall, 1993.（免费在线）
80. **Taha & Sheard.** *MetaML and Multi-stage Programming with Explicit Annotations.* TCS 2000.
81. **Rompf & Odersky.** *Lightweight Modular Staging.* GPCE 2010.
82. **Würthinger et al.** *One VM to Rule Them All.* Onward! 2013.（Truffle = 第一投影）
83. **Kell, S.** *In Search of Types.* Onward! 2014.
84. **Aho & Johnson.** *Optimal Code Generation for Expression Trees.* JACM 23(3), 1976.
85. **Sethi & Ullman.** *The Generation of Optimal Code for Arithmetic Expressions.* JACM 17(4), 1970.
86. **Aho, Ganapathi, Tjiang.** *Code Generation Using Tree Matching and Dynamic Programming.* TOPLAS 11(4), 1989.（twig）
87. **Fraser, Hanson, Proebsting.** *Engineering a Simple, Efficient Code Generator Generator.* LOPLAS 1(3), 1992.（**iburg：为什么不确定化是对的**）
88. **Hoffmann & O'Donnell.** *Pattern Matching in Trees.* JACM 29(1), 1982.（树 NFA→DFA）
89. **Koes & Goldstein.** *Near-Optimal Instruction Selection on DAGs.* CGO 2008.
90. **Eckstein, König, Scholz.** *Code Instruction Selection Based on SSA-Graphs.* SCOPES 2003.（PBQP）
91. **Acar, Blelloch, Harper.** *Adaptive Functional Programming.* POPL 2002.
92. **Hammer et al.** *Adapton: Composable, Demand-Driven Incremental Computation.* PLDI 2014.
93. **Brunsfeld, M.** *Tree-sitter: An Incremental Parsing System.* 2018.
94. **Erdweg, Bracevac, Kuci et al.** *A Co-contextual Formulation of Type Rules and Its Application to Incremental Type Checking.* OOPSLA 2015.
95. **Szabó, Erdweg, Voelter.** *IncA: A DSL for the Definition of Incremental Program Analyses.* ASE 2016.
96. **Hölzle, Chambers, Ungar.** *Optimizing Dynamically-Typed Object-Oriented Languages With Polymorphic Inline Caches.* ECOOP 1991.
97. **Hölzle, Chambers, Ungar.** *Debugging Optimized Code with Dynamic Deoptimization.* PLDI 1992.（去优化）
98. **Gal et al.** *Trace-based Just-in-Time Type Specialization for Dynamic Languages.* PLDI 2009.
99. **Parr, Harwell, Fisher.** *Adaptive LL(∗) Parsing: The Power of Dynamic Analysis.* OOPSLA 2014.（**与 §18 对照阅读**）
100. **Parr & Fisher.** *LL(∗): The Foundation of the ANTLR Parser Generator.* PLDI 2011.
101. **Scott & Johnstone.** *GLL Parsing.* LDTA 2009.（**与 e-graph 对照阅读**）

#### 机制 V：归约、图问题、搜索与分层

102. **Chaitin, G.** *Register Allocation and Spilling via Graph Coloring.* CC 1982.（NP-hard 归约）
103. **Briggs, Cooper, Torczon.** *Improvements to Graph Coloring Register Allocation.* TOPLAS 16(3), 1994.
104. **George & Appel.** *Iterated Register Coalescing.* TOPLAS 18(3), 1996.
105. **Poletto & Sarkar.** *Linear Scan Register Allocation.* TOPLAS 21(5), 1999.
106. **Bouchez, Darte, Rastello.** *On the Complexity of Register Coalescing.* CGO 2007.
107. **Bouchez, Darte, Rastello.** *On the Complexity of Spill Everywhere Under SSA Form.* LCTES 2007.
108. **Rau, B.** *Iterative Modulo Scheduling.* MICRO 1994.
109. **Knoop, Rüthing, Steffen.** *Lazy Code Motion.* PLDI 1992.
110. **Cai & Xue.** *Optimal and Efficient Speculation-Based Partial Redundancy Elimination.* CGO 2003.（最小割）
111. **Pettis & Hansen.** *Profile Guided Code Positioning.* PLDI 1990.
112. **Newell & Pupyrev.** *Improved Basic Block Reordering.* IEEE TC 2020.（ext-TSP / BOLT）
113. **Massalin, H.** *Superoptimizer: A Look at the Smallest Program.* ASPLOS 1987.
114. **Schkufza, Sharma, Aiken.** *Stochastic Superoptimization.* ASPLOS 2013.（STOKE）
115. **Sasnauskas et al.** *Souper: A Synthesizing Superoptimizer.* arXiv 2017.
116. **Ragan-Kelley et al.** *Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation.* PLDI 2013.
117. **Chen et al.** *TVM: An Automated End-to-End Optimizing Compiler for Deep Learning.* OSDI 2018.
118. **Zheng et al.** *Ansor: Generating High-Performance Tensor Programs for Deep Learning.* OSDI 2020.
119. **Mendis et al.** *Ithemal: Accurate, Portable and Fast Basic Block Throughput Estimation using Deep Neural Networks.* ICML 2019.
120. **Trofin et al.** *MLGO: A Machine Learning Guided Compiler Optimizations Framework.* arXiv 2021.
121. **Sarkar, Waddell, Dybvig.** *A Nanopass Infrastructure for Compiler Education.* ICFP 2004.
122. **Keep & Dybvig.** *A Nanopass Framework for Commercial Compiler Development.* ICFP 2013.
123. **Matsakis, N.** *Responsive Compilers* / rustc dev guide: *Queries: demand-driven compilation*.

#### 小锤与理论边界

124. **Baeza-Yates & Gonnet.** *A New Approach to Text Searching.* CACM 35(10), 1992.（Shift-Or）
125. **Myers, G.** *A Fast Bit-Vector Algorithm for Approximate String Matching Based on Dynamic Programming.* JACM 46(3), 1999.
126. **Navarro & Raffinot.** *Flexible Pattern Matching in Strings.* Cambridge, 2002.
127. **Wang et al.** *Hyperscan: A Fast Multi-pattern Regex Matcher for Modern CPUs.* NSDI 2019.
128. **Langdale & Lemire.** *Parsing Gigabytes of JSON per Second.* VLDB J. 28, 2019.（simdjson）
129. **Tofte & Talpin.** *Region-Based Memory Management.* Information and Computation 132(2), 1997.
130. **Grossman et al.** *Region-Based Memory Management in Cyclone.* PLDI 2002.
131. **Matsakis, N.** *Non-Lexical Lifetimes (NLL)*, RFC 2094；以及 *Polonius* 设计笔记。
132. **Rice, H. G.** *Classes of Recursively Enumerable Sets and Their Decision Problems.* TAMS 74, 1953.
133. **Proebsting, T.** *Least-Cost Instruction Selection in DAGs is NP-Complete.* 1998.
134. **Van Horn & Mairson.** *Deciding kCFA is Complete for EXPTIME.* ICFP 2008.

#### 教科书

135. **Aho, Lam, Sethi, Ullman.** *Compilers: Principles, Techniques, and Tools*, 2nd ed.（龙书；第 8–12 章）
136. **Cooper & Torczon.** *Engineering a Compiler*, 3rd ed.（后端讲解优于龙书）
137. **Muchnick, S.** *Advanced Compiler Design and Implementation.* Morgan Kaufmann, 1997.
138. **Appel, A.** *Modern Compiler Implementation in ML.*（SSA、指令选择、寄存器分配的简洁处理）

---

## 收束

**前端的锤子是 NFA → DFA：一个精确的、多项式的、消除不确定性的构造。**

**后端的主锤是格上的单调不动点迭代：一个故意不精确的、保守的、逼近真理的构造。**

**而它们是同一把锤子**——子集构造就是幂集格上的最小不动点。差别只在于：

- 前端的问题**可判定**，所以追求"精确"，敌人是**效率**（$2^n$），武器是确定化、最小化、压缩、惰性；
- 后端的问题**不可判定或 NP-hard**，所以只能追求"保守且够好"，敌人是**精度**和**代价模型不可知**，武器是抽象、启发式、换表示、以及最终——**去看真实的执行**。

把这把主锤摊开，就是本文的五种机制：

**① 在归纳结构上做计算。** 结构无环就折叠一遍；有环就迭代到不动点；用 SCC 把环隔离出来，让大部分计算退化为折叠。子集构造、LR 项目集、数据流分析、FIRST/FOLLOW、支配关系、类型推导、e-graph rebuild，做的都是这一件事，区别只在于格和图不同。

**② 管理等价性。** 判定等价（合一、划分精化、同余闭包）、表示等价（hash-consing、规范化、e-graph）、证明等价（模拟关系、SMT、差分测试）。前两者决定编译器**算得快不快**，后者决定它**算得对不对**。

**③ 换表示。** DFA、LR 自动机、SSA、CPS、状态机、判定树、多面体、弦图、E-graph、多层 dialect，每一次都是"用一次不可逆的信息重组，换掉一整类分析"。最漂亮的两条结构定理（活前缀构成正则语言、SSA 干扰图是弦图）都属于这一类。

**④ 特化并摊销。** 偏求值是它的完整理论（编译本身就是对解释器的偏求值）。常量折叠、内联、单态化、宏、JIT、PIC、lazy DFA、查询式架构、构建系统缓存，都是它在不同粒度上的实例。它永恒的难题是终止性（泛化 = 加宽 = 限制 $k$），以及猜错时的退路。

**⑤ 归约到已解决的问题，并分层。** 每一代编译器的"归约目标"都是那一代最强的通用求解技术。归约的代价永远是信息丢失，而现代编译器的主要演进方向就是**推迟丢失**。

**贯穿全部的是三条元原则：**

**迭代到不动点。**
**换一个使问题变简单的表示。**
**决定何时承诺、何时丢弃信息，并为承诺出错准备一条可检测的退路。**

最后一条最难，也最重要。它解释了为什么 `SLR → LALR → LR(1)`、`SLL → LL`、`CHA → PIC`、`Tier-1 → Tier-N JIT`、`合一 → 包含约束`、`折叠 → 不动点`、`AOT → JIT + deopt` 这些看起来毫不相干的阶梯，其实是同一条阶梯。它也解释了为什么 **PEG 的有序选择**、**贪心窥孔优化**、**上下文不敏感的指向分析**这三样东西的共同缺陷并不是"不够精确"，而是：

**它们失败的时候，你无从知晓。**
