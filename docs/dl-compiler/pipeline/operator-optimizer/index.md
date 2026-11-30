# Operator Optimizer

`Operator Optimizer`（OpsOptimizer）对 [Tensor IR](docs/AI-compiler/pipeline/tensor-IR/index.md) 进行算子级优化，也叫**后端优化**。

> **定位**：AI 编译器**中端底层**的优化，针对**单个算子内核**做细粒度调度优化，最大化单 SM（Streaming Multiprocessor）硬件利用率。图级优化把图"化简干净"后，就轮到这一层把每个算子的实现"压榨到极限"。

## 后端优化概述

- 针对单个算子的内部具体实现优化，使算子性能达到最优。
- 主要流程为对算子节点的输入、输出、内存循环方式和计算逻辑进行编排与转换。
- 优化是硬件相关的，主要包括循环优化、算子融合、tiling、张量化。
- 只关注单个算子节点，与前端优化的局部或全局视野不同。

![后端优化](https://developer.qcloudimg.com/http-save/11307734/68e2035b2adf594a5c04cc8db249cebf.png)

在这一阶段，需要针对不同的硬件架构/微架构，选择不同的算法实现方式，目的是找到算子的最优实现，达到最优性能。同一算子的不同形态（如 Conv1x1、Conv3x3、Conv7x7）会有不同的循环优化方法。实现方式多种多样，可以人工凭经验手写算子实现，也可以通过自动调优搜索高性能实现。

### 为什么需要算子级优化

图级优化关心的是 **"要算什么"**（计算图结构），算子级优化关心的是 **"怎么算得快"**（单算子实现）。同一个 MatMul 算子，在不同的分块策略、向量化方式下，性能可能相差**十倍以上**。

```
关键事实：
  · 现代 GPU 有几千个 CUDA Core / 上百个 Tensor Core
  · 一个"朴素"算子内核往往只能用到 <10% 的算力
  · 通过 tiling / 向量化 / Tensor Core 映射，可提升 5~10x
```

### 在编译流水线中的位置

```
图级优化（决定要算什么）
      ↓ Lowering
算子级优化（决定每个算子怎么算）   ← 本层
      ↓ Lowering
指令优化 / Codegen（决定生成什么机器指令）
```

图级优化后的图越"干净"（融合充分、冗余消除彻底），算子级优化的空间越大——一个含大量小算子的脏图，根本没法做有效 tiling。

算子级优化结束后，进入 [Codegen](docs/AI-compiler/pipeline/codegen/index.md) 阶段。

## 算子优化的挑战

算子根据计算形式的特点可分为访存密集型与计算密集型。

### 访存密集（Memory-Bound）型

执行过程中主要涉及大量内存读写。这类算子频繁从内存读取数据，执行简单计算，再将结果写回内存，性能受限于内存带宽和访问延迟，而不太受计算能力限制。

例如 RNN 训练任务，其网络结构计算密度很低，瓶颈转移到 host 端的 Op Launch 上，算子的计算 kernel 之间出现大量空白。

### 计算密集（Compute-Bound）型

执行过程中主要涉及大量计算，对内存访问相对较少。这类算子主要依赖 CPU 或 GPU 的计算能力，对内存带宽和访问延迟的需求不是特别高。矩阵乘法、卷积运算、复杂数学函数计算等数值计算密集型的算法通常属于这一类。

### 主要挑战

由于算子种类多样，没有一个一网打尽的优化手段能解决所有算子的高性能执行问题，算子优化存在以下挑战：

- **优化手段多样**：针对不同种类算子、相同算子的不同参数，需要在不同情况下权衡优化手段及其参数，即使对优化专家也相当耗费精力。
- **通用性与移植性**：不同硬件架构差异大，优化方法需考虑硬件可用指令集、内存带宽、算力以及存储层次等因素。
- **不同优化间相互影响**：各种优化之间可能相互制约、相互影响，找到最优的优化组合与序列是困难的组合优化问题，甚至是 NP 问题。

## 核心优化技术

### 循环分块（Tiling / Loop Blocking）

[循环分块](docs/AI-compiler/pipeline/operator-optimizer/tag-loop-tiling=循环分块.txt)将大张量切分为**适配共享内存/寄存器容量**的小块，最大化数据复用，减少全局访存。

```
朴素矩阵乘（每次读整行整列）：
  for i, j, k:  C[i,j] += A[i,k] * B[k,j]
      → A、B 反复被读入 → 严重访存瓶颈

Tiling 后（把 A、B 的一个 tile 载入共享内存）：
  for i0, j0, k0:                       ← 外层遍历 tile
    load A_tile, B_tile 到共享内存
    for i1, j1, k1:                     ← 内层复用 tile 中的数据
      C[..] += A_tile[..] * B_tile[..]
      → 每个数据元素被读 O(tile_size) 次全部命中共享内存
```

**多级 tiling**：Block Tile（共享内存） → Warp Tile（寄存器分片） → Thread Tile（单线程寄存器），层层适配 GPU 的存储金字塔。详见 [Tile](docs/AI-compiler/pipeline/operator-optimizer/tile/tile.md)。

### 循环重排（Loop Reordering / Loop Permutation）

调整循环嵌套顺序，改善**空间局部性**与**并行度**。

```
访问 A[i][j]（行主序）：
  外层 i，内层 j → 顺序访问 → 缓存友好 ✅
  外层 j，内层 i → 跨行跳跃 → 频繁 cache miss ❌
```

### 向量化（Vectorization）

将标量操作合并为 SIMD/SIMT 向量指令，一次完成多元素运算。

```
标量：   for i: y[i] = a*x[i] + b        (1 element / cycle)
向量化： for i step 4:                    (4 elements / cycle)
           y[i:i+4] = a*x[i:i+4] + b     ← 用 vec4/float4 加载
```

在 GPU 上通常表现为使用 `float4`、`half2`、`ldmatrix.sync` 等向量化访存指令。

### 并行化（Parallelization）

将循环维度映射到 GPU 的**线程层级**：Grid（多 SM） / Block（单 SM 内多 warp） / Warp（32 线程 SIMT） / Thread。

```
for i in range(N):
    y[i] = f(x[i])

→ 映射为：
    Block idx.x  = i / block_size
    Thread idx.x = i % block_size
    每个线程处理 y[i]
```

关键权衡：**并行度 vs 单线程负载**。线程太少 → 占用率低；线程太多 → 寄存器溢出、共享内存不够。

### 张量化（Tensorize）/ Tensor Core 映射

现代 GPU 有专用矩阵计算单元。算子级优化需要**把小块矩阵乘映射到 Tensor Core 的固定尺寸指令**（如 `mma.m16n8k16`）。

```
需要精确匹配的：
  · 数据类型（FP16/BF16/TF32/FP8/INT8）
  · 矩阵形状（16x16、8x8 等固定 tile）
  · 数据在共享内存中的排布（swizzle 模式）
```

详见 [Tensorize](docs/AI-compiler/pipeline/operator-optimizer/tensorize/tensorize.md)。

## 算子优化方法

算子的不同实现，性能差距千差万别，最好与最差相比甚至可达上百倍的时间开销。业界有多种做法获得高性能算子。

### 算子库

最常见的方式是将预置的算子实现封装成**计算库**。算子库是一组高度优化的计算核心函数，用于加速特定类型的计算任务，例如矩阵乘法、卷积、循环神经网络等，通常由硬件厂商或第三方开发者编写，旨在充分利用硬件平台的计算能力，并提供易用高效的接口。

- **cuDNN**：英伟达开发的深度学习加速库，针对常见深度学习算法高度优化。算子函数基于 CUDA 实现，利用 GPU 的并行性和向量化特性，并通过半精度浮点数运算、算法重排等技术进一步加速。
- **Eigen**：C++ 编写的线性代数库，实现矩阵乘法、矩阵求解、特征值分解等。算子函数使用 SIMD 指令集实现，可在不同 CPU 架构上自动优化。

这种方法存在三个问题：

- **算子迭代更新快**：AI 领域算法和模型经常迭代，算子库需要及时跟进，开发者要不断更新和优化现有实现。
- **多平台移植的一致性**：算子库通常针对特定硬件平台（GPU、CPU）优化设计，移植到不同平台时，硬件架构和指令集的差异需要特定优化和调整，才能保证计算结果一致。
- **算子组合爆炸**：复杂模型结构或多阶段数据处理流程中算子组合繁多，参数多样、融合大算子等使算子之间的参数与组合方式变得多样而复杂。

### 自动生成

为解决上述问题，可通过自动化生成高性能 kernel 来减小算子开发开销。目前有两种主流方法：

- **Auto Tuning**：通过自动搜索和优化参数组合来生成高效 kernel 代码。通常基于启发式算法或机器学习技术，自动探索不同参数组合以找到最佳性能配置，并可根据具体硬件平台和任务特性自动选择合适的优化策略。
- **Polyhedral**：基于数学多面体理论的编译优化方法，用于描述循环嵌套的迭代空间和数据依赖关系，并生成高效的循环 kernel 代码。通过对循环迭代空间进行变换和重组，可实现循环并行化、内存局部性优化等，从而提升性能。

一个算子的"最优实现"依赖于**输入形状 + 硬件型号**，参数空间巨大（tile 尺寸、循环顺序、向量化因子、unroll 因子……）无法手工穷举。主流自动调优框架：

| 框架 | 特点 |
| --- | --- |
| **AutoTVM** | 基于模板 + 机器学习代价模型搜索 |
| **Ansor / MetaSchedule** | 无模板，自动生成调度空间 |
| **Triton Autotune** | 编译期常量 + 装饰器语法，工程易用 |
| **CUTLASS Profiler** | NVIDIA 官方，针对 GEMM/Conv 等 |

多面体模型之后，auto-tiling 与 auto-tensorize 各自的技术演进分别见 [Tile §7.3](docs/AI-compiler/pipeline/operator-optimizer/tile/tile.md) 与 [Tensorize §8.6](docs/AI-compiler/pipeline/operator-optimizer/tensorize/tensorize.md)。

## 实践清单

- 判断算子是**计算密集型（Compute-Bound）** 还是 **访存密集型（Memory-Bound）**（用 roofline 模型）
- 计算密集型 → 重点做 Tensor Core 映射、寄存器分块
- 访存密集型 → 重点做 tiling、共享内存复用、[向量化](docs/AI-compiler/pipeline/graph-optimizer/tag-vectorization=向量化.txt)访存
- 用 Nsight Compute / rocprof 等工具验证优化效果

## 子章节

| 章节 | 内容 |
| --- | --- |
| [Tile](docs/AI-compiler/pipeline/operator-optimizer/tile/tile.md) | 循环分块：算术强度与屋顶线模型、多级分块、tile 大小选择（含多面体模型之后的 auto-tiling 演进）、tile 与融合、主流编译器实现 |
| [Polyhedral Model](docs/AI-compiler/pipeline/operator-optimizer/tile/polyhedral-model/index.md) | 多面体编译：Pluto、polyhedral 等资料 |
| [Tensorize](docs/AI-compiler/pipeline/operator-optimizer/tensorize/tensorize.md) | 张量化：张量指令契约、匹配与替换、自动张量化（含 auto-tensorize 演进）、主流编译器实现 |

相关横切主题：[Memory-Optimization](docs/AI-compiler/pipeline/Memory-Optimization/index.md)、[LLM-Specific-Optimization](docs/AI-compiler/pipeline/LLM-Specific-Optimization/index.md)。
