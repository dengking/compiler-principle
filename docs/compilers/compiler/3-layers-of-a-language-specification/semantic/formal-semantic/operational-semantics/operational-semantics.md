# 操作语义：给程序写一份"执行说明书"

> 程序到底"意味着"什么？操作语义（Operational Semantics）的回答是：**看它怎么一步步运行。**

---

## 一、从一道小学算术题说起

假设你是一位小学数学老师，正在批改这道题：

```
(1 + 2) × (3 + 4) = ?
```

**小明**的作业是这样写的：

```
  (1 + 2) × (3 + 4)
= 3 × (3 + 4)
= 3 × 7
= 21
```

**小红**只写了一行：

```
(1 + 2) × (3 + 4) = 21
```

如果有人问"小红是怎么得到 21 的"，她会这样解释：

> "要算一个乘法，我先把左边算出来，是 3；再把右边算出来，是 7；然后 3 乘 7 等于 21。"

两人答案相同，描述"计算"的方式却不一样：

- **小明**展示的是**每一小步**怎么变：每次只做一个最基本的运算，把式子改写成一个更简单的式子，直到无法再化简。
- **小红**给出的是**整体推理**：一个大式子的结果，由它各个部分的结果组合而成。

再看第三位同学**小刚**，他是这么写的：

```
  (1 + 2) × (3 + 4)
= (1 + 2) × 7
= 3 × 7
= 21
```

他先算了右边。在纯算术里，先算哪边都不影响结果。但如果把题目换成"两个人共用一个计数器，各自加一再相乘"，计算顺序就会改变答案。这时老师就必须规定：**先算左边，还是先算右边？**

这个课堂场景已经包含了操作语义的几个核心问题：

| 课堂上的现象 | 操作语义中的概念 |
|---|---|
| 小明一步一步改写式子 | 小步语义（Small-step Semantics） |
| 小红由部分结果拼出整体结果 | 大步语义（Big-step Semantics） |
| 老师规定"每一步只能做什么" | 推导规则（Inference Rules） |
| 先算左边还是右边 | 求值顺序（Evaluation Order） |
| 21 不能再化简了 | 值（Value） |

操作语义做的事，就是**把"老师的批改标准"写成严格的数学规则**，让"程序怎么运行"这件事没有歧义。

---

## 二、为什么需要"语义"

### 2.1 语法与语义

一门编程语言有两个层面：

- **语法（Syntax）**：什么样的文本是合法的程序。例如 `x = x + 1;` 在 C 里是合法的，`x + = 1 x;` 不是。语法通常用 **BNF（Backus–Naur Form）** 描述，已经有很成熟的工具。
- **语义（Semantics）**：一段合法的程序**是什么意思**、运行起来会**发生什么**。

语法的问题基本已经解决，语义却常常只写在自然语言文档里。自然语言有歧义，例如：

- C 语言中 `i = i++ + ++i;` 的结果是什么？（答案：未定义行为）
- JavaScript 中 `[] + {}` 和 `{} + []` 为什么结果不同？
- 函数参数是先求值再传入，还是用到时才求值？

要精确回答这些问题，需要一套**形式语义（Formal Semantics）**。

### 2.2 形式语义的三大流派

用"菜谱"打个比方，有三种描述一道菜的方式：

| 流派 | 英文 | 菜谱比喻 | 关注点 |
|---|---|---|---|
| **操作语义** | Operational Semantics | 写清楚"第一步切菜、第二步热油……" | 程序**如何执行** |
| **指称语义** | Denotational Semantics | 说明"这道菜就是某种味道与营养的组合" | 程序**对应什么数学对象**（通常是函数） |
| **公理语义** | Axiomatic Semantics | 承诺"按此做完，菜一定是熟的、咸度适中" | 程序执行前后满足什么**逻辑性质**（如 Hoare 逻辑） |

三者各有用途。其中**操作语义最接近程序员的直觉**：它描述的就是一台抽象机器怎样一步步执行程序，也最容易直接改写成解释器。

---

## 三、一门玩具语言：算术表达式

我们从最简单的语言开始，它只有数字、加法和乘法。

### 3.1 抽象语法（Abstract Syntax）

```
e ::= n             (数字字面量, numeral)
    | e₁ + e₂       (加法)
    | e₁ × e₂       (乘法)
```

这里的 `e` 是**元变量（Metavariable）**，代表任意一个表达式；`n` 代表任意一个整数。我们讨论的是**抽象语法树（Abstract Syntax Tree, AST）**，因此不需要关心括号和优先级，它们属于具体语法（Concrete Syntax）的问题。

**值（Value）** 是计算的终点，在这门语言里就是数字：

```
v ::= n
```

### 3.2 推导规则：写下"老师的批改标准"

操作语义用 **推导规则（Inference Rule）** 来定义，形式如下：

```
   前提₁    前提₂    ...         (premises)
  ─────────────────────────  [规则名]
           结论                  (conclusion)
```

意思是：**如果横线上方的前提都成立，那么横线下方的结论成立。** 没有前提的规则称为**公理（Axiom）**。

这种写法源自逻辑学中的**自然演绎（Natural Deduction）**。

---

## 四、小步语义：小明的做法

**小步语义（Small-step Semantics）**，又称**结构化操作语义（Structural Operational Semantics, SOS）**，由 Gordon Plotkin 于 1981 年系统提出。它定义一个**单步归约关系（One-step Reduction Relation）**：

```
e → e'      读作"e 一步归约到 e'"
```

### 4.1 加法的规则

```
                  n = n₁ + n₂
  ────────────────────────────────  [E-Add]
          n₁ + n₂  →  n


            e₁ → e₁'
  ────────────────────────────────  [E-AddL]
        e₁ + e₂  →  e₁' + e₂


            e₂ → e₂'
  ────────────────────────────────  [E-AddR]
        v₁ + e₂  →  v₁ + e₂'
```

逐条解释：

- **[E-Add]**：两边都是数字时，直接相加。这一步真正完成了计算，这类规则称为**计算规则（Computation Rule）**，被改写的部分称为**可归约式（Redex，reducible expression）**。
- **[E-AddL]**：左边还能化简时，先化简左边。
- **[E-AddR]**：**左边已经是值 `v₁`** 时，才化简右边。

后两条规则只负责"往子表达式里找可以计算的地方"，称为**同余规则（Congruence Rules）**。

**求值顺序就体现在这里。** [E-AddR] 要求左边是值 `v₁`，而不是任意表达式 `e₁`，这就规定了"先左后右"。小刚那种先算右边的做法，在这套规则下推不出来。

乘法的规则完全类似（[E-Mul]、[E-MulL]、[E-MulR]），不再重复。

### 4.2 推导树：为什么这一步是合法的

小明的第一步 `(1+2) × (3+4) → 3 × (3+4)` 有严格的依据，可以写成一棵**推导树（Derivation Tree）**：

```
              3 = 1 + 2
         ─────────────────── [E-Add]
           1 + 2  →  3
  ──────────────────────────────────── [E-MulL]
   (1+2) × (3+4)  →  3 × (3+4)
```

从叶子往根读：`1+2 → 3` 由 [E-Add] 得到；在此基础上，由 [E-MulL] 得出整个式子的一步归约。

### 4.3 多步归约

把单步归约连起来，就得到**多步归约（Multi-step Reduction）** `→*`。它是 `→` 的**自反传递闭包（Reflexive-Transitive Closure）**，表示"零步或多步"：

```
(1+2) × (3+4)  →  3 × (3+4)  →  3 × 7  →  21

所以  (1+2) × (3+4)  →*  21
```

当一个表达式无法再归约时，称它处于**范式（Normal Form）**。在设计良好的语言里，范式应该就是值。

### 4.4 把规则翻译成代码

操作语义可以几乎逐行翻译成解释器。下面是一个 Python 版本：

```python
from dataclasses import dataclass

@dataclass
class Num:  n: int
@dataclass
class Add:  l: object; r: object
@dataclass
class Mul:  l: object; r: object

def is_value(e):
    return isinstance(e, Num)

def step(e):
    """单步归约 e → e'；若无法归约则返回 None"""
    if isinstance(e, (Add, Mul)):
        op = (lambda a, b: a + b) if isinstance(e, Add) else (lambda a, b: a * b)
        Ctor = type(e)
        if is_value(e.l) and is_value(e.r):          # [E-Add] / [E-Mul]
            return Num(op(e.l.n, e.r.n))
        if not is_value(e.l):                        # [E-AddL] / [E-MulL]
            return Ctor(step(e.l), e.r)
        return Ctor(e.l, step(e.r))                  # [E-AddR] / [E-MulR]
    return None                                      # 值，无法继续归约

def run(e):
    """多步归约 →*，打印每一步"""
    while e is not None:
        print(e)
        e = step(e)

run(Mul(Add(Num(1), Num(2)), Add(Num(3), Num(4))))
```

代码中的每个分支都对应一条推导规则。这也是操作语义在工程上很受欢迎的原因：**规格说明本身就几乎是一个参考实现。**

---

## 五、大步语义：小红的做法

**大步语义（Big-step Semantics）**，又称**自然语义（Natural Semantics）**，由 Gilles Kahn 于 1987 年提出。它不描述中间过程，直接定义表达式与最终结果之间的**求值关系（Evaluation Relation）**：

```
e ⇓ v       读作"e 求值得到 v"
```

### 5.1 规则

```
  ──────────  [B-Num]
    n ⇓ n


    e₁ ⇓ n₁      e₂ ⇓ n₂      n = n₁ + n₂
  ─────────────────────────────────────────  [B-Add]
                e₁ + e₂ ⇓ n
```

这与小红的口头解释一致："要算 `e₁ + e₂`，先算出 `e₁` 得 `n₁`，再算出 `e₂` 得 `n₂`，然后相加。"

### 5.2 推导树

```
  1⇓1  2⇓2              3⇓3  4⇓4
  ───────── [B-Add]     ───────── [B-Add]
   1+2 ⇓ 3               3+4 ⇓ 7
  ─────────────────────────────────── [B-Mul]
        (1+2) × (3+4) ⇓ 21
```

一棵树就给出了完整答案。对应的代码就是最常见的**递归求值器（Recursive Evaluator）**：

```python
def eval_(e):
    if isinstance(e, Num): return e.n                     # [B-Num]
    if isinstance(e, Add): return eval_(e.l) + eval_(e.r) # [B-Add]
    if isinstance(e, Mul): return eval_(e.l) * eval_(e.r) # [B-Mul]
```

大多数人写的第一个解释器，用的其实就是大步语义。

---

## 六、加入状态：一门命令式语言 IMP

纯算术没有副作用。真实的程序有变量和赋值，计算会**改变状态**。教科书常用的小型命令式语言叫 **IMP**：

```
a ::= n | x | a₁ + a₂ | a₁ × a₂                    (算术表达式)
b ::= true | false | a₁ ≤ a₂ | ¬b | b₁ ∧ b₂         (布尔表达式)
c ::= skip                                          (空语句)
    | x := a                                        (赋值)
    | c₁ ; c₂                                       (顺序执行)
    | if b then c₁ else c₂                          (条件)
    | while b do c                                  (循环)
```

### 6.1 状态与格局

**状态（State / Store）** `σ` 是从变量到整数的映射，例如 `σ = {x ↦ 3, y ↦ 5}`。
记号 `σ[x ↦ n]` 表示"把 `σ` 中 `x` 的值改成 `n`，其余不变"。

程序执行时需要同时记录"还剩什么代码要执行"和"当前内存是什么样"，两者组成的二元组称为**格局（Configuration）**：

```
⟨c, σ⟩
```

### 6.2 IMP 的小步语义

为简洁起见，这里假设表达式的求值 `⟨a, σ⟩ ⇓ n` 已用大步方式定义好，只对命令采用小步语义：

```
          ⟨a, σ⟩ ⇓ n
  ─────────────────────────────────  [Assign]
   ⟨x := a, σ⟩ → ⟨skip, σ[x ↦ n]⟩


  ───────────────────────────────  [Seq-Skip]
   ⟨skip ; c₂, σ⟩ → ⟨c₂, σ⟩


         ⟨c₁, σ⟩ → ⟨c₁', σ'⟩
  ─────────────────────────────────────  [Seq]
   ⟨c₁ ; c₂, σ⟩ → ⟨c₁' ; c₂, σ'⟩


          ⟨b, σ⟩ ⇓ true
  ─────────────────────────────────────────────  [If-True]
   ⟨if b then c₁ else c₂, σ⟩ → ⟨c₁, σ⟩

  （[If-False] 对称）


  ─────────────────────────────────────────────────────────────────  [While]
   ⟨while b do c, σ⟩ → ⟨if b then (c ; while b do c) else skip, σ⟩
```

**[While] 规则的思路是展开（Unfolding）**：一个 while 循环等价于"判断一次条件，若成立就执行一遍循环体，然后再回到这个循环"。循环的含义被归结为条件语句加上自身。

### 6.3 一次执行轨迹

运行 `x := 0 ; while x ≤ 1 do x := x + 1`，记 `W = while x ≤ 1 do x := x + 1`：

```
  ⟨x := 0 ; W,                                 {}      ⟩
→ ⟨skip ; W,                                   {x↦0}   ⟩   [Seq]+[Assign]
→ ⟨W,                                          {x↦0}   ⟩   [Seq-Skip]
→ ⟨if x≤1 then (x:=x+1 ; W) else skip,         {x↦0}   ⟩   [While]
→ ⟨x := x+1 ; W,                               {x↦0}   ⟩   [If-True]
→ ⟨skip ; W,                                   {x↦1}   ⟩   [Seq]+[Assign]
→ ⟨W,                                          {x↦1}   ⟩
→ ...                                                       (再循环一次)
→ ⟨W,                                          {x↦2}   ⟩
→ ⟨if x≤1 then (x:=x+1 ; W) else skip,         {x↦2}   ⟩
→ ⟨skip,                                       {x↦2}   ⟩   [If-False]
```

这一串格局序列称为**执行轨迹（Execution Trace）**。它就像调试器的单步执行，只不过每一步都有数学规则作为依据。

### 6.4 IMP 的大步语义（对比）

```
    ⟨b, σ⟩ ⇓ false
  ─────────────────────────  [B-WhileFalse]
   ⟨while b do c, σ⟩ ⇓ σ


   ⟨b, σ⟩ ⇓ true    ⟨c, σ⟩ ⇓ σ'    ⟨while b do c, σ'⟩ ⇓ σ''
  ──────────────────────────────────────────────────────────────  [B-WhileTrue]
                   ⟨while b do c, σ⟩ ⇓ σ''
```

大步语义直接把"初始状态"映射到"最终状态"。

---

## 七、大步与小步：怎么选

两种风格各有长处，主要差别体现在下面几种情形。

### 7.1 不终止（Non-termination）

考虑 `while true do skip`：

- **小步语义**会产生一条**无限的归约序列**，能清楚地刻画"程序一直在运行"。
- **大步语义**中**不存在任何推导树**能得出结果。问题在于，一个出错卡死的程序同样没有推导树。所以大步语义**无法区分"死循环"和"出错"**。

### 7.2 并发（Concurrency）

假设加入并行组合 `c₁ ∥ c₂`。小步语义可以很自然地描述**交错执行（Interleaving）**：

```
       ⟨c₁, σ⟩ → ⟨c₁', σ'⟩                         ⟨c₂, σ⟩ → ⟨c₂', σ'⟩
  ───────────────────────────────────        ───────────────────────────────────
   ⟨c₁ ∥ c₂, σ⟩ → ⟨c₁' ∥ c₂, σ'⟩               ⟨c₁ ∥ c₂, σ⟩ → ⟨c₁ ∥ c₂', σ'⟩
```

每一步非确定地选一个线程向前推进。大步语义把每个子程序当作一次性执行完的整体，很难表达"执行到一半被另一个线程插入"。

### 7.3 对比总结

| 维度 | 小步语义 (Small-step / SOS) | 大步语义 (Big-step / Natural) |
|---|---|---|
| 关系形式 | `e → e'` | `e ⇓ v` |
| 粒度 | 单步，可观察中间状态 | 整体，只关心最终结果 |
| 不终止 vs 出错 | 可区分 | 难以区分 |
| 并发与交错 | 自然 | 困难 |
| 规则数量 | 较多（需要同余规则） | 较少，更简洁 |
| 对应的实现 | 单步解释器、抽象机 | 递归求值器 |
| 典型用途 | 类型安全证明、并发 | 编译器正确性证明、快速原型 |

---

## 八、操作语义能证明什么

有了精确的语义，就可以对语言**本身**做数学证明。

### 8.1 确定性（Determinism）

> 若 `e → e'` 且 `e → e''`，则 `e' = e''`。

我们的算术语言是确定的，因为 [E-AddR] 要求左边已是值，任何时刻最多只有一条规则适用。加入 `∥` 后，确定性就不再成立。

### 8.2 卡住状态（Stuck State）

如果语言里同时有布尔值和数字，那么 `true + 1` 怎么办？没有任何规则能处理它，它也不是值。这样的表达式称为**卡住（Stuck）**。

卡住状态在形式上描述了**运行时错误（Runtime Error）**，例如 Python 的 `TypeError` 或 C 的未定义行为。

### 8.3 类型安全 = 进展 + 保持

Robin Milner 有一句名言：

> **"Well-typed programs cannot go wrong."**（类型正确的程序不会出错。）

借助操作语义，这句话可以精确表述为两个定理（Wright & Felleisen, 1994）：

- **进展（Progress）**：如果 `⊢ e : T`（e 类型正确），那么 e 要么是值，要么存在 `e'` 使得 `e → e'`。也就是说，类型正确的程序**不会卡住**。
- **保持（Preservation / Subject Reduction）**：如果 `⊢ e : T` 且 `e → e'`，那么 `⊢ e' : T`。也就是说，**走一步之后类型依然正确**。

两者合起来，用**数学归纳法（Induction）**就能证明：类型正确的程序在任意多步之后都不会卡住。这就是**类型安全（Type Safety / Type Soundness）**。

这个证明完全依赖小步语义，因为它需要谈论"每一步"。

---

## 九、更进一步

### 9.1 求值上下文（Evaluation Contexts）

前面的同余规则（[E-AddL]、[E-AddR]……）写起来很繁琐。Matthias Felleisen 提出用**求值上下文**统一处理：

```
E ::= [ ]  |  E + e  |  v + E  |  E × e  |  v × E
```

`E` 是一个"带洞的表达式"，`[ ]` 是**洞（Hole）**，`E[r]` 表示把 `r` 填进洞里。于是所有同余规则可以合并成一条：

```
          r ⇝ r'
  ───────────────────  [Context]
     E[r] → E[r']
```

这种风格称为**归约语义（Reduction Semantics）**。它把"在哪里算"（由上下文 E 决定）和"怎么算"（由 `⇝` 决定）分开。求值顺序完全由 `E` 的定义决定：`v + E` 表示必须先把左边算成值。

更重要的是，有了显式的上下文，就能定义 `call/cc`、异常、`async/await` 等**控制操作（Control Operators）**，因为"抓住当前上下文"就是在抓住**续延（Continuation）**。

### 9.2 λ 演算

函数式语言的核心是 **λ 演算（Lambda Calculus）**。它在**传值调用（Call-by-Value）**下的核心规则只有一条 **β 归约（β-reduction）**：

```
  ──────────────────────────  [E-AppAbs]
   (λx. e) v  →  e[v / x]
```

`e[v/x]` 表示**代换（Substitution）**：把 e 中的 x 替换为 v。

注意这里要求参数是值 `v`，所以参数必须先求值。如果改成任意表达式 `e₂`，就得到**传名调用（Call-by-Name）**，Haskell 的惰性求值正是基于它的变体**传需调用（Call-by-Need）**。**这两种求值策略的差别，在规则上只是一个元变量的区别。** 这是操作语义精确性的一个直观体现。

### 9.3 抽象机（Abstract Machines）

小步语义每一步都要从树根往下找 redex，效率很低。**抽象机**把"上下文"显式地存成数据结构（栈、环境等），使每一步只需常数时间。经典例子有：

- **SECD 机**（Landin, 1964）
- **CEK 机**（Control, Environment, Kontinuation；Felleisen & Friedman）
- **Krivine 机**（用于传名调用）

可以证明抽象机与小步语义等价。这样就从数学规格出发，一步步推导出可实现的执行模型，这也是**虚拟机（Virtual Machine）**设计的理论基础。

---

## 十、操作语义在现实中的应用

操作语义早已走出教科书，被用于很多工业级项目：

- **WebAssembly**：官方规范直接用小步归约语义书写，并已在 Isabelle 中完成机械化验证。它是少数从一开始就带有完整形式语义的主流语言。
- **CompCert**：经过形式化验证的 C 编译器（Coq 实现）。它为源语言、各层中间语言和汇编都定义了操作语义，并证明编译前后**语义保持（Semantic Preservation）**。
- **K Framework**：基于重写逻辑的语义框架，已为 C（KCC）、Java、JavaScript、以太坊虚拟机（KEVM）等定义了完整语义，可以直接生成解释器和验证器。
- **PLT Redex**：Racket 中的领域专用语言，用于编写、运行和随机测试归约语义。
- **证明助手（Proof Assistants）**：在 Coq / Rocq、Isabelle、Lean、Agda 中把语义写成**归纳定义（Inductive Definition）**，让机器检查类型安全等证明，这一做法称为**机械化元理论（Mechanized Metatheory）**。

---

## 十一、小结

回到那间教室：

- 操作语义的核心，是把"计算"描述为**一台抽象机器上格局的变化**。
- **小步语义**像小明，一次只走一步，适合刻画不终止、并发和类型安全。
- **大步语义**像小红，直接从部分结果推出整体结果，简洁，接近递归解释器。
- **推导规则**就是"批改标准"，规则的细微差别（例如要求 `v` 还是 `e`）决定了求值顺序和求值策略。
- 有了精确的语义，"类型正确的程序不会出错"这类说法就能被**证明**。

下次你写解释器、读语言规范，或者想弄清某段代码"到底会怎么跑"的时候，可以试着把它想成一棵推导树，或者一串 `→`。

---

## 附录 A：术语对照表

| 中文 | English |
|---|---|
| 操作语义 | Operational Semantics |
| 指称语义 | Denotational Semantics |
| 公理语义 | Axiomatic Semantics |
| 小步语义 / 结构化操作语义 | Small-step Semantics / Structural Operational Semantics (SOS) |
| 大步语义 / 自然语义 | Big-step Semantics / Natural Semantics |
| 归约语义 | Reduction Semantics |
| 抽象语法（树） | Abstract Syntax (Tree) |
| 元变量 | Metavariable |
| 推导规则 / 公理 | Inference Rule / Axiom |
| 前提 / 结论 | Premise / Conclusion |
| 推导树 | Derivation Tree |
| 值 | Value |
| 可归约式 | Redex (Reducible Expression) |
| 计算规则 / 同余规则 | Computation Rule / Congruence Rule |
| 单步归约 / 多步归约 | One-step / Multi-step Reduction |
| 自反传递闭包 | Reflexive-Transitive Closure |
| 范式 | Normal Form |
| 卡住状态 | Stuck State |
| 状态 / 存储 | State / Store |
| 格局 | Configuration |
| 执行轨迹 | Execution Trace |
| 求值顺序 / 求值策略 | Evaluation Order / Evaluation Strategy |
| 传值调用 / 传名调用 / 传需调用 | Call-by-Value / Call-by-Name / Call-by-Need |
| 代换 | Substitution |
| 求值上下文 / 洞 | Evaluation Context / Hole |
| 续延 | Continuation |
| 确定性 | Determinism |
| 进展 / 保持 | Progress / Preservation (Subject Reduction) |
| 类型安全 | Type Safety / Type Soundness |
| 抽象机 | Abstract Machine |
| 语义保持 | Semantic Preservation |
| 交错执行 | Interleaving |

## 附录 B：延伸阅读

1. **Benjamin C. Pierce**, *Types and Programming Languages* (TAPL), MIT Press, 2002。第 3 章和第 8 章是学习小步语义与类型安全的经典入门。
2. **Benjamin C. Pierce et al.**, *Software Foundations*（在线免费），第 1、2 卷。在 Coq 中亲手定义 IMP 并证明其性质。
3. **Glynn Winskel**, *The Formal Semantics of Programming Languages*, MIT Press, 1993。系统比较操作语义、指称语义与公理语义。
4. **Hanne Riis Nielson & Flemming Nielson**, *Semantics with Applications*, Springer。篇幅适中，适合自学。
5. **Gordon D. Plotkin**, "A Structural Approach to Operational Semantics", 1981（2004 年重刊于 *JLAP*）。SOS 的奠基之作。
6. **Matthias Felleisen, Robert B. Findler, Matthew Flatt**, *Semantics Engineering with PLT Redex*, MIT Press, 2009。归约语义与工程实践。