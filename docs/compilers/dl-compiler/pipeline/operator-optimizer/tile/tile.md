# 一块瓷砖里的性能秘密：深入浅出 DL 编译器中的 Tile

> **Tile** 的英文原意是"瓷砖"。铺地板时，没有人会一次浇一整块水泥地，而是把地面分成一块块大小合适的瓷砖，一块一块地铺。深度学习编译器处理张量计算时也是这样：先把巨大的计算切成大小合适的小块，再把每一块放到离计算单元最近的地方去算。
>
> 这篇文章从一个厨房的比喻讲起，依次介绍 tile 的数学本质、多级结构、尺寸选择、与算子融合的关系，最后讲 Halide、TVM、MLIR、Triton、CUTLASS、XLA/Pallas 等主流编译器分别如何实现 tile。

---

## 目录

1. 从厨房说起：为什么需要 Tile
2. 量化"慢"：算术强度与屋顶线模型
3. Tile 的本体：循环变换
4. 复用从哪里来：一个判断数据复用的简单规则
5. 多级分块：CPU 与 GPU 的分块结构
6. Tile 与并行：切出来的块分给谁
7. Tile 大小怎么选：约束与权衡
8. Tile 与算子融合：从 Halo 到 FlashAttention
9. 主流编译器中的 Tile 实现
10. 进阶话题：布局分块、Swizzle、动态形状、等价饱和
11. 总结

---

## 1. 从厨房说起：为什么需要 Tile

### 1.1 一个厨师的困境

假设你是一名厨师，要做 1000 份宫保鸡丁，厨房的布局如下：

| 位置 | 容量 | 取一次东西要多久 |
|---|---|---|
| 🏪 **城郊大仓库** | 无限大 | 开车 1 小时 |
| 🧊 **厨房冰箱** | 能放几十斤 | 走过去 1 分钟 |
| 🔪 **案板** | 只能放几样食材 | 伸手 2 秒 |
| ✋ **手里** | 一两样 | 0 秒 |

最笨的做法是：每做一份菜，都开车去仓库取一份鸡肉、一份花生、一份辣椒，回来做完，再去取下一份。1000 份菜就要跑 1000 趟仓库，时间几乎全花在路上，灶台大部分时间是空着的。

聪明的做法是：一次从仓库拉一车食材放进冰箱，每次从冰箱拿一批放到案板上，切好的食材在手边连续翻炒好几份。**每一级只在需要时从更远的那一级批量取货，取来的东西尽量多用几次再放回去。**

这就是 tile 要做的事。

### 1.2 对应到硬件

厨房的布局对应的就是硬件的**存储层次（Memory Hierarchy）**。以 NVIDIA A100 GPU 为例（数量级近似）：

```
         容量            访问延迟          带宽（整卡量级）
┌──────────────┐
│  寄存器       │   ~256 KB/SM      ~1 cycle         极高
│  (Register)  │   ← 手里
├──────────────┤
│  共享内存/L1  │   ~192 KB/SM      ~20-30 cycles    ~十几 TB/s
│(Shared Mem)  │   ← 案板
├──────────────┤
│  L2 Cache    │   40 MB           ~200 cycles      数 TB/s
│              │   ← 冰箱
├──────────────┤
│  HBM 显存     │   40/80 GB        ~400-600 cycles  ~1.5-2 TB/s
│  (DRAM)      │   ← 城郊仓库
└──────────────┘
```

而 A100 的 Tensor Core 的 FP16 峰值算力约 312 TFLOPS。也就是说，"灶台"非常快，"路"相对很慢。如果每次计算都要去 HBM 取数据，算力就会大量闲置。

**Tile（分块，也叫 Tiling 或 Loop Tiling/Blocking）** 的核心思想是：把大计算切成小块，使每一块需要的数据能放进更快的存储层级，并在数据被换出之前尽可能多次复用它。

---

## 2. 量化"慢"：算术强度与屋顶线模型

只有直觉还不够，我们需要一个能计算的指标。

### 2.1 算术强度

**算术强度（Arithmetic Intensity, AI）** 的定义是：

$$
\text{AI} = \frac{\text{计算量（FLOPs）}}{\text{访存量（Bytes）}}
$$

它表示每从内存搬运 1 字节数据，能做多少次运算。用厨房的话说，就是每跑一趟仓库能做出几份菜。

### 2.2 屋顶线模型

**屋顶线模型（Roofline Model）** 给出了一个程序能达到的性能上限：

$$
\text{可达性能} = \min(\text{峰值算力},\ \text{带宽} \times \text{AI})
$$

```
性能 (FLOPS)
  ▲
  │                 ┌────────────────────── 峰值算力（屋顶）
  │                /
  │               /   ← 拐点 (Ridge Point)
  │              /       AI = 峰值算力 / 带宽
  │             /
  │            /  ← 访存受限区 (Memory-bound)
  │           /       性能 = 带宽 × AI
  │          /
  └─────────┴──────────────────────────────▶ AI (FLOP/Byte)
       访存受限         │      计算受限 (Compute-bound)
```

对 A100 而言，拐点约为 312 TFLOPS / 2 TB/s ≈ **156 FLOP/Byte**。算术强度低于这个值的程序受带宽限制，高于这个值才受算力限制。

### 2.3 用矩阵乘做一次计算

以矩阵乘 `C[M,N] = A[M,K] × B[K,N]` 为例，数据类型为 FP16（2 字节）。

**不分块的朴素实现**：计算 C 的每个元素都要读取 A 的一整行和 B 的一整列，没有任何复用。每做一次乘加（2 FLOPs），就要读取 2 个元素（4 字节）：

$$
\text{AI}_{\text{naive}} = \frac{2}{4} = 0.5\ \text{FLOP/Byte}
$$

这离 156 差了两个多数量级，相当于 Tensor Core 有超过 99% 的时间在等数据。

**分块之后**：让一个计算单元负责 C 的一个 $T \times T$ 的块。每次沿 K 方向前进 $T_k$ 步，需要加载 A 的 $T \times T_k$ 块和 B 的 $T_k \times T$ 块：

$$
\text{访存量} = 2 \cdot T \cdot T_k \cdot 2\ \text{Bytes},\quad
\text{计算量} = 2 \cdot T^2 \cdot T_k\ \text{FLOPs}
$$

$$
\text{AI}_{\text{tiled}} = \frac{2T^2 T_k}{4 T T_k} = \frac{T}{2}\ \text{FLOP/Byte}
$$

**结论：算术强度与 tile 边长 $T$ 成正比。** $T=128$ 时 AI = 64，$T=256$ 时 AI = 128，已经接近拐点（再加上 L2 cache 的额外复用，就可以达到计算受限）。

这个公式解释了"为什么要 tile"，也解释了"为什么 tile 不能太小"。下面看 tile 具体是怎么实现的。

---

## 3. Tile 的本体：循环变换

在编译器看来，算子就是一个**循环嵌套（Loop Nest）**，所有循环变量的取值组合构成**迭代空间（Iteration Space）**。Tile 本质上是对迭代空间的重新划分和重新排序。

### 3.1 第一步：条带挖掘（Strip-mining / Split）

把一个循环拆成两层：

```c
// 原始
for (i = 0; i < 1024; i++)
    body(i);

// Split：i = io * 32 + ii
for (io = 0; io < 32; io++)        // 外层：第几块
    for (ii = 0; ii < 32; ii++)    // 内层：块内第几个
        body(io * 32 + ii);
```

单独 split 并不改变执行顺序，只是给循环换了一种写法。split 的作用是为后续变换提供可以操作的循环层次。

### 3.2 第二步：循环重排（Loop Reorder / Interchange）

**多维 tile = 对每个维度做 split + 把所有"块内循环"移到最内层。**

```c
// 原始的二维遍历
for (i = 0; i < M; i++)
    for (j = 0; j < N; j++)
        body(i, j);

// Tile：split i 和 j，然后 reorder 为 (io, jo, ii, ji)
for (io = 0; io < M/Ti; io++)
    for (jo = 0; jo < N/Tj; jo++)
        for (ii = 0; ii < Ti; ii++)        // ┐
            for (ji = 0; ji < Tj; ji++)    // ┘ 在一块瓷砖内部走完
                body(io*Ti + ii, jo*Tj + ji);
```

用图表示迭代空间的遍历顺序：

```
   原始顺序（逐行扫描）            Tile 后（逐块扫描）
  ┌──────────────────┐         ┌────┬────┬────┬────┐
  │→→→→→→→→→→→→→→→→→→│         │ 1  │ 2  │ 3  │ 4  │
  │→→→→→→→→→→→→→→→→→→│         │↘↘↘ │    │    │    │
  │→→→→→→→→→→→→→→→→→→│         ├────┼────┼────┼────┤
  │→→→→→→→→→→→→→→→→→→│         │ 5  │ 6  │ 7  │ 8  │
  │       ...        │         │    │    │    │    │
  └──────────────────┘         └────┴────┴────┴────┘
                                 先铺完一块瓷砖，再铺下一块
```

### 3.3 一个完整的矩阵乘 Tile

```c
// 原始三重循环
for (i = 0; i < M; i++)
  for (j = 0; j < N; j++)
    for (k = 0; k < K; k++)
      C[i][j] += A[i][k] * B[k][j];

// 三个维度都做 tile
for (io = 0; io < M; io += Ti)
  for (jo = 0; jo < N; jo += Tj)
    for (ko = 0; ko < K; ko += Tk)
      // ---- 以下处理一块：A[Ti×Tk], B[Tk×Tj], C[Ti×Tj] ----
      for (ii = io; ii < io + Ti; ii++)
        for (ji = jo; ji < jo + Tj; ji++)
          for (ki = ko; ki < ko + Tk; ki++)
            C[ii][ji] += A[ii][ki] * B[ki][ji];
```

最内三层循环访问的数据总量是 `Ti*Tk + Tk*Tj + Ti*Tj` 个元素，这就是这块 tile 的**工作集（Working Set）**。只要工作集能放进目标存储（例如 L1 或 shared memory），内层循环运行期间就不需要访问慢速内存。

### 3.4 合法性：不是所有循环都能随便 Tile

Tile 改变了执行顺序，所以必须保证不破坏**数据依赖（Data Dependence）**。经典结论是：**当一组循环是完全可交换的（Fully Permutable）时，对它们做 tile 是合法的。**

- 矩阵乘、卷积这类算子，空间轴之间没有依赖，归约轴上只有满足结合律的累加（浮点加法近似满足结合律），因此可以任意 tile。DL 编译器大部分时候面对的都是这种算子。
- 像 `A[i][j] = A[i-1][j] + A[i][j-1]` 这样的模板计算（Stencil）存在跨迭代依赖，需要先做**循环倾斜（Loop Skewing）**，把依赖方向变成可交换的，然后才能 tile。这是**多面体模型（Polyhedral Model）** 的经典应用场景。

---

## 4. 复用从哪里来：一个判断数据复用的简单规则

Tile 能提高性能的前提是存在**数据复用（Data Reuse）**。复用分为两种：

- **时间局部性（Temporal Locality）**：同一个数据在短时间内被多次使用。
- **空间局部性（Spatial Locality）**：相邻地址的数据被连续使用（一次加载一整条 cache line，没有浪费）。

### 4.1 判断规则：张量的下标中缺少哪个循环变量，它就沿哪个循环被复用

再看矩阵乘：

```
C[i][j] += A[i][k] * B[k][j]
```

| 张量 | 下标中包含的循环变量 | 不包含的循环变量 | 含义 |
|---|---|---|---|
| A | i, k | **j** | j 变化时 A[i][k] 不变，因此沿 j 方向复用 |
| B | k, j | **i** | 沿 i 方向复用 |
| C | i, j | **k** | 沿 k 方向复用（累加器一直留在原地） |

这条规则直接说明了 tile 的作用：**把 j 方向切出 Tj 个元素放在内层，A 的每个元素就会被复用 Tj 次；把 i 方向切出 Ti 个元素放在内层，B 的每个元素就会被复用 Ti 次。**

### 4.2 回到厨房

C 的 $T_i \times T_j$ 块就像一张订单表：

- A 的一行好比"一种主料"，B 的一列好比"一种配料"，C[i][j] 就是"主料 i + 配料 j"做出的菜。
- 朴素做法是每做一道菜都去仓库取一次主料和配料。
- 分块的做法是一次取来 $T_i$ 种主料和 $T_j$ 种配料放在案板上，然后做出 $T_i \times T_j$ 种组合。取货量是 $T_i + T_j$，产出量是 $T_i \times T_j$。

**取货量按"周长"增长，产出量按"面积"增长**，所以块越大越划算。这和第 2 节推导出的 $\text{AI} \propto T$ 是同一个结论。

### 4.3 循环顺序本身也会影响性能

即使不做 tile，循环顺序也很重要。以行主序（Row-major）存储为例：

```c
// ijk 顺序：最内层沿 k 移动，B[k][j] 是跨行访问，每次跳过 N 个元素
// ikj 顺序：最内层沿 j 移动，B[k][j] 和 C[i][j] 都是连续访问
for (i...) for (k...) { a = A[i][k]; for (j...) C[i][j] += a * B[k][j]; }
```

`ikj` 顺序的空间局部性更好，也更容易**向量化（Vectorization）**。因此 tile 之后块内循环的排列顺序也是调度要决定的内容。

---

## 5. 多级分块：CPU 与 GPU 的分块结构

存储层次有多级，tile 自然也要分多级。这就是**多级分块（Multi-level Tiling）**：每一级 tile 对应一级存储，外层的大块放进较大但较慢的存储，内层的小块放进较小但较快的存储。

### 5.1 CPU：GotoBLAS / BLIS 的经典结构

高性能 CPU GEMM 库（GotoBLAS、OpenBLAS、BLIS）使用的结构几乎是 CPU 多级 tile 的标准答案：

```
for jc in 0..N step nc          ← nc：B 的块放进 L3
  for pc in 0..K step kc        ← kc：B 的 kc×nc 面板，打包后放进 L3
    Pack B[pc:pc+kc, jc:jc+nc] → B̃
    for ic in 0..M step mc      ← mc：A 的 mc×kc 块，打包后放进 L2
      Pack A[ic:ic+mc, pc:pc+kc] → Ã
      for jr in 0..nc step nr        ← nr：B̃ 的一条 kc×nr 放进 L1
        for ir in 0..mc step mr      ← mr×nr：C 的块放进寄存器
          micro_kernel(Ã, B̃, C)      ← 微内核
```

其中有两个关键概念：

**① 微内核（Micro-kernel）**：最内层是一个 $m_r \times n_r$ 的**寄存器分块（Register Blocking）**。以 AVX2（16 个 256-bit `ymm` 寄存器，每个可放 8 个 fp32）为例，常用的配置是 $6 \times 16$：

```
C 累加器：6 行 × 2 个 ymm = 12 个 ymm 寄存器
B 的一行：2 个 ymm
A 的广播值：1 个 ymm
总计 15 / 16 个寄存器
```

每次 k 迭代加载 6 + 16 = 22 个数，执行 96 次 FMA，寄存器的复用率非常高。

**② 数据打包（Packing）**：把 A、B 的块复制成一块连续的内存，并按照微内核的访问顺序排列。这样可以消除跨步访问和 TLB 缺失，让微内核可以顺序读取数据。**Packing 实际上是在做"布局层面的 tile"**，第 10 节还会讲到。

### 5.2 GPU：CUTLASS 的层次化结构

GPU 上的多级 tile 同时对应**存储层次**和**并行层次**。NVIDIA CUTLASS 把它总结为下面这个结构：

```
                 C 矩阵 (M × N)
┌─────────────────────────────────────────────┐
│  Grid：所有 Thread Block                      │  ← 全局内存 (HBM)
│  ┌──────────────┬──────────────┬─────┐      │
│  │ Thread Block │              │     │      │
│  │  Tile        │   128×128    │ ... │      │  ← 共享内存
│  │ ┌─────┬─────┐│              │     │      │
│  │ │Warp │Warp ││              │     │      │
│  │ │Tile │Tile ││  64×64       │     │      │  ← 寄存器 (fragment)
│  │ ├─────┼─────┤│              │     │      │
│  │ │ ┌─┬─┐     ││              │     │      │
│  │ │ │M│M│ ... ││  16×8×16     │     │      │  ← Tensor Core MMA 指令
│  │ │ └─┴─┘     ││              │     │      │
│  │ └─────┴─────┘│              │     │      │
│  └──────────────┴──────────────┴─────┘      │
└─────────────────────────────────────────────┘
```

| 层级 | 典型大小 | 存储 | 并行单元 |
|---|---|---|---|
| **线程块分块（Threadblock Tile）** | 128×128×32 | 共享内存 | 一个线程块（Thread Block / CTA）运行在一个**流多处理器（Streaming Multiprocessor, SM）** 上 |
| **线程束分块（Warp Tile）** | 64×64×32 | 寄存器 | 一个**线程束（Warp）**，32 个线程 |
| **指令分块（Instruction Tile）** | 16×8×16 | 寄存器 | 一条 `mma.sync` 指令 |

在 CUTLASS 2.x 中，这三级 tile 直接作为模板参数出现：

```cpp
using Gemm = cutlass::gemm::device::Gemm<
    cutlass::half_t, cutlass::layout::RowMajor,      // A
    cutlass::half_t, cutlass::layout::ColumnMajor,   // B
    float,           cutlass::layout::RowMajor,      // C
    float,                                           // 累加类型
    cutlass::arch::OpClassTensorOp,
    cutlass::arch::Sm80,
    cutlass::gemm::GemmShape<128, 128, 32>,  // Threadblock Tile
    cutlass::gemm::GemmShape<64, 64, 32>,    // Warp Tile
    cutlass::gemm::GemmShape<16, 8, 16>      // Instruction Tile (MMA)
>;
```

最内层的指令分块必须与硬件的张量指令形状一致，这就是 tile 和**张量化（Tensorization）** 的衔接点：tile 负责把计算切到指令大小，tensorize 负责用硬件指令替换这一块。

### 5.3 Ansor 的结构模板："SSRSRS"与"SSSRRSRS"

TVM 的自动调度器 Ansor 把多级 tile 抽象成由两类字母组成的结构模板：

- **S = 空间轴（Spatial Axis）**：输出张量的维度，例如 i、j，可以并行。
- **R = 归约轴（Reduction Axis）**：被累加掉的维度，例如 k，不能直接并行。

| 目标 | 模板 | 含义（由外到内） |
|---|---|---|
| CPU | `SSRSRS` | 两级 S 分块分别对应并行和 cache，R 与 S 交替出现，提高寄存器复用 |
| GPU | `SSSRRSRS` | 前三级 S 分别绑定 blockIdx、虚拟线程（vthread）、threadIdx，后面的 R/S 用于共享内存和寄存器层 |

以 GPU 的 `SSSRRSRS` 为例，矩阵乘的 i 轴会被切成 5 段（对应 5 个 S），k 轴会被切成 3 段（对应 3 个 R）：

```
i → i0  i1  i2  ·   ·   i3  ·   i4
j → j0  j1  j2  ·   ·   j3  ·   j4
k →  ·   ·   ·  k0  k1  ·   k2  ·
    [S] [S] [S] [R] [R] [S] [R] [S]
     │   │   │   │       │       │
  block vthr thread  shared   寄存器层
```

这种 S、R 交替的结构有明确的用途：**R 层出现的位置就是加载数据的位置**。在 R 层之下的 S 层越大，加载进来的数据被复用的次数就越多。

---

## 6. Tile 与并行：切出来的块分给谁

Tile 不仅改善局部性，也是并行化的基本单位：**外层 tile 循环之间相互独立，可以直接分给不同的处理器。**

### 6.1 空间轴并行

C 的每个块之间没有依赖，所以外层的 `io, jo` 可以并行：
- CPU 上用 `#pragma omp parallel for` 并行外层 tile 循环；
- GPU 上把 `(io, jo)` 绑定到 `(blockIdx.y, blockIdx.x)`。

### 6.2 归约轴切分（Split-K）

当 M、N 很小而 K 很大时（例如 `M=N=256, K=65536`），按 128×128 切分只能得到 4 个块，而 A100 有 108 个 SM，大部分 SM 会闲置。

**Split-K** 的做法是把归约轴 K 也切开，交给不同的线程块，最后再把部分和加起来：

```
          K 方向切成 4 段
A: [ A0 | A1 | A2 | A3 ]       C = A0·B0 + A1·B1 + A2·B2 + A3·B3
                                    │       │       │       │
                                  Block0  Block1  Block2  Block3
                                    └───────┴───┬───┴───────┘
                                          最后归约（原子加或额外 kernel）
```

这样做用一些额外的归约开销换取了更多的并行度。CUTLASS 中有 `GemmSplitKParallel`，TVM 中有 `rfactor` 调度原语，作用都类似。

### 6.3 波次量化（Wave Quantization）：被忽视的尾巴

GPU 是按"波次"执行线程块的。假设每个 SM 同一时刻只运行一个块（简化假设），A100 有 108 个 SM：

| 问题规模 | Tile 大小 | 块数 | 波次数 | 最后一波利用率 |
|---|---|---|---|---|
| 4096×4096 | 128×128 | 32×32 = 1024 | 1024/108 ≈ **9.48** | 52/108 ≈ 48% |
| 4096×4096 | 256×128 | 16×32 = 512 | 512/108 ≈ **4.74** | 80/108 ≈ 74% |

就像搬家时最后一趟车只装了半车，**块的数量最好接近 SM 数量的整数倍**。这也是 tile 大小不能只考虑局部性的原因之一。较新的 **Stream-K** 方案把 K 方向的迭代均匀分配给固定数量的块，可以消除这个尾部效应。

### 6.4 块的执行顺序：L2 光栅化（Rasterization）

块的执行顺序也会影响 L2 cache 的命中率。如果按行优先顺序发射块，同一时间运行的块会共享 A 的同一行块，但 B 的块各不相同，B 的复用很差。Triton 教程中的 **"分组排序（Grouped Ordering）"** 让同时运行的块组成一个接近正方形的区域：

```
行优先顺序（L2 复用差）          分组顺序（GROUP_M=2）
 0  1  2  3  4  5  6  7          0  2  4  6  8 10 12 14
 8  9 10 11 12 13 14 15          1  3  5  7  9 11 13 15
16 ...                          16 18 ...
```

这是在"块与块之间"再做一次 tile，相当于为 L2 cache 设计的又一级分块。第 9 节会给出对应的代码。

---

## 7. Tile 大小怎么选：约束与权衡

这是 tile 中最难的问题。tile 太小则复用不足，tile 太大则存储放不下或并行度不够，最优解通常只存在于一个很窄的区间。

### 7.1 约束清单

以 GPU 上的 FP16 GEMM 为例，考虑 `BM=128, BN=128, BK=32`：

**① 容量约束（Capacity）**

```
共享内存：A 块 128×32×2B = 8 KB，B 块 32×128×2B = 8 KB
         每级流水 16 KB，3 级流水（Pipelining Stages）共 48 KB
         A100 每个 SM 最多可配置 164 KB 共享内存   ✓

寄存器：C 累加器 128×128 个 fp32，由 256 个线程分担
         每个线程 64 个累加寄存器，再加上 A/B fragment 和地址计算
         每个线程最多 255 个寄存器   ✓
```

**② 占用率（Occupancy）**：每个块使用的资源越多，一个 SM 上能同时驻留的块就越少，用来隐藏延迟的线程也越少。较大的 tile 提高了复用，但降低了占用率。

**③ 对齐约束（Alignment）**：
- 最内层 tile 必须是张量指令形状（例如 16×8×16）的整数倍；
- 全局内存访问需要满足**合并访存（Memory Coalescing）**，即一个 warp 内的线程访问连续地址，通常要求 tile 的连续维度是 32 或 64 的倍数；
- 向量化加载（例如 128-bit 的 `ld.global.v4`）要求地址对齐。

**④ Bank 冲突（Bank Conflict）**：共享内存分为 32 个 bank。如果 tile 的行跨度（stride）恰好是 bank 数的倍数，同一列的元素会落在同一个 bank 上，访问会被串行化。解决办法是**填充（Padding）**（每行多分配几个元素）或者 **Swizzle**（对地址做 XOR 重排）。

**⑤ 并行度**：块数需要足够多且尽量匹配 SM 数量（见 6.3 节）。

### 7.2 边界处理（Boundary Handling）

如果 M=1000 而 tile 为 128，就会多出一个不完整的块。常见的处理方法有三种：

| 方法 | 做法 | 优缺点 |
|---|---|---|
| **填充（Padding）** | 把张量补零到 1024 | 实现简单，但浪费计算，并且需要额外的内存拷贝 |
| **掩码/谓词（Masking / Predication）** | 加载和存储时检查越界，越界的位置不访问 | 不浪费内存，但每次访存都有判断开销。Triton 的 `mask=` 参数用的就是这种方式 |
| **循环剥离（Loop Peeling）** | 主体部分用无判断的快速路径，尾部单独生成一段代码 | 性能最好，但代码量变大 |

### 7.3 选择方法的演进：从多面体模型到搜索与学习

```
手写库             模板 + 搜索          自动生成搜索空间         解析建模 / 用户指定
(cuBLAS, MKL)  →  (AutoTVM)       →  (Ansor, MetaSchedule)  (Polyhedral / Triton)
人来定            人写模板、机器调参     机器生成结构、机器调参
```

- **AutoTVM**：人写调度模板，tile 大小作为"旋钮（Knob）"，然后用搜索算法和**代价模型（Cost Model）** 找出最优配置。
- **Ansor / MetaSchedule**：自动生成多级 tile 结构，在**搜索空间（Search Space）** 中进行进化搜索，并用 XGBoost 或神经网络作为代价模型。
- **多面体编译器**（Pluto、PPCG、AKG）：根据依赖关系和容量约束直接求解 tile 的形状。
- **Triton**：把 tile 大小交给用户声明，再通过 `@triton.autotune` 从少量候选配置中实测选出最优的。

下面沿着"多面体模型之后"这条主线，把 auto-tiling 的几条技术路线展开。

#### 7.3.1 起点：多面体模型的局限

多面体模型（Pluto、PPCG、isl 等，见 9.6 节）奠定了循环变换的理论基础：它精确建模迭代空间与依赖关系，能自动推导出 tiling / fusion / skewing 的**结构**，并保证变换合法。但在实践中有几个根本局限：

```
擅长：
    ✅ 循环变换合法性判定（依赖分析）
    ✅ 自动发现 tiling / fusion / skewing 的【结构】

痛点：
    ❌ tile size 的具体取值 → Pluto 只回答"可以 tile"，不回答"tile 多大最优"
       （tile size 选择本质上是非凸优化问题）
    ❌ 硬件张量指令映射（Tensor Core 等）→ 模型本身不涉及（见 Tensorize 一文 8.6 节）
    ❌ 搜索空间爆炸 + 解析代价模型不准
    ❌ 只适用于静态控制流的仿射循环嵌套（SCoP），对非仿射、动态 shape、
       稀疏计算、不规则访存支持弱
```

一句话：**多面体模型解决了"如何合法地变换循环"，却把"选多大的 tile"留给了后人。** 此后的工作大致沿以下几条路线展开。

#### 7.3.2 路线一：搜索式自动调度（工业界主流）

把 tiling/调度当作**搜索问题**，用代价模型 + 搜索算法自动探索：

| 系统 | 年份 | 核心思想 | 对 tiling 的处理 |
|---|---|---|---|
| **Halide auto-scheduler** | 2016+ | 算法与调度分离，beam search / 树搜索 + 学习代价模型 | 自动选择 tile 大小与 compute_at 位置 |
| **AutoTVM** | 2018 | 手写模板 + ML 代价模型 + 模拟退火搜索 | 模板中预定义 tiling 参数，搜索最优 tile size |
| **Ansor** | 2020 | **无模板**，分层生成 sketch + 随机注解 + 进化搜索 | 自动生成包含多种 tiling 结构的草图（见 5.3 节），再搜索参数 |
| **MetaSchedule** | 2022 | 统一 AutoTVM 与 Ansor，可编程的随机调度原语 | 用 `split`、`reorder`、`sample_perfect_tile` 等原语描述 tiling（见 9.2 节） |

```
计算定义（algorithm）
      │
      ▼
生成搜索空间（tiling 结构 / sketch）
      │
      ▼
代价模型（学习 / 解析） ◄──────┐
      │                       │ 实测结果反馈，迭代更新
      ▼                       │
搜索算法（进化 / beam / RL）───┘
      │
      ▼
最优 tile 配置 + 调度
```

Ansor 是分水岭：它不依赖手写模板，而是通过递归分解计算自动生成包含各种 tiling 结构的搜索空间，再用进化搜索 + 学习代价模型剪枝。这标志着 tile 选择从"理论推导"转向"数据驱动搜索"。

#### 7.3.3 路线二：多面体 + 自动调优

这条线试图**保留多面体的合法性保证**，同时用搜索或学习弥补 tile size 决策：

| 系统 | 特点 |
|---|---|
| **Tensor Comprehensions**（Facebook） | 多面体 IR + 遗传算法调 tile size |
| **Tiramisu** | 多层 IR，多面体调度 + 显式调度命令 |
| **AKG**（华为，昇腾） | 多面体自动 tiling + 针对 NPU 的存储层次（见 9.6 节） |
| **Polly / MLIR Affine** | LLVM / MLIR 内的多面体基础设施 |
| **LOOPer**（2024） | 首个使用深度学习代价模型的多面体自动调度器，预测不同 tile size 与循环变换组合的性能，弥补 Pluto 等解析代价模型不准的问题 |

#### 7.3.4 路线三：构造式——ROLLER

ROLLER（OSDI 2022，Microsoft）走了一条"**不搜索，而是构造**"的路。它的核心抽象 **rTile** 是一种与硬件特性对齐的 tile 表示：tile 形状要与内存事务宽度、bank 数、SM 数量、Tensor Core 规格等对齐。算子计算被建模为基于 rTile 的数据处理流水线，再通过递归构造算法直接生成 **rProgram**。

由于"对齐硬件"已经把有效 tile 的候选压缩到很少，ROLLER 的编译时间只需数秒，而不是搜索式方法的小时级，性能则与之相当。它说明：**把硬件约束（7.1 节）直接编码进 tile 的表示，就可以大幅缩小甚至消除搜索空间。**

#### 7.3.5 路线四：代价模型——从解析到学习

tile 选择的核心难点是**代价预测**，因为每次真实测量都很昂贵：

```
纯解析模型（roofline、cache model）→ 不够准
        ↓
学习式代价模型（XGBoost / GNN / Transformer）
    • TVM / Ansor 的代价模型
    • TenSet：大规模张量程序性能数据集，用于预训练与迁移
    • TLP、TiRex 等基于学习模型的性能预测器
        ↓
减少真实硬件测量次数，加速搜索
```

#### 7.3.6 路线五：强化学习

- **Pearl**（2025）：用深度强化学习选择代码优化序列（tiling、unroll、向量化等）。RL agent 学习的是"在什么代码上下文中应用什么优化"的**策略**，而不是对每个 kernel 从头搜索。
- **AutoTriton**（2025）：用强化学习自动生成 Triton kernel，包括 tiling 结构与参数，把"人写 Triton kernel"这个过程本身自动化。

#### 7.3.7 路线六：可分层的自动化

另一种思路是不追求全自动，而是在合适的抽象层提供自动化：

- **MLIR Linalg + Transform Dialect**（见 9.3 节）：编译器提供 tiling 的框架，由人或上层工具通过 transform 脚本指定多层分块（"tiling tower"）和 tile 大小；之后的向量化 / 张量化按 pass 逐层下降。社区也在推进"分块感知"的向量化，让 tile 之后的向量化自动衔接。
- **Triton**（见 9.4 节）：程序员管块级（tile 大小与块间数据流），编译器管块内（合并访存、共享内存、流水线、张量化）。

#### 7.3.8 演进脉络与对比

```
Polyhedral Model（1990s–2010s）
    │  理论优美，但 tile size 选择和张量指令映射是弱项
    │
    ├── 搜索驱动 ──────────────────────────────────────
    │   Halide auto-scheduler → AutoTVM (2018) → Ansor (2020) → MetaSchedule (2022)
    │
    ├── 多面体 + 调优 ─────────────────────────────────
    │   Tensor Comprehensions / Tiramisu / AKG → LOOPer (2024，DL 代价模型)
    │
    ├── 构造式 ────────────────────────────────────────
    │   ROLLER (2022) —— 硬件对齐的 rTile，秒级编译
    │
    ├── 学习 / RL ─────────────────────────────────────
    │   学习代价模型 + TenSet → Pearl (2025) / AutoTriton (2025)
    │
    ├── IR 结构 / 分层自动化 ─────────────────────────
    │   MLIR Linalg + Transform Dialect；Triton 块级编程
    │
    └── 融合与端到端（见 8.4 节）─────────────────────
        Welder (2023) / TileFlow (2023) → Nautilus (2026)
```

| 维度 | 多面体模型 | 搜索式（Ansor 等） | 构造式（ROLLER） |
|---|---|---|---|
| **tiling 结构** | 解析推导（合法性强） | 自动生成 sketch | 按硬件对齐规则构造 |
| **tile size** | 不擅长 | 搜索 + 代价模型 | 构造 + 少量评估 |
| **编译时间** | 较长 | 小时级 | 秒级 |
| **张量指令映射** | 不涉及 | 依赖 tensorize 原语 | 通过对齐 Tensor Core 规格间接支持 |
| **合法性保证** | ✅ 强 | 依赖框架 | 依赖框架 |
| **动态 shape** | 弱 | 逐步支持（见 10.4 节） | 弱 |

总体趋势：

- 从"纯编译器推导"走向"**搜索 + 学习**"的混合范式，多面体退居为合法性骨架；
- 从"通用循环优化"走向"**硬件感知**"：tile size 必须与 Tensor Core、共享内存等规格对齐；
- 从"全自动"走向"**可分层的自动化**"（Triton 让人管块级，MLIR 让人或工具管 transform pipeline）；
- 最新的方向是"**数学描述直接到高效 kernel**"，用逐层下降 + 自动调度统一处理 tiling、融合与张量化（见 8.4 节）。

> 注：2024 年之后的工作（LOOPer、Pearl、AutoTriton、Nautilus 等）仍在快速演进，具体数据与发表信息以原论文为准。

---

## 8. Tile 与算子融合：从 Halo 到 FlashAttention

到目前为止我们只讨论了单个算子。真实网络是由一串算子组成的，tile 与**算子融合（Operator Fusion）** 结合起来效果会更好。

### 8.1 分块后融合（Tile-and-Fuse）

考虑 `D = ReLU(A × B)`。不融合时，`A×B` 的结果会写回 HBM，然后 ReLU 再从 HBM 读出来。

分块后融合的做法是：**先对消费者（Consumer）做 tile，然后把生产者（Producer）中计算这块所需的部分移到这个 tile 循环内部去算。**

```
for each tile (io, jo):
    tmp_tile = matmul_tile(A, B, io, jo)   // 在寄存器中
    D[io, jo] = relu(tmp_tile)             // 直接使用，不经过 HBM
```

这正是 Halide 和 TVM 中 `compute_at` 原语的语义："把生产者的计算放到消费者的某一层循环下面"。MLIR 中对应的变换叫 **tile-and-fuse**。

### 8.2 Halo：卷积的"瓷砖缝"

对于逐元素算子，输出块和输入块是一一对应的。但对于卷积，一块输出需要一块**更大**的输入：

```
3×3 卷积，输出块 8×8：

       输入需要 10×10
  ┌──────────────────┐
  │ ░░░░░░░░░░░░░░░░ │  ← 外圈 1 个像素就是光环区域 (Halo Region)
  │ ░┌────────────┐░ │
  │ ░│            │░ │
  │ ░│  输出 8×8   │░ │
  │ ░│            │░ │
  │ ░└────────────┘░ │
  │ ░░░░░░░░░░░░░░░░ │
  └──────────────────┘
```

额外加载的比例是 (100−64)/64 ≈ 56%。如果把输出块扩大到 32×32，输入为 34×34，额外比例降到约 13%。又是周长与面积的关系。

如果把**两个**连续的 3×3 卷积融合，第二个卷积输出 8×8 需要中间结果 10×10，中间结果 10×10 又需要输入 12×12，halo 会逐层变大。相邻块的 halo 区域会被重复计算，这种做法叫做**重叠分块（Overlapped Tiling）**，本质上是用**重计算（Recomputation）** 来换取更少的内存读写。融合的层数越多，重复计算越多，因此融合的深度也需要权衡。

### 8.3 FlashAttention：Tile 的经典应用

注意力计算为 $O = \text{softmax}(QK^\top)V$，其中 $Q, K, V \in \mathbb{R}^{N \times d}$。标准实现会生成 $N \times N$ 的注意力矩阵 $S$。当 $N = 32\text{K}$ 时，一个头就需要 2 GB，读写 HBM 的开销非常大。

问题在于 softmax 需要整行的最大值和总和，看起来似乎没法对行做 tile。

FlashAttention 用**在线 Softmax（Online Softmax）** 解决了这个问题：对每个 Q 块，在依次处理 K/V 块的过程中维护两个统计量，即当前的行最大值 $m$ 和归一化分母 $\ell$。每处理一个新块，就用新的最大值修正之前的结果：

$$
m^{\text{new}} = \max(m, \tilde m),\quad
\ell^{\text{new}} = e^{m - m^{\text{new}}}\ell + e^{\tilde m - m^{\text{new}}}\tilde \ell
$$

$$
O^{\text{new}} = e^{m - m^{\text{new}}} O + e^{\tilde m - m^{\text{new}}} \tilde P V_j
$$

```
         K/V 块 j →
       ┌────┬────┬────┬────┐
Q 块 i │ S₀ │ S₁ │ S₂ │ S₃ │  每次只在 SRAM 中计算一个 Br×Bc 的块
       └────┴────┴────┴────┘  同时更新 m, ℓ, O；N×N 矩阵不会写回 HBM
         ──────────────▶
```

FlashAttention 展示了一个重要的事实：**能否对某个维度做 tile，有时取决于能否对算法做数学上的改写。** 普通的 tile 只是重新排列循环，FlashAttention 则先改写了归约的数学形式，才使 tile 成为可能。目前 Triton、TVM、MLIR 等都能表达这类 kernel，但通常还需要人工给出算法上的改写。

### 8.4 融合与分块的联合优化：Welder、TileFlow 与 Nautilus

8.1～8.3 节的例子都需要人来决定"融合哪些算子、在哪一层融合、块多大"。近年的研究开始把**融合 + 分块**作为一个整体自动优化：

- **Welder**（OSDI 2023）：引入 **tile-graph** 抽象，把一串算子的内存访问建模为 tile 之间的数据流图，从**整体访存**而不是单个算子的角度，逐层（全局内存 → 共享内存 → 寄存器）决定 tile 大小和融合边界。相比多面体模型，它更直接地考虑了存储层次的影响。
- **TileFlow**（MICRO 2023）：把融合数据流的设计空间刻画为三个维度——**计算顺序（Compute Ordering）、资源绑定（Resource Binding）、循环分块（Loop Tiling）**，并用以 tile 为中心的树形表示（tile-centric notation）表达各种融合数据流，为 tiling + fusion 的联合优化提供了形式化基础与快速的性能建模。
- **Nautilus**（2026，UIUC）：尝试从"类数学公式"的代数描述**全自动**编译出高效的分块 GPU kernel。它通过多层逐级下降（高层表达式重写 → tile 优化器），让自动调度器在搜索优化序列时既保持程序结构足够规整、便于 tile 优化器施展，又能捕捉归约融合等全局变换对性能的影响。对注意力，它能自动发现 FlashAttention-3 级别的融合 kernel，据报告在 GH200 上相比现有编译器吞吐量最高提升 23%，在 RTX 5090 上最高提升 42%。

这条线的意义在于：FlashAttention 式的"先改写数学、再分块"，正在从专家手工设计走向编译器自动发现。

---

## 9. 主流编译器中的 Tile 实现

下面用同一个矩阵乘例子，看各个编译器中 tile 是怎样表达的。

### 9.1 Halide：算法与调度分离的开创者

Halide 提出了**算法与调度分离（Decoupling Algorithm from Schedule）** 的思想：算法只描述"算什么"，调度单独描述"怎么算"，tile 属于调度的一部分。

```cpp
// 算法：只描述数学关系
Func C("C");
Var x("x"), y("y");
RDom k(0, K);                     // 归约域 (Reduction Domain)
C(x, y) = 0.0f;
C(x, y) += A(k, y) * B(x, k);

// 调度：描述执行方式
Var xo, yo, xi, yi;
C.update()
 .tile(x, y, xo, yo, xi, yi, 64, 64)   // 二维分块 = split ×2 + reorder
 .parallel(yo)                         // 外层块并行
 .vectorize(xi, 8);                    // 块内向量化
```

`tile()` 是 `split + reorder` 的简写。Halide 的 `compute_at` / `store_at` 是实现 tile-and-fuse 的基础，TVM 后来直接继承了这套原语。Halide 也有自动调度器（Adams2019、Li2018 等），可以自动选择 tile 大小。

### 9.2 TVM：从 TE 到 TensorIR + MetaSchedule

TVM 早期的 **TE（Tensor Expression）** 继承了 Halide 的调度原语。新一代的 **TensorIR** 以 **block** 作为计算单元，调度原语直接作用在 IR 上，每一步变换都可以检查和打印。

**算子定义：**

```python
import tvm
from tvm.script import tir as T

@T.prim_func
def matmul(A: T.Buffer((1024, 1024), "float32"),
           B: T.Buffer((1024, 1024), "float32"),
           C: T.Buffer((1024, 1024), "float32")):
    for i, j, k in T.grid(1024, 1024, 1024):
        with T.block("C"):
            vi, vj, vk = T.axis.remap("SSR", [i, j, k])   # S/R 标记轴的类型
            with T.init():
                C[vi, vj] = 0.0
            C[vi, vj] += A[vi, vk] * B[vk, vj]
```

注意 `"SSR"` 这个标记：TensorIR 显式记录了每个轴是空间轴还是归约轴，自动调度规则依靠这个信息来决定 tile 结构。

**手写一个 GPU 多级 tile 调度：**

```python
sch = tvm.tir.Schedule(matmul)
blk = sch.get_block("C")
i, j, k = sch.get_loops(blk)

# 多级 split：块 / 线程 / 每个线程负责的寄存器块
i0, i1, i2 = sch.split(i, factors=[None, 8, 8])   # 1024 = 16 × 8 × 8
j0, j1, j2 = sch.split(j, factors=[None, 8, 8])
k0, k1     = sch.split(k, factors=[None, 16])
sch.reorder(i0, j0, i1, j1, k0, k1, i2, j2)       # 得到 S S R R S 结构

# 并行映射
bx = sch.fuse(i0, j0); sch.bind(bx, "blockIdx.x")
tx = sch.fuse(i1, j1); sch.bind(tx, "threadIdx.x")

# 存储层次：在 k0 层把 A/B 的块搬进共享内存
A_sh = sch.cache_read(blk, 0, "shared"); sch.compute_at(A_sh, k0)
B_sh = sch.cache_read(blk, 1, "shared"); sch.compute_at(B_sh, k0)
# C 的累加器放在寄存器（local）中，最后写回
C_loc = sch.cache_write(blk, 0, "local"); sch.reverse_compute_at(C_loc, tx)
# （此处省略协同加载的线程绑定和向量化）
```

可以看到，tile 在 TVM 中不是单个原语，而是 **split、reorder、fuse、bind、cache_read/write、compute_at** 的组合。这几个原语分别处理"切分、排序、并行、存储"四个方面。

**MetaSchedule 自动生成 tile：**

```python
# MultiLevelTiling 调度规则内部的核心逻辑（简化）
factors = sch.sample_perfect_tile(i, n=5, max_innermost_factor=64)
i0, i1, i2, i3, i4 = sch.split(i, factors=factors)
```

`sample_perfect_tile` 会随机采样一组乘积恰好等于循环长度的分解因子，作为搜索空间中的一个决策。MetaSchedule 内置了多种规则：
- `MultiLevelTiling`：通用的多级 tile（对应 Ansor 的 SSRSRS / SSSRRSRS）；
- `MultiLevelTilingTensorCore`：最内层强制对齐到 Tensor Core 指令形状，并在之后自动做 tensorize；
- `MultiLevelTilingWideVector` 等：面向特定目标的变体。

### 9.3 MLIR：基于接口的 Tile 与 Transform Dialect

MLIR 的设计思路是："tile 不应该绑定在某一种算子上，而应该作为一个**接口（Interface）**"。

- **`TilingInterface`**：任何实现了这个接口的 op（`linalg.matmul`、`linalg.conv`、`linalg.generic`，以及自定义 op）都能被统一的 tile 驱动处理。op 只需要回答几个问题：迭代空间是什么，每个轴是 parallel 还是 reduction，给定一个块的偏移和大小时，需要输入的哪一部分。
- tile 的结果是 `scf.for`（串行循环）或 `scf.forall`（并行循环）包裹的小尺寸 linalg op，再配合 `tensor.extract_slice` / `tensor.insert_slice` 表示取出和放回数据块。

**Transform Dialect** 让调度本身也成为一段 IR：

```mlir
module attributes {transform.with_named_sequence} {
  transform.named_sequence @__transform_main(
      %root: !transform.any_op {transform.readonly}) {
    %mm = transform.structured.match ops{["linalg.matmul"]} in %root
        : (!transform.any_op) -> !transform.any_op

    // 第一级：M、N 轴切成 128×128，用并行的 forall 映射到 workgroup / block
    %t1, %forall = transform.structured.tile_using_forall %mm
        tile_sizes [128, 128]
        : (!transform.any_op) -> (!transform.any_op, !transform.any_op)

    // 第二级：在块内沿 K 轴（归约轴）串行分块
    %t2, %loop = transform.structured.tile_using_for %t1
        tile_sizes [0, 0, 32]        // 0 表示该维不切分
        : (!transform.any_op) -> (!transform.any_op, !transform.any_op)
    transform.yield
  }
}
```

> 注：MLIR 的 transform op 名称和签名在不同版本之间变化较大（例如早期叫 `transform.structured.tile`），请以所用版本的文档为准。

基于 MLIR 的 **IREE** 编译器把 tile 分成几层：分发层（Distribution，对应 workgroup）、归约层、向量层（Vector，对应向量寄存器），每层的 tile 大小记录在 `lowering_config` 属性中。最内层的 tile 被下降到 `vector.contract`，之后再交给 `nvgpu.mma_sync`、`amx`、`arm_sme` 等硬件 dialect，从而完成从 tile 到张量化的衔接。`transform.structured.fuse_into_containing_op` 则提供了 tile-and-fuse 的能力。

### 9.4 Triton：把 Tile 作为编程模型

Triton 的思路与前面几种都不同：**它不让编译器去推断 tile，而是让用户直接以 tile 为单位编写程序（Block-level Programming）。** 一个 Triton 程序实例（program）处理一个块，块内部的线程映射、共享内存分配、张量化和流水线都由编译器负责。

```python
import triton
import triton.language as tl

@triton.autotune(
    configs=[
        triton.Config({'BLOCK_M': 128, 'BLOCK_N': 256, 'BLOCK_K': 64, 'GROUP_M': 8},
                      num_stages=3, num_warps=8),
        triton.Config({'BLOCK_M': 64,  'BLOCK_N': 64,  'BLOCK_K': 32, 'GROUP_M': 8},
                      num_stages=4, num_warps=4),
    ],
    key=['M', 'N', 'K'],           # 问题形状变化时重新调优
)
@triton.jit
def matmul_kernel(a_ptr, b_ptr, c_ptr, M, N, K,
                  stride_am, stride_ak, stride_bk, stride_bn, stride_cm, stride_cn,
                  BLOCK_M: tl.constexpr, BLOCK_N: tl.constexpr,
                  BLOCK_K: tl.constexpr, GROUP_M: tl.constexpr):
    # ---- 分组排序 (Grouped Ordering)，提高 L2 复用（见 6.4 节）----
    pid = tl.program_id(0)
    num_pid_m = tl.cdiv(M, BLOCK_M)
    num_pid_n = tl.cdiv(N, BLOCK_N)
    num_pid_in_group = GROUP_M * num_pid_n
    group_id = pid // num_pid_in_group
    first_pid_m = group_id * GROUP_M
    group_size_m = min(num_pid_m - first_pid_m, GROUP_M)
    pid_m = first_pid_m + (pid % num_pid_in_group) % group_size_m
    pid_n = (pid % num_pid_in_group) // group_size_m

    # ---- 当前块负责的坐标范围 ----
    offs_m = pid_m * BLOCK_M + tl.arange(0, BLOCK_M)
    offs_n = pid_n * BLOCK_N + tl.arange(0, BLOCK_N)
    offs_k = tl.arange(0, BLOCK_K)
    a_ptrs = a_ptr + offs_m[:, None] * stride_am + offs_k[None, :] * stride_ak
    b_ptrs = b_ptr + offs_k[:, None] * stride_bk + offs_n[None, :] * stride_bn

    acc = tl.zeros((BLOCK_M, BLOCK_N), dtype=tl.float32)   # 寄存器累加器
    for k in range(0, tl.cdiv(K, BLOCK_K)):                # 沿归约轴串行分块
        k_remaining = K - k * BLOCK_K
        a = tl.load(a_ptrs, mask=(offs_m[:, None] < M) & (offs_k[None, :] < k_remaining), other=0.0)
        b = tl.load(b_ptrs, mask=(offs_k[:, None] < k_remaining) & (offs_n[None, :] < N), other=0.0)
        acc += tl.dot(a, b)            # 编译器负责下降为 MMA / WGMMA（张量化）
        a_ptrs += BLOCK_K * stride_ak
        b_ptrs += BLOCK_K * stride_bk

    c_ptrs = c_ptr + offs_m[:, None] * stride_cm + offs_n[None, :] * stride_cn
    tl.store(c_ptrs, acc.to(tl.float16),
             mask=(offs_m[:, None] < M) & (offs_n[None, :] < N))   # 掩码处理边界
```

这段代码中包含了前面讲过的很多概念：
- `BLOCK_M/N/K` 是线程块级的 tile 大小；
- `GROUP_M` 是为 L2 设计的块排序；
- `mask=` 是边界处理中的掩码方法；
- `num_stages` 是软件流水的级数；
- `num_warps` 间接决定了 warp 级 tile 的划分。

Triton 编译器内部用**布局编码（Layout Encoding）**（如 `#blocked`、`#mma`、`#shared`）描述块中的元素如何分配到线程和寄存器上。warp 级和指令级的 tile 是由编译器根据这些布局自动推导出来的。

### 9.5 XLA 与 Pallas：从布局分块到 BlockSpec

**XLA** 中的 tile 有两种含义：

1. **计算分块**：GPU 后端在生成归约（Reduction）和转置（Transpose）kernel 时使用 tile。例如经典的**分块转置（Tiled Transpose）**：先把一个 32×32 的块按行读入共享内存，再按列写出，使读和写都满足合并访存。近年来 XLA GPU 的矩阵乘融合越来越多地通过 Triton 来生成代码。

2. **布局分块（Layout Tiling）**：TPU 的内存本身就是按 tile 组织的。HLO 中可以看到这样的布局：

   ```
   f32[1024,1024]{1,0:T(8,128)}
   ```

   `T(8,128)` 表示这个张量在内存中以 8×128 的块为单位存储，这对应 TPU 向量寄存器（8 个 sublane × 128 个 lane）的形状。如果张量维度不能整除这个形状，就会产生填充浪费。这也是为什么 TPU 上建议把维度设为 128 的倍数。

**Pallas**（JAX 的 kernel 语言）通过 **BlockSpec** 显式描述 tile：

```python
from jax.experimental import pallas as pl
import jax, jax.numpy as jnp

def matmul_kernel(x_ref, y_ref, z_ref):
    @pl.when(pl.program_id(2) == 0)          # 每个输出块的第一次 K 迭代时清零
    def _():
        z_ref[...] = jnp.zeros_like(z_ref)
    z_ref[...] += x_ref[...] @ y_ref[...]     # 块内计算

def matmul(x, y, bm=128, bk=128, bn=128):
    m, k = x.shape
    _, n = y.shape
    return pl.pallas_call(
        matmul_kernel,
        out_shape=jax.ShapeDtypeStruct((m, n), x.dtype),
        grid=(m // bm, n // bn, k // bk),                        # 块网格
        in_specs=[pl.BlockSpec((bm, bk), lambda i, j, kk: (i, kk)),
                  pl.BlockSpec((bk, bn), lambda i, j, kk: (kk, j))],
        out_specs=pl.BlockSpec((bm, bn), lambda i, j, kk: (i, j)),
    )(x, y)
```

`BlockSpec` 由两部分组成：**块形状**和**索引映射函数（index_map）**。后者描述"第 (i, j, kk) 个程序实例需要哪一块数据"。Pallas 在 TPU 上会根据这些信息自动生成从 HBM 到 VMEM 的流水化搬运（双缓冲）。这种写法把 tile 的数据流表达得非常清楚。

### 9.6 多面体编译器与 NPU 编译器

- **多面体模型（Polyhedral Model）**：把迭代空间看作整数点构成的多面体，把依赖表示为仿射关系，用整数线性规划求出合法且局部性好的**分块超平面（Tiling Hyperplane）**。代表性工作有 Pluto、PPCG、Tensor Comprehensions（Facebook）、Tiramisu 和华为的 **AKG**。它的优点是能够严格处理依赖关系复杂的循环，缺点是编译时间较长，对非仿射计算的支持有限。多面体模型之后 tile 大小选择的各条技术路线见 7.3 节。

- **昇腾 NPU（CANN / AKG / Ascend C）**：昇腾的存储层次是 GM（全局内存）→ L1 Buffer → L0A/L0B（Cube 单元的输入缓冲）→ L0C（累加缓冲），以及供 Vector 单元使用的 Unified Buffer，每一级都需要显式的 tile 和数据搬运。在 Ascend C 编程中，开发者需要在 Host 侧编写 **Tiling 函数**，根据输入形状计算出每个核、每次循环处理的数据块大小，将结果作为 TilingData 传给 Device 侧的 kernel。这把"tile 大小的决策"和"kernel 的执行"在架构上明确分开了。

### 9.7 横向对比

| 编译器 | Tile 的表达方式 | 谁来决定 tile 大小 | 特点 |
|---|---|---|---|
| **Halide** | `tile/split/reorder` + `compute_at` | 人工 / 自动调度器 | 算法与调度分离的开创者 |
| **TVM (TE/TIR)** | `split/reorder/fuse/bind/cache_*` | AutoTVM 模板 → Ansor/MetaSchedule 自动搜索 | 搜索空间自动生成，调度原语丰富 |
| **MLIR / IREE** | `TilingInterface` + Transform Dialect | 启发式配置 / transform 脚本 | 基于接口，可组合，覆盖多种硬件 |
| **Triton** | 用户编写块级程序 | 用户给出候选，autotune 实测选择 | 块级编程，块内由编译器负责 |
| **CUTLASS / CuTe** | 模板参数 `GemmShape` / CuTe Layout | 人工 / 性能分析工具 | 性能标杆，层次结构清晰 |
| **XLA / Pallas** | emitter 内部 tile / 布局 `T(8,128)` / `BlockSpec` | 启发式 / 用户 | 布局分块和计算分块并存 |
| **多面体 (Pluto/AKG)** | 仿射调度 + 分块超平面 | 求解器 | 依赖分析严格 |

---

## 10. 进阶话题

### 10.1 布局分块（Layout Tiling）：把块固化到存储格式中

与其在每次计算时重新从普通布局中取出数据块，不如**直接把数据按块存储**：

```
NCHW  →  NCHW[x]c   (例如 NCHW16c：通道每 16 个为一组，放在最内层)

原始 C 维度：  c0 c1 c2 ... c31
分块后：      [c0..c15] [c16..c31]   ← 每组 16 个连续，正好对应一个 AVX-512 寄存器
```

- **Intel oneDNN** 使用 `nChw16c` 等**分块布局（Blocked Layout）**，以匹配 AVX-512 的宽度；
- **昇腾** 使用 `NC1HWC0`，其中 C0 = 16，对应 Cube 单元的分形（fractal）大小；
- **TPU** 使用 `T(8,128)` 内存布局；
- TVM 的 `AlterOpLayout` pass、MetaSchedule 的 `transform_layout` 原语，以及 MLIR 的 `tensor.pack` / `tensor.unpack` 都是用来做布局分块的工具。

布局分块相当于提前完成了第 5.1 节中的 Packing。计算分块的形状和布局分块的形状一致时效率最高。图级优化通常会尽量让布局转换只在网络入口和出口发生一次，而不是在每个算子之间反复转换。

### 10.2 Swizzle：块内的位置重排

在 Hopper/Ampere GPU 上，把块写入共享内存时通常不是按行原样存放，而是对地址做 **XOR Swizzle**：

```
物理列号 = 逻辑列号 XOR (行号 % 8)
```

这样，同一逻辑列的不同行会被分散到不同的 bank 上，既不需要 padding 浪费空间，也能消除 bank 冲突。CuTe 的 `Swizzle<B, M, S>` 和 Hopper TMA 的 swizzle 模式都是这样做的。Triton 的 `#shared` 布局中也有相应的 `vec/perPhase/maxPhase` 参数。

### 10.3 软件流水与双缓冲：在时间维度上安排 Tile

Tile 把计算在空间上切开以后，还可以在**时间**上让不同块的搬运和计算重叠：

```
不做流水：  [Load 0][Comp 0][Load 1][Comp 1][Load 2][Comp 2]

双缓冲：    [Load 0][Load 1][Load 2][Load 3]
                    [Comp 0][Comp 1][Comp 2][Comp 3]
                    ↑ 计算第 i 块的同时加载第 i+1 块
```

这称为**软件流水（Software Pipelining）**，两级的情况叫**双缓冲（Double Buffering）**。它的代价是共享内存占用乘以流水级数，所以 tile 大小和流水级数需要一起考虑（见 7.1 节的容量计算）。Ampere 的 `cp.async`、Hopper 的 **TMA（Tensor Memory Accelerator）** 都是为异步搬运 tile 设计的硬件。TMA 的描述符中直接写明了 tile 的形状，说明 tile 已经成为硬件层面的概念。Hopper 的**线程块集群（Thread Block Cluster）** 还在 block 之上又增加了一个层级，集群内的块可以通过**分布式共享内存（Distributed Shared Memory）** 和 TMA 多播共享数据。

### 10.4 动态形状（Dynamic Shape）下的 Tile

在 LLM 推理中，序列长度和 batch 大小会动态变化，tile 大小没办法针对某一个形状调到最优。常用的策略有：

- **分桶（Bucketing）**：把形状划分成若干区间，每个区间分别编译一个 kernel；
- **符号化 Tile**：tile 大小保持固定，循环次数作为符号变量，边界用掩码处理（Triton 和 TVM Relax 都支持）；
- **运行时选择**：预先编译多种 tile 配置，在运行时根据实际形状选择（cuBLAS 的启发式选择、CUTLASS 的 profiler 结果、Ascend C 的 Host 侧 Tiling 函数都属于这类方法）。
- 特殊情况：在 decode 阶段 M 很小（M=1~16），大块 tile 会造成大量浪费，因此会改用 Split-K 或者 GEMV 专用的 tile 方案。

多面体模型假设静态的仿射边界，这正是它在动态形状场景下吃力的原因；TVM Unity / Relax 等则把**符号化形状**贯穿到 tile 与张量化的决策中。

### 10.5 等价饱和：避免变换的阶段顺序问题

tile、融合、张量化等变换之间相互影响，按固定顺序逐个应用时，前一步的选择可能堵死后一步更好的选择，这就是**阶段顺序问题（Phase-Ordering Problem）**。

**等价饱和（Equality Saturation）** 用 **e-graph** 同时保存一个程序的所有等价形式：先把所有重写规则（例如各种 split / reorder / 融合方式）反复应用到饱和，再从 e-graph 中按代价模型抽取最优程序，从而避免过早提交某个变换。

- **egg / egglog**：通用的 e-graph 库，已被用于探索 tiling / tensorize 等变换空间；
- 在张量图层，**TASO / PET** 用类似的思路做子图替换，**Tensat** 则直接用 egg 实现了图级的等价饱和优化。

这一方向目前主要处于研究阶段，难点在于 e-graph 规模的膨胀与抽取阶段的代价建模。

---

## 11. 总结

回到开头的厨房：

| 厨房 | DL 编译器 |
|---|---|
| 分批取食材 | **Tile**：把迭代空间切块 |
| 案板一次放多少 | 工作集要能放进目标存储（容量约束） |
| 一批食材做尽量多的菜 | **数据复用**，AI ∝ tile 边长 |
| 仓库 → 冰箱 → 案板 → 手里 | **多级分块**，对应存储层次 |
| 多位厨师各负责一批 | 外层 tile 并行（block / SM） |
| 最后一锅只做半锅 | 波次量化、边界处理 |
| 炒这锅时洗下一锅的菜 | 软件流水 / 双缓冲 |
| 两道菜共用中间食材，不放回冰箱 | Tile-and-Fuse |
| 食材出厂就按份分装 | 布局分块（Layout Tiling） |

最后归纳几条要点：

1. **Tile 的目的**：用周长级的访存换取面积级的计算，把 Memory-bound 的计算推向 Compute-bound。
2. **Tile 的实现**：split + reorder 是基本操作，再配合 bind（并行）、cache/compute_at（存储）、vectorize/tensorize（指令）才能构成完整的调度。
3. **Tile 的层次**：有几级存储和几级并行，通常就有几级 tile，最内层与硬件指令形状对齐。
4. **Tile 的权衡**：大块提高复用，小块提高并行度和占用率。容量、对齐、bank 冲突、波次量化和边界处理共同决定了最优 tile 大小。
5. **Tile 的发展方向**：从人工编写（cuBLAS）到模板搜索（AutoTVM），再到自动生成搜索空间（Ansor/MetaSchedule）；多面体模型退居合法性骨架，tile 大小交给搜索、学习代价模型、强化学习或硬件对齐的构造（ROLLER）来决定；另一个方向是把 tile 交给用户作为编程模型（Triton/Pallas）；融合与分块的联合优化（Welder、TileFlow、Nautilus）正走向端到端自动化；同时硬件也开始直接支持 tile（TMA、AMX、NPU 的分形格式）。

不管编译器的形式如何变化，它们处理的都是同一个问题：**按照硬件的存储层次，把数据和计算组织成大小合适的块。**

---

### 延伸阅读

- Goto & van de Geijn, *Anatomy of High-Performance Matrix Multiplication*, 2008（CPU GEMM 多级分块的经典论文）
- Ragan-Kelley et al., *Halide: A Language and Compiler for Optimizing Parallelism, Locality, and Recomputation*, PLDI 2013
- Chen et al., *TVM: An Automated End-to-End Optimizing Compiler for Deep Learning*, OSDI 2018
- Zheng et al., *Ansor: Generating High-Performance Tensor Programs for Deep Learning*, OSDI 2020
- Feng et al., *TensorIR: An Abstraction for Automatic Tensorized Program Optimization*, ASPLOS 2023
- Tillet et al., *Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations*, MAPL 2019
- Dao et al., *FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness*, NeurIPS 2022
- Bondhugula et al., *A Practical Automatic Polyhedral Parallelizer and Locality Optimizer*, PLDI 2008（Pluto）
- Vasilache et al., *Tensor Comprehensions: Framework-Agnostic High-Performance Machine Learning Abstractions*, 2018
- Baghdadi et al., *Tiramisu: A Polyhedral Compiler for Expressing Fast and Portable Code*, CGO 2019
- Zhao et al., *AKG: Automatic Kernel Generation for Neural Processing Units using Polyhedral Transformations*, PLDI 2021
- Chen et al., *Learning to Optimize Tensor Programs*, NeurIPS 2018（AutoTVM）
- Adams et al., *Learning to Optimize Halide with Tree Search and Random Programs*, SIGGRAPH 2019
- Shao et al., *Tensor Program Optimization with Probabilistic Programs*, NeurIPS 2022（MetaSchedule）
- Zheng et al., *TenSet: A Large-scale Program Performance Dataset for Learned Tensor Compilers*, NeurIPS 2021
- Zhu et al., *ROLLER: Fast and Efficient Tensor Compilation for Deep Learning*, OSDI 2022
- Shi et al., *Welder: Scheduling Deep Learning Memory Access via Tile-graph*, OSDI 2023
- Zheng et al., *TileFlow: A Framework for Modeling Fusion Dataflow via Tree-based Analysis*, MICRO 2023
- Willsey et al., *egg: Fast and Extensible Equality Saturation*, POPL 2021
- NVIDIA CUTLASS 文档：*Efficient GEMM in CUDA*
- MLIR 文档：*Transform Dialect Tutorial*、*Linalg Dialect Rationale*