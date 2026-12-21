## 合一：等价格上的最小不动点，Union-Find 实现
一阶逻辑、类型推导（如 Hindley-Milner 算法）和自动定理证明中的**合一（Unification）问题**，在理论计算机科学中可以被严格形式化为**项代数（Term Algebra）上的等价格（Equivalence Lattice）中的最小不动点（Least Fixed Point）求解**，而 **Union-Find（并查集）** 是实现这一过程近乎线性时间复杂度的核心数据结构。

以下从**数学形式化**到**工程实现**对这一过程进行拆解：

---

### 一、 理论视角：等价格上的最小不动点

#### 1. 项代数上的等价格（Equivalence Lattice）

设 $\mathcal{T}$ 为由变量集 $\mathcal{V}$ 和函数符号集 $\mathcal{F}$ 自由生成的项（Term）的集合。

- **等价关系与格结构**：$\mathcal{T}$ 上的所有等价关系构成一个完备格 $(Eq(\mathcal{T}), \subseteq)$，其中偏序 ⊆ 是关系的集合包含（即“更精细”的划分）。底元素 $\bot$ 是恒等关系 ${(t, t) \mid t \in \mathcal{T}}$。
- **同余关系（Congruence）**：若一个等价关系 ~ 满足**同余封闭性**（即对于任意 n 元函数符号 f，若 $s_1 \sim t_1, \dots, s_n \sim t_n$，则 $f(s_1, \dots, s_n) \sim f(t_1, \dots, t_n)$），则称其为同余关系。所有同余关系也构成一个完备格。

#### 2. 统一（Unification）作为最小不动点

给定一组项方程 $E = { s_1 \approx t_1, \dots, s_k \approx t_k }$，寻找最一般合一子（MGU）等价于寻找包含 E 的**最小同余关系** $\sim^*$，且该关系满足函数符号的**单射性（Injectivity / Decomposition）**： $f(s_1, \dots, s_n) \sim f(t_1, \dots, t_n) \iff \forall i \in {1,\dots,n}, s_i \sim t_i$

我们可以定义等价格上的单调算子 $F: Eq(\mathcal{T}) \to Eq(\mathcal{T})$： $F(R) = \text{EqClosure}\Big( E \cup R \cup { (s_i, t_i) \mid (f(s_1,\dots,s_n), f(t_1,\dots,t_n)) \in R } \Big)$

- 其中 EqClosure 为等价闭包（自反、对称、传递闭包）。
- 根据 **Knaster-Tarski 不动点定理**，由于 F 在完备格 $(Eq(\mathcal{T}), \subseteq)$ 上单调，它存在唯一的**最小不动点** $\text{lfp}(F) = \bigcup_{n \ge 0} F^n(\bot)$。
- **失败判定（Clash & Occurs Check）**：
    1. **符号冲突（Clash）**：若在 lfp(F) 中存在 $f(\dots) \sim g(\dots)$ 且 f ≠ g，则无解（对应格中的顶元素 $\top$ 坍缩）。
    2. **出现检查（Occurs Check）**：若在 lfp(F) 中存在变量 x 与包含 x 的真子项 $t[x]$ 等价（即 $x \sim t[x]$），在有限树模型下无解（在有理树 Rational Trees 模型下允许）。

---

### 二、 算法映射：Union-Find 如何计算最小不动点

在算法层面，每个项被表示为有向无环图（DAG）中的一个节点，Union-Find 维护的正是当前等价关系的**等价类划分**：

|格理论概念|Union-Find 算法操作|作用与意义|
|---|---|---|
|**初始底元素 $\bot$**|每个 AST / DAG 节点独立为一个集合|初始时每个项只与自身等价|
|**等价闭包 EqClosure**|`find(u)` 与 `union(u, v)`|动态维护传递性与对称性，路径压缩加速查询|
|**同余分解算子 F(R)**|递归对子节点的调用 `unify(s_i, t_i)`|将父节点的等价关系向下传播到子节点|
|**代表元选择策略**|优先将非变量节点（构造器）设为根|保证等价类中若存在具体结构，`find(x)` 直接返回该结构，实现代换（Substitution）的隐式应用|

---

### 三、 核心实现（Python 完整代码）

以下代码展示了结合**路径压缩**、**构造器优先合并**以及**出现检查（Occurs Check）** 的经典合一算法（Paterson-Wegman / Martelli-Montanari 风格）：

```python
class Term:
    pass

class Var(Term):
    def __init__(self, name: str):
        self.name = name
    def __repr__(self):
        return self.name

class Fun(Term):
    def __init__(self, name: str, args: list[Term]):
        self.name = name
        self.args = args
    def __repr__(self):
        if not self.args:
            return self.name
        return f"{self.name}({', '.join(map(str, self.args))})"

class UnificationError(Exception):
    pass

class UnionFindUnifier:
    def __init__(self):
        # parent 字典维护等价格上的划分，键为 Term 对象引用（或唯一 ID）
        self.parent: dict[Term, Term] = {}

    def find(self, t: Term) -> Term:
        """查找等价类代表元，带路径压缩"""
        if t not in self.parent:
            self.parent[t] = t
            return t
        if self.parent[t] != t:
            self.parent[t] = self.find(self.parent[t])
        return self.parent[t]

    def union(self, t1: Term, t2: Term):
        """合并两个等价类：强制让具体函数项 (Fun) 成为变量 (Var) 的代表元"""
        r1, r2 = self.find(t1), self.find(t2)
        if r1 == r2:
            return
        if isinstance(r1, Var):
            self.parent[r1] = r2
        else:
            self.parent[r2] = r1

    def occurs_in(self, var: Var, term: Term) -> bool:
        """出现检查：判断 var 是否出现在 term 的等价结构中"""
        term = self.find(term)
        if term == var:
            return True
        if isinstance(term, Fun):
            return any(self.occurs_in(var, arg) for arg in term.args)
        return False

    def unify(self, t1: Term, t2: Term):
        """迭代计算等价格上的最小不动点"""
        r1, r2 = self.find(t1), self.find(t2)
        if r1 == r2:
            return

        # 情况 1：至少有一个是变量
        if isinstance(r1, Var):
            if self.occurs_in(r1, r2):
                raise UnificationError(f"Occurs check failed: {r1} in {r2}")
            self.union(r1, r2)
        elif isinstance(r2, Var):
            if self.occurs_in(r2, r1):
                raise UnificationError(f"Occurs check failed: {r2} in {r1}")
            self.union(r2, r1)
        
        # 情况 2：两个都是函数构造器，应用单调分解算子 F(R)
        elif isinstance(r1, Fun) and isinstance(r2, Fun):
            if r1.name != r2.name or len(r1.args) != len(r2.args):
                raise UnificationError(f"Symbol clash: {r1} != {r2}")
            # 先合并父节点，再递归统一子节点（防止有环结构死循环）
            self.union(r1, r2)
            for a1, a2 in zip(r1.args, r2.args):
                self.unify(a1, a2)

    def resolve(self, t: Term) -> Term:
        """从最小不动点中提取最终的代换结果 (MGU)"""
        t = self.find(t)
        if isinstance(t, Fun):
            return Fun(t.name, [self.resolve(arg) for arg in t.args])
        return t

# ================= 测试示例 =================
if __name__ == "__main__":
    # 求解方程: f(X, g(Y)) = f(g(Z), X)
    X, Y, Z = Var("X"), Var("Y"), Var("Z")
    t1 = Fun("f", [X, Fun("g", [Y])])
    t2 = Fun("f", [Fun("g", [Z]), X])

    unifier = UnionFindUnifier()
    unifier.unify(t1, t2)

    print("X ->", unifier.resolve(X))  # 输出: g(Z)
    print("Y ->", unifier.resolve(Y))  # 输出: Z
```

---

### 四、 关键细节与复杂度权衡

1. **为什么需要先 `union(r1, r2)` 再递归？** 如果去掉 `occurs_in` 检查（即在有理树 / 循环类型系统如 OCaml `-rectypes` 中），先执行 `self.union(r1, r2)` 可以让后续遇到相同节点对时在入口处 `if r1 == r2: return` 直接终止，从而避免无限递归。
2. **复杂度分析**：
    - 若不做出现检查（或使用基于拓扑排序的延迟出现检查），对于大小为 $N$ 的输入 DAG，该算法的时间复杂度为 **$O(N \alpha(N))$**（近乎线性），其中 $\alpha$ 是反阿克曼函数。
    - 如果每次绑定变量都直接调用递归版 `occurs_in`，最坏情况下（如嵌套的链式项结构）单次检查可能退化为 $O(N)$。工业级编译器通常在 `unify` 阶段允许成环，最后用一次 $O(N)$ 的 **DFS 环检测（三色标记法）** 统一完成出现检查。

