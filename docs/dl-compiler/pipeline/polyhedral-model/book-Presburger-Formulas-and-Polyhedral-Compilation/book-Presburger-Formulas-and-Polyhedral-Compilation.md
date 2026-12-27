

## 1.1 Polyhedral Compilation

dynamic execution instance: **动态执行实例** 或者 **语句实例** 

Since there can be many, possibly even an infinite number, of such instances in the program, they are typically described intensionally rather than extensionally, using mathematical objects such as **polyhedra** and **Presburger formulas**.
翻译: 由于程序中这类实例的数量可能极为庞大，甚至可达无穷多个，因此通常借助多面体、普雷斯伯格公式等数学对象，对其进行**内涵式描述**，而非**外延式枚举**。


polyhedra: 多面体
Presburger formulas: 普雷斯伯格公式

Note that the use of polyhedra is neither required nor sufficient in **polyhedral compilation**, in the sense that it is perfectly possible to perform polyhedral compilation without polyhedra and that there are techniques outside polyhedral compilation such as **abstract interpretation** and **array region analysis** that may also use polyhedra.
翻译: 需要注意的是，多面体的使用对于多面体编译而言**既非必要条件，也非充分条件**。换言之，完全可以不依托多面体开展多面体编译；同时，抽象解释、数组区域分析等多面体编译范畴之外的技术，也可能使用多面体。

### Example 1.1
dynamic execution instance: S、T

The tree to the right of the code expresses the execution order of the statement instances. The tree comes in two forms, an intensional(内涵式) one on top and an (informal) extensional(外延式) one below.
翻译: 代码右侧的树状图用于表示各**语句实例**的执行顺序。该树状图分为两种呈现形式：上方为**内涵式**表示，下方为 **（非正式的）外延式** 表示。

dependence analysis: ordering constraint

这张图是 polyhedral compilation 的经典示意，出自 Bastoul 关于多面体代码生成的工作，也是教科书中反复使用的标准例子。它完整展示了一个典型的编译流水线：**输入代码 → 抽取模型 → 计算新的执行顺序 → 生成新代码**。

#### 1. 输入代码：两个循环，依赖方向相反

```c
for (i = 0; i < 3; ++i)
  S: B[i] = f(A[i]);
for (i = 0; i < 3; ++i)
  T: C[i] = g(B[2 - i]);
```

两条语句分别叫做 S（红色）和 T（蓝色）。S 写 `B[i]`，T 的实例 `T[j]` 读 `B[2-j]`，因此 `T[i]` 所需要的元素，是由 `S[2-i]` 写入的。这形成了**反对角方向的依赖**：S 正向遍历 B，T 反向读 B。

#### 2. 中间左边的 model：显式依赖图

图中 S[0..2] 是红色的点，T[0..2] 是蓝色的点，B[0..2] 是深色方块（表示“内存中的数组元素”），这些点被单独画出来：

- **黑色实线**表示通过内存的读写流：`S[i] → B[i]`（写）和 `B[i] → T[2-i]`（读），合起来就是“S 写、T 读”这条数据通路；
- **绿色虚线**表示真正的依赖边 `S[i] → T[2-i]`（这是去掉内存这层中继、只看语句之间必须满足的先后关系），三条虚线在中间交叉，这正是反对角关系的图像表现。

一般情形下，这些实例不会被逐个画成点，而是用**仿射约束**表示的整数点集（多面体），例如 `{S[i] : 0 ≤ i < 3}`、`{T[i] : 0 ≤ i < 3}`，依赖则是一个多面体关系。图里只有 3 个实例，所以可以直接画出来。注意这个模型只描述**偏序**：除了依赖要求的顺序，其他顺序都是自由的；调度可以改变的正是这部分自由度。

#### 3. 右边两棵树：执行顺序的表示形式

右上角画的是“input execution order（输入执行顺序）”，它对应一棵层次化的调度树：

- 根 `{S[i]}, {T[i]}` 表示两条语句构成的实例集合；
- 子节点 `{S[i] → [i]}` 与 `{T[i] → [i]}` 分别表示对每条语句的实例给定时间戳，这里就是恒等映射 i；
- 再往下展开成具体实例：S[0], S[1], S[2] 与 T[0], T[1], T[2]。

合起来就表示原来的全序 `S[0] S[1] S[2] T[0] T[1] T[2]`：两条语句各自占用独立的时间维度，因此 S 整体先执行完，T 才执行。

右下角画的是“new execution order”，**同一棵树倒过来画，也就是根在下方**，但结构变了：S 和 T 被放进了**同一个时间维度**：

$$\{S[i] \to [i];\quad T[i] \to [2-i]\}$$

展开后的全序是 `S[0]T[2], S[1]T[1], S[2]T[0]`。在同一个时间步上，两条语句同时出现；这时就需要它们之间的语句次序：树里的 `S[], T[]` 这一层就是同时间戳下的次级排序，表示 S 排在 T 前面。这一点是合法的关键：`T[2-c]` 与 `S[c]` 处在时间 c，而 `T[2-c]` 需要的正是 `S[c]` 写出的 `B[c]`，因此让 S 在前即可。图中间两条双向箭头表示“执行顺序”和“代码”互为表示。

#### 4. 生成的新代码

```
for (c = 0; c < 3; ++c) {
  B[c] = f(A[c]);
  C[2 - c] = g(B[c]);
}
```

S 保持原方向，即 `S[i] → [i]`；T 的迭代方向被翻转，即 `T[i] → [2-i]`；两条语句随后融合进同一个循环。结果是一个循环、三趟，每条语句各执行一次，数组 B 每次只被写一次、紧接着被读一次。

这就是所谓的**循环反转 + 循环融合**：如果直接融合而不反转 T 的迭代方向，那么 T 需要的元素要等到 B 的正向遍历走完才就绪，融合后无法满足依赖；polyhedral 方法则依靠仿射调度先把 T 的实例时间取反，让两条语句的时间戳对齐，再融合。收益是消除了第二个循环的循环开销，B 的访问变成一趟顺序的单次流式访问（局部性更好，也不需要先把整个 B 物化再从头读一遍）。


## 5.1 Main Concepts

A polyhedral model is an abstraction of a piece of code that is used in various contexts and that therefore exists in various incarnations. 
翻译: 多面体模型是对一段代码的抽象表示，它可应用于多种不同场景，因此也存在多种不同的具体形态。

**Instance Set**
The instance set is the set of all "dynamic execution instances", i.e., the set of operations that are performed by the abstracted piece of code.

**Dependence Relation**
The **dependence relation** is a binary relation between elements of the **instance set** where one of the instances depends on the other in some way. Several types of dependence relations can be considered and the exact nature of the dependence of one instance on the other depends on the type of the dependence relation. Typically, though, the dependence relation expresses that one instance needs to be executed before the other.

**Schedule**
A schedule $S$ defines a strict partial order $<_S$, i.e., an irreflexive and transitive relation, on the elements of the instance set that specifies the order in which they are or should be executed.

While some polyhedral compilation techniques only use a polyhedral model for *analysis* purposes, others also use it to *transform* the program fragment under consideration. These transformations are expressed through modifications of the schedule. The resulting schedules need to satisfy the following property.

**Definition 5.1 (Valid Schedule).** Let $D$ be a **dependence relation** that expresses that the first instance needs to be executed before the second and let $S$ be a **schedule**. The **schedule** $S$ is said to be a valid schedule with respect to $D$, or, equivalently, to respect the dependences in $D$, if
$$
D \subseteq (<_S). \tag{5.1}
$$
In order to accommodate dependences of instances on themselves, this condition may also be relaxed to
$$
\big(D \setminus 1_{\operatorname{dom} D}\big) \subseteq (<_S). \tag{5.2}
$$

## 6.1 Dependence Analysis
Recall from Section 5.4 Dependence Relations that there is a dependence between two statement instances if they both (may) access the same memory element, at least one of which by writing to the memory element, and the first is executed before the second in the input program.

Computing **dependence relations** from the **access relations** and the **schedule** is fairly easy. Let us consider the read-after-write(先写后读) dependence relation as an example. Let $W$ refer to the may-write access relation and let $R$ refer to the may-read access relation. The first step is to compute the pairs of statement instances, one performing a write and one performing a read, that may access the same data element. This relation can be obtained by composing the **may-write access relation** with the inverse of the **may-read access relation**, i.e.,
$$
R^{-1} \circ W. \tag{6.1}
$$

Finally, only those pairs of statement instances should be retained(保留) where the first instance is executed before the second. That is, the pair needs to be a member of the order relation defined by the input schedule $S$. In other words, (6.1) needs to be intersected with this order relation, i.e.,
$$
(R^{-1} \circ W) \cap <_S. \tag{6.2}
$$

The write-after-read(先写后读) dependence relation and the write-after-write dependence relation can be similarly computed as
$$
(W^{-1} \circ R) \cap <_S \tag{6.3}
$$
and
$$
(W^{-1} \circ W) \cap <_S. \tag{6.4}
$$

A direct evaluation of the above expressions for the dependence relations requires the execution order relation $<_S$ to be computed from the schedule $S$ first. This order relation can be easily computed from a Presburger relation
