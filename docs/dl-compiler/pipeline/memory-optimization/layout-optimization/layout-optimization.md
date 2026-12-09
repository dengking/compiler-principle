# 布局优化（Layout Optimization）：深度学习编译器里最容易被低估的一层

先说一个真实场景。

同一个 3×3 卷积（convolution），同样的 GPU，同样的分块尺寸（tile size），同样的人写的代码。唯一的变化是：把输入张量（tensor）从 `NCHW` 改成 `NHWC` 再喂进去。耗时从 1.2 ms 掉到 0.4 ms。

算法没变，浮点运算次数（FLOPs）一个都没少，数学上这两个张量完全等价。变快的唯一原因是：**数据在内存里的排列顺序变了，于是硬件每次搬运的东西，恰好就是计算下一步要用的东西。**

这就是布局优化。它不像算子融合（operator fusion）那样显眼，也不像量化（quantization）那样能上头条，但它可能是深度学习编译器里“投入产出比最高”的一类优化——因为它几乎不改变计算量（compute），只改变访存效率（memory access efficiency），而现代加速器（accelerator）上，绝大多数算子压根不是算得慢，是**等数据等得慢**（memory-bound）。

---

## 一、布局到底是什么

### 1.1 逻辑张量与物理存储之间的一层协议

我们说一个张量是 `[N, C, H, W] = [1, 256, 56, 56]`，这是**逻辑视图**（logical view）：一个四维索引空间。但内存是一维的。中间必须有一个映射（mapping）：

```
物理偏移(physical offset) = n·(C·H·W) + c·(H·W) + h·W + w      ← NCHW
物理偏移 = n·(H·W·C) + h·(W·C) + w·C  + c      ← NHWC
```

数学上，这就是一个从 $\mathbb{Z}^4$ 到 $\mathbb{Z}$ 的仿射函数（affine function）。一般化地写：

$$L(\vec{i}) = \text{offset} + \sum_{k} i_k \cdot s_k$$

其中 $s_k$ 是第 $k$ 维的步长（stride）。更一般地，还可以有分块（tiling）和置换（permutation），写成 $L = P \circ B \circ S$ 这种复合（composition）形式。

**关键认知：布局不是数据的属性，而是“逻辑坐标”（logical coordinate）与“物理地址”（physical address）之间的一个约定（contract）。** 张量承载的数学含义完全不变，变的只是“谁和谁在内存里挨着”。

### 1.2 一个类比

想象一个图书馆。书的集合是固定的（逻辑张量），但书架怎么摆（布局）决定了你一次能抱走多少本。

- 按作者姓氏排列：想研究“某位作者的全部著作”，一次拿一大摞，很爽；想研究“1970 年代的所有科幻小说”，得跑遍整个馆。
- 按年代排列：反过来。

没有“最好的摆法”，只有“最适合你当前这批读者的摆法”。而深度学习编译器的处境更麻烦：**同一本书，要同时服务一批需求互相冲突的读者**（卷积想要一种顺序，批归一化（BatchNorm）无所谓，输出层又要另一种）。布局优化要做的，就是在整个图书馆里划出尽可能大的区域，让每个区域内部的排列方式一致，只在区域交界处付一次“重新上架”的代价。

---

## 二、为什么“挨着”这么重要：四个物理机制

要建立直觉，必须知道硬件到底在惩罚什么。

### 2.1 内存事务与合并访问（Memory Transaction & Coalescing）

GPU 执行一条加载指令（load instruction）时，一个线程束（warp）的 32 个线程会一起发出地址。硬件把这些地址合并成尽量少的 128 字节事务（transaction）。

- 32 个线程访问 32 个连续的 `float`（共 128 B）→ **1 个事务**，带宽利用率（bandwidth utilization）100%。
- 32 个线程访问的地址彼此相隔 $H \cdot W \cdot 4$ 字节 → **32 个事务**，每个事务只用上 4 个字节，利用率 1/32。

后者不是“慢一点”，是**慢 32 倍**。这就是 NCHW 上沿 C 维归约（reduction）的处境。

### 2.2 向量化宽度（Vectorization Width）

现代指令集架构（ISA）的一条加载能取 128 bit（4 个 fp32）甚至 512 bit（16 个 fp32）。前提是被取的元素**连续且对齐**（contiguous and aligned）。布局决定了“沿哪个维度连续”，也就决定了“能沿哪个维度向量化”。

有意思的是，这两个机制经常**互相冲突**：线程间要连续（合并访问关心低地址位），单线程内要连续（向量化关心同一线程的多元素连续）。一个精确的布局设计必须在两个尺度上同时满足——这正是分块布局（blocked layout）存在的理由：块内连续供单线程向量化，块间连续供线程并行。

### 2.3 矩阵指令的硬性要求

张量核心（Tensor Core）不是“更快的乘加（FMA）”，它是一个有固定数据通路的功能单元。`mma.m16n8k16` 要求 A 矩阵的每个元素落在**指定的线程、指定的寄存器（register）**里；`ldmatrix` 要求共享内存（shared memory）中 8×8 的小块按行连续。布局不对，你要么用不上这条指令，要么得先做一堆 `shfl` 把数据摆正——而线程洗牌（shuffle）的开销经常把 Tensor Core 省下的时间全吃掉。

这一层的布局约束是**离散的、不可协商的**：C 维必须是 8 或 16 的倍数，否则连门都进不去。所以“把 C 从 3 填充（padding）到 16”这种看似浪费的操作，本质也是布局优化——用 5 倍的计算量，换一张进入 Tensor Core 的门票。

### 2.4 银行冲突与异或重排（Bank Conflict & Swizzle）

共享内存有 32 个银行（bank），每个 4 字节宽。如果 32 个线程恰好访问同一个 bank 的不同地址，就串行化（serialize）32 次。

经典场景：一个 `[32][32]` 的分块（tile）按行存放，转置访问（transposed access）时列步长 = 32，正好是 bank 数的倍数 → 32 路冲突（32-way conflict）。解法有两个：填充成 `[32][33]`（把步长打歪），或者异或重排（XOR swizzle，把地址的高位异或进低位，让冲突的访问散开）。

Swizzle 是个特别漂亮的例子：它**不改变任何逻辑索引，只改变物理地址的位运算（bit operation）**。也就是说，它是在仿射映射之外，额外加了一层非仿射的“混淆”。现代 GPU 的共享内存布局、cuBLAS 的 CUTLASS 实现里到处是它。

### 2.5 CPU 侧同理，但参数不同

CPU 上是缓存行（cache line）64 B、单指令多数据（SIMD）16/32/64 B、以及页表（TLB）与大页（huge page）。原则一样：**让同时被访问的东西落在同一条 cache line、同一个页里**。差别在于 CPU 有巨量缓存和多级预取器（prefetcher），所以它对“跨步但可预测”的访问容忍度更高——这也是为什么 CPU 上 NCHW 活得比 GPU 上久。

---

## 三、一个具体例子：卷积为什么偏爱 NHWC

把 1×1 卷积看成通用矩阵乘（GEMM）：$M = N H W$，$N = K$（输出通道，output channel），$K = C$（输入通道，input channel）。隐式 GEMM（implicit GEMM）的内层循环沿 K 累加。

**NCHW 下，C 维的步长是 $H \cdot W$。**

沿 K 走一步，地址跳 $H \cdot W \cdot 4$ 字节。对 $56 \times 56$ 的特征图（feature map），这是 12 KB 的跳跃——每次累加都要一条新的 cache line，无一命中（cache miss），无法向量化。这个 GEMM 的算术强度（arithmetic intensity）被访存彻底淹没。

**NHWC 下，C 维的步长是 1。**

沿 K 连续。一次 128 B 的加载取回 32 个通道，正好喂进 32 条 FMA 流水线（pipeline）。A 矩阵（激活，activation）和 B 矩阵（权重，weight，`HWIO` 布局）的 K 维同时连续，皆大欢喜。

所以 cuDNN 从 Volta 时代起，Tensor Core 路径的最优选择基本都落在 NHWC（或 `NDHWC`）上；TensorFlow 干脆把 NHWC 定为默认；XLA 在 TPU 上默认也是 NHWC。这不是审美偏好，是硬件逼出来的。

**那 NCHW 什么时候是对的？** 当你要沿 W 维做向量化（比如 CPU 上的直接卷积（direct convolution）、或者某些基于窗口（window-based）的算子），或者当你的 C 维很小（比如第一层 RGB 三通道）时，NHWC 的“C 连续”根本没有东西可连续。

**工程上的第三条路：分块布局。** oneDNN 的 `nChw16c` 把 C 切成 16 个一组放到最内层：

```
[N][C/16][H][W][16]
```

块内 16 个通道连续 → 可向量化；块间保持空间局部性（spatial locality）→ 卷积窗口滑动依然顺序友好。这是 CPU 上 AVX-512 的标准答案，也是“为什么布局不是二选一，而是一个连续的设计空间（design space）”的最好例证。

| 布局（layout） | 最内层维（innermost dim） | 典型受益者 |
|---|---|---|
| NCHW | W | 早期 cuDNN、CPU 空间滤波（spatial filtering） |
| NHWC | C | Tensor Core implicit GEMM、TPU、TF 默认 |
| NCHWc (`nChw16c`) | c(16) | oneDNN + AVX-512 |
| 分块 NHWC + tile（tiled NHWC） | tile 内 | 大 tile GEMM、shared memory 复用（reuse） |
| 重排布局（swizzled layout） | 位混合（bit-mixed） | shared memory、CUTLASS |

---

## 四、布局的代数（Algebra of Layouts）：编译器凭什么能自动做这件事

如果布局只是“随手换个顺序”，编译器就没法推理了。真正让它可自动化的是：**布局构成一个可运算的代数结构（algebraic structure）**。

把布局看成函数 $L: \mathbb{Z}^d \to \mathbb{Z}$，那么：

- **复合**：$A \to B$ 再做 $B \to C$，等于 $A \to C$。可以符号化简（symbolic simplification）。
- **求逆**（inverse）：给定 $L_1, L_2$，算 $L_1 \circ L_2^{-1}$。
- **判等**（equivalence check）：如果 $L_1 \circ L_2^{-1}$ 是恒等映射（identity map），那么这次转换是**空操作（no-op）**，可以直接删掉。
- **降维投影**（projection）：如果某维 size = 1 或 stride = 0，可以把这一维投影掉——这是广播（broadcast）能免费穿布局的原因。

这套代数带来一个非常实用的能力：**编译器不需要真的搬数据，就能判断“这次搬运是不是白搬”**。TVM 里的 `BijectiveLayout`、XLA 里的 `Layout` 比较，都是这个思路的实现。

第二个关键概念是**布局敏感性（layout sensitivity）**：

- **不敏感**（layout-agnostic）：逐元素算子（elementwise operator）、广播、绝大多数激活函数（activation function）。布局可以**自由穿过**它们。
- **半敏感**：归约（对归约维敏感，对非归约维不敏感）、重塑（reshape，只有在步长满足整除关系时才是免费的（free））。
- **敏感**：卷积、GEMM、池化（pooling）、集合通信（collective communication，很多通信库对特定的分片（sharding）与排列有硬要求）。

编译器要做的第一件事，就是给每个算子打上这个标签。有了标签，“哪些区域可以统一布局”就变成了一个图上的**连通分量（connected component）划分**问题。

---

## 五、布局优化的三个层次

### 5.1 图级：传播与重写（Propagation & Rewriting）

这是最经典、也是收益最大的一层。目标函数（objective）很直白：

> **最小化转换次数 × 转换代价（conversion cost）**，同时让尽量大的子图（subgraph）共享同一种布局。

形式上这是个带权图标注问题（weighted graph labeling），每个算子从“可接受布局集合”（admissible layout set）里选一个标签，边上是转换代价，精确求解等价于一种多标签最小割（min-cut）变体，是 NP 难（NP-hard）的。所以现实中的编译器全都走“约束求解（constraint solving）+ 局部搜索（local search）+ 规则（heuristic rules）”的混合路线。

**XLA 的做法**（`LayoutAssignment` pass）比较优雅：先把所有硬约束（hard constraint）收集起来（cuDNN 要求 NHWC、群通信需要特定 sharding、某些 op 被用户通过 `kConstrained` 钉死），用并查集（union-find）把这些算子的布局合并成等价类（equivalence class）；然后从已约束的算子出发，向操作数（operand）和消费者（consumer）双向传播（“我要求输入是 NHWC”），传播不冲突就采纳，冲突就在边上插一个拷贝（copy）算子。最后再跑一轮消除，把 `copy∘copy` 和 `copy∘identity` 删掉。

**TensorFlow Grappler 的 `LayoutOptimizer`** 更朴素：纯图重写规则（graph rewriting rule），把 GPU 上的 NCHW 子图整体翻成 NHWC，边界处插转置（transpose）。优点是实现简单、可预测；缺点是对“混合布局”（mixed layout）这种真实情况无能为力。

**PyTorch Inductor 的思路**是“按需声明 + 冗余消除（redundant elimination）”：每个缓冲区（buffer）有 `FlexibleLayout`（随便）或 `FixedLayout`（钉死步长），外部内核（extern kernel，如 cuBLAS/cuDNN 调用）通过 `require_stride_order` 声明自己的要求；如果当前布局已满足，这个调用是空操作；不满足才插 copy。之后有独立的 pass 扫描并删掉相互抵消的 copy。这是一种**惰性（lazy）**策略：不预先规划全局最优，而是让约束自然浮现，再局部清理。

**TVM Relay** 则是显式重写：`ConvertLayout` 把 `conv2d` 从 `NCHW/HWIO` 改成 `NHWC/HWIO`，`AlterOpLayout` 把 `conv2d` 换成 `conv2d_NCHWc`，然后沿图传播。

### 5.2 算子级：布局就是调度（Layout is Schedule）

这一层有个洞见值得单独说：**分块本质上也是一种布局**。

`split` + `reorder` + `fuse` —— Halide 的调度三件套，说的全是“怎么把逻辑索引映射到物理顺序、执行顺序”。TVM 的 `schedule` 也一样。所谓“选 tile size”，就是在选一个粗粒度的分块布局；所谓“要不要把 C 切块”，就是在选 `NCHW` 还是 `NCHWc`。

一旦接受这个视角，自动调优（auto-tuning）的意义就清楚了：**Ansor、TensetT、AutoTVM 做的事情，是把布局决策从“人工规则”变成“搜索空间（search space）里的一个维度”**。Ansor 的草图（sketch）里就包含“这个 conv 用 NHWC 还是 NCHWc、C 切多大”，然后用实测或代价模型（cost model）挑。代价是编译时间（compile time），收益是不用为每种新硬件重新设计规则。

Triton 走了另一条路：程序员写块级程序（block-level program），不指定布局，编译器在 **TTGIR** 里把布局变成一等公民（first-class citizen）——`#blocked`、`#shared`、`#mma`、`#slice` 这些布局属性跟着每个值走，需要转换时显式插 `convert_layout`，最后再下降（lowering）成具体的寄存器与共享内存安排。这是目前“布局作为中间表示（IR）类型系统（type system）的一部分”最干净的工程实现。

MLIR 的 `linalg` 生态则更保守：布局藏在 `memref` 的仿射布局映射（affine layout map）里，`transform.structured.pack` 负责生成打包布局（packed layout），向量化靠 `vector.transfer` 的 `in_bounds` 与置换映射（permutation map）表达。灵活，但对全局布局决策的支持不如 XLA 系统化。

### 5.3 指令级：片段与 swizzle（Fragment & Swizzle）

这一层用户完全看不见，但它决定了上一层能不能成立。Tensor Core 的片段布局（fragment layout）、`ldmatrix` 的 swizzle 模式、寄存器 bank 的分配——这些是 CUTLASS 这类模板库（template library）花最多力气的地方。写编译器的人通常把这一层交给后端（backend，LLVM / NVPTX / 厂商库），但**如果你的布局在上两层选错了，这一层再优化也救不回来**。

---

## 六、代价模型（Cost Model）：什么时候转换才划算

这是布局优化里最容易做错的地方。很多人以为“转换 = 一次转置 = 读写一遍全张量”，其实真实情况分三档：

**第一档：可消除（eliminable，代价 ≈ 0）**
中间隔着逐元素算子或广播时，布局可以穿过去。这靠第四节那套代数判定。

**第二档：可融合（fusible，代价 ≈ 0，但需要后端支持）**
如果转换能吸收进前一个内核的尾声（epilogue）——写回（write-back）结果时直接按目标布局写——那它根本不是一个独立内核，只是一个不同的写地址。Inductor 和 Triton 都能做到这一点，前提是布局决策发生在融合之前（或者融合能感知布局，layout-aware fusion）。**这是最容易被低估的优化机会。**

**第三档：真搬运（real data movement，代价 = 2 × bytes / 有效带宽）**
访存受限（memory-bound），无法避免。这时唯一的策略是**把它放在张量最小的地方**：图的入口、权重加载（一次性）、或者通道数最小的那一层。

由此得到一条很实用的经验法则：

> **在“布局敏感算子”的连通分量内部统一布局；在分量边界转换；优先在张量尺寸最小处转换。**

举个完整的例子。`input(NCHW) → conv → bn → relu → ... → conv → output(NCHW)`，中间 20 个卷积：

- 入口转一次 NCHW→NHWC（代价 = 输入大小，通常很小，可能就 3 通道）
- conv/bn/relu 全部在 NHWC 里传播（bn 和 relu 完全不敏感，白送）
- 出口转一次 NHWC→NCHW（代价 = 输出大小）
- **总共 2 次转换，无论中间有 20 层还是 200 层**

如果中间夹了一个重塑或视图（`view`）操作，事情就麻烦了：`view` 要求步长兼容，布局一变 `view` 就失效，编译器被迫物化（materialize）一个 copy。这也是为什么 PyTorch 里 `.view()` 和 `.reshape()` 的混用经常是性能事故的源头。

---

## 七、主流实现横向对比

| 系统 | 布局的表示（representation） | 决策方式（decision） | 转换插入（insertion） | 特点 |
|---|---|---|---|---|
| **XLA** | `Layout` 对象（minor-to-major + tiles + memory space） | 约束收集 + 并查集 + 双向传播 | 冲突处插 `copy` + 消除 pass | 全局最优性最好，编译期确定 |
| **TVM** | `Layout` / `BijectiveLayout` | `ConvertLayout` / `AlterOpLayout` 显式重写；Ansor 搜索 | 显式插 `layout_transform` | 可组合性强，搜索空间可扩展 |
| **oneDNN** | `format_tag`（`nchw`, `nChw16c`, …） | 原语描述符（primitive descriptor）协商 + “任意格式”（format any）回退（fallback） | 库内部插重排（reorder） | CPU 上最成熟，分块格式（blocked format）体系完整 |
| **TF Grappler** | 无显式表示 | 规则式图重写 | 边界插 `transpose` | 简单可预测，不支持混合布局 |
| **Inductor** | `FlexibleLayout` / `FixedLayout` / `MutationLayout` | 惰性：`require_stride_order` 按需声明 | 冲突处插 copy + 冗余消除 | 与融合深度耦合，能吃掉第二档代价 |
| **Triton** | TTGIR 的 `#blocked`/`#shared`/`#mma`/`#slice` | 编译器推导 + 显式 `convert_layout` | IR 层显式 op | 布局是一等公民，最“干净” |
| **cuDNN / cuBLAS** | 用户指定 + 内部 blocked | 算法枚举（algorithm enumeration）+ 启发式（heuristic） | 隐式（implicit） | 黑盒（black box），但对用户最省心 |

这张表里有个值得注意的趋势：**布局的表示正在从“算子属性”（operator attribute）变成“IR 类型”（IR type）**。XLA 的 `Layout` 挂在指令（instruction）上，Triton 的 layout 是值的类型属性，Inductor 是 buffer 的属性。表示越显式，能做全局推理的空间越大——这也是 MLIR 生态正在走的方向。

---

## 八、实践中的坑（Pitfalls）

**1. 隐式转换在偷偷吃掉你的性能。**
PyTorch 里混用 `channels_last` 和默认布局，每层都在悄悄转置，而且 `torch.profiler` 里它们可能被归到内核名字里看不出来。判断方法：看是否有大量小内核（small kernel）的耗时占比异常高，或者直接导出（dump）FX 图（FX graph）看 `to_memory_format` 调用。

**2. `view` 是布局传播的杀手。**
`view` 只在步长满足整除关系时才是免费的。布局一变它就成了 copy。能用 `reshape` 的地方别用 `view`（反过来，需要确保零拷贝（zero-copy）的地方只能用 `view`）。

**3. 填充是双刃剑。**
把 C 从 3 padding 到 16，计算量 ×5.3，但对第一层这种“计算量本来就小、访存是瓶颈”的算子往往还是赚的。稳妥做法：第一层单独走 NCHW 特化路径（specialized path），从第二层开始才进 NHWC。

**4. 小张量上转换是纯亏。**
转换的内核启动开销（kernel launch overhead，~5 μs）可能超过收益。代价模型里必须包含固定开销项（fixed overhead），否则会为一堆 `[1, 64, 1, 1]` 的张量插满 transpose。

**5. 动态形状下布局决策会失效。**
布局的最优性依赖具体尺寸（比如 C 是否能被 16 整除）。动态形状（dynamic shape）下要么选保守方案（永远不用分块格式），要么做形状特化编译（shape-specialized compilation，Inductor 的动态形状支持就是这么做的）。

**6. 布局转换会改变归约顺序。**
融合进尾声的转换加上重排，可能让浮点累加顺序（floating-point accumulation order）变化，结果出现 1e-6 级的差异。对大多数推理（inference）无所谓，但对需要位精确（bit-exact）复现的训练与科学计算场景是个坑。

**7. 别忘了集合通信。**
分布式训练（distributed training）里，全归约（all-reduce）对张量的分片与排列有硬要求。布局优化如果只考虑单卡（single device），会在通信边界插一堆代价高昂的全对全（all-to-all）。

---

## 九、把心智模型收拢成一句话

回到开头那个 3 倍加速。

布局优化做的事情，抽象地说只有三件：

1. **感知（perception）**：给每个算子标注它“喜欢什么布局”和“能接受什么布局”。
2. **传播（propagation）**：在图上把偏好一致的区域尽量扩成大块，让布局转换的次数与块数同阶，而不是与层数同阶。
3. **定价（pricing）**：在区域边界选择最便宜的转换点，并尽力让转换被融合或消除掉。

所以，**布局优化的本质是：用最少的搬运（data movement），换取最大面积的“访存友好”。**

它之所以值得单独拿出来讲，是因为它揭示了一个反直觉的事实：在今天的加速器上，**“算得快”这件事，越来越不取决于你算了多少，而取决于你算的时候，东西是不是刚好在手边。** 布局就是决定“手边”的那层协议。而编译器的工作，就是替你在整张计算图上，把这份协议谈成。

下次看到一个模型在某个硬件上跑得莫名其妙地慢，先别怀疑算法——去看看它的内存布局，和那个硬件的访存粒度（memory access granularity），是不是在说同一种语言。