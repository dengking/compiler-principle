# 张量生命周期分析：深度学习编译器怎样节省显存

> 一个 ResNet-50 推理所有中间结果的大小加起来，往往是实际所需内存的好几倍。编译器能省下这部分内存，靠的是先弄清楚每个张量**从什么时候开始需要、到什么时候不再需要**。这就是**张量生命周期分析（Tensor Lifetime Analysis）**。

---

## 一、厨房里的碗

假设你是一家小餐馆的厨师，要做一道"红烧排骨配双色酱"。灶台边只有一个**长条形的置物架**，所有碗都要放在上面。菜谱如下：

```
第 0 步：把排骨焯水，盛进一个大碗 A            （大碗，占 4 格）
第 1 步：把 A 里的排骨炸好，盛进大碗 B         （大碗，占 4 格）
第 2 步：用一部分 B 调出红酱，放进小碗 C        （小碗，占 2 格）
第 3 步：用另一部分 B 调出黄酱，放进小碗 D      （小碗，占 2 格）
第 4 步：把 C 和 D 混合成双色酱，放进小碗 E     （小碗，占 2 格）
第 5 步：把 E 浇在盘子上，装进碟子 F 出餐        （碟子，占 1 格）
```

新手厨师会给每样东西准备一个新碗，用完也不洗，置物架上最后堆了 `4+4+2+2+2+1 = 15` 格。

老师傅的做法不同。他会留意每个碗**最后一次被用到**是在哪一步：

- 碗 A 在第 1 步之后就没用了，洗干净就能腾出位置；
- 碗 B 要一直留到第 3 步，因为两种酱都要用它；
- 碗 C 和 D 要留到第 4 步混合完。

他还知道一些更细的技巧：

| 厨房技巧                 | 编译器中的对应概念                                  |
| -------------------- | ------------------------------------------ |
| 记下每个碗"何时装东西、何时最后一次用" | **生命周期区间（Live Interval）**                  |
| 用过的碗洗了再用             | **内存复用（Memory Reuse）**                     |
| 炸排骨时直接在 A 碗里操作，不换碗   | **原地操作（In-place Operation）**               |
| 给同一碗东西贴一张新标签，不另外盛    | **别名（Aliasing）** / 视图（View）                |
| 调整做菜顺序，让同时摆在架上的碗更少   | **内存感知调度（Memory-aware Scheduling）**        |
| 规划每个碗放在架子的哪个位置，避免空隙  | **偏移分配（Offset Assignment）**                |
| 中间材料不留着，需要时再现做一份     | **重计算（Rematerialization / Recomputation）** |
| 暂时用不到的材料先放进冰箱        | **卸载（Offloading / Swapping）**              |

用这些办法，老师傅只需要 **8 格**置物架。

把碗换成**缓冲区（Buffer）**，把食材换成**张量（Tensor）**，把置物架换成**显存（Device Memory）**，这就是深度学习编译器的**内存规划**。下面逐一展开。

---

## 二、基本概念

### 2.1 张量与缓冲区

需要先区分两个层面：

- **逻辑张量（Logical Tensor）**：计算图中一条边上的值，也就是某个算子的一个输出。
- **物理缓冲区（Physical Buffer）**：真正占用的一段内存。

二者不是一一对应的。多个逻辑张量可以共享一个缓冲区，比如 `reshape` 的输出和输入就是同一块内存。一个缓冲区也可以先后存放多个生命周期不重叠的张量。XLA 把这种区分写进了类型系统：`HloValue` 表示逻辑值，`HloBuffer` 表示必须共享存储的一组值，`BufferAllocation` 表示最终分配出的物理内存块。

### 2.2 定义点、最后使用与生命周期

计算图确定了 **执行顺序（Execution Order）** 之后，每个算子会得到一个逻辑时间步（Time Step）。对每个张量 `t`：

- **定义点（Definition Point, def）**：产生 `t` 的算子所在的时间步；
- **最后使用点（Last Use）**：最后一个读取 `t` 的算子所在的时间步；
- **生命周期区间（Live Interval / Live Range）**：`[def(t), last_use(t)]`。

在某个时刻 `i`，所有满足 `def(t) ≤ i ≤ last_use(t)` 的张量组成**活跃集合（Live Set）**。

### 2.3 运行示例

把厨房的菜谱写成一个小型卷积网络：

```
t0: a = conv1(x)        # 4 MB
t1: b = relu(a)         # 4 MB
t2: c = conv2(b)        # 2 MB
t3: d = conv3(b)        # 2 MB
t4: e = add(c, d)       # 2 MB
t5: f = pool(e)         # 1 MB   ← 图输出
```

各张量的生命周期：

| 张量 | 大小 | def | last use | 区间 |
|---|---|---|---|---|
| a | 4 | 0 | 1 | [0, 1] |
| b | 4 | 1 | 3 | [1, 3] |
| c | 2 | 2 | 4 | [2, 4] |
| d | 2 | 3 | 4 | [3, 4] |
| e | 2 | 4 | 5 | [4, 5] |
| f | 1 | 5 | 5（输出） | [5, 5] |

画成时间线：

```
time     0    1    2    3    4    5
a(4)     ■━━━━■
b(4)          ■━━━━━━━━━■
c(2)               ■━━━━━━━━━■
d(2)                    ■━━━━■
e(2)                         ■━━━━■
f(1)                              ■
-----------------------------------------
live MB  4    8    6    8    6    3
```

### 2.4 峰值内存与理论下界

每个时刻活跃张量的大小之和称为该时刻的**内存压力（Memory Pressure）**。所有时刻中的最大值：

```
MaxLive = max_i  Σ_{t ∈ Live(i)} size(t)  =  8 MB
```

这是 **峰值内存（Peak Memory）** 的 **理论下界（Lower Bound）** 。无论内存怎样布置，都不可能比它更少。全部单独分配需要 15 MB，按生命周期复用后，最好可以做到 8 MB。

> 注意：这里约定算子执行时，它的输入和输出**同时活跃**。所以 `a` 和 `b` 在 t1 时刻有重叠，不能共用内存，除非 relu 原地执行。这个约定决定了区间是闭区间。

---

## 三、理论背景：活跃变量分析与格

张量生命周期分析的理论基础是传统编译器中的**活跃变量分析（Liveness Analysis）**。它属于**单调数据流框架（Monotone Dataflow Framework）**：

- 定义在变量集合的幂集**格（Lattice）** `(𝒫(Vars), ⊆)` 上；
- 是一种**后向分析（Backward Analysis）**，传递函数为 `IN = USE ∪ (OUT − DEF)`；
- 汇合点取并集，在 **控制流图（Control Flow Graph, CFG）** 上迭代到 **不动点（Fixpoint）**。

大部分推理计算图是**有向无环图（Directed Acyclic Graph, DAG）**，排好序以后就是一条直线。直线代码上没有回边，倒序扫描一遍就已经到达不动点，格的结构没有用武之地。于是分析退化成**记录每个张量最后一次被谁使用**这样一次线性扫描。

图中有 `while`、`if` 等控制流时，就要回到经典的格上的不动点迭代，见第十节。

这个问题和寄存器分配也很相似：

| 寄存器分配（Register Allocation）         | 张量内存规划（Memory Planning） |
| ---------------------------------- | ----------------------- |
| 变量                                 | 张量                      |
| 寄存器（大小相同）                          | 内存区域（大小各异）              |
| 干涉图着色（Interference Graph Coloring） | 区间图着色 / 二维装箱            |
| 线性扫描分配（Linear Scan Allocation）     | 贪心偏移分配                  |
| 溢出（Spilling）                       | 卸载（Offloading）          |
| 重物化（Rematerialization）             | 重计算（Recomputation）      |

最大的区别在于**张量大小不一**。寄存器分配可以看作"着色"问题，张量分配却是"在一维空间里摆放长短不一的积木"。下文会看到，这个区别会导致 **碎片（Fragmentation）** 问题。

---

## 四、完整流水线

主流编译器的内存规划大致分为下面几个阶段：

```
   计算图 (Graph IR)
        │
        ▼
 ① 调度 Scheduling ───────────── 确定算子执行顺序，决定 MaxLive
        │
        ▼
 ② 生命周期计算 Live Range Analysis ── 求出每个张量的 [def, last_use]
        │
        ▼
 ③ 别名 / 原地分析 Alias & In-place Analysis ── 合并必须共享的张量
        │
        ▼
 ④ 内存分配 Memory Allocation / Assignment ── 给每个缓冲区一个偏移
        │
        ▼
 ⑤ 代码生成 Codegen ─────────── 插入 alloc / free，或用 arena + offset
```

下面按顺序介绍。

---

## 五、第一步：执行顺序决定峰值

### 5.1 一个例子

同一张图，换一种执行顺序，峰值内存可能相差很多。考虑一个两分支结构：

```
          ┌── p1 = big1(x)  [8MB] ── q1 = small1(p1) [1MB] ──┐
    x ────┤                                                   ├── r = concat(q1, q2)
          └── p2 = big2(x)  [8MB] ── q2 = small2(p2) [1MB] ──┘
```

**顺序 A（广度优先，BFS）**：`p1 → p2 → q1 → q2 → r`

```
时刻:        p1    p2    q1    q2    r
活跃张量:    p1    p1,p2 p1,q1 p2,q1 q1,q2,r
                         p2    q2
MB:          8     16    17    10    ...
```

执行 q1 时 p1、p2、q1 同时活跃，**峰值 17 MB**。

**顺序 B（深度优先，DFS）**：`p1 → q1 → p2 → q2 → r`

```
时刻:        p1    q1    p2    q2    r
活跃张量:    p1    p1,q1 q1,p2 q1,p2 q1,q2,r
                               q2
MB:          8     9     9     10    ...
```

**峰值约 10 MB**。顺序 B 的道理是"一道菜做完、洗好碗，再做下一道"，不会让两个大碗同时摆在架上。

### 5.2 难度与实践

在任意 DAG 上寻找峰值内存最小的拓扑序是 **NP-hard** 问题。工程上常用这几类方法：

- **启发式列表调度（List Scheduling）**：每一步选择"释放最多、新增最少"的就绪算子；
- **多种策略取最优**：XLA 的 `HloMemoryScheduler` 里有 `ListMemoryScheduler`、`DFSMemoryScheduler`、`PostOrderMemoryScheduler` 等，默认策略会把几种都试一遍，再交给 `HeapSimulator` 模拟，挑出峰值最低的序列；
- **专门的峰值内存重排**：PyTorch Inductor 的 `torch/_inductor/memory.py` 提供 `reorder_for_peak_memory`，内置 `lpmf`（least peak memory first）、`bfs`、`dfs` 等算法，选结果最好的一种；
- **精确求解**：面向边缘设备的研究（例如 SERENITY, MLSys 2020）对不规则连接的网络使用动态规划求最优序。

调度和 **算子融合（Operator Fusion）** 互相影响。融合会直接消灭中间张量，例如 `conv+relu` 融合后中间结果根本不需要写回内存。所以在多数编译器里，生命周期分析是在**融合和调度之后**进行的。

---

## 六、第二步：计算生命周期

### 6.1 基本算法

在线性序列上，计算生命周期只需要一次正向扫描：

```python
from dataclasses import dataclass

# 每个算子：(输出张量名, 输入张量名列表, 输出大小 MB)
graph = [
    ("a", ["x"], 4),       # t0 conv1
    ("b", ["a"], 4),       # t1 relu
    ("c", ["b"], 2),       # t2 conv2
    ("d", ["b"], 2),       # t3 conv3
    ("e", ["c", "d"], 2),  # t4 add
    ("f", ["e"], 1),       # t5 pool
]
outputs = {"f"}

@dataclass
class Interval:
    name: str
    size: int
    start: int
    end: int

def live_intervals(graph, outputs):
    size, start, end = {}, {}, {}
    for t, (out, ins, sz) in enumerate(graph):
        size[out] = sz
        start[out] = end[out] = t
        for i in ins:
            if i in start:      # 图输入 x 由调用者提供，不参与规划
                end[i] = t      # 不断后移，最终停在 last use
    last = len(graph) - 1
    for o in outputs:
        end[o] = last           # 图输出必须活到最后，交还给调用者
    return [Interval(n, size[n], start[n], end[n]) for n in size]

def peak_memory(intervals, steps):
    return max(sum(iv.size for iv in intervals if iv.start <= t <= iv.end)
               for t in range(steps))

ivs = live_intervals(graph, outputs)
print("理论下界 MaxLive =", peak_memory(ivs, len(graph)), "MB")   # 8 MB
```

### 6.2 需要特殊处理的张量

真实系统中，有几类张量不能简单地按区间处理：

| 张量类别 | 处理方式 |
|---|---|
| **图输入（Graph Input）** | 由调用者持有，编译器通常不能复用或释放（除非调用者把它让出，见 7.3） |
| **图输出（Graph Output）** | 生命周期延伸到图结束，内存往往由调用者分配 |
| **权重 / 常量（Weights / Constants）** | 常驻内存，单独放在常量区，不参与中间结果的复用 |
| **多输出算子（Multi-output Op）** | 每个输出各有区间，有时还需要分配在同一块连续内存里 |
| **元组 / 嵌套结构（Tuple）** | XLA 用 `ShapeIndex` 区分元组中的各个叶子 |
| **零大小或标量张量** | 可以合并，或放进寄存器或参数区 |

TFLite 的 `ArenaPlanner` 默认保留图输入和输出。它还提供 `preserve_all_tensors` 调试选项，打开后所有中间张量都不复用，便于调试时查看中间结果。

---

## 七、第三步：别名与原地操作

### 7.1 视图：同一碗东西贴新标签

`reshape`、`transpose`（在支持步长的系统中）、`slice`、`squeeze` 等 **视图算子（View Op）** 只改变 **元数据（Metadata）**，比如形状和**步长（Stride）**，不复制数据。它们的输出和输入是**别名（Alias）**：

```
a = conv(x)          # 分配 buffer_0
v = a.view(-1)       # v 与 a 共享 buffer_0
y = linear(v)        # 最后使用 v
```

单独看，`a` 在 `view` 之后就不再被直接使用了。但 `buffer_0` 必须活到 `y` 读取 `v` 为止。规则是：

```
live(buffer) = ∪ live(t)，其中 t 取遍该 buffer 的所有别名
```

实现上通常用 **并查集（Union-Find）** 把别名张量合并成一个 **别名集合（Alias Set）**，再对整个集合求区间的并。XLA 的 `HloAliasAnalysis` 就是为这件事服务的：它在 `HloDataflowAnalysis` 的基础上，把必须共享存储的 `HloValue` 合成一个 `HloBuffer`。

### 7.2 原地操作：在原碗里直接炸

回到运行示例。如果 `relu` 原地执行，`b` 直接覆盖 `a` 的内存：

```
t0: a = conv1(x)          buffer_0
t1: b = relu_(a)          buffer_0   ← 原地
```

原地执行需要同时满足以下条件：

1. **输入在此之后不再使用**：当前算子是输入张量（以及它所有别名）的最后使用者；
2. **大小和布局兼容**：输出不大于输入，**内存布局（Memory Layout）**也兼容；
3. **算子语义允许**：逐元素（Element-wise）算子通常可以；卷积和矩阵乘在计算过程中还要反复读取输入，一般不行；
4. **输入不是受保护的张量**：不能是图输入、权重或其他外部可见的张量。

不同框架的做法：

- **ONNX Runtime**：内核注册时声明 `MayInplace(input_idx, output_idx)`。`AllocationPlanner` 分析到输入恰好在这里最后一次使用，就把输出标记为复用该输入（`AllocKind::kReuse`）；
- **MLIR One-Shot Bufferize**：在把 `tensor` 转成 `memref` 的过程中做**读后写冲突分析（Read-after-Write Conflict Analysis）**，判断每个操作数能否原地写入，不能就插入拷贝；
- **XLA**：`DynamicUpdateSlice`、融合算子等可以与操作数共享缓冲区，由 `HloDataflowAnalysis` 中的 in-place 判定逻辑决定。

### 7.3 缓冲区捐赠与输入输出别名

训练时，参数更新 `w_new = w - lr * grad` 的输入 `w` 和输出 `w_new` 大小完全相同，而且旧的 `w` 之后不再需要。如果调用者愿意**捐赠（Donate）**输入缓冲区，编译器就能把输出直接写进去：

- JAX：`jax.jit(f, donate_argnums=(0,))`；
- XLA：`HloModule` 上的 `input_output_alias` 配置；
- 这样能省掉一整份参数和优化器状态的内存，在大模型训练中效果很明显。

---

## 八、第四步：内存分配

知道了每个缓冲区"何时占用、占多大"，接下来要决定把它们放在内存的哪个位置。

### 8.1 动态策略：引用计数

最直接的做法是在运行时维护**引用计数（Reference Counting）**，计数归零就释放：

- **PyTorch Eager 模式**：Python 对象的引用计数一旦归零，张量的存储就交还给 **CUDA 缓存分配器（CUDA Caching Allocator）**。分配器不会真的调用 `cudaFree`，而是把内存块留在池子里，下次分配时按大小匹配，大块还可以拆分（Block Splitting）；
- **ncnn、MNN 等推理引擎**的部分模式也使用引用计数配合内存池。

优点是简单，对动态形状友好。缺点是看不到全局：分配顺序由运行时决定，容易产生碎片，峰值通常比静态规划高。

### 8.2 静态策略：编译期规划

形状已知时，编译器可以在编译期一次性规划好，生成一块**内存竞技场（Memory Arena）**，并为每个张量算好**偏移（Offset）**。运行时只需要分配一次，没有分配开销，也没有碎片。

静态规划有两种建模方式。

**方式一：共享对象（Shared Objects）**

把张量分配到若干"对象"上，每个对象的大小取所有分到它上面的张量的最大值。这就是**区间图着色（Interval Graph Coloring）**。在运行示例上的一种结果：

```
obj0 (4MB): a [0,1] → c [2,4] → f [5,5]
obj1 (4MB): b [1,3] → e [4,5]
obj2 (2MB): d [3,4]
总计 = 10 MB
```

c 只有 2 MB，却占着一个 4 MB 的对象，浪费了一半。在 GPU 上需要把张量放进**纹理（Texture）**等无法按偏移切分的资源时，只能用这种方式。

**方式二：偏移计算（Offset Calculation）**

所有张量共用一块连续内存，每个张量占用 `[offset, offset + size)` 这一段。它本质上是**二维装箱（2D Bin Packing）**：横轴是时间，纵轴是地址，每个张量是一个矩形，要求矩形互不重叠，同时让总高度尽量小。

这个问题在学术上叫**动态存储分配问题（Dynamic Storage Allocation, DSA）**，已被证明是 **NP-complete**。

### 8.3 Greedy by Size 算法

工业界最常用的启发式之一来自 TFLite 团队的论文 *Efficient Memory Management for Deep Neural Net Inference*（Pisarchyk & Lee, 2020）：

> **按大小从大到小依次放置张量；对每个张量，在与它时间重叠的已放置张量之间，找一个放得下的最低地址空隙。**

先放大块是因为大块最难安排，小块可以填进剩下的缝隙。这和往行李箱里装东西的经验一样。

```python
def overlap(a, b):
    return a.start <= b.end and b.start <= a.end

def greedy_by_size(intervals):
    placed = []                                    # [(interval, offset)]
    for iv in sorted(intervals, key=lambda x: -x.size):
        # 找出时间上冲突的已放置张量，按地址排序
        conflicts = sorted((off, off + p.size)
                           for p, off in placed if overlap(p, iv))
        offset = 0
        for lo, hi in conflicts:
            if offset + iv.size <= lo:             # 空隙够大，放下
                break
            offset = max(offset, hi)               # 否则跳到这块之后
        placed.append((iv, offset))
    arena = max(off + iv.size for iv, off in placed)
    return placed, arena

placed, arena = greedy_by_size(ivs)
for iv, off in placed:
    print(f"{iv.name}: offset={off}MB size={iv.size}MB live=[{iv.start},{iv.end}]")
print("arena size =", arena, "MB")                 # 8 MB，达到理论下界
```

> 这里实现的是"首次适配（First Fit）"。论文和 TFLite 的实现会在所有可行空隙中选最小的一个，即"最佳适配（Best Fit）"，碎片通常更少。

在运行示例上的放置结果如下（纵轴是地址，横轴是时间）：

```
offset    t0  t1  t2  t3  t4  t5
 7-8MB    ·   b   b   b   ·   ·
 6-7      ·   b   b   b   ·   ·
 5-6      ·   b   b   b   e   e
 4-5      ·   b   b   b   e   e
 3-4      a   a   ·   d   d   ·
 2-3      a   a   ·   d   d   ·
 1-2      a   a   c   c   c   ·
 0-1      a   a   c   c   c   f
```

总共 **8 MB**，正好等于理论下界。这和厨房里老师傅给出的答案相同。

### 8.4 碎片：为什么常常达不到下界

DSA 的最优解可能**严格大于** MaxLive。原因是地址空间是一维连续的，空闲内存的总量够用，但可能被切成几段不连续的小块，放不下一个大张量，这就是**外部碎片（External Fragmentation）**。主流实现会同时尝试多种启发式：

- XLA：`GlobalDecreasingSizeBestFitHeap` 支持按大小或按"时空面积"排序，`ChooseBestHeapAlgorithm` 会运行多种策略，选出结果最小的；
- TFLite GPU Delegate：提供 `GREEDY_BY_SIZE`、`GREEDY_BY_BREADTH`、`GREEDY_IN_ORDER`、`MINCOSTFLOW` 等多种内存策略；
- TVM USMP（Unified Static Memory Planner）：提供 `greedy_by_size`、`greedy_by_conflicts`、`hill_climb` 等算法。

---

## 九、训练场景：激活值的长生命周期

### 9.1 反向传播让生命周期变成嵌套结构

训练时，前向传播的 **激活值（Activation）** 要保存到反向传播再用：

```
前向:  a1 → a2 → a3 → ... → aL → loss
反向:  ... ← g3 ← g2 ← g1            (g_i 需要读取 a_i)

时间线:
a1  ■━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━■
a2     ■━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━■
a3        ■━━━━━━━━━━━━━━━━━━━━━━━━━━━■
...              ...
aL                   ■━━━━━━━━━━━■
                          ↑
                 前向与反向的交界处，所有激活同时活跃 → 峰值
```

这些生命周期区间呈 **嵌套（Nested）** 结构，越早产生的激活活得越久。在前向和反向的交界处，几乎所有激活都同时活跃。区间之间本来就互相重叠，单靠复用基本省不下什么。这时只能**缩短生命周期**，或者**把张量移到别的地方**。

### 9.2 重计算：不留着，需要时再做一份

**激活检查点（Activation Checkpointing）**，也叫**梯度检查点（Gradient Checkpointing）**，只保存一部分激活，其余的在反向时重新计算：

- Chen et al.（2016）的 **√n 策略**：每隔 √n 层保存一个检查点，激活内存从 O(n) 降到 O(√n)，代价是大约多做一次前向；
- **Checkmate**（MLSys 2020）：把"存什么、重算什么"建模为 **整数线性规划（Integer Linear Programming, ILP）** 求最优解；
- **XLA `HloRematerialization`**：在给定内存预算下，自动挑选代价低的指令重新计算；
- **PyTorch AOTAutograd**：`min_cut_rematerialization_partition` 把前向和反向的划分建模为 **最小割（Min-Cut）** 问题，倾向于保存少量张量，把便宜的逐元素运算放到反向重算；
- **动态张量重物化（Dynamic Tensor Rematerialization, DTR）**：在运行时按启发式驱逐和重算张量。

### 9.3 卸载：先放进冰箱

在激活生命周期中的"空闲期"，可以把它搬到 CPU 内存，用之前再搬回来：

```
a1:  [GPU]──前向──[→CPU]·············闲置·············[→GPU]──反向──
                    ↑ 与计算重叠的异步拷贝                ↑ 提前预取 (Prefetch)
```

vDNN（2016）、ZeRO-Offload 等工作采用这个思路。XLA 在 TPU 上的 **内存空间分配（Memory Space Assignment, MSA）** 道理相同，只是方向反过来：根据生命周期把热点张量**预取（Prefetch）**到更快的**备用内存（Alternate Memory）**，用完再**驱逐（Evict）**回主存。

---

## 十、复杂情形

### 10.1 控制流

计算图中出现循环和分支时，DAG 上的简单扫描就不够了：

- **循环携带张量（Loop-carried Tensor）**：在 `while` 循环中，每一轮的输出成为下一轮的输入，它的缓冲区必须在**整个循环期间**都活跃。XLA 会让 `while` 的输入、循环体参数、循环体输出和 `while` 的输出共享同一个 `HloBuffer`；
- **分支汇合（Branch Merge）**：`if` 两个分支中都可能使用的张量，活跃区间要取并集；
- **基于区域的 IR（Region-based IR）**：MLIR 的 `mlir::Liveness`（`mlir/Analysis/Liveness.h`）在基本块和嵌套 Region 上计算 live-in / live-out，这是经典的格上不动点分析。MLIR 的稀疏数据流框架里还有一个 `LivenessAnalysis`，用于删除死值。

### 10.2 动态形状

**动态形状（Dynamic Shape）** 下，张量大小在编译期是符号表达式（例如 `batch × 1024 × 4`），区间计算不受影响，但分配会更麻烦：

- **TVM Relax**：`StaticPlanBlockMemory` 可以借助函数属性 `tir_var_upper_bound` 给出的符号上界做静态规划；无法确定的部分留到运行时动态分配；
- **PyTorch Inductor**：只有在符号推理能证明两个缓冲区大小相等或兼容时才复用（通过 `sizevars` 做静态判定），否则保守地另外分配；
- **ONNX Runtime**：形状固定时，首次运行会记录**内存模式（Memory Pattern）**，之后一次性预分配；形状变化时退回逐次分配。

### 10.3 多流并发与异步执行

GPU 上的多个 **流（Stream）** 可能并行执行。一个张量在流 A 上"最后使用"完毕，不代表流 B 上的读取也已经结束：

- PyTorch 中，跨流使用的张量要调用 `tensor.record_stream(s)`，缓存分配器会等对应流的事件完成后才复用这块内存；
- XLA 中，异步集合通信（如 `all-reduce-start` / `all-reduce-done`）会把相关缓冲区的区间延长到 `done` 为止。**计算通信重叠（Computation-Communication Overlap）** 越多，同时活跃的张量就越多，这是一个需要权衡的地方。

### 10.4 算子内部：片上缓冲区

同样的问题也出现在单个算子内部，只是对象变成了**共享内存（Shared Memory）**、**寄存器（Register）** 和 **局部缓冲区（Local Buffer）**：

- **TVM TIR `StorageRewrite`**：对 TIR 中的 `Allocate` 节点做线性访问模式分析，找出生命周期不重叠的缓冲区并合并；
- **Triton**：`lib/Analysis/Allocation.cpp` 对 kernel 中使用的共享内存缓冲区计算生命周期，再分配偏移，算法框架与图级规划相同。

---

## 十一、主流编译器实现概览

### 11.1 XLA

| 组件 | 作用 |
|---|---|
| `HloSchedule` / `HloMemoryScheduler` | 确定指令序列，尝试多种调度器取最优 |
| `HloDataflowAnalysis` | 求出每个位置可能的 `HloValue` |
| `HloAliasAnalysis` | 合并必须共享存储的值，得到 `HloBuffer` |
| `HloLiveRange` | 在展平的指令序列上计算每个值的区间 |
| `HeapSimulator` + `GlobalDecreasingSizeBestFitHeap` | 模拟分配和释放事件，计算偏移 |
| `BufferAssignment` | 输出最终的 `BufferAllocation` 及其中每个逻辑缓冲区的偏移 |
| `HloRematerialization` / `MemorySpaceAssignment` | 内存超出预算时重算；在 TPU 上做多级内存分配 |

调试时可以加 `--xla_dump_to=<dir>`，导出的 `*buffer-assignment.txt` 会列出每块分配中各缓冲区的偏移和大小。

### 11.2 TVM

- **Relay**：`GraphPlanMemory`（`src/relay/backend/graph_plan_memory.cc`）用基于令牌的分配器，引用计数归零的存储令牌放回空闲池，后续请求按尺寸就近匹配；
- **Relax**：`relax.transform.StaticPlanBlockMemory` 在数据流块内分析生命周期，把 `R.builtin.alloc_tensor` 改写为 `R.memory.alloc_storage` 加 `R.memory.alloc_tensor`，并在最后使用之后插入 `R.memory.kill_tensor` / `kill_storage`；
- **TIR**：`StorageRewrite` 负责 kernel 内部的缓冲区合并；
- **USMP**：面向 microTVM 等嵌入式场景，在整个程序范围内（包括算子内部的工作区）统一做偏移规划。

### 11.3 PyTorch

- **Eager 模式**：Python 引用计数加 CUDA 缓存分配器，即动态策略；
- **TorchInductor**：调度器计算每个缓冲区的最后使用（`compute_last_usage`）。生成的 wrapper 代码中可以直接看到复用和释放：

```python
buf0 = empty_strided_cuda((64, 1024), (1024, 1), torch.float32)
triton_poi_fused_relu_0.run(arg0_1, buf0, 65536, grid=...)
...
buf3 = buf0; del buf0  # reuse
triton_poi_fused_add_1.run(buf3, buf2, 65536, grid=...)
del buf2
```

  `torch._inductor.config.allow_buffer_reuse` 控制是否复用。`config.memory_planning = True` 会启用 `codegen/memory_planning.py` 中基于 `LiveRange` 和 `AllocationPool` 的池化规划，它更接近 8.2 节的偏移计算；
- **AOTAutograd**：用最小割决定前向和反向之间保存哪些张量；
- **CUDA Graphs**：图捕获期间的分配来自专门的内存池，生命周期问题由 CUDA Graph Trees 管理。

### 11.4 MLIR / IREE

- **Bufferization**：One-Shot Bufferize 把张量语义转为缓冲区语义，同时决定能否原地写；`-ownership-based-buffer-deallocation` 根据所有权和生命周期插入 `bufferization.dealloc`；`-buffer-hoisting`、`-promote-buffers-to-stack` 等 pass 负责移动或降级分配；
- **IREE**：在 Stream 方言中，同一执行区域内的临时资源由 `stream.resource.pack` 根据每个切片的生命周期区间和大小统一计算偏移，打包进一块临时分配。这正是 8.3 节的算法，以 IR 操作的形式出现。

### 11.5 TensorFlow Lite / TFLite Micro

- `ArenaPlanner`（`tensorflow/lite/arena_planner.cc`）计算每个张量的首次分配点和释放点，在 `SimpleMemoryArena` 中计算偏移；
- TFLite Micro 提供 `GreedyMemoryPlanner`（按大小贪心的偏移分配）和 `LinearMemoryPlanner`（不复用，用于调试），适合内存只有几百 KB 的 MCU；
- GPU Delegate 根据资源类型（buffer 或 texture）在共享对象和偏移计算两种模型之间选择。

### 11.6 ONNX Runtime 与 TensorRT

- **ONNX Runtime**：`AllocationPlanner`（`allocation_planner.cc`）为每个值计算使用计数，并区分 `kAllocate`、`kReuse`、`kPreExisting`、`kAllocateOutput` 等分配类型；`enable_mem_pattern` 打开后会做静态模式规划；
- **TensorRT**：构建引擎时在内部完成激活内存规划，通过 `ICudaEngine` 报告所需的设备内存大小。用户可以用 `createExecutionContextWithoutDeviceMemory` 加 `setDeviceMemory`，让多个执行上下文共享同一块激活内存。这相当于在"模型之间"再复用一层。

### 11.7 横向对比

| 系统 | 调度 | 别名 / 原地 | 分配模型 | 特色 |
|---|---|---|---|---|
| XLA | 多策略取最优 | `HloAliasAnalysis` | 偏移（多种 heap 算法） | 重计算、MSA、缓冲区捐赠 |
| TVM Relax | 拓扑序 | 视图分析 | 存储令牌 + 符号上界 | 动态形状静态规划 |
| PyTorch Inductor | 融合后调度 + 峰值重排 | 视图与 mutation 追踪 | 复用（可选池化） | 生成代码中可直接看到 `del` 和 reuse |
| MLIR / IREE | Region 结构 | One-Shot Bufferize | `dealloc` / pack 偏移 | 在 IR 层面显式表达 |
| TFLite | 模型给定顺序 | 有限 | 偏移（Greedy by Size） | 适合极小内存设备 |
| ONNX Runtime | 拓扑序 | `MayInplace` 声明 | 复用 + 内存模式 | 首次运行后固化分配 |

---

## 十二、小结

回到厨房：

1. **先记账**：每个张量何时产生（def）、何时最后一次使用（last use），构成生命周期区间。理论上这是格上的活跃变量分析，在无控制流的 DAG 上退化为一次线性扫描。
2. **再排序**：执行顺序决定同时活跃的张量有多少，也就决定了峰值内存的下界 MaxLive。
3. **识别别名**：视图和原地操作把多个逻辑张量合并到一个物理缓冲区，缓冲区的区间是所有别名区间的并集。
4. **做摆放**：在"时间 × 地址"平面上无重叠地放置矩形。这是 NP-complete 的 DSA 问题，工业界主要用 Greedy by Size 等启发式。
5. **还不够时**：重计算用算力换内存，卸载用带宽换内存，在训练场景尤其重要。
6. **复杂情形**：控制流、动态形状、多流异步都会拉长或模糊生命周期，需要更保守或更精细的分析。

各家编译器的 API 不同，但做的都是这几步：分析出张量的生命周期，再在不重叠的前提下让内存尽量复用。

---

## 附录 A：术语对照表

| 中文 | English |
|---|---|
| 张量生命周期分析 | Tensor Lifetime Analysis |
| 逻辑张量 / 物理缓冲区 | Logical Tensor / Physical Buffer |
| 定义点 / 最后使用点 | Definition Point / Last Use |
| 生命周期区间 | Live Interval / Live Range |
| 活跃集合 | Live Set |
| 内存压力 / 峰值内存 | Memory Pressure / Peak Memory |
| 理论下界 | Lower Bound (MaxLive) |
| 活跃变量分析 | Liveness Analysis |
| 单调数据流框架 | Monotone Dataflow Framework |
| 格 / 不动点 | Lattice / Fixpoint |
| 后向分析 | Backward Analysis |
| 控制流图 | Control Flow Graph (CFG) |
| 有向无环图 | Directed Acyclic Graph (DAG) |
| 寄存器分配 / 线性扫描 | Register Allocation / Linear Scan |
| 干涉图 / 区间图着色 | Interference Graph / Interval Graph Coloring |
| 溢出 | Spilling |
| 执行顺序 / 内存感知调度 | Execution Order / Memory-aware Scheduling |
| 列表调度 | List Scheduling |
| 算子融合 | Operator Fusion |
| 别名 / 别名集合 | Alias / Alias Set |
| 视图算子 / 步长 | View Op / Stride |
| 原地操作 | In-place Operation |
| 读后写冲突 | Read-after-Write (RaW) Conflict |
| 缓冲区捐赠 | Buffer Donation |
| 并查集 | Union-Find |
| 引用计数 | Reference Counting |
| 缓存分配器 | Caching Allocator |
| 内存竞技场 / 偏移 | Memory Arena / Offset |
| 共享对象 / 偏移计算 | Shared Objects / Offset Calculation |
| 动态存储分配问题 | Dynamic Storage Allocation (DSA) |
| 二维装箱 | 2D Bin Packing |
| 首次适配 / 最佳适配 | First Fit / Best Fit |
| 外部碎片 | External Fragmentation |
| 激活值 | Activation |
| 激活检查点 / 梯度检查点 | Activation Checkpointing / Gradient Checkpointing |
| 重计算 / 重物化 | Recomputation / Rematerialization |
| 卸载 / 换出 | Offloading / Swapping |
| 预取 / 驱逐 | Prefetch / Evict |
| 整数线性规划 / 最小割 | Integer Linear Programming (ILP) / Min-Cut |
| 循环携带张量 | Loop-carried Tensor |
| 动态形状 | Dynamic Shape |
| 内存模式 | Memory Pattern |
| 流 | Stream |
| 计算通信重叠 | Computation-Communication Overlap |
| 共享内存 / 寄存器 | Shared Memory / Register |

## 附录 B：延伸阅读

1. Y. Pisarchyk, J. Lee. *Efficient Memory Management for Deep Neural Net Inference*. arXiv:2001.03288, 2020。共享对象与偏移计算两种模型及多种贪心算法，TFLite 的实现依据。
2. T. Chen et al. *Training Deep Nets with Sublinear Memory Cost*. arXiv:1604.06174, 2016。√n 激活检查点。
3. P. Jain et al. *Checkmate: Breaking the Memory Wall with Optimal Tensor Rematerialization*. MLSys 2020。
4. M. Kirisame et al. *Dynamic Tensor Rematerialization*. ICLR 2021。
5. B. H. Ahn et al. *Ordering Chaos: Memory-Aware Scheduling of Irregularly Wired Neural Networks for Edge Devices*. MLSys 2020。
6. M. Rhu et al. *vDNN: Virtualized Deep Neural Networks for Scalable, Memory-Efficient Neural Network Design*. MICRO 2016。
7. M. Poletto, V. Sarkar. *Linear Scan Register Allocation*. TOPLAS 1999。与内存规划同构的经典寄存器分配算法。
8. 源码入口：XLA `xla/service/buffer_assignment.cc`、`heap_simulator.cc`；TVM `src/relax/transform/static_plan_block_memory.cc`；PyTorch `torch/_inductor/memory.py`、`codegen/memory_planning.py`；TFLite `tensorflow/lite/arena_planner.cc`；ONNX Runtime `onnxruntime/core/framework/allocation_planner.cc`；MLIR `mlir/lib/Analysis/Liveness.cpp`。