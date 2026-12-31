
# 深入理解 AI 芯片：微架构(microarchitecture)、内存模型与底层指令集

芯片的要素: 功耗(散热)、芯片的成本(良率)、算力(性能)、带宽

我们都想制造出功耗低、性能高、成本低的芯片

从难以逾越的物理规律来理解它的演进


这三件事并非并列的三个科目，而是同一垂直剖面（vertical cross-section）上的三层。要做到真正深入，需要在同一个问题上反复往下切：写一个 GEMM（General Matrix Multiplication，通用矩阵乘）→ 看它在 SM（Streaming Multiprocessor，流式多处理器）上如何调度 → 看它如何访问 HBM（High Bandwidth Memory，高带宽内存）→ 再看编译出来的 PTX（Parallel Thread Execution，NVIDIA 虚拟指令集）与 SASS（Shader Assembly，NVIDIA 真实指令集）长什么样。

三层的分工可以先记成一句话：**微架构决定"数据如何流动"，内存模型决定"什么顺序可被观察"，指令集决定"你如何向它下命令"。**

全文分三部分：第一部分是通用方法论，以 NVIDIA GPU 为样本（硬件帮你调度）；第二部分是华为昇腾 DaVinci（scratchpad + 显式流水）；第三部分是寒武纪 MLU（同为显式搬运路线，但公开资料以学术论文为主）。方法相同，变的是公开资料的结构，因此不能拿 GPU 的直觉（cache miss、occupancy）去套后两者。

---

# 第一部分　通用方法论：以 NVIDIA GPU 为样本

## 一、先建立坐标系：三个正交轴 + 一条贯穿线

任何 AI 芯片的微架构（microarchitecture）都可以拆成三个正交决策（orthogonal design decisions），再叠加一条贯穿线：

| 轴                          | 关键问题                                            | 代表选择                                                                               |
| -------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------- |
| 计算组织（compute organization） | 空间并行（多 lane）还是时间并行（深流水）                         | GPU SIMT（Single Instruction, Multiple Threads）/ TPU 脉动阵列（systolic array）/ VLIW DSP |
| 数据流（dataflow）              | 谁驻留、谁移动                                         | 权重驻留（WS, weight stationary）/ 输出驻留（OS, output stationary）/ 行驻留（RS, row stationary）  |
| 存储层次（memory hierarchy）     | 复用（data reuse）发生在哪一级                            | 寄存器堆 / 软件管理的片上暂存（scratchpad、SRAM、on-chip buffer）/ 硬件管理的 cache                      |
| **贯穿线**                    | **算术强度（arithmetic intensity）与 roofline（屋顶线模型）** | 每搬 1 字节能换来多少 FLOP（floating-point operation，浮点运算）                                   |

贯穿线最重要，因为它是**唯一能约束微架构设计**的指标：

- 峰值算力（peak compute）= 每拍 MAC（multiply-accumulate，乘累加）数 × 2 × 主频，其中位宽（bit width）决定同一阵列在不同精度下的吞吐倍数；
- 峰值带宽（peak bandwidth）= HBM 通道数 × 位宽 × 速率；
- 二者之比就是这台机器的 ridge point（拐点算力比）。H100 SXM5 约 3.35 TB/s HBM3、约 989 TFLOPS BF16 稠密（dense），ridge point 约 300 FLOP/Byte。**任何想把利用率显著提上去的优化，第一步都是先把这个数算出来。**

另一个约束是能量。经典数据（Horowitz，45 nm，0.9 V）给出：32 位整数加约 0.1 pJ；32 位 SRAM（Static Random-Access Memory，静态随机存取存储器）读约 5 pJ；32 位 DRAM（Dynamic Random-Access Memory，动态随机存取存储器）读约 640 pJ，是 SRAM 读的约 128 倍。这就是为什么所有 DSA（Domain-Specific Architecture，领域专用架构）都极力把数据复用做在寄存器或 SRAM 里，以及为什么脉动阵列的数据流设计（dataflow design）比"算得快"更重要。具体参见[[hardware/manufacturers/dl-chips/how-to-grasp-AI-chips/energy/energy|energy]] 。

## 二、微架构层：从 SIMT 到脉动阵列

### 2.1 基础概念要先完整掌握（1~2 周）

超标量（superscalar）、乱序执行（out-of-order execution, OoO）、寄存器重命名（register renaming）、分支预测（branch prediction）、cache 一致性（cache coherence，MESI：Modified / Exclusive / Shared / Invalid）、TLB（Translation Lookaside Buffer，地址转换后备缓冲器）、内存级并行（memory-level parallelism, MLP）、Dennard 缩放失效（end of Dennard scaling）。推荐 Hennessy & Patterson《Computer Architecture: A Quantitative Approach》第 6 版的附录与第 2 章，以及 Onur Mutlu 的体系结构课程录像。

**关键**：深入理解 **延迟隐藏（latency hiding）** 这个概念——GPU 是靠线程级并行（thread-level parallelism）加 warp（线程束）的零开销切换（zero-overhead context switch）来隐藏延迟，而不是靠 OoO 和粗大的 cache。所有微架构细节都是对这一条原理的展开。参见 [[hardware/manufacturers/dl-chips/how-to-grasp-AI-chips/latency-hiding|latency-hiding]]。



### 2.2 GPU：读白皮书只能算翻过目录，读微基准论文才算入门

理解顺序：

1. **SIMT 与 warp 划分（warp partitioning）**：32 个线程共用一条取指（instruction fetch）、一条发射（issue）；warp 内部有活跃掩码（active mask），因此分支发散（branch divergence）会串行化（serialization）——这是指令集层面的事，并非编译器 bug。
2. **SM 内部组成**（以 Ampere / Hopper 为例）：4 个 sub-core，每个 sub-core 配一个 warp scheduler（线程束调度器）；每个 SM 有 4 个 warp scheduler、4 条执行管线（execution pipeline），寄存器堆约 256 KB，共享内存 SMEM（shared memory）在 H100 上最大 228 KB。
3. **占用率（occupancy）与寄存器压力（register pressure）的权衡**：寄存器越多，同时驻留（resident）的 warp 越少，越难隐藏延迟。这条约束决定了几乎所有 kernel（核函数）的寄存器上限（register cap）与启动边界（launch bound）。
4. **Tensor Core（张量核心）的演化**是微架构学习的最佳案例，因为每一代都在"从线程手中把计算密度转移走"：
   - Volta：`mma.sync.m8n8k4`，CUDA core 与 Tensor Core（TC）混合调度；
   - Ampere：`mma.sync.m16n8k16`，引入 2:4 结构化稀疏（structured sparsity）与异步拷贝 `cp.async`；
   - Hopper：`wgmma.mma_async.m64nNk16`（warpgroup 级，4 个 warp 共 128 线程共同发起，累加器驻留寄存器）、TMA（Tensor Memory Accelerator，张量内存加速器，单线程发起整块张量搬运）、cluster（线程块簇）+ 分布式共享内存（distributed shared memory，跨 SM 直读对方 SMEM）。
   - 这些特性改变了微架构的"控制面"（control plane）：搬运与计算解耦（decoupling），硬件里多了一个异步代理（async proxy）。
5. **微基准方法论（microbenchmarking methodology）**：Jia et al. 对 Volta 的剖析（arXiv:1804.06826）及后续的 Hopper 剖析示范了做法——用精心构造的指令序列测出 L1 延迟、TLB、warp 调度策略、双发射（dual-issue）能力。不必复现全部结论，但应能自己测出"这块卡的 L2 延迟是多少、SMEM 带宽是多少"。

### 2.3 TPU：另一条路线，必须对照着学

脉动阵列（systolic array）：PE（processing element，处理单元）阵列里权重驻留不动，激活值（activation）像流水一样逐拍向右、部分和（partial sum）逐拍向下传递，每个 PE 每拍只做一次 MAC 加一次短距离转发。TPU v1 是 256×256 的 MXU（Matrix Multiply Unit，矩阵乘单元，8 位，约 92 TOPS，28 nm，约 28 MB 片上 SRAM），它没有 cache、也没有向量寄存器堆，全靠软件静态排布（static scheduling）。

这条路线值得学，因为它把"数据流"这个词具体化了，也解释了为什么 TPU 的编译器（XLA）要做那么多静态内存规划（static memory planning）与分块（tiling）。与 GPU 对照：GPU 靠硬件缓存加 warp 级乱序来隐藏延迟，TPU 靠软件、巨大的片上 SRAM 和确定性流水（deterministic pipeline）来消除延迟。现代加速器（无论是 NPU 还是自研 DSA）几乎都是这两者的组合。

## 三、内存模型：把"内存模型"拆成两件事

初学者最大的混乱来自把下面两件事混成一个词。请务必分开。

### A. 性能内存模型（执行工程师天天用的）

即存储层次加数据复用，要求能做定量推导（quantitative derivation）：

- **层次参数**：寄存器 → SMEM/L1（约 30 拍）→ L2（约 200 拍）→ HBM（约 500+ 拍）；HBM3e 单堆叠（stack）约 1.2 TB/s，H100 六个堆叠约 3.35 TB/s。
- **tile 尺寸怎么定**：对 C = A×B 的 `BM×BN` 输出块，累加留在寄存器，SMEM 缓存 A/B 条带（strip）。SMEM 占用（footprint）=`(BM·BK + BN·BK)·bytes`；按 `BM×BN×BK` 分块后需要 `(M/BM)(N/BN)(K/BK)` 个块，总搬运量化简后正比于 `MNK(1/BM + 1/BN)·bytes`。算一遍就能知道：在给定 228 KB SMEM 的条件下 `BK` 最大能取多少、SMEM 层面带宽是否成为瓶颈（bottleneck）。
- **bank conflict（存储体冲突）与 swizzle（地址交错映射）**：SMEM 是 32 bank × 4 byte，`ldmatrix` 要求连续 128 字节对齐，因此需要 XOR swizzle 模式（CUTLASS 的 `Swizzle<3,3,3>` 之类）。这是纯手工推导，能算出来才算懂。
- **通信下界（communication lower bound）**：理想情况下的全局内存流量（global memory traffic）是 `MN + NK + MK`，实际流量是它乘以分块因子（tiling factor）。照这个公式算出优化空间还剩多少，比"试出来快了 30%"更有说服力。

### B. 形式化一致性模型（编译器/硬件验证工程师用的）

这才是术语意义上的"memory model"。GPU 是弱内存序（weak memory ordering），要能回答"为什么我的 flag + data 模式在设备上是错的"：

- **PTX 内存一致性模型**：操作带语义（`.relaxed` / `.acquire` / `.release` / `.acq_rel`）与作用域（`.cta` / `.cluster` / `.gpu` / `.sys`），并定义 happens-before（先行发生关系）与累积性（cumulativity）。要能说清：为什么线程 A 先写 data 再 release 写 flag、线程 B acquire 读到 flag 后一定能看到 data，而换成 relaxed 就可能出问题（硬件允许 store 的可见性重排，visibility reordering）。
- **proxy（代理）概念**：异步代理（`cp.async`、TMA）写的数据，对通用代理（generic proxy）需要 `fence.proxy.async.shared::cta` 才可见，因为异步代理不参与同一套一致性协议（coherence protocol）。这是实际调试中最容易忽略的问题。
- **一致性协议本身**：L1 与 SMEM 共享同一块物理 SRAM，所以"把 SMEM 调大"会挤掉 L1，自 Volta 起可配置切分（configurable partitioning）。这是物理层面的耦合，软件绕不过去。
- **阅读材料**：PTX ISA 的内存一致性章节；Lustig et al., *A Formal Analysis of the NVIDIA PTX Memory Consistency Model*（ASPLOS 2019）；RISC-V RVWMO（RISC-V Weak Memory Ordering，弱内存序模型）规范——把 RISC-V 的模型读懂后再回来看 PTX，会容易很多。

## 四、底层指令集：从 HLL 一路读到 SASS

能看懂下图并把三层对应起来，才算真正理解：

```
CUDA C++ / Triton / TileLang / CUTLASS
        ↓  (nvcc / MLIR / ptxas)
PTX  （虚拟 ISA：稳定、可手写、有明确语义）
        ↓  (ptxas 后端调度、寄存器分配)
SASS （真实 ISA：编码难读，但决定实际行为）
        ↓
硬件 scheduler / 执行单元
```

关键点：

1. **PTX 是"可编程的契约"（contract），SASS 才是事实**。调性能时两者都要看：`cuobjdump -sass` / `nvdisasm`。
2. **必须认识的核心指令族**（以 NVIDIA 为例）：`LDG/STG`、`LDS/STS`、`LDGSTS`（`cp.async`）、`UTMALDG`（TMA）、`LDSM`（ldmatrix）、`mma.sync` / `wgmma.mma_async`、`SHFL.SYNC`、`BAR.SYNC`、`MEMBAR`/`FENCE`、`ELECT`（warp 内单线程发起）。知道每条指令走哪条执行管线（INT32/FP32/HMMA/LSU/XU），就能解释为什么要追求双发射与指令配比（instruction mix）。
3. **手写 PTX 是性价比最高的一步练习**。哪怕只写一个 `shfl` 归约和一个 5 行的 `mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32`，你也会立刻明白 fragment（分片）的线程-元素映射、为什么 A/B 是不同 layout、以及寄存器如何被重排——这些正是 CUTLASS 里所有"看不懂的魔术"。
4. **横向对照另一种 ISA**，会大幅提高理解层次：
   - **RISC-V Vector（RVV 1.0）**：长度无关（length-agnostic）的向量模型加 `vsetvl`，理解向量长度与循环 strip-mining（条带挖掘）如何解耦；
   - **x86 AMX / AVX-512 VNNI**：二维 tile 寄存器与点积指令（dot-product instruction），看 Intel 怎么把脉动阵列塞进通用 CPU；
   - **Arm SME / SVE**；
   - **TPU 的 VLIW + MXU 指令**：两类指令分别驱动向量单元与矩阵单元，编译器全静态调度。
5. **编译栈**：MLIR（多层中间表示，多 dialect 的分层 IR）、Triton（块级语言 + 自动 layout）、CUTLASS/CuTe（基于 layout algebra 的张量代数）。**强烈建议**读懂 CuTe 的 `Layout<Shape, Stride>` 代数——它是把"分块 + 交错 + swizzle"用类型系统表达的范本：一个 layout 就是一个 (coord → offset) 的仿射函数（affine function），与第三节的存储层次完全对应。

## 五、动手实验清单

按顺序做，每一步都有可验证的产出：

1. **测机器**：写 microbenchmark 测本机峰值 FLOPS（不同精度）、SMEM/L2/HBM 带宽、各级延迟，画出 roofline。**产出**：属于你手上这张卡的一张真实 roofline 图。
2. **手写 SGEMM 逐级优化**（global memory → SMEM tiling → register tiling → 双缓冲 → Tensor Core）。每一级用 Nsight Compute 看 `sm__throughput`、`dram__throughput` 与 warp stall 原因分布（`stall_long_scoreboard` 占比高说明在等内存）。**产出**：能自己解释每一级为什么提升、又撞到了什么限制。
3. **读编译器输出**：把 `-O3` 与手写 PTX 的 SASS 并排看，找出"多出来的指令"。**产出**：知道为什么某种写法会破坏 128-bit 合并访存（coalesced memory access）。
4. **写一个内存模型反例**：用 relaxed 语义实现 producer/consumer，证明它在弱序下会出错；再用 `release/acquire` 修好。**产出**：对 acquire/release 形成牢固记忆。
5. **写一个脉动阵列模拟器**（Python 100 行足够）：实现 3×3 阵列与 WS 数据流，输入一个卷积，统计每个 PE 的 MAC 数与 SRAM 读次数。**产出**：亲手验证"计算量不变，访存量下降两个数量级"。
6. **读一篇开源 kernel**：FlashAttention 或 CUTLASS 的 `sm90_gemm`，逐个解释每条指令在微架构上对应什么。**产出**：能从源码预测性能瓶颈。

## 六、资料顺序（按"容易读进去"排序）

- **入门**：Kirk & Hwu《Programming Massively Parallel Processors》；NVIDIA 各代架构白皮书（Volta / Turing / Ampere / Hopper）。
- **微架构真相**：Jia et al., *Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking*；同系列的 Hopper 剖析。
- **脉动阵列**：Jouppi et al. 的 TPU v1 论文（ISCA 2017，注意读它的 ROI 论证与"为什么不用缓存"的讨论）；Parashar et al., *SCNN*（ISCA 2017，数据流对比）。
- **内存模型**：PTX ISA 内存一致性章；Lustig et al.（ASPLOS 2019）；RISC-V RVWMO。
- **指令集与编译器**：PTX ISA 全本（当字典用）；CUTLASS 文档与 CuTe 教程；Triton 论文（Tillet et al., MAPS 2019）。
- **能量与物理约束**：Horowitz, *Computing's Energy Problem*（ISSCC 2014）。

## 七、三个常见误区

1. **只看白皮书不看微基准**。白皮书是市场材料，微基准论文才告诉你 warp scheduler 的真实策略和实际可达带宽。
2. **把"memory model"只当性能问题**。性能层面的 tiling 谁都会做，一致性（consistency）与作用域语义（scope semantics）才区分出真正懂硬件的工程师——而这一块恰恰几乎没人读。
3. **跳过指令集直接调框架**。用 Triton 或 CUTLASS 能跑出很好的性能，但回答不了"为什么这里要 swizzle"，于是遇到新架构、新形状就完全没思路。指令集是你唯一通用的信息来源。

---

# 第二部分　昇腾（Ascend / DaVinci）

方法论可以直接沿用，真正变的是**公开资料的结构**。昇腾不属于"cache + 硬件藏延迟"的 GPU 路线，而是"**软件管理的片上缓冲 + DMA 与计算解耦**"的路线——更像 TPU，但多了完整的向量流水。所以不能拿 GPU 的直觉去套它，两边需要不同的解释框架。

## 一、微架构：DaVinci Core 的五个部件

公开的技术入口是华为在 Hot Chips 31（2019）的 *DaVinci: A Scalable Architecture for Efficient AI Processing*，再加上 910 的白皮书。一个 AI Core 由五部分组成：

1. **Cube Unit**：矩阵单元，一拍完成一个 `16×16×16`（FP16）矩阵乘累加，即 4096 MAC/拍。
2. **Vector Unit**：SIMD 引擎（公开论文描述为 256 字节宽量级，带谓词寄存器），负责逐元素、归约、激活等。
3. **Scalar Unit**：标量控制、地址生成与循环控制。
4. **Buffer（片上存储）**：L1（约 MB 级）、L0A/L0B（各约 64 KB）、L0C（约 256 KB，存放累加结果）、UB（Unified Buffer，统一缓冲区，约 256 KB）。（以 910 为例，不同资料略有出入，以白皮书为准。）
5. **MTE（Memory Transfer Engine）**：专用 DMA，另有 **Fixpipe** 通路。MTE 按通路分为 GM↔L1、L1→L0A/L0B、UB/L0C→GM；Fixpipe 负责把 L0C 的输出搬出，并顺带完成量化、反量化与格式转换。

数据流长这样：

```
GM(HBM) ──MTE2──> L1 ──MTE1──> L0A/L0B ──Cube──> L0C ──Fixpipe──> UB ──Vector──> UB ──MTE3──> GM
```

**关键结论（决定了整个性能模型）**：Cube、Vector、MTE 是三条可以**并发**的流水线。对昇腾而言，"算力峰值"从来不是可用算力；性能设计其实是**让三条流水同时不闲置**——Cube 在算第 k 个块时，MTE2 预取第 k+1 个块，Vector 处理第 k-1 个块。

## 二、用公开数字反推微架构

Cube 一拍 4096 MAC = 8192 FLOP：

- Ascend 310：1 核，官方 8 TFLOPS FP16 / 16 TOPS INT8 → 8192 × 约 1 GHz ≈ 8 TFLOPS ✔
- Ascend 910：32 核，官方 256 TFLOPS FP16 / 512 TOPS INT8 → 32 × 8192 × 约 1 GHz ≈ 262 TFLOPS ✔
- 以下从原文第二部分第二节末尾（“≈ 262 TFLOPS ✔”）处接续，一直写到文末附录。

---

- 反推还能解释官方口径中的“倍率”从哪来：INT8 恰好是 FP16 的两倍，因为同一拍里 16×16×16 的阵列在低精度下要么一拍做两次，要么按 16×16×32 组织。**位宽决定倍数**——这条在三家芯片上都成立，属于结构层面的结论，跟具体厂商无关。
- 再往前一步：用官方带宽计算 ridge point。以公开资料中 910 的约 1.2 TB/s HBM 为例，256 TFLOPS / 1.2 TB/s ≈ 213 FLOP/Byte，与 H100 的约 300 处于同一量级。这说明**“高 ridge point”是这一代 AI 芯片的共性**，本质是在说同一句话：数据复用必须做到极致，做不到就得不到算力。

## 三、显式流水：性能模型从一个 max 开始

GPU 的性能模型是“延迟能否被隐藏”，昇腾的性能模型是“三条流水线能否同时不闲置”。写成公式只有一行：

```
T_total ≈ max( T_MTE2 , T_MTE1 , T_Cube , T_Fixpipe + T_Vector ) + 首尾排空
Cube 利用率 = T_Cube / T_total
```

这个 max 是整个第二部分的核心。它在实际工程中的含义是：在昇腾上，**优化某个阶段的时间几乎没有意义，缩短最慢的那个阶段才有意义**；而在 GPU 上，优化通常表现为减少 stall，两者所需的直觉完全不同。

代入具体数字算一遍，模型立刻变得可用。取 910 的单核（约 1 GHz，Cube 每拍 4096 MAC，FP16）、一个 `BM=128, BN=128, BK=64` 的分块：

- Cube 计算量：`128×128×64 = 1,048,576` MAC → **256 拍**；
- L0A / L0B 需求：各 `128×64×2 B = 16 KB`，双缓冲共 32 KB，落在约 64 KB 的容量内 ✔；
- L0C 累加：`128×128×4 B = 64 KB`，落在约 256 KB 的容量内，还能同时驻留四个这样的块 ✔；
- MTE1 需求：256 拍内搬完 32 KB，即**每拍 128 B**。若 MTE1 的实际带宽明显高于这个数（实测往往如此），说明这一档分块下 MTE1 有富余，于是可以放大分块。

放大到 `BM=256, BN=128, BK=64`：Cube 变为 512 拍；L0A 需要 32 KB（双缓冲正好等于 64 KB 的上限），L0C 需要 128 KB，仍然放得下。收益体现在全局内存流量的系数上：`1/BM + 1/BN` 从 `1/128+1/128 = 1/64` 降到 `1/256+1/128 = 3/256`，**约降 25%**。这就是第一节所说的“贯穿线”在真实芯片上的用法：不需要运行任何代码，先用容量约束和系数把可行域框出来。

**一个必须记住的差异**：Hopper 的 SMEM 是统一的，放权重还是放激活由你自己决定；DaVinci 则把片上存储按用途切成 L1 / L0A / L0B / L0C / UB，**每块都有职责归属**。这带来两个后果：约束更窄（你不能把 L0A 挪作他用），但编译期更容易做静态规划（每块容量的用途在指令层面就确定了）。**“把复用写死在指令集里”是昇腾与 GPU 最本质的分野。**

## 四、内存模型：没有公开的形式化模型时怎么办

这是昇腾与 NVIDIA 最大的信息落差。PTX 有公开的、经过形式化验证的内存一致性模型（Lustig et al., ASPLOS 2019），你可以逐条推演 happens-before；昇腾**没有公开的完整形式化模型**，你能拿到的只是“数据可见性由显式依赖保证”这类描述。

工程上的应对办法只有三个，按可靠性排序：

1. **不依赖顺序**：让跨 agent 的数据传递都经过“搬运完成事件”，把顺序问题转换为同步问题，把同步问题转换为 API 契约；
2. **保守写法**：当文档没有定义某一层的可见性时，按最强约束处理（等价于到处加全局屏障），先保证正确，再通过测量把多余的屏障去掉；
3. **写 litmus test（试金石测试）并自己测**：对“线程 A 写 data → 写 flag，线程 B 读 flag → 读 data”这类模式在目标平台上反复运行，记录是否出现重排。注意，这类结论只对该芯片版本、该驱动、该固件有效，不能上升为架构级结论。

与 GPU 的对照非常值得细看：GPU 的一致性模型把“语义 + 作用域”做成了指令级属性（`.release.gpu`），所以你能在代码里精确表达“这条写只需要在块内可见”；昇腾把这类问题交给了同步原语的粒度，代价是表达力弱、性能上限受制于“最保守的同步粒度”，收益是硬件实现简单、行为确定性高。**这不是优劣问题，是用可表达性换可预测性。**

## 五、资料结构与阅读顺序

- **一手微架构**：华为在 Hot Chips 31（2019）的 *DaVinci: A Scalable Architecture for Efficient AI Processing*——目前最清晰的公开材料，五个部件与数据流图都在其中；
- **学术化描述**：Liao et al., *Ascend: a Scalable and Unified Architecture for Ubiquitous Deep Neural Network Computing*（HPCA 2021）；
- **数字核对**：官方白皮书与产品 datasheet，只用来核对峰值算力与带宽；
- **模型校正**：第三方 benchmark 报告与公开算子实现，用第二节的“反推”办法把实测带宽与延迟填回公式。

## 六、三个误区

1. **拿 occupancy 类比**。昇腾没有 occupancy 这个旋钮；它只有“流水线排布”与“各 buffer 的容量”，调整粒度完全不同。
2. **把峰值 TFLOPS 当作可用算力**。三条流水线不同时流动时，实测可以掉到标称值的几分之一，而且掉的原因通常是 MTE2 等外部带宽或 Fixpipe 排队，而不是 Cube 不够快。
3. **以为“没有 cache 就简单”**。没有 cache 意味着没有兜底：手工排布一旦算错，性能就会直接下降一半，复杂度只是从“理解硬件策略”转移到了“管理自己的状态机”。

---

# 第三部分　寒武纪（Cambricon MLU）

## 一、先解决“资料在哪”的问题

寒武纪的资料结构和昇腾**方向相反**。昇腾是“官方演讲 + 论文 + 白皮书”自上而下，寒武纪是“学术论文 + datasheet + 手册 + 第三方实测”自下而上：微架构的范式与 ISA 的设计思想在 ISCA / MICRO / ASPLOS 的论文里写得最细，而商业芯片（MLU 系列）的容量、带宽、指令版本则散落在 datasheet、编程手册与社区逆向资料中。

所以阅读顺序也要反过来：**先用论文建立坐标系，再拿商业参数去核对**。直接看 datasheet 只会得到一串数字，没有坐标系就无法判断这些数字是由什么结构决定的。

## 二、DianNao 家族：学术线上的五个坐标

| 论文 | 会议 / 年份 | 关键设计 | 留下的概念 |
|---|---|---|---|
| DianNao | ASPLOS 2014 | 三个片上缓冲（输入 NBin / 输出 NBout / 权重 SB）+ NFU 阵列，无 cache，DMA 搬运 | 确立“scratchpad + 显式搬运”范式 |
| DaDianNao | MICRO 2014 | 权重驻留到片上 eDRAM，多芯片扩展 | 权重驻留（WS）的极端化：物理边界就是“权重放不下” |
| ShiDianNao | ISCA 2015 | 面向视觉前端，权重驻留、输入被“推”过阵列，避免 DRAM 访问 | 数据流可以按“谁不动”来组织 |
| PuDianNao | ASPLOS 2015 | 覆盖多类机器学习算子的通用加速器，分层存储 + 专用功能单元 | DSA 也可以是多面的，不必只服务卷积 |
| Cambricon（ISA） | ISCA 2016 | 寄存器式指令集，按标量 / 向量 / 矩阵（卷积）/ 控制四类组织，并配显式数据搬运指令 | 把“矩阵指令”提升为一等公民，片上缓冲成为指令地址空间的一部分 |

读这些论文时，建议**始终带着 NVIDIA 的对照项**：DianNao 的 NBin / NBout / SB 对应到 GPU 的 SMEM 与寄存器堆；PuDianNao 的“专用功能单元 + 层次化存储”对应到 Hopper 的 Tensor Core + TMA；Cambricon ISA 的四类指令对应到 PTX 的 LDG / LDS / mma.sync / BAR 组合。**对照着读，才能看出哪些是“范式”，哪些只是“当年那一版的实现”。**

## 三、MLU 微架构：把论文坐标系套到商业芯片上

以下内容分为“公开资料可确认”与“基于可得文档的推断”两类，界线要分清。

**可确认的部分**：

- **计算组织**：每个 MLU core 内是矩阵 / 卷积单元加向量单元加标量单元，与 DaVinci 的三类单元结构相同。**异构流水线的收敛是行业共性**：三家芯片最终都收敛到“一个大矩阵单元 + 一个向量单元 + 一个标量控制单元”。
- **存储组织**：全局存储（GDRAM，板级为 HBM / DDR）之下，片上存储按用途分离成 **NRAM**（Neural RAM，存激活与中间结果）与 **WRAM**（Weight RAM，存权重），另有 LDRAM 充当片上共享 / 中转空间，容量随型号变化。这与 NBin / NBout / SB 的划分一脉相承，但工程上做了归并。
- **指令集**：商业 MLU 的 ISA 版本没有完整公开手册，但指令分类与 Cambricon ISA 一脉相承：标量、向量、矩阵 / 卷积、控制、数据搬运。查看指令编码时需要依靠第三方逆向资料。
- **编程入口**：以 C 类 DSL 为主，把 tile 显式映射到片上存储空间，编译期做**静态内存规划**（static memory planning）。这一点很关键：**原本由 cache 承担的“什么该留在片上”，在这里被编译器和开发者接管了。**

**推断部分（需要用实验验证）**：昇腾有独立的 MTE 通道，搬运可以不占用指令发射；MLU 的公开文档更强调用指令发起搬运，因此“搬运与计算能否完全并行”更多取决于指令队列深度与发射带宽，取决于独立通道的数量。两者都可能出现“流水线没能同时运转”，但原因不同：昇腾是通道带宽不足，MLU 更可能是发射带宽与依赖发射的指令争用。**如何区分**：做一个只搬运、零计算的 kernel 测出搬运发射的开销，再与“搬运加计算”混合时的时间对比。如果混合时间明显小于两者之和但大于两者最大值，说明部分并行；如果接近两者之和，说明串行化了。

## 四、性能模型：同一套公式，不同的可观测性

- **峰值算力**：`每拍 MAC × 2 × 主频 × 核数`，在这条线上同样成立；位宽决定不同精度下的倍数，这一条不需要重新推导。
- **ridge point**：与 H100、昇腾同量级的高 ridge point，意味着“复用必须写进片上存储”。MLU 的做法是把权重与激活分置于 WRAM / NRAM——**从指令集的层面强制你回答“谁是驻留方”**。这比 GPU 的统一 SMEM 约束更窄，但也让“权重驻留”成为默认的数据流，减少了大块权重反复进出片上的可能。
- **可观测性是最大瓶颈**：GPU 有逐指令、逐停顿原因的计数器；昇腾与寒武纪的公开工具通常只做到算子级或流水线级。可观测性变弱意味着性能模型必须这样建立：**用算子级时间加上理论下界，从两个方向夹出实际曲线**——例如固定 `K=4096` 扫 `BM / BN`，记录时间，画出实测折线，再与“容量约束线”和“带宽下界线”叠上去。如果拐点位置恰好落在片上容量对应的尺寸上，说明你反推出的模型是对的；如果不对，就说明忽略了某一级存储——这通常比任何 profiler 都更有说服力。

## 五、资料结构与阅读顺序

- **建立坐标系**：Cambricon ISA（ISCA 2016）→ DianNao（ASPLOS 2014）→ DaDianNao / PuDianNao；
- **核对数字**：官方 datasheet 与编程手册，重点是“存储模型”和“同步”两章；
- **校正模型**：第三方 benchmark 报告、社区逆向（含指令编码）与公开算子实现；
- **补足空缺**：当某代芯片的某一级容量没有公开时，用第四节那种扫描实验反推，并把反推依据写进你自己的笔记。

## 六、三个误区

1. **把 DianNao 当成 MLU 的微架构图**。论文是学术原型，商业芯片是几代工程化的产物，两者共享范式、不共享细节，拿论文里的 buffer 大小去解释 MLU 的实测拐点必然出错。
2. **用“通用加速器”的眼光看专用指令**。矩阵指令 + 显式搬运意味着你写的其实是“数据流的时刻表”，并非算法本身；先排搬运再排计算，顺序反了会白做。
3. **因为文档少就跳过定量分析**。恰恰相反：文档越少，“能自证的定量模型”越是你唯一能跨版本、跨型号迁移的知识。

---

## 结语　三条线汇成同一个问题

把三部分并排放在一起，能看到同一条主线。任何 AI 芯片的微架构，最终都在回答三个问题，而这三个问题正是第一部分那三个轴的同一次提问：

- **复用发生在哪一级？**（寄存器 / scratchpad / cache——决定数据流）
- **顺序由谁来保证？**（硬件一致性协议 / 显式同步原语——“内存模型”真正的分歧所在）
- **命令以什么粒度下达？**（线程级 SIMT / 块级 DSL / 整块张量搬运——决定指令集与编译栈的形态）

GPU 把每个问题都分了一半给硬件：cache 帮你决定复用，一致性模型帮你定义顺序，warp 调度器帮你隐藏延迟，代价是“你只能影响它，不能命令它”。昇腾与寒武纪把更多答案收回给软件：容量自己分、流水自己排、同步自己插，代价是“错了没有任何东西兜底”，收益是时序确定、可静态规划。

所以换到一个新架构上时，真正该问的是三个具体问题：**它的几条流水线分别叫什么名字、它们共享哪一级存储、同步由谁在什么时候插入**——不必先问“它像不像 GPU”。这整套问题不需要先看文档：看它的存储层次图、看它的同步原语清单、反推它的 ridge point，顺序不能反过来。第一部分教的是方法，第二、三部分教的是：同一个方法换个坐标系之后，需要重新校准哪几个直觉。

---

# 附录 A　三方对照表

| 维度 | NVIDIA GPU（Ampere / Hopper） | 昇腾 DaVinci（以 910 为例） | 寒武纪 MLU（MLU2xx / 3xx） |
|---|---|---|---|
| 计算组织 | SIMT，32 线程的 warp + Tensor Core 子系统 | Cube + Vector + Scalar 三类独立单元 | 矩阵 / 卷积单元 + 向量单元 + 标量单元 |
| 指令粒度 | `mma.sync m16n8k16`（warp 级）/ `wgmma m64nNk16`（warpgroup 级） | 以一拍 `16×16×16` 的 Cube 阵列为基础，按块循环 | ISA 级矩阵 / 卷积指令，形状与片上缓冲对应（以手册为准） |
| 数据流 | 不显式指定，由分块与缓存共同决定；kernel 可自行实现 WS 变体 | 权重 / 激活在 L0A、L0B 中显式排布，可自行实现 WS / OS 变体 | NRAM（激活）/ WRAM（权重）分置，天然偏向权重驻留 |
| 片上存储 | 寄存器堆≈256 KB/SM，SMEM/L1 最大 228 KB，L2≈50 MB | L1（MB 级）、L0A/L0B（各≈64 KB）、L0C（≈256 KB）、UB（≈256 KB） | NRAM + WRAM（+ LDRAM），容量随型号 |
| 存储管理 | SMEM 手工分 + 寄存器由编译器分配 + cache 自动 | 全软件（所有缓冲显式分配） | 全软件，编译器做静态内存规划 |
| 搬运引擎 | `cp.async`、TMA（异步代理） | MTE1 / MTE2 / MTE3 三条通道 + Fixpipe | 以搬运指令为主（向片上空间做 LD / ST） |
| 同步原语 | mbarrier、`MEMBAR` / `FENCE`、`.release` / `.acquire` + 作用域 | 显式依赖插入 + 搬运完成事件 | 显式同步指令 + barrier（以手册为准） |
| 形式化内存模型 | 有（PTX 内存一致性模型，经形式化分析） | 未见公开的完整形式化模型 | 未见公开的完整形式化模型 |
| 编译栈 | CUDA C++ / Triton / CUTLASS → PTX → SASS | 图编译器 + 算子开发接口 / DSL → 机器码 | C 类 DSL（tile 显式映射）+ 算子库 |
| 可观测性 | 逐指令、逐停顿原因计数 | 算子级 / 流水线级计数 | 算子级为主 |
| 公开资料结构 | 白皮书 + 微基准论文 + ISA 手册（最完整） | 官方演讲 + HPCA 论文 + 白皮书 + 部分手册 | 学术论文为主 + datasheet + 手册 + 第三方实测 |
| 学习入口 | PTX ISA + microbenchmark 论文 | Hot Chips 31（2019）+ HPCA 2021 | Cambricon ISA（ISCA 2016）+ DianNao 系列论文 |

# 附录 B　术语速查表

| 术语           | 英文 / 缩写                                        | 一句话解释                                               |
| ------------ | ---------------------------------------------- | --------------------------------------------------- |
| 微架构          | microarchitecture                              | 硬件在指令集之下的实现方式：有哪些单元、怎么调度、怎么存                        |
| 算术强度         | arithmetic intensity                           | 每搬运 1 字节可完成的浮点操作数                                   |
| 屋顶线          | roofline                                       | 用峰值算力与峰值带宽两条界线限定性能上限的模型                             |
| 拐点算力比        | ridge point                                    | 峰值算力 / 峰值带宽，超过它的算子受带宽限制                             |
| 乘累加          | MAC                                            | 一次乘法加一次加法，通常计                                       |
| 乘累加          | MAC (multiply-accumulate)                      | 一次乘法加一次加法，通常计为 2 FLOP（浮点运算）                         |
| 稠密（矩阵乘）      | dense                                          | 不做稀疏剪枝的常规矩阵乘，与结构化稀疏（structured sparsity）相对          |
| 脉动阵列         | systolic array                                 | 数据逐拍在 PE（processing element，处理单元）阵列中流动、权重驻留的确定性流水阵列 |
| 处理单元         | PE (processing element)                        | 脉动阵列中承担一次 MAC 与一次短距离转发的最小单元                         |
| 数据流          | dataflow                                       | 规定"谁驻留、谁移动"的映射方式                                    |
| 权重驻留         | WS (weight stationary)                         | 权重固定在阵列中，激活流过阵列                                     |
| 输出驻留         | OS (output stationary)                         | 部分和（partial sum）原地累加，权重与激活流动                        |
| 行驻留          | RS (row stationary)                            | 以卷积的行/列为复用单位，兼顾权重复用与部分和复用                           |
| 通用矩阵乘        | GEMM (General Matrix Multiplication)           | C = A×B 的矩阵乘，AI 加速器的主要工作负载                          |
| 流式多处理器       | SM (Streaming Multiprocessor)                  | GPU 的独立执行单元，内含多个 sub-core 与寄存器堆                     |
| 单指令多线程       | SIMT (Single Instruction, Multiple Threads)    | 一条指令驱动多个线程（lane），共享取指与发射                            |
| 线程束          | warp                                           | SIMT 的调度与执行单位，NVIDIA 为 32 线程                        |
| 线程束调度器       | warp scheduler                                 | 每拍从驻留 warp 中挑选可发射者的硬件                               |
| 活跃掩码         | active mask                                    | 记录 warp 内哪些 lane 在当前指令上有效                           |
| 分支发散         | branch divergence                              | warp 内线程走不同分支，导致串行化（serialization）执行                |
| 占用率          | occupancy                                      | 驻留 warp 数与硬件上限之比                                    |
| 寄存器压力        | register pressure                              | 每线程寄存器需求限制了可同时驻留的 warp 数                            |
| 延迟隐藏         | latency hiding                                 | 用线程级并行掩盖访存与计算延迟                                     |
| 零开销上下文切换     | zero-overhead context switch                   | warp 切换不需保存/恢复现场，硬件直接换寄存器窗口                         |
| 内存级并行        | MLP (memory-level parallelism)                 | 同时存在多个未完成的访存请求                                      |
| 乱序执行         | OoO (out-of-order execution)                   | 由硬件动态重排指令顺序以隐藏延迟                                    |
| 寄存器重命名       | register renaming                              | 用物理寄存器消除假依赖                                         |
| 缓存一致性        | cache coherence                                | 保证多个观察者对同一地址看到一致的写入顺序（MESI 协议）                      |
| 地址转换后备缓冲器    | TLB (Translation Lookaside Buffer)             | 缓存虚拟地址到物理地址的映射                                      |
| Dennard 缩放失效 | end of Dennard scaling                         | 电压不再随尺寸等比下降，功耗密度成为硬约束                               |
| 张量核心         | Tensor Core (TC)                               | 每拍完成小矩阵乘加的专用单元                                      |
| 张量内存加速器      | TMA (Tensor Memory Accelerator)                | 单线程发起整块张量搬运的异步引擎                                    |
| 线程块簇         | cluster                                        | Hopper 中可跨 SM 协作的线程块组                               |
| 分布式共享内存      | distributed shared memory                      | 簇内 SM 之间直接读对方的 SMEM                                 |
| 异步代理         | async proxy                                    | 与通用代理（generic proxy）不共享一致性协议的搬运引擎                   |
| 代理栅栏         | fence.proxy.async                              | 让异步代理写入对通用代理可见的栅栏指令                                 |
| 高带宽内存        | HBM (High Bandwidth Memory)                    | 3D 堆叠的 DRAM，通道多、位宽宽                                 |
| 共享内存         | SMEM (shared memory)                           | 片上、软件显式管理的 SRAM                                     |
| 静态随机存取存储器    | SRAM (Static Random-Access Memory)             | 片上高速存储，能耗远低于 DRAM                                   |
| 动态随机存取存储器    | DRAM (Dynamic Random-Access Memory)            | 片外大容量存储，访问能耗高出约两个数量级                                |
| 存储体冲突        | bank conflict                                  | 多个 lane 访问同一 bank 的不同地址导致串行                         |
| 地址交错         | swizzle                                        | 用 XOR 重排地址以避免 bank conflict 的映射模式                   |
| 全局内存流量       | global memory traffic                          | kernel 与 HBM 之间搬运的总字节数                              |
| 通信下界         | communication lower bound                      | 在容量约束下不可避免的最小搬运量                                    |
| 弱内存序         | weak memory ordering                           | 硬件允许访存的可见性重排（visibility reordering）                 |
| 先行发生         | happens-before                                 | 形式化模型中定义操作间可见性顺序的偏序关系                               |
| 累积性          | cumulativity                                   | 同步关系的传递性质：A→B、B→C 则 A→C                             |
| 作用域          | scope                                          | 同步语义生效的范围（.cta / .cluster / .gpu / .sys）            |
| 试金石测试        | litmus test                                    | 用小规模并发程序探测硬件允许的重排                                   |
| 片上暂存         | scratchpad                                     | 软件显式管理的片上存储，没有硬件兜底                                  |
| 直接内存访问       | DMA (Direct Memory Access)                     | 不占用计算单元的搬运引擎                                        |
| 内存传输引擎       | MTE (Memory Transfer Engine)                   | DaVinci 的专用搬运通道（MTE1 / MTE2 / MTE3）                 |
| 统一缓冲区        | UB (Unified Buffer)                            | 昇腾向量单元使用的片上缓冲                                       |
| 静态内存规划       | static memory planning                         | 编译期确定每个缓冲的地址与生命周期                                   |
| 领域专用架构       | DSA (Domain-Specific Architecture)             | 为特定负载定制的架构                                          |
| 超长指令字        | VLIW (Very Long Instruction Word)              | 多条操作打包成一条长指令，由编译器静态排程                               |
| 多层中间表示       | MLIR (Multi-Level Intermediate Representation) | 多 dialect 的分层编译器基础设施                                |
| 分块           | tiling                                         | 把大矩阵切成能放进片上存储的块                                     |
| 条带挖掘         | strip-mining                                   | 把长循环拆成外层块循环与内层定长循环                                  |
| 结构化稀疏        | structured sparsity                            | 按固定模式（如 2:4）剪枝以获得硬件加速                               |
| 双发射          | dual-issue                                     | 一拍发射两条指令                                            |
| 指令配比         | instruction mix                                | 不同类型指令在程序中的占比                                       |
| 分片           | fragment                                       | 一条矩阵指令中每个线程持有的元素集合                                  |
| 布局代数         | layout algebra                                 | 用 Shape/Stride 的仿射函数（affine function）表达分块与交错        |
| 合并访存         | coalesced memory access                        | warp 内相邻线程访问连续地址，合并为一次事务                            |
| 性能剖析         | profiling                                      | 用硬件计数器定位瓶颈                                          |

---

## 附录 C　一页速记

三条问题、三家公司、一张对照：

1. **数据如何流动** → 看存储层次图与数据流（dataflow）：GPU 由 cache 与分块共同决定，昇腾在 L0A/L0B 里显式排布，MLU 在 NRAM/WRAM 里分置；
2. **什么顺序可被观察** → 看同步原语（synchronization primitive）清单：GPU 有指令级的作用域语义，昇腾与寒武纪把顺序交给显式依赖与搬运完成事件；
3. **命令以什么粒度下达** → 看指令集（ISA）：warp 级矩阵指令、块级 DSL、整块张量搬运，三种粒度分别对应三套编译栈（compilation stack）。

换到任何新架构，先把这三件事写成一页纸，再去读文档——顺序反过来，就只剩下背参数。

## 深入理解 AI 芯片，除了 微架构(microarchitecture)、内存模型与底层指令集，还有哪些

问得好。前面那三层其实都在回答同一个问题：**在单颗芯片内部，一个算子如何被正确地、高效地执行**。把视野往上、往下、往旁边各挪一步，还能补上六类同样关键的维度。

## 一、往下：物理与实现层

这三层是任何架构讨论的前提，也是"标称数字从哪来"的答案。

- **工艺与器件（process & device）**：节点（如 N5/N4/N3）、FinFET 到 GAA 的演进、阈值电压与漏电、SRAM 位元面积随节点的缩放停滞（SRAM scaling 已明显慢于逻辑缩放）。这直接解释了为什么大型 AI 芯片的片上 SRAM 容量上不去，从而逼出 HBM 与显式搬运路线。
- **封装与集成（packaging & integration）**：CoWoS/InFO、2.5D/3D 堆叠、chiplet 与 die-to-die 接口（UCIe、NV-HBI）。HBM 的位宽上限、单封装能塞几个堆叠、良率与成本的平衡，都是在封装层决定的。
- **供电与热（power delivery & thermal）**：PDN、IR drop、DVFS 与时钟门控、TDP 与实际功耗墙、液冷冷板（cold plate）与热点（hot spot）。Hopper 级芯片能跑到近 700 W，性能曲线的拐点常常由散热而不是晶体管决定。
- **时钟、复位与良率（clocking, reset, yield, binning）**：时钟域划分、冗余修复（repair/ECC on SRAM）、die 屏蔽与分档（binning），决定了市场上同一型号为什么有差异。

## 二、往上：系统与互连层

单芯片性能只解释集群性能的一部分。规模一大，通信就变成主要约束。

- **芯片间互连（interconnect）**：NVLink / NVSwitch、InfiniBand / RoCE / Ultra Ethernet、昇腾 HCCS、寒武纪的板间互连。要能回答：拓扑（fat-tree / torus / rail-optimized）、带宽与延迟、是否支持内存语义（memory semantics）与原子操作。
- **集合通信（collective communication）**：All-Reduce / All-Gather / Reduce-Scatter 的实现、ring / tree / NVLS 算法选择，以及与计算的重叠（overlap）。
- **通信 roofline（communication roofline）**：把第一部分那张 roofline 扩展成"计算—访存—通信"三维，判断算子受哪一种约束。
- **内存子系统作为整体**：不只是 HBM 带宽，还有容量、ECC、内存池化与 CXL、统一内存（unified memory）与页迁移代价。
- **I/O 与主机边界**：PCIe 代际、P2P 直连、DMA 引擎挂载位置、host↔device 拷贝的隐性开销。初学者最常见的问题就是只算 kernel 时间不算传输时间。

## 三、横向：数值与架构特性层

这一层决定"能算多准、能算多省"。

- **数值格式（numerical formats）**：FP32/TF32/BF16/FP16/FP8（E4M3 vs E5M2）、FP4、以及微缩放格式（MXFP4/MXFP6）、块浮点（block floating point）。要能说清每种格式的动态范围与尾数位如何影响收敛，而不只是看吞吐表。
- **量化与反量化（quantization / dequantization）**：per-tensor 与 per-block 缩放的差别、量化误差如何传播、硬件里的缩放因子单元（scale factor unit）放在哪一级流水。
- **稀疏性（sparsity）**：2:4 结构化稀疏、非结构化稀疏、动态稀疏、稀疏索引的压缩存储与解压开销，以及"稀疏率 vs 实际加速比"为什么常常打折。
- **算子覆盖度（operator coverage）与柔性**：卷积阵列 vs 通用矩阵单元，对 attention、动态形状（dynamic shapes）、控制流、MoE 路由的支持程度。一个只有高 GEMM 算力的芯片可能在这些负载上完全失效。
- **确定性（determinism）**：浮点累加顺序与归约顺序是否固定，这对可复现训练（reproducibility）是硬需求，而 SIMT 与脉动阵列在这一点上差别很大。

## 四、软硬件协同层：编译与运行时

前面那三层是硬件侧，但"实际性能"有一半在这里。

- **编译栈（compilation stack）**：图优化、算子融合（operator fusion）、layout 推导、静态内存规划、自动分块（auto-tiling/auto-scheduling）、指令调度。XLA / TVM / MLIR / Triton / CUTLASS 属于这一层。
- **运行时与驱动（runtime & driver）**：流（stream）/ 队列 / 事件模型、kernel launch 开销、任务图与依赖调度、多流并发。
- **编程模型（programming model）**：SIMT、块级 DSL、显式搬运式 API、图级编程，及其"表达力 vs 可优化性"的权衡。
- **算子库与生态（kernel library & ecosystem）**：cuDNN / CUTLASS / CANN 算子库的成熟度，往往比微架构差异更能决定实际可用性能。

## 五、工程与部署层

- **虚拟化与多租户（virtualization & multi-tenancy）**：MIG 式硬件切分、SR-IOV、时间片调度、显存隔离。多租户下的 QoS 与性能抖动是一等公民。
- **可靠性、可用性、可维护性（RAS）**：ECC、行/列冗余、坏点屏蔽、线上错误的静默与上报。训练大模型时，一个不能容忍错误的加速器集群几乎不可用。
- **功能安全（functional safety）**：车规 SoC 的 ISO 26262、锁步核对（lockstep）、端到端的确定性延迟。
- **可观测性与性能模型（observability & perforformance model）**：硬件计数器粒度、profiling 工具、能否自建解析模型（analytic model）预测性能。这一条在第二、三部分已反复出现。
- **成本与能效（TCO & energy efficiency）**：每瓦性能（performance per watt）、每模元性能、良率与封装成本、整机与机房级供电和散热。

## 六、把维度组织成一句话

如果第一部分的三层回答的是"**数据如何在片内流动、顺序如何被观察、命令如何下达**"，那么补上的维度回答的是另外三个问题：

- **数字从哪来、能撑多久**？→ 工艺、封装、供电、散热；
- **算出来的东西怎么送出去、规模怎么扩**？→ 互连、集合通信、主机边界；
- **算得有多准、多省、对什么负载有效、在真实系统里有多可靠**？→ 数值格式、稀疏、算子覆盖度、编译栈、虚拟化与 RAS。

一个成熟的判断顺序大致是：先读**存储层次图与互连拓扑**（确定物理边界），再读**指令集与同步原语清单**（确定可表达性），然后核对**数值格式与算子覆盖**（确定适用范围），最后用**集群通信模型与 TCO**（确定它值不值得大规模部署）。三条原有主线并不因此被替代，它们依然是最贴近硅片、也最容易被白皮书含糊过去的那一层。