# 印章式计算：深入浅出 DL 编译器中的 Tensorize

> 想象你在抄写一本书。最开始你用毛笔一个字一个字地写；后来有了排笔，一笔能刷出一整行；再后来有了**印章**，盖一下就印出一整块图案。
>
> 硬件的计算单元也是这样演进的：从 **标量（Scalar）** 到 **向量（Vector）**，再到 **张量（Tensor）**。现代 AI 芯片最强的算力几乎都来自这些"印章"：NVIDIA 的 Tensor Core、Intel 的 AMX、ARM 的 SME、Google TPU 的 MXU、昇腾的 Cube 单元。
>
> 印章有固定的大小和固定的图案，纸必须铺在印台上、摆正方向才能盖。编译器要做的就是在算子的循环嵌套中找出"可以盖章的那一块"，把这块的数据准备成印章要求的格式，再把整块计算换成一次盖章。这个过程就是 **Tensorize（张量化）**。
>
> 本文是《深入浅出 DL 编译器中的 Tile》的姊妹篇。Tile 负责把计算切成小块，Tensorize 负责用硬件指令一次算完一块。

---

## 目录

1. 从毛笔到印章：为什么需要 Tensorize
2. 硬件"印章"图鉴：主流张量指令一览
3. Tensorize 的本质：识别、匹配、替换
4. 印章的使用说明：一条张量指令的"契约"
5. 动手实践一：在 CPU 上用 VNNI 张量化 int8 矩阵乘
6. 动手实践二：在 GPU 上用 Tensor Core 张量化矩阵乘
7. 匹配是怎样完成的：编译器如何判断"这块能盖章"
8. 自动张量化：让卷积等算子也能用上印章
9. 不只是计算：数据搬运的张量化
10. 主流编译器中的 Tensorize 实现
11. 难点与进阶话题
12. 总结

---

## 1. 从毛笔到印章：为什么需要 Tensorize

### 1.1 计算单元的三次升级

以 `C += A × B` 中最基础的乘加运算为例：

| 时代 | 计算单元 | 一条指令完成的工作 | 比喻 |
|---|---|---|---|
| 标量 | **融合乘加（Fused Multiply-Add, FMA）** | 1 次乘加 | 毛笔写一个字 |
| 向量 | **单指令多数据（Single Instruction Multiple Data, SIMD）**，如 AVX-512、NEON | 8~16 次乘加（一维） | 排笔刷一行 |
| 张量 | **张量指令（Tensor Instruction）/ 矩阵乘累加（Matrix Multiply-Accumulate, MMA）** | 数百到数万次乘加（二维/三维） | 印章盖一块 |

例如 NVIDIA 的一条 `mma.sync.m16n8k16` 指令由一个线程束（Warp，32 个线程）协同执行，完成 16×8×16 = **2048 次乘加**。TPU 的 MXU 是一个 128×128 的脉动阵列（Systolic Array），每个周期能完成 16384 次乘加。

### 1.2 为什么印章更快

**原因一：摊薄指令开销（Instruction Overhead）。** 执行一条指令需要取指（Fetch）、译码（Decode）、读写寄存器堆（Register File）、调度（Scheduling）等，这些开销往往远大于一次乘加本身的能耗。NVIDIA 首席科学家 Bill Dally 在多次报告中给出过一个对比：一条标量半精度 FMA 中，"真正做计算"的能耗只占很小一部分，大部分花在了指令开销上；而一条 HMMA（Tensor Core 半精度矩阵乘）指令把开销摊到上千次乘加上，开销占比降到约两成。用印章来说，盖章时"拿起印章、蘸印泥"的动作只做一次，却印出了一整块图案。

**原因二：单元内部的数据复用。** 在矩阵乘中，A 的一个元素要和 B 的一整行相乘。在张量单元内部，操作数通过 **广播（Broadcast）** 或在 **脉动阵列** 中逐级传递，一个数据读进来以后会在单元内部被多次使用，不用反复从寄存器堆读取。这和 Tile 文章中讲的"周长换面积"是同一个道理，只是发生在硬件内部。

**原因三：硅片面积的分配。** 专用的乘加阵列比通用的标量流水线密度高得多。以 A100 为例，FP16 非 Tensor Core 算力约 78 TFLOPS，Tensor Core 约 312 TFLOPS，差了 4 倍。到了 H100，差距更大。**不用 Tensor Core，就相当于放弃了大部分算力。**

### 1.3 编译器的困难

问题在于，没有任何高级语言会写"请调用 Tensor Core"。用户写出的是：

```python
C = A @ B                          # PyTorch
y = conv2d(x, w, stride=2)         # 或者一个卷积
```

编译器看到的是一个循环嵌套：

```c
for i, j, k:
    C[i][j] += A[i][k] * B[k][j];
```

而硬件提供的是一条"黑盒"指令：

```
mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32 {d0,d1,d2,d3}, {a0,a1,a2,a3}, {b0,b1}, {c0,c1,c2,c3};
```

两者之间存在巨大的鸿沟。**Tensorize 就是在这个鸿沟上架桥：从循环嵌套中识别出与硬件指令语义等价的子计算，把它替换成对这条指令的调用。**

---

## 2. 硬件"印章"图鉴：主流张量指令一览

### 2.1 按几何形态分类

各家的张量指令看起来五花八门，但从计算的几何形态来看可以分成四类：

```
① 点积型 (Dot Product)        ② 矩阵乘型 (Matrix Multiply)
   c += a·b (短向量)              C[m×n] += A[m×k] · B[k×n]
   ┌─┬─┬─┬─┐                     ┌───┐   ┌─────┐
   │a│a│a│a│ · [b b b b]ᵀ        │ A │ × │  B  │
   └─┴─┴─┴─┘    ↓                └───┘   └─────┘
              一个标量              ↓ 一块矩阵

③ 外积型 (Outer Product)       ④ 脉动阵列 (Systolic Array)
   C[m×n] += a[m] ⊗ b[n]          数据像心跳一样在 PE 网格中流动
   b: ─ ─ ─ ─ ─                   →[PE]→[PE]→[PE]→
 a ┌─────────┐                     ↓     ↓     ↓
 │ │  C 块   │                    →[PE]→[PE]→[PE]→
 │ │         │                     ↓     ↓     ↓
   └─────────┘                    →[PE]→[PE]→[PE]→
```

### 2.2 主流硬件一览

| 硬件 | 指令 / 单元 | 形态 | 典型形状与类型 |
|---|---|---|---|
| **Intel CPU** | AVX-512 VNNI：`vpdpbusd` | 点积 | 每个 32 位通道做 4 个 u8×s8 的点积，512 位寄存器共 16 个通道 |
| **Intel CPU** | **AMX（Advanced Matrix Extensions）**：`tdpbssd`、`tdpbf16ps` | 矩阵乘 | 8 个 **Tile 寄存器**，每个最大 16 行 × 64 字节；BF16 时为 C[16×16 fp32] += A[16×32] · B[32×16] |
| **ARM CPU** | `sdot`/`udot`（dotprod 扩展） | 点积 | 每个 32 位通道做 4 个 int8 点积 |
| **ARM CPU** | `smmla`（i8mm 扩展） | 小矩阵乘 | [2×8] · [8×2] → [2×2] int32 |
| **ARM CPU** | **SME（Scalable Matrix Extension）**：`fmopa` | 外积 | 累加到 ZA 矩阵寄存器，尺寸随向量长度可伸缩 |
| **NVIDIA GPU** | `wmma`（Volta 起） | 矩阵乘（warp 级） | 16×16×16 等，API 层抽象 |
| **NVIDIA GPU** | `mma.sync`（Ampere 常用） | 矩阵乘（warp 级） | m16n8k16 (FP16/BF16)、m16n8k32 (INT8) 等 |
| **NVIDIA GPU** | `wgmma.mma_async`（Hopper） | 矩阵乘（warpgroup 级，异步） | m64nNk16，N 从 8 到 256；操作数可直接来自共享内存 |
| **NVIDIA GPU** | `tcgen05.mma`（Blackwell） | 矩阵乘（单线程发射，异步） | 累加器放在专用的 **张量内存（Tensor Memory, TMEM）** 中 |
| **AMD GPU** | MFMA（CDNA）/ WMMA（RDNA3） | 矩阵乘 | 如 `v_mfma_f32_32x32x8f16`、16×16×16 |
| **Google TPU** | **MXU（Matrix Multiply Unit）** | 脉动阵列 | 128×128（较新的代际为 256×256） |
| **华为昇腾** | **Cube 单元**，Mmad 指令 | 矩阵乘 | 基本分形 16×16×16（FP16） |

### 2.3 从这张表中能看出什么

1. **形状各不相同**：从 4 元素的点积到 256 宽的阵列，编译器的 tile 必须与之对齐；
2. **执行粒度不同**：CPU 指令由单线程执行；GPU 的 `mma.sync` 需要 32 个线程**协同执行（Warp-level Collective）**；`wgmma` 需要 128 个线程；`tcgen05` 又回到了单线程发射；
3. **同步方式不同**：从同步（sync）演变为异步（async），张量化逐渐和流水线设计结合在一起；
4. **数据位置不同**：普通向量寄存器、专用 Tile 寄存器、共享内存、专用缓冲区（昇腾的 L0A/L0B/L0C）、专用张量内存。

编译器必须用统一的方法应对这些差异，下面看它是怎么做的。

---

## 3. Tensorize 的本质：识别、匹配、替换

### 3.1 一个类比：放大版的向量化

先回顾**向量化（Vectorization）**：

```c
// 原始
for (i = 0; i < 8; i++) c[i] = a[i] + b[i];
// 向量化：整个循环 → 一条 SIMD 指令
c[0:8] = _mm256_add_ps(a[0:8], b[0:8]);
```

向量化把**一维循环**映射到**一维 SIMD 指令**。张量化把**多维循环嵌套**（通常包括归约维度）映射到**多维张量指令**：

```c
// 原始：tile 之后的内层三重循环
for (ii = 0; ii < 16; ii++)
  for (ji = 0; ji < 8; ji++)
    for (ki = 0; ki < 16; ki++)
      C[ii][ji] += A[ii][ki] * B[ki][ji];
// 张量化：整个子循环嵌套 → 一条 MMA 指令
mma_m16n8k16(C_frag, A_frag, B_frag);
```

所以 Tensorize 可以理解为**向量化在多维上的推广**，也可以理解为传统编译器中**指令选择（Instruction Selection）**的推广。传统指令选择匹配的是表达式树（DAG）中的几个节点，Tensorize 匹配的是一整个循环嵌套。

### 3.2 三个步骤

```
          ┌──────────────────────────────────────────────┐
          │           循环嵌套 (Loop Nest)                 │
          │  for io, jo, ko:                             │
          │    for ii in 16, ji in 8, ki in 16:  ◄──┐    │
          │      C[..] += A[..] * B[..]             │    │
          └─────────────────────────────────────────┼────┘
                                                    │
 ① 识别 (Identify)：通过 tile 切出与指令形状一致的子循环 ┘
                                                    │
 ② 匹配 (Match)：检查子循环与指令语义是否等价          │
    形状？数据类型？访问模式？存储位置？对齐？           │
                                                    │
 ③ 替换 (Replace)：用指令调用替换整个子循环            ▼
          ┌──────────────────────────────────────────────┐
          │  for io, jo, ko:                             │
          │    mma_m16n8k16(C_frag, A_frag, B_frag)      │
          └──────────────────────────────────────────────┘
```

### 3.3 张量内建函数的三要素

为了让编译器能完成匹配和替换，需要先把硬件指令"描述"给编译器。这种描述叫做**张量内建函数（Tensor Intrinsic）**，它包含三个要素：

| 要素 | 英文 | 回答的问题 | 印章比喻 |
|---|---|---|---|
| **语义描述** | Description | 这条指令在数学上做了什么？ | 印章的图案 |
| **实现** | Implementation | 怎样调用这条指令？ | 怎样拿起印章、对准、按下去 |
| **接口约束** | Interface / Buffer Constraints | 操作数需要什么形状、类型、布局、存储位置、对齐？ | 纸要多大、放在哪个印台上、什么方向 |

关键在于：**语义描述用的是与算子相同的 IR 来写的。** 也就是说，编译器用"写算子的语言"再写一个小算子来描述硬件指令，这样匹配就变成了比较两段 IR 是否结构相同。这个设计来自 TVM，后来被许多编译器采用。

---

## 4. 印章的使用说明：一条张量指令的"契约"

能不能盖章，取决于是否满足印章的全部使用条件。我们把这些条件称为张量指令的**契约（Contract）**。以 NVIDIA `mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32` 为例，逐条说明。

### 4.1 形状（Shape）

`m16n8k16` 表示 C[16×8] += A[16×16] · B[16×8]。循环嵌套中最内层的 tile 必须**恰好**是这个形状，或者能拆分成若干个这样的块。

### 4.2 数据类型与混合精度（Data Type & Mixed Precision）

`.f32.f16.f16.f32` 依次是 D、A、B、C 的类型：输入为 FP16，累加为 FP32。这对应的语义是：

```
C[i][j] = C[i][j] + float32(A[i][k]) * float32(B[k][j])
```

注意 **类型转换（Cast）的位置**是语义的一部分。如果用户的算子写的是"先用 FP16 乘、再转成 FP32 加"，那么它与指令的语义并不严格一致，编译器需要决定是否允许这种近似。

### 4.3 布局（Layout）：最容易被忽视的约束

`.row.col` 表示 A 是**行主序（Row-major）**，B 是**列主序（Column-major）**。

这里有一个巧合：PyTorch 中 `nn.Linear` 的权重形状是 `[out_features, in_features]`，也就是 `[N, K]` 行主序，从 K×N 的视角看正好是列主序。所以 `Y = X · Wᵀ` 天然满足 `row.col` 的要求，不需要转置。

更深一层的布局约束在**寄存器片段（Register Fragment）**上。这条指令由 32 个线程协同执行，每个线程只持有矩阵的一部分：

| 操作数 | 元素总数 | 每个线程持有 |
|---|---|---|
| A (16×16, f16) | 256 | 8 个 f16（4 个 32 位寄存器） |
| B (16×8, f16) | 128 | 4 个 f16（2 个 32 位寄存器） |
| C/D (16×8, f32) | 128 | 4 个 f32（4 个 32 位寄存器） |

**哪个线程持有哪个元素，是由硬件规定的。** 以累加器 C 为例（T0~T31 表示线程号）：

```
         列 0   1    2   3    4   5    6   7
行  0  │ T0  T0 │ T1  T1 │ T2  T2 │ T3  T3 │   ← 寄存器 c0, c1
行  1  │ T4  T4 │ T5  T5 │ T6  T6 │ T7  T7 │
 ...   │              ...                   │
行  7  │ T28 T28│ T29 T29│ T30 T30│ T31 T31│
行  8  │ T0  T0 │ T1  T1 │ T2  T2 │ T3  T3 │   ← 寄存器 c2, c3
 ...   │              ...                   │
行 15  │ T28 T28│ T29 T29│ T30 T30│ T31 T31│

规律：行号 = lane / 4 (+8)，列号 = (lane % 4) × 2 + {0, 1}
```

这个奇怪的布局带来两个后果：
- **加载数据时**：数据不能简单地按行读入，NVIDIA 专门提供了 `ldmatrix` 指令，把共享内存中的 8×8 矩阵块按这个布局分发给 32 个线程（见第 9 节）；
- **融合后处理时**：如果在矩阵乘之后加偏置（bias），每个线程必须知道自己持有的元素对应哪一列，才能加上正确的偏置值。**布局信息会泄漏到后续的融合算子中**，这是编译器必须处理的问题。

### 4.4 存储位置（Memory Scope）

操作数必须位于特定的存储中：
- `mma.sync`：寄存器；
- `wgmma`：A 可以在寄存器或共享内存，B 必须在共享内存，并用**矩阵描述符（Matrix Descriptor）**描述；
- Intel AMX：专用的 Tile 寄存器 `tmm0`~`tmm7`，使用前要用 `ldtilecfg` 配置每个 tile 的行数和列宽；
- 昇腾 Cube：A 在 L0A，B 在 L0B，结果在 L0C。

这相当于"纸必须铺在印台上"。编译器需要插入数据搬运，把数据放到正确的位置。

### 4.5 对齐（Alignment）

地址必须按一定字节数对齐，例如 `ldmatrix` 要求每行地址 16 字节对齐，`wgmma` 的共享内存操作数要求特定的对齐和 **Swizzle** 模式。

### 4.6 执行与同步语义（Execution & Synchronization）

- `mma.sync` 中的 `.aligned` 表示 warp 内所有线程必须执行同一条指令，不能有分支分歧（Divergence）；
- `wgmma` 是异步的，需要 `wgmma.fence`、`commit_group`、`wait_group` 来管理依赖。

### 4.7 契约总结

```
                    ┌────────────────────────┐
     形状 ─────────►│                        │
     数据类型 ──────►│                        │
     布局 ─────────►│    张量指令 (印章)       │──► 一次完成整块计算
     存储位置 ──────►│                        │
     对齐 ─────────►│                        │
     同步语义 ──────►│                        │
                    └────────────────────────┘
       任何一条不满足，就不能盖章
```

**Tensorize 中真正困难的工作，大部分不在于"调用指令"本身，而在于让数据满足契约。**

---

## 5. 动手实践一：在 CPU 上用 VNNI 张量化 int8 矩阵乘

先从最简单的"印章"开始：Intel 的 `vpdpbusd`。

### 5.1 这条指令做了什么

`vpdpbusd zmm_c, zmm_a, zmm_b`（512 位版本）：

```
对于 16 个 32 位通道中的每一个 i：
    C[i] += A[i][0]*B[i][0] + A[i][1]*B[i][1] + A[i][2]*B[i][2] + A[i][3]*B[i][3]
    其中 A 为 uint8，B 为 int8，C 为 int32
```

用于矩阵乘时，通常把 A 的同 4 个值**广播**到 16 个通道上，于是语义变为：

```
for i in 0..16:          # 16 个输出通道 (空间轴)
  for k in 0..4:         # 4 元素点积 (归约轴)
    C[i] += int32(A[k]) * int32(B[i][k])
```

这就是一个 16×4 的"小印章"，相当于一次完成 64 次乘加。

### 5.2 契约中的布局要求

指令要求 B 在寄存器中的排列是 `[16][4]`：**同一个输出通道的 4 个 k 值相邻**。而原始权重通常是 `B[K][N]` 或 `B[N][K]`，所以需要把它重新打包为：

```
原始 B[N][K]                 打包后 B_packed[N/16][K/4][16][4]
┌────────────────────┐        每 16 个输出通道、每 4 个 k 组成一个 64 字节的小块
│ n0: k0 k1 k2 k3 ...│       ┌────────────────────────────────────┐
│ n1: k0 k1 k2 k3 ...│  ──►  │ n0k0 n0k1 n0k2 n0k3 n1k0 n1k1 ...  │ = 一条 zmm
│ ...                │       │ ...                       n15k3    │
└────────────────────┘       └────────────────────────────────────┘
```

这种布局常被称为 **"VNNI 布局"**，在 TVM 中写作 `NC16n4c` 一类的形式。因为权重是常量，这个打包可以在编译期一次完成，属于**常量折叠（Constant Folding）**。

### 5.3 在 TVM TensorIR 中描述这枚印章

TVM 在 `tvm/tir/tensor_intrin/x86.py` 中内置了这个内建函数，简化后的代码如下：

```python
from tvm.script import tir as T

# ① 语义描述：用 TensorIR 写出"这条指令算的是什么"
@T.prim_func
def dot_16x4_desc(
    A: T.Buffer((4,), "uint8", offset_factor=1),
    B: T.Buffer((16, 4), "int8", offset_factor=1),
    C: T.Buffer((16,), "int32", offset_factor=1),
) -> None:
    with T.block("root"):
        T.reads(C[0:16], A[0:4], B[0:16, 0:4])
        T.writes(C[0:16])
        for i, k in T.grid(16, 4):
            with T.block("update"):
                vi, vk = T.axis.remap("SR", [i, k])      # i 为空间轴, k 为归约轴
                C[vi] = C[vi] + T.cast(A[vk], "int32") * T.cast(B[vi, vk], "int32")

# ② 实现：怎样调用硬件指令
@T.prim_func
def dot_16x4_vnni_impl(
    A: T.Buffer((4,), "uint8", offset_factor=1),
    B: T.Buffer((16, 4), "int8", offset_factor=1),
    C: T.Buffer((16,), "int32", offset_factor=1),
) -> None:
    with T.block("root"):
        T.reads(C[0:16], A[0:4], B[0:16, 0:4])
        T.writes(C[0:16])
        A_i32 = T.reinterpret(A.vload([0], "uint8x4"), dtype="int32")      # 4 个 u8 拼成 1 个 i32
        B_i32x16 = T.reinterpret(B.vload([0, 0], "int8x64"), dtype="int32x16")
        C[T.ramp(0, 1, 16)] = T.call_llvm_pure_intrin(
            T.llvm_lookup_intrinsic_id("llvm.x86.avx512.vpdpbusd.512"),
            T.uint32(3),
            C[T.ramp(0, 1, 16)],          # 累加器
            T.broadcast(A_i32, 16),       # A 广播到 16 个通道
            B_i32x16,
            dtype="int32x16",
        )

# ③ 注册
tvm.tir.TensorIntrin.register("my_dot_16x4_vnni", dot_16x4_desc, dot_16x4_vnni_impl)
```

> 注：上面的代码对 TVM 源码做了简化，具体写法请以所用版本为准。

注意 `T.Buffer` 的形状 `(16, 4)` 就是印章的形状，而 `offset_factor` 等参数描述了对齐要求，它们共同构成了第 3.3 节说的"接口约束"。

### 5.4 调度：先切块，再盖章

```python
sch = tvm.tir.Schedule(dense_mod)       # 假设 B 已打包为 [N/16, K/4, 16, 4]
blk = sch.get_block("compute")
i, j, k = sch.get_loops(blk)            # i: M, j: N, k: K

j_o, j_i = sch.split(j, factors=[None, 16])   # 切出 16 个输出通道
k_o, k_i = sch.split(k, factors=[None, 4])    # 切出 4 个归约元素
sch.reorder(i, j_o, k_o, j_i, k_i)            # 把 (j_i, k_i) 放到最内层

sch.decompose_reduction(blk, k_o)             # 把"清零"和"累加"拆成两个块
sch.tensorize(j_i, "my_dot_16x4_vnni")        # 盖章
```

这里能清楚地看到 Tile 与 Tensorize 的分工：`split` + `reorder` 切出与印章一样大的块，`tensorize` 把这块换成指令。

`decompose_reduction` 也值得一提：张量指令通常只负责"累加"，而归约开始前的清零是另一件事。所以带归约的算子在张量化之前，通常要先把**初始化（Init）**和**更新（Update）**拆开，清零部分单独处理（或者用另一个"清零印章"，例如 GPU 上的 `wmma.fill`）。

### 5.5 一个实际中的陷阱：有符号与无符号

`vpdpbusd` 要求 A 是 **uint8**，B 是 **int8**。但量化模型中激活值往往也是 int8，怎么办？

常用的技巧是**补偿（Compensation）**：把 A 加上 128 转成 uint8，再从结果中减去多出来的部分：

$$
\sum_k (a_k + 128) \cdot b_k = \sum_k a_k b_k + 128 \sum_k b_k
$$

因为 $\sum_k b_k$ 只和权重有关，可以在编译期预先计算好，运行时只需减去一个常数向量。oneDNN 和 TVM 的 x86 int8 实现中都使用了这类技巧。这个例子说明，**为了满足印章的契约，有时需要对计算做数学上的改写。**

---

## 6. 动手实践二：在 GPU 上用 Tensor Core 张量化矩阵乘

GPU 上的情况更复杂：不仅要张量化计算，还要张量化数据的加载、存储和初始化。

### 6.1 一次完整的 Tensor Core 计算需要几枚"印章"

以 WMMA 为例，一个完整的流程需要 5 种内建函数：

```
 全局内存 ──► 共享内存 ──[load_a/load_b]──► 寄存器片段
                                              │
                         [fill] 清零累加器 ──► │
                                              ▼
                                        [mma_sync] 计算
                                              │
 全局内存 ◄──────────────[store]──────────── 寄存器片段
```

| 内建函数 | 作用 | 对应 CUDA |
|---|---|---|
| fill | 累加器清零 | `wmma::fill_fragment` |
| load_a / load_b | 从共享内存加载到片段 | `wmma::load_matrix_sync` |
| mma_sync | 计算 | `wmma::mma_sync` |
| store | 把累加器写出 | `wmma::store_matrix_sync` |

### 6.2 TVM TensorIR 中的完整调度

TVM 在 `tvm.tir.tensor_intrin.cuda` 中已经注册好了这些内建函数。下面是一个简化的手写调度：

```python
from tvm.tir.tensor_intrin.cuda import (
    WMMA_FILL_16x16x16_F32_INTRIN,
    WMMA_LOAD_16x16x16_F16_A_INTRIN,
    WMMA_LOAD_16x16x16_F16_B_INTRIN,
    WMMA_SYNC_16x16x16_f16f16f32_INTRIN,
    WMMA_STORE_16x16x16_F32_GLOBAL_INTRIN,
)

sch = tvm.tir.Schedule(matmul_fp16)
C = sch.get_block("C")
i, j, k = sch.get_loops(C)

# ---- 第一步：多级 Tile（详见 Tile 一文）----
i0, i1, i2 = sch.split(i, [None, 4, 16])   # block / warp 内的多个片段 / 指令大小
j0, j1, j2 = sch.split(j, [None, 4, 16])
k0, k1     = sch.split(k, [None, 16])
sch.reorder(i0, j0, k0, i1, j1, i2, j2, k1)
sch.bind(sch.fuse(i0, j0), "blockIdx.x")

# ---- 第二步：把数据搬到指令要求的存储位置 ----
A_sh = sch.cache_read(C, 0, "shared");            sch.compute_at(A_sh, k0)
B_sh = sch.cache_read(C, 1, "shared");            sch.compute_at(B_sh, k0)
A_fr = sch.cache_read(C, 0, "wmma.matrix_a");     sch.compute_at(A_fr, j1)
B_fr = sch.cache_read(C, 1, "wmma.matrix_b");     sch.compute_at(B_fr, j1)
C_fr = sch.cache_write(C, 0, "wmma.accumulator"); sch.reverse_compute_at(C_fr, j0)

# ---- 第三步：拆分初始化与累加 ----
C_init = sch.decompose_reduction(C, k0)

# ---- 第四步：分别盖章 ----
sch.tensorize(sch.get_loops(C_init)[-2], WMMA_FILL_16x16x16_F32_INTRIN)
sch.tensorize(sch.get_loops(A_fr)[-2],   WMMA_LOAD_16x16x16_F16_A_INTRIN)
sch.tensorize(sch.get_loops(B_fr)[-2],   WMMA_LOAD_16x16x16_F16_B_INTRIN)
sch.tensorize(i2,                        WMMA_SYNC_16x16x16_f16f16f32_INTRIN)
sch.tensorize(sch.get_loops(C_fr)[-2],   WMMA_STORE_16x16x16_F32_GLOBAL_INTRIN)
# （省略共享内存的协同加载、向量化、线程绑定、流水线等）
```

> 注：循环索引需要根据实际的循环结构调整，内建函数名称以 TVM 版本为准。

`"wmma.matrix_a"` 这样的**存储作用域（Storage Scope）**就是第 4.4 节中的"印台"。只有当数据位于这个作用域中，`load_a` 的描述才能匹配成功。

### 6.3 再看一遍分工

```
       split / reorder        ──► 切出 16×16×16 的块          (Tile)
       cache_read / write     ──► 把数据放到正确的存储位置      (满足契约)
       decompose_reduction    ──► 分离清零与累加               (满足契约)
       tensorize × 5          ──► 盖章                        (Tensorize)
```

真正"盖章"只有最后一步，前面的步骤都是在为盖章做准备。

---

## 7. 匹配是怎样完成的：编译器如何判断"这块能盖章"

### 7.1 TVM TE 的做法：表达式比较

在早期的 TVM **TE（Tensor Expression）**中，张量内建函数这样声明：

```python
from tvm import te

def intrin_gemv(m, l):
    a = te.placeholder((l,), name="a")
    b = te.placeholder((m, l), name="b")
    k = te.reduce_axis((0, l), name="k")
    c = te.compute((m,), lambda i: te.sum(a[k] * b[i, k], axis=k), name="c")   # 语义描述

    Ab = tvm.tir.decl_buffer(a.shape, a.dtype, name="A", offset_factor=1, strides=[1])
    Bb = tvm.tir.decl_buffer(b.shape, b.dtype, name="B", offset_factor=1,
                             strides=[te.var("s1"), 1])        # 行跨度可以是任意值
    Cb = tvm.tir.decl_buffer(c.shape, c.dtype, name="C", offset_factor=1, strides=[1])

    def intrin_func(ins, outs):
        aa, bb = ins
        cc = outs[0]
        def _body():      # 完整计算：覆盖写
            ib = tvm.tir.ir_builder.create()
            ib.emit(tvm.tir.call_extern("int32", "gemv_update", cc.access_ptr("w"),
                    aa.access_ptr("r"), bb.access_ptr("r"), m, l, bb.strides[0]))
            return ib.get()
        def _reset():     # 清零
            ib = tvm.tir.ir_builder.create()
            ib.emit(tvm.tir.call_extern("int32", "gemv_reset", cc.access_ptr("w"), m))
            return ib.get()
        def _update():    # 累加
            return _body()   # 实际中通常是带累加语义的版本
        return _body(), _reset(), _update()

    return te.decl_tensor_intrin(c.op, intrin_func, binds={a: Ab, b: Bb, c: Cb})

# 使用
s[C].tensorize(yi, intrin_gemv(16, 64))
```

注意两点：
1. **`body / reset / update` 三种实现**：当归约轴也被 tile 时，内建函数可能出现在归约的第一次迭代（需要清零或覆盖写）或后续迭代（需要累加），编译器会根据位置选择合适的版本。这和 TensorIR 中的 `decompose_reduction` 解决的是同一个问题。
2. **`decl_buffer` 中的 strides**：`strides=[te.var("s1"), 1]` 表示 B 的行跨度可以是任意值，但列必须连续。这就是"接口约束"在 TE 中的写法。

匹配时，编译器会把 `yi` 以下的计算表达式与 `c.op` 的表达式做**结构相等性比较（Structural Equality）**，把循环变量对应起来，并推导出每个 buffer 的访问区域。

### 7.2 TVM TensorIR 的做法：分块化 + 比较 + 绑定

在 TensorIR 中，`sch.tensorize(loop, intrin)` 大致分为三步：

```
① 分块化 (Blockize)：
   把 loop 以下的子树包成一个新的外层 block。
   外层 block 的迭代变量描述"这是第几块"，内层描述"块内第几个元素"。

② 比较 (Compare)：
   用 TensorizeComparator 把内层子树和内建函数的 description 逐节点比较：
   - block 迭代变量的类型（S/R）是否一致？
   - 计算表达式结构是否一致（包括 cast 的位置）？
   - buffer 访问的区域是否一致？

③ 绑定 (Bind)：
   把 description 中的 match_buffer 绑定到实际的 buffer 区域：
   - elem_offset：这块在实际 buffer 中的起始偏移
   - strides：实际 buffer 的跨度
   - scope：实际 buffer 的存储作用域
   检查 offset_factor（对齐）、scope 等约束，然后用 implementation 替换子树。
```

`match_buffer` 相当于印章的"接口"：description 中声明一个 16×16 的 buffer，实际匹配到的是一个大 buffer 中的某个 16×16 区域，起始位置和跨度作为符号变量传给 implementation。

### 7.3 语法相等与语义相等

结构比较是**语法层面**的：两段 IR 必须"长得一样"。这会带来一些问题：

```python
# 内建函数描述：
C[i, j] += A[i, k] * B[k, j]
# 用户的算子 1：乘法交换了顺序
C[i, j] += B[k, j] * A[i, k]          # 数学上等价，语法上不同
# 用户的算子 2：B 是转置存储的
C[i, j] += A[i, k] * B[j, k]          # 需要不同布局的内建函数
# 用户的算子 3：cast 的位置不同
C[i, j] += cast(A[i, k] * B[k, j])    # 先乘后转，语义也不同
```

编译器常用的应对方法有：
- **规范化（Canonicalization）**：在匹配前把表达式整理成标准形式（例如对乘法的操作数排序）；
- **注册多个变体**：为 NN、NT、TN 等不同转置组合分别注册内建函数（TVM 中的 `trans_b` 参数就是如此）；
- **布局变换**：先把数据转换成内建函数要求的布局，再匹配（见第 8 节）；
- **形式化验证**：如 Exo 编译器在替换时检查语义等价性（见第 10.6 节）。

---

## 8. 自动张量化：让卷积等算子也能用上印章

### 8.1 问题：并不是所有算子都长得像矩阵乘

手写的 Tensor Core 调度只能覆盖矩阵乘。但实际模型中还有：

- 二维卷积（Conv2D），7 层循环：`n, h, w, co, ci, r, s`
- 批量矩阵乘（Batch Matmul）
- 分组卷积（Grouped Conv）、转置卷积（Transposed Conv）
- 爱因斯坦求和（Einsum）表示的各种张量收缩（Tensor Contraction）

为每一种算子、每一种硬件、每一种指令都写一份模板是不现实的。这就是**自动张量化（Auto-tensorization）**要解决的问题：**自动找到算子的循环与指令的循环之间的映射关系，并完成所需的变换。**

### 8.2 关键想法：看每个循环变量出现在哪些张量的下标中

在 Tile 一文中我们用过一条规则："张量的下标中缺少哪个循环变量，它就沿哪个循环被复用。" 这条规则在这里也很有用。

先看矩阵乘指令中每个循环变量的"出现特征"：

| 指令循环变量 | 出现在 A 中？ | 出现在 B 中？ | 出现在 C 中？ | 角色 |
|---|---|---|---|---|
| m | ✓ | | ✓ | 类似 M 的空间轴 |
| n | | ✓ | ✓ | 类似 N 的空间轴 |
| k | ✓ | ✓ | | 归约轴 |

再看 Conv2D：`Out[n, h, w, co] += In[n, h+r, w+s, ci] * W[r, s, ci, co]`

| 卷积循环变量 | 出现在 In 中？ | 出现在 W 中？ | 出现在 Out 中？ | 映射到 |
|---|---|---|---|---|
| n, h, w | ✓ | | ✓ | **m** |
| co | | ✓ | ✓ | **n** |
| ci, r, s | ✓ | ✓ | | **k** |

**特征相同的循环变量就可以映射到同一个指令维度，然后把它们融合（Fuse）成一个维度。**

$$
M = N \cdot H \cdot W,\qquad N_{\text{gemm}} = C_{out},\qquad K = C_{in} \cdot R \cdot S
$$

这正是 **im2col / 隐式 GEMM（Implicit GEMM）**的原理。区别在于：
- **显式 im2col**：真的把输入展开成一个 `[NHW, CRS]` 的大矩阵，再调用 GEMM。简单，但会占用大量额外内存。
- **隐式 GEMM**：不展开矩阵，只在加载 tile 时实时计算地址。cuDNN 和 CUTLASS 的卷积都使用隐式 GEMM。

### 8.3 一个反例：深度可分离卷积

再看**深度可分离卷积（Depthwise Conv）**：`Out[n, h, w, c] += In[n, h+r, w+s, c] * W[r, s, c]`

| 循环变量 | In | W | Out | 映射 |
|---|---|---|---|---|
| n, h, w | ✓ | | ✓ | m |
| **c** | ✓ | ✓ | ✓ | **出现在全部三个张量中 → 类似 batch** |
| r, s | ✓ | ✓ | | k |

这里没有任何循环变量能映射到 n 维度，而 k 维度只有 r×s = 9。如果硬要用 Tensor Core，就只能构造对角矩阵，大部分计算都会被浪费。

这个分析给出了一个实际经验的解释：**深度可分离卷积很难从 Tensor Core 获益**，它本身的算术强度也很低，通常用普通的向量单元计算，并且是访存受限的。自动张量化的分析不仅能找到映射，也能告诉我们什么时候不存在好的映射。

### 8.4 学术与工程中的方案

| 方案 | 核心思想 |
|---|---|
| **TVM tensorize 原语**（OSDI 2018） | 人工声明张量内建函数，编译器做匹配替换（见 7.1 节）。最早的实用机制，但每条指令、每种算子都需要人工描述 |
| **UNIT**（CGO 2021） | 统一描述不同硬件的张量指令，自动检查算子是否可以张量化，并生成相应的调度 |
| **AMOS**（ISCA 2022） | 把软件循环到硬件指令维度的映射形式化，枚举所有合法映射，再用性能模型选择最优的 |
| **Hidet**（ASPLOS 2023） | **任务映射（Task-Mapping）** 编程范式：把"哪个线程算哪些元素"作为一等公民，细粒度控制张量程序，调度表达力更强 |
| **Graphene**（ASPLOS 2023） | 面向 GPU 的张量 IR，用层次化的布局与线程映射抽象表达复杂的张量核心指令映射 |
| **TensorIR**（ASPLOS 2023） | 在 TVM 中实现上述"出现特征"分析，配合 `transform_block_layout`、`transform_layout`、`pad_einsum` 等原语，自动把任意算子变换成内建函数能匹配的形式 |
| **Triton / Mosaic** | 块级编程：程序员写块，编译器负责把块内计算映射到 Tensor Core / MXU（见 10.3 节）。以牺牲部分自动化换取性能可控 |

AMOS 的思路较有代表性：

```
传统 tensorize：人工描述硬件指令的 compute intrinsic + 手工匹配
        ↓
AMOS：定义"软件-硬件映射"抽象
    • 描述硬件指令的计算语义与访存能力
    • 自动探索：循环如何切分、映射到指令的哪个维度
    • 结合搜索找最优映射
        ↓
显著降低支持新硬件 / 新算子的人工成本
```

### 8.5 TVM MetaSchedule 的自动张量化流程

MetaSchedule 中的 `MultiLevelTilingTensorCore` 调度规则把这一切串成了一条流水线：

```
原始 Conv2D block
   │
   ▼ ① 映射分析：get_auto_tensorize_mapping_info
   │    根据"出现特征"计算卷积循环到 (m, n, k) 的映射
   ▼ ② 块布局变换：transform_block_layout
   │    把 (n, h, w) 融合为 m，(ci, r, s) 融合为 k
   ▼ ③ 填充：pad_einsum
   │    把 M、N、K 填充到指令形状的整数倍
   ▼ ④ 多级 Tile（详见 Tile 一文）
   │    最内层强制为 16×16×16 等指令形状
   ▼ ⑤ 数据搬运
   │    cache_read 到 shared → wmma.matrix_a/b；cache_write 到 accumulator
   ▼ ⑥ 对 fill / load / mma / store 分别 tensorize
   │
   ▼ ⑦ 搜索 + 代价模型：调整 tile 大小、流水级数等
```

内建函数通过一个"内建函数组（Intrin Group）"提供：

```python
from tvm.tir.tensor_intrin.cuda import get_wmma_intrin_group

intrin_group = get_wmma_intrin_group(
    load_scope="shared", store_scope="global",
    in_dtype="float16", out_dtype="float32", trans_b=False,
)
# 返回 {"init": ..., "load_a": ..., "load_b": ..., "compute": ..., "store": ...}
```

值得一提的是，TVM 早期的自动调度器 **Ansor 不支持张量化**，这是它在 Tensor Core 上性能不足的主要原因之一，也是 TensorIR 被提出的重要动机。

### 8.6 多面体模型之后：Auto-Tensorize 的技术演进

多面体模型（Pluto、PPCG、isl 等）擅长判定循环变换的合法性、推导 tiling / fusion 的结构，但**模型本身不涉及硬件张量指令**：它能告诉你"这段循环可以怎样切"，却不知道"切出来的块能不能、该怎样交给 Tensor Core"。auto-tiling 一侧的演进见 Tile 一文 7.3 节；auto-tensorize 一侧要额外解决三个问题：

```
循环嵌套（如 GEMM / Conv）
      │
      │ ① 计算模式匹配：这段循环 ≟ 指令语义？（7 章：结构比较 / 8.2 节：出现特征映射）
      ▼
模式匹配 / 等价性判定
      │
      │ ② 循环重排 + tiling：切出与指令形状对齐的块（Tile 一文）
      ▼
tensorize 边界对齐
      │
      │ ③ 数据布局变换：fragment / 共享内存布局 / 分形格式（4.3 节）
      ▼
硬件张量指令（mma 16×8×16、MXU、Cube 等：固定的数据形状 + 布局要求）
```

沿着这三个问题，技术路线大致经历了以下几个阶段：

```
手工 intrinsic 匹配
    TVM tensorize 原语（2018）：人写内建函数描述，编译器做结构匹配
        ↓
自动 intrinsic 匹配
    UNIT（2021）：统一指令抽象，自动检测可张量化的循环
    TensorIR（2023）：出现特征分析 + 布局变换原语，MetaSchedule 自动张量化
        ↓
自动软硬件映射
    AMOS（2022）：形式化"循环 → 指令维度"的映射，枚举 + 性能模型选择
        ↓
更强的映射表达力
    Hidet / Graphene（2023）：把线程映射与布局作为一等公民描述
        ↓
分层的自动化
    Triton / Mosaic：用户写块，编译器负责块内张量化（10.3 节）
    MLIR：linalg → vector.contract → 硬件 dialect 的逐层下降（10.2 节）
```

研究前沿：

- **等价饱和（Equality Saturation）**：用 e-graph（egg / egglog）同时保留 tiling、张量化等变换的多种等价形式，再按代价模型抽取最优程序，避免过早提交某种映射（详见 Tile 一文 10.5 节）；
- **学习式代价模型与强化学习**：选择哪枚印章、哪种维度映射本身就是搜索空间的一部分（11.6 节），学习代价模型与 RL 被用来减少实测次数；
- **动态形状**：TVM Unity / Relax 等把符号化形状贯穿到 tiling 与张量化的决策中，填充与掩码的选择要在运行时形状未知的情况下完成（11.1 节）；
- **端到端生成**：Nautilus 等工作尝试从数学描述出发，在一个逐层下降的流程中统一处理分块、融合与张量化（Tile 一文 8.4 节）。

| 维度 | 多面体模型 | 搜索式（Ansor 等） | Auto-tensorize（AMOS 等） |
|---|---|---|---|
| **tiling 结构** | 解析推导（合法性强） | 自动生成 sketch | 由指令映射决定 |
| **tile size** | 不擅长 | 搜索 + 代价模型 | 搜索 |
| **张量指令映射** | 不涉及 | 有限（需 tensorize 原语） | **核心目标** |
| **合法性保证** | ✅ 强 | 依赖框架 | 依赖映射抽象 |
| **动态 shape** | 弱 | 逐步支持 | 逐步支持 |

一句话概括：**auto-tensorize 正在从"手工 intrinsic 匹配"走向"自动软硬件映射抽象"，并与 auto-tiling 一起以 MLIR 等多层 IR 为共同底座。**

---

## 9. 不只是计算：数据搬运的张量化

印章不仅用于"计算"。现代硬件也为**搬运数据块**提供了专门的指令，这些指令同样需要张量化。

### 9.1 从共享内存到寄存器：`ldmatrix`

第 4.3 节提到 Tensor Core 的片段布局很复杂。如果每个线程自己计算地址、逐个加载，效率很低。`ldmatrix` 指令让一个 warp 协同地一次加载最多 4 个 8×8 的 16 位矩阵，并且**自动按照 MMA 所需的片段布局分发到各个线程**：

```
共享内存中的 8×8 矩阵            寄存器中的分布
┌──────────────────┐          T0: (0,0)(0,1)   T1: (0,2)(0,3) ...
│ 第 0 行 (16 字节) │ ──────►   T4: (1,0)(1,1)   ...
│ 第 1 行          │          ...
│ ...              │          完全符合 mma 的要求，无需再重排
└──────────────────┘
  每个线程提供一行的地址
```

带 `.trans` 修饰的版本还能在加载时完成转置。TVM 中有 `LDMATRIX_f16_A_INTRIN` 等内建函数，CuTe 中有 `SM75_U32x4_LDSM_N` 这样的 **Copy Atom**。

### 9.2 从全局内存到共享内存：TMA

Hopper 引入的 **TMA（Tensor Memory Accelerator）**让单个线程就能发起一个多维数据块的异步搬运。数据块的形状、跨度、swizzle 模式都写在一个**张量映射（Tensor Map）描述符**中：

```
cp.async.bulk.tensor.2d.shared::cluster.global [smem_addr], [tensor_map, {x, y}], [mbarrier];
```

这条指令本身就是一枚"搬运印章"，搬运的是一整个 tile。

### 9.3 其他硬件

- **Intel AMX**：`tileloadd` / `tilestored` 按行跨度加载或存储整个 Tile 寄存器；
- **昇腾**：数据从 L1 搬运到 L0A/L0B 时，需要转换成 Cube 单元要求的**分形格式（Fractal Format）**，例如 zZ、nZ、zN 格式，搬运指令可以在搬运的同时完成格式转换；
- **TPU**：编译器自动生成 HBM 到 VMEM 的 DMA 搬运。

**一个完整的张量化 kernel，计算和搬运都需要"盖章"。** 而且搬运的印章与计算的印章在布局上必须衔接：`ldmatrix` 输出的布局就是 `mma` 输入的布局，TMA 写入的 swizzle 布局就是 `wgmma` 描述符要求的布局。

---

## 10. 主流编译器中的 Tensorize 实现

### 10.1 TVM：显式的内建函数注册 + 调度原语

TVM 的特点已经在前面展示得比较充分：

| 层面 | TE | TensorIR |
|---|---|---|
| 描述内建函数 | `te.decl_tensor_intrin(op, intrin_func, binds)` | `TensorIntrin.register(name, desc, impl)` |
| 使用 | `s[C].tensorize(axis, intrin)` | `sch.tensorize(loop_or_block, name)` |
| 归约处理 | body / reset / update | `decompose_reduction` + init 内建函数 |
| 自动化 | 依赖人工模板（AutoTVM） | MetaSchedule 自动张量化 |
| 内置内建函数 | 分散在 topi 中 | `tvm.tir.tensor_intrin` 下的 cuda / x86 / arm_cpu / rocm / hexagon 等 |

TVM 的思路可以概括为：**把硬件指令写成 IR，通过 IR 比较进行匹配。** 优点是扩展新硬件只需注册新的内建函数，不需要改动编译器核心。

### 10.2 MLIR：逐层下降（Progressive Lowering）

MLIR 中没有一个单独的 `tensorize` 原语，张量化是通过**多个方言（Dialect）之间的逐层下降**完成的：

```
linalg.matmul / linalg.generic                ← 高层语义
     │  tile（Tile 一文中的 TilingInterface）
     ▼
小尺寸 linalg op
     │  向量化（transform.structured.vectorize）
     ▼
vector.contract                               ← 与硬件无关的"抽象印章"
     │  根据目标硬件选择下降路径
     ├──► nvgpu.mma.sync / nvgpu.warpgroup.mma   → nvvm   (NVIDIA)
     ├──► amdgpu.mfma / amdgpu.wmma              → rocdl  (AMD)
     ├──► amx.tile_mulf / amx.tile_muli          → x86     (Intel AMX)
     ├──► arm_sme.outerproduct                   → SME     (ARM)
     ├──► arm_neon.intr.smmla                    → NEON    (ARM i8mm)
     └──► vector.fma / vector.outerproduct       → 普通 SIMD（兜底）
```

其中最关键的是 **`vector.contract`**，它用**仿射映射（Affine Map）**描述一个通用的张量收缩：

```mlir
%r = vector.contract {
    indexing_maps = [affine_map<(m, n, k) -> (m, k)>,     // A 的下标
                     affine_map<(m, n, k) -> (k, n)>,     // B 的下标
                     affine_map<(m, n, k) -> (m, n)>],    // C 的下标
    iterator_types = ["parallel", "parallel", "reduction"],
    kind = #vector.kind<add>
  } %a, %b, %c : vector<16x16xf16>, vector<16x8xf16> into vector<16x8xf32>
```

`indexing_maps` 记录的正是第 8.2 节中"每个循环变量出现在哪些张量中"的信息，所以下降时能据此判断能否映射到硬件指令。

下降到 NVIDIA 后，会得到这样的操作，注意操作数的类型就是**每个线程持有的片段**：

```mlir
%d = nvgpu.mma.sync (%a_frag, %b_frag, %c_frag) {mmaShape = [16, 8, 16]}
  : (vector<4x2xf16>, vector<2x2xf16>, vector<2x2xf32>) -> vector<2x2xf32>
//   A：4 个寄存器 × 2 个 f16 = 8 个元素   ← 与第 4.3 节的表格一致
```

基于 MLIR 的 **IREE** 编译器在此基础上，用属性（如 `#iree_gpu.mma_layout<MFMA_F32_16x16x16_F16>`）显式记录选中的硬件指令及其布局，并据此决定 tile 大小和线程分布，使 tile 与张量化的决策保持一致。

MLIR 的思路是：**设计一个与硬件无关的中间抽象（`vector.contract`），再为每种硬件提供一条下降路径。**

### 10.3 Triton：张量化对用户完全透明

在 Triton 中，用户只需写：

```python
acc += tl.dot(a, b)      # a: [BLOCK_M, BLOCK_K], b: [BLOCK_K, BLOCK_N]
```

所有张量化工作都由编译器完成。核心机制是 **布局编码（Layout Encoding）**：TritonGPU 方言中的每个张量都带有一个描述"元素如何分布在线程和寄存器上"的属性。

```
tt.dot（Triton IR，无布局）
   │  AccelerateMatmul pass：根据 GPU 架构选择指令
   ▼
操作数和结果带上 MMA 相关的布局：
   结果 C   : #mma        (例如 versionMajor = 2 对应 mma.sync，= 3 对应 wgmma)
   操作数 A : #dot_op<{opIdx = 0, parent = #mma}>
   操作数 B : #dot_op<{opIdx = 1, parent = #mma}>
   │  在需要的位置插入 convert_layout（布局转换）
   │  共享内存使用 #shared 布局（含 swizzle 参数）
   ▼
下降到 LLVM IR：生成内联 PTX 的 mma.sync / wgmma，以及 ldmatrix 等
```

一个简化的 TritonGPU IR 片段：

```mlir
#mma = #triton_gpu.nvidia_mma<{versionMajor = 2, versionMinor = 0,
                               warpsPerCTA = [4, 1], instrShape = [16, 8]}>
%c = tt.dot %a, %b, %acc
   : tensor<128x32xf16, #triton_gpu.dot_op<{opIdx = 0, parent = #mma, kWidth = 2}>>
   * tensor<32x128xf16, #triton_gpu.dot_op<{opIdx = 1, parent = #mma, kWidth = 2}>>
   -> tensor<128x128xf32, #mma>
```

> 注：Triton 的方言前缀和属性名称在不同版本中有变化（例如新版本中前缀简写为 `ttg`），请以实际版本为准。

在 AMD GPU 上，同样的 `tl.dot` 会选择 `#amd_mfma` 或 `#amd_wmma` 布局。Triton 的思路是：**把指令的片段布局建模为张量的类型属性，通过布局推导和布局转换完成张量化。** 这也自然地解决了第 4.3 节提到的"布局泄漏"问题：后续的逐元素操作会直接在 `#mma` 布局上进行，每个线程只处理自己持有的元素。

### 10.4 CUTLASS / CuTe：以"原子"为单位的张量化抽象

CUTLASS 3.x 的底层库 **CuTe** 用 **MMA Atom（MMA 原子）**来描述一条硬件指令。原子中包含指令的形状，以及每个线程持有哪些元素的**线程-值布局（Thread-Value Layout, TV Layout）**：

```cpp
using namespace cute;

// 用一条 m16n8k16 指令作为原子，在 2×2 个 warp 上平铺
TiledMMA tiled_mma = make_tiled_mma(
    SM80_16x8x16_F32F16F16F32_TN{},      // MMA Atom：对应一条 mma.sync 指令
    Layout<Shape<_2, _2, _1>>{});         // 在 M、N 方向各排列 2 个 warp

auto thr_mma = tiled_mma.get_slice(threadIdx.x);
Tensor tCrA = thr_mma.partition_fragment_A(sA);   // 本线程负责的 A 片段
Tensor tCrB = thr_mma.partition_fragment_B(sB);
Tensor tCrC = thr_mma.partition_fragment_C(gC);
clear(tCrC);
gemm(tiled_mma, tCrA, tCrB, tCrC);                 // 展开为若干条 mma 指令
```

数据搬运也用同样的方式描述，例如 `Copy_Atom<SM75_U32x4_LDSM_N, half_t>` 对应 `ldmatrix`，`SM90_TMA_LOAD` 对应 TMA。

CuTe 的思路是：**用统一的布局代数（Layout Algebra）描述"原子"指令，再通过平铺（Tiling）组合出更大的块。** 计算原子与搬运原子使用同一套布局表达，所以能够检查它们是否衔接。这是一个 C++ 模板库，但其设计思想对编译器（例如 Triton 后来的线性布局 Linear Layout 改进）也有很大影响。

### 10.5 XLA、PyTorch Inductor：调用库与生成代码并存

- **XLA（GPU）**：长期以来把矩阵乘和卷积交给 cuBLAS / cuDNN，作为**自定义调用（Custom Call）**。这可以看作一种"粗粒度的张量化"：把整个算子交给库来盖章。缺点是库调用是融合的边界，前后的逐元素算子难以融合进去。因此 XLA 近年来越来越多地通过 Triton 生成矩阵乘融合 kernel。
- **XLA（TPU）**：编译器直接把 `dot` 和 `convolution` 映射到 MXU，并通过 `T(8,128)` 等布局分块保证数据形状适合 MXU（详见 Tile 一文第 9.5 节）。
- **PyTorch Inductor**：矩阵乘可以选择调用 cuBLAS（外部 kernel），也可以使用 Triton 模板（template）生成，后者可以把后处理融合进来。在 `max-autotune` 模式下会对两者实测比较。

### 10.6 Halide、Exo 与其他

- **Halide**：没有通用的 tensorize 原语，主要依靠后端的**模式匹配（Pattern Matching）**。例如 Halide 有一个专门的 pass（`ExtractTileOperations`）在 IR 中识别矩阵乘模式并生成 Intel AMX 指令，在 Hexagon DSP 上也通过模式匹配生成 HVX 向量指令。
- **Exo**（PLDI 2022）：提出了**外部编译（Exocompilation）**的思路，允许用户在编译器外部定义硬件指令。每条指令有一个用 Exo 语言写的语义和一个 C 代码模板：

  ```python
  @instr("{dst_data} = _mm256_fmadd_ps({a_data}, {b_data}, {dst_data});")
  def mm256_fmadd(dst: [f32][8] @ AVX2, a: [f32][8] @ AVX2, b: [f32][8] @ AVX2):
      for i in seq(0, 8):
          dst[i] += a[i] * b[i]

  # 在调度中替换匹配的循环
  p = replace(p, "for i in _: _", mm256_fmadd)
  ```

  这与 TVM 的"语义描述 + 实现"思路一致，但 Exo 更强调替换的正确性检查，以及为新加速器快速编写指令库。
- **LLVM**：提供了 `llvm.matrix.multiply` 等矩阵内建函数，以及各平台的指令内建函数（如 `llvm.x86.avx512.vpdpbusd.512`），通常作为上层编译器张量化后的目标。

### 10.7 昇腾 NPU：显式的 Cube 编程

昇腾的 Cube 单元要求数据以分形格式存放在 L0A/L0B 中，结果写入 L0C。在 **Ascend C** 中，开发者需要显式管理数据从 GM 到 L1、再到 L0A/L0B 的搬运，然后调用 `Mmad` 接口完成计算（高层也提供了封装好的 Matmul API）。图编译层面会在合适的位置插入 `NC1HWC0`、`FRACTAL_NZ` 等格式转换。基于多面体模型的 **AKG** 编译器则自动完成 Cube 和 Vector 单元的指令映射。

### 10.8 横向对比

| 编译器 | 指令如何描述 | 如何匹配 / 选择 | 布局如何处理 | 自动化程度 |
|---|---|---|---|---|
| **TVM TE** | `decl_tensor_intrin` | 表达式结构比较 | 人工打包、调度 | 人工模板 |
| **TVM TensorIR** | `TensorIntrin.register` (desc + impl) | Blockize + 结构比较 + buffer 绑定 | `transform_layout` 等原语 | MetaSchedule 自动张量化 |
| **MLIR / IREE** | 各硬件方言中的 op | `vector.contract` 的下降模式 | 向量类型 + 布局属性 | 基于规则 / 配置 |
| **Triton** | 编译器内置 | `tl.dot` + AccelerateMatmul | 布局编码 + `convert_layout` | 对用户完全透明 |
| **CUTLASS / CuTe** | MMA Atom / Copy Atom | 人工选择原子 | 布局代数 (TV Layout) | 模板库，人工组合 |
| **XLA** | 库调用 / Triton / TPU 后端 | 算子级 | TPU 布局分块 | 自动 |
| **Halide** | 后端内置 | 模式匹配 | 有限 | 有限 |
| **Exo** | `@instr`（语义 + C 模板） | `replace` + 等价性检查 | 用户调度 | 人工调度 |
| **昇腾 Ascend C / AKG** | Cube 指令 / API | 显式调用 / 多面体映射 | 分形格式 | 人工 / 自动 |

---

## 11. 难点与进阶话题

### 11.1 形状不匹配：填充的浪费与"交换 AB"技巧

当问题维度不是指令形状的整数倍时，需要**填充（Padding）**，被填充的部分是浪费的计算。

LLM 推理的**解码（Decode）**阶段是一个典型例子：每次只生成 1 个 token，矩阵乘变成 `[1, K] × [K, N]`。`mma.m16n8k16` 的 M 维至少是 16，batch 为 1 时 15/16 的计算被浪费。

一个常见的技巧是**交换 AB（Swap AB）**：利用 $C^\top = B^\top A^\top$，把权重的 N 维度映射到指令的 M 维度（16），把很小的 batch 维度映射到指令的 N 维度（8）。这样 batch 为 8 时就没有浪费了。这也说明**指令维度的映射本身是一个优化决策**，并不只有一种方式。

不过对 batch 为 1 的情况，矩阵乘本质上是**矩阵-向量乘（GEMV）**，算术强度极低，瓶颈在读取权重的带宽上。这种情况下是否使用 Tensor Core 影响不大，关键是把带宽用满。

### 11.2 布局变换的代价与传播

张量化通常需要特定的布局（VNNI 布局、分形格式、swizzle 布局等）。布局变换本身需要读写内存，如果每个算子前后都要转换一次，节省的计算时间可能被转换开销抵消。所以编译器需要在**图级别（Graph Level）**做**布局传播（Layout Propagation）**：

- 权重的布局变换在编译期完成（常量折叠）；
- 激活值的布局尽量在连续的多个算子之间保持不变，只在网络的入口和出口转换；
- TVM 的 `AlterOpLayout`、MLIR 的 `tensor.pack` / `tensor.unpack` 传播、昇腾的格式推导都在做这件事。

### 11.3 尾声融合（Epilogue Fusion）与布局泄漏

第 4.3 节提到，累加器的片段布局决定了每个线程持有哪些元素。矩阵乘之后的偏置加法、激活函数、量化、残差相加等**尾声（Epilogue）**操作需要在这个布局上完成：

- 逐元素操作（如 ReLU）不关心布局，可以直接在寄存器上计算；
- 按列加偏置需要知道每个寄存器对应的列号；
- 按行做归约（如 LayerNorm）需要在持有同一行的线程之间通信（例如 warp shuffle）。

Triton 的布局编码和 CuTe 的 TV Layout 都把这些信息显式地表达出来，所以能比较方便地生成正确的尾声代码。

### 11.4 数据类型：低精度带来的新契约

新的数据类型不断带来新的"印章"：

- **FP8**（E4M3 / E5M2）：Hopper 起支持，通常需要额外的缩放因子（Scale）；
- **微缩放格式（Microscaling, MX）**：如 MXFP8、MXFP4，每 32 个元素共享一个缩放因子。Blackwell 的块缩放（Block-scaled）MMA 指令在硬件中直接处理这些缩放因子，因此语义描述中必须包含缩放的计算；
- **结构化稀疏（Structured Sparsity）**：Ampere 起的 2:4 稀疏 Tensor Core 要求每 4 个元素中最多 2 个非零，并额外传入元数据（Metadata）说明非零元素的位置。

每种新格式都意味着新的语义描述和新的布局约束。这是可扩展的内建函数注册机制如此重要的原因。

### 11.5 异步与线程束专用化：张量化变成了流水线设计

从 Ampere 到 Hopper 再到 Blackwell，张量指令越来越"异步"：

| 架构 | 计算指令 | 搬运指令 | 执行方式 |
|---|---|---|---|
| Ampere | `mma.sync`（同步，warp 级） | `cp.async` + `ldmatrix` | 计算和搬运交错执行 |
| Hopper | `wgmma`（异步，warpgroup 级） | TMA（异步，单线程发射） | 生产者-消费者（Producer-Consumer） |
| Blackwell | `tcgen05.mma`（异步，单线程发射，TMEM 累加器） | TMA | 更彻底的解耦 |

Hopper 上的高性能 kernel 通常使用**线程束专用化（Warp Specialization）**：一部分 warp 专门负责用 TMA 搬运数据（生产者），另一部分 warp 专门负责发射 `wgmma`（消费者），两者通过**异步屏障（mbarrier）**同步。

这时张量化已经不再是"把一个循环换成一条指令"这么简单，而是要同时设计**指令、数据流、同步和流水线**。CUTLASS 3.x、Triton（较新版本对 Hopper/Blackwell 的支持）和 ThunderKittens 等框架都在探索如何更好地表达这类 kernel。

### 11.6 张量化对搜索空间的影响

张量化会限制 tile 的选择：最内层必须是指令形状，warp 级 tile 要考虑片段占用的寄存器数量，共享内存布局要匹配 `ldmatrix` 和 swizzle 的要求。另一方面，一个算子常常有多种可用的指令（例如 `m16n8k8` 与 `m16n8k16`，或者 WMMA 与 MMA），以及多种维度映射（第 11.1 节的交换 AB）。**选择哪枚印章、怎样摆放纸张，本身也属于搜索空间的一部分。** MetaSchedule 和 AMOS 都把这些选择纳入搜索中。

---

## 12. 总结

回到开头的印章比喻：

| 印章 | DL 编译器 |
|---|---|
| 毛笔 → 排笔 → 印章 | 标量 → 向量（SIMD）→ 张量指令（MMA） |
| 印章的图案 | 内建函数的**语义描述**（Description） |
| 怎样拿起并按下印章 | 内建函数的**实现**（Implementation） |
| 纸张大小必须合适 | **形状**约束 → 需要 Tile 和填充 |
| 纸要铺在印台上 | **存储位置**约束 → cache_read / 数据搬运 |
| 纸要摆正方向 | **布局**约束 → 打包、片段布局、分形格式 |
| 先判断这块能不能盖章 | **匹配**：结构比较、映射分析 |
| 盖章 | **替换**：用指令调用取代循环嵌套 |
| 搬纸也有专用工具 | **数据搬运张量化**：ldmatrix、TMA、tileload |
| 形状不规则的纸也想办法盖 | **自动张量化**：卷积 → 隐式 GEMM |
| 有些图案根本盖不了 | 深度可分离卷积等难以张量化的算子 |

最后归纳几条要点：

1. **Tensorize 的目的**：使用硬件中算力最强的张量单元，它的算力通常是普通向量单元的数倍。
2. **Tensorize 的本质**：识别、匹配、替换。用与算子相同的 IR 描述硬件指令，通过 IR 比较完成匹配。这是向量化和指令选择在多维循环上的推广。
3. **Tensorize 的难点**：主要不在调用指令，而在**满足契约**，包括形状、数据类型、布局、存储位置、对齐和同步。其中布局问题会一直影响到数据搬运和尾声融合。
4. **Tile 与 Tensorize 的关系**：Tile 把计算切成指令大小的块，Tensorize 用指令完成这块计算；而指令的形状和布局又反过来约束 tile 的选择。
5. **各编译器的思路**：
   - TVM：显式注册内建函数，基于 IR 比较匹配，MetaSchedule 实现自动张量化；
   - MLIR：以 `vector.contract` 为通用抽象，为每种硬件提供下降路径；
   - Triton：把片段布局建模为张量的类型属性，对用户完全透明；
   - CuTe：用布局代数描述计算原子和搬运原子；
   - XLA / Inductor：库调用与代码生成并存。
6. **发展方向**：硬件指令越来越大、越来越异步、数据类型越来越多样，张量化正在从"单条指令的替换"演变为"指令、数据流、同步和流水线的整体设计"。

无论硬件如何演进，编译器面对的问题都是一样的：**在用户写出的计算中找到适合硬件"印章"的部分，把数据准备成印章要求的样子，然后盖章。**

---

### 延伸阅读

- Chen et al., *TVM: An Automated End-to-End Optimizing Compiler for Deep Learning*, OSDI 2018（首次提出 tensorize 原语）
- Feng et al., *TensorIR: An Abstraction for Automatic Tensorized Program Optimization*, ASPLOS 2023
- Weng et al., *UNIT: Unifying Tensorized Instruction Compilation*, CGO 2021
- Zheng et al., *AMOS: Enabling Automatic Mapping for Tensor Computations on Spatial Accelerators with Hardware Abstraction*, ISCA 2022
- Ding et al., *Hidet: Task-Mapping Programming Paradigm for Deep Learning Tensor Programs*, ASPLOS 2023
- Hagedorn et al., *Graphene: An IR for Optimized Tensor Computations on GPUs*, ASPLOS 2023
- Ikarashi et al., *Exocompilation for Productive Programming of Hardware Accelerators*, PLDI 2022
- Tillet et al., *Triton: An Intermediate Language and Compiler for Tiled Neural Network Computations*, MAPL 2019
- Jouppi et al., *In-Datacenter Performance Analysis of a Tensor Processing Unit*, ISCA 2017
- NVIDIA, *PTX ISA* 文档中关于 `mma`、`ldmatrix`、`wgmma`、`tcgen05` 的章节
- NVIDIA CUTLASS / CuTe 文档：*CuTe Layouts*、*MMA Atoms*
- MLIR 文档：*Vector Dialect*、*NVGPU Dialect*、*AMX Dialect*、*ArmSME Dialect*
- Intel, *Intel® Architecture Instruction Set Extensions Programming Reference*（VNNI 与 AMX 章节）