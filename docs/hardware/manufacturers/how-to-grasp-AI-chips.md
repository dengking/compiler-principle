# 深入理解 AI 芯片：微架构(microarchitecture)、内存模型(memory model)、底层指令集(low-level instruction set)

这三件事并非并列的三个科目，而是同一垂直剖面(vertical cross-section)上的三层。要做到真正深入，需要在同一个问题上反复往下切：写一个 GEMM(General Matrix Multiplication, 通用矩阵乘) → 看它在 SM(Streaming Multiprocessor, 流式多处理器) 上如何调度 → 看它如何访问 HBM(High Bandwidth Memory, 高带宽内存) → 再看编译出来的 SASS(Shader Assembly, NVIDIA 真实指令集) 和 PTX(Parallel Thread Execution, NVIDIA 虚拟指令集) 是什么样。下面给出一条可执行的路径。

---

## 一、先建立坐标系：三个正交轴(orthogonal axes) + 一条贯穿线

任何 AI 芯片的微架构(microarchitecture)都可以拆成三个正交决策(orthogonal design decisions)，再叠加一条贯穿线：

| 轴 | 关键问题 | 代表选择 |
|---|---|---|
| 计算组织(compute organization) | 空间并行(spatial parallelism, 多 lane) 还是时间并行(temporal parallelism, 深度流水 deep pipelining) | GPU SIMT(Single Instruction, Multiple Threads) / TPU 脉动阵列(systolic array) / VLIW(Very Long Instruction Word) DSP(Digital Signal Processor) |
| 数据流(dataflow) | 谁驻留、谁移动 | 权重驻留(weight stationary, WS) / 输出驻留(output stationary, OS) / 行驻留(row stationary, RS) |
| 存储层次(memory hierarchy) | 复用(data reuse)发生在哪一级 | Register file(寄存器堆) / Scratchpad SRAM(软件管理的暂存器 SRAM) / 软件管理的片上缓存(on-chip buffer) / 硬件 cache(高速缓存) |
| **贯穿线(common thread)** | **算术强度(arithmetic intensity)与 roofline(roofline model, 屋顶线模型)** | 每搬 1 字节能换来多少 FLOP(floating-point operation, 浮点运算) |

贯穿线最重要，因为它是**唯一能约束微架构设计**的指标：

- 峰值算力(peak compute)由 MAC(multiply-accumulate, 乘累加) 阵列宽度 × 频率 × 位宽(bit width)决定
- 峰值带宽(peak bandwidth)由 HBM 通道数 × 位宽 × 速率决定
- 二者的比值就是这台机器的“拐点算力比”也就是 ridge point（拐点算力比）。H100 SXM5 大约 3.35 TB/s HBM3、约 989 TFLOPS BF16 稠密(dense)，ridge point 约 300 FLOP/Byte。任何一夜之间无法提高这台机器利用率的优化，几乎都是没有计算这个数值。

另一个约束是能量。经典数据（Horowitz，45 nm，0.9 V）给出：32 位整数加约 0.1 pJ；32 位 SRAM(Static Random-Access Memory, 静态随机存取存储器) 读约 5 pJ；32 位 DRAM(Dynamic Random-Access Memory, 动态随机存取存储器) 读则约 640 pJ，约 128 倍。这就是为什么所有 DSA(Domain-Specific Architecture, 领域专用架构) 都极力把复用(data reuse)做在寄存器(register)或 SRAM 里，以及为什么脉动阵列的数据流设计(dataflow design)比“算得快”更重要。

---

## 二、微架构层(microarchitecture level)：从 SIMT 到脉动阵列

### 2.1 基础概念需要先完整掌握（1~2 周）

超标量(superscalar)、乱序执行(out-of-order execution, OoO)、寄存器重命名(register renaming)、分支预测(branch prediction)、cache 一致性(cache coherence, MESI: Modified-Exclusive-Shared-Invalid)、TLB(Translation Lookaside Buffer, 地址转换后备缓冲器)、内存级并行(memory-level parallelism, MLP)、Dennard 缩放失效(end of Dennard scaling)。推荐 Hennessy & Patterson《Computer Architecture: A Quantitative Approach》第 6 版的附录与第 2 章，以及 Onur Mutlu 的体系结构课程录像。**关键**：深入理解延迟隐藏(latency hiding)这个概念——GPU 是**用线程级并行(thread-level parallelism) + 零开销切换(zero-overhead context switch) warp(线程束) 来隐藏延迟**，而不是靠 OoO 和粗大的 cache；所有微架构细节都是对这一条原理的展开。

### 2.2 GPU：读白皮书(whitepaper)只能算入门，读微基准论文(microbenchmarking paper)才算入门

理解顺序：

1. **SIMT 与 warp 划分(warp partitioning)**：32 个线程共用一条取指(instruction fetch)、一条发射(issue)；warp 内部有活跃掩码(active mask)，因此分支发散(branch divergence)会串行化(serialization)——这是指令集层面的事，并非编译器 bug。
2. **SM 内部组成**（以 Hopper/Ampere 为例）：4 个 sub-core(子核)，每个 sub-core 有一个 warp scheduler(线程束调度器)；每个 SM 有 4 个 warp scheduler 和 4 条执行管线(execution pipeline)，register file(寄存器堆) 约 256 KB，shared memory(SMEM, 共享内存) 最大 228 KB（H100）。
3. **占用率(occupancy)与寄存器压力(register pressure)的权衡**：寄存器越多，同时驻留(resident)的 warp 越少，越难隐藏延迟。这条约束决定了几乎所有 kernel(核函数) 的 register cap(寄存器上限)和 launch bound(启动边界)。
4. **Tensor Core(张量核心)的演化**是微架构学习的最佳案例，因为每一代都在“从线程手中把计算密度转移走”：
   - Volta：`mma.sync.m8n8k4`，CUDA core 与 TC(Tensor Core) 混合调度(hybrid scheduling)
   - Ampere：`mma.sync.m16n8k16`，引入稀疏(2:4 structured sparsity, 2:4 结构化稀疏)、异步拷贝(asynchronous copy) `cp.async`
   - Hopper：`wgmma.mma_async.m64nNk16`（warpgroup(线程束组) 级，4 warp = 128 线程共同发起，输出驻留寄存器(accumulator resident in registers)）、**TMA(Tensor Memory Accelerator, 张量内存加速器)**（单线程发起整块张量搬运）、**cluster(线程块簇) + distributed shared memory(分布式共享内存)**（跨 SM 直接读对方 SMEM）
   - 这些特性改变了微架构的“控制面”(control plane)：搬运与计算解耦(decoupling)，硬件里多了一个异步代理(async proxy)。
5. **微基准方法论(microbenchmarking methodology)**：Jia et al. 的 Volta 剖析(dissection)（arXiv:1804.06826）和后续 Hopper 剖析论文示范了做法——用精心构造的指令序列测出 L1 延迟、TLB、warp 调度策略、dual-issue(双发射)能力。你不必复现全部结论，但应能自己测出“这台卡 L2 延迟是多少、SMEM 带宽是多少”。

### 2.3 TPU：另一条路线，必须对照着学

脉动阵列(systolic array)：PE(processing element, 处理单元)阵列里权重驻留不动，激活值(activation)像流水一样逐拍向右、部分和(partial sum)逐拍向下传递，每个 PE 每拍只做一次 MAC 和一次短距离转发。TPU v1 是 256×256 的 MXU(Matrix Multiply Unit, 矩阵乘单元)（8 位，约 92 TOPS(Tera Operations Per Second, 每秒万亿次操作)，28 nm，约 28 MB 片上 SRAM(on-chip SRAM)），因为它没有 cache、也没有向量寄存器堆(vector register file)，全靠软件静态排布(static scheduling)。

这一路线值得学，是因为它把“数据流(dataflow)”这个词具体化了，也解释了为什么 TPU 的编译器(XLA compiler)要做那么多静态内存规划(static memory planning)与分块(tiling)。与 GPU 对照：GPU 靠硬件缓存 + warp 级乱序来隐藏延迟，TPU 靠软件 + 巨大片上 SRAM + 确定性流水(deterministic pipeline)来消除延迟。现代加速器（无论是 NPU(Neural Processing Unit) 还是研习用的 DSA）几乎都是这两者的组合。

---

## 三、内存模型：把“内存模型”拆成两件事

初学者最大的混乱来自把下面两件事混成一个词。请务必分开：

### A. 性能内存模型(performance memory model)（执行工程师天天用的）

即存储层次(memory hierarchy) + 数据复用(data reuse)。要能做出定量推导(quantitative derivation)：

- 层次参数：register → SMEM/L1（约 30 拍(cycle)）→ L2（约 200 拍）→ HBM（约 500+ 拍）；HBM3e 单堆叠(stack)约 1.2 TB/s，H100 六个堆叠约 3.35 TB/s。
- **tile 尺寸(tile size)怎么定**：对 C=A×B 的 `BM×BN` 输出块，累加在寄存器，SMEM 缓存 A/B 条带(strip)。SMEM 占用(footprint) = `(BM·BK + BN·BK)·bytes`；总共需要 `M·N·K/(BM·BN·BK) × ...`。计算一遍就能知道：在给定 228 KB SMEM 的条件下，`BK` 最大可取多少、SMEM 层面带宽是否是瓶颈(bottleneck)。
- **bank conflict(存储体冲突) 与 swizzle(地址交错映射)**：SMEM 32 bank × 4 byte，`ldmatrix` 需要连续 128 字节对齐(128-byte alignment)，因此需要 XOR swizzle pattern（CUTLASS 的 `Swizzle<3,3,3>` 之类）。这是纯手工推导，能算出来才算懂。
- **通信下界(communication lower bound)**：典型写法是使用“全局内存流量(global memory traffic) = MN+NK+MK（理想情况乘上 tiling factor(分块因子)）”，据此推导优化空间还有多少，比“试出来快了 30%”更有说服力。

### B. 形式化一致性模型(formal memory consistency model)（编译器/硬件验证工程师用的）

这才是术语上的“memory model”。GPU 是**弱内存序(weak memory ordering)**，要能回答“为什么我的 flag+data 模式在设备上是错的”：

- PTX 内存一致性模型(PTX memory consistency model)：操作带**语义(semantics)**（`.relaxed` / `.acquire` / `.release` / `.acq_rel`）和**作用域(scope)**（`.cta` / `.cluster` / `.gpu` / `.sys`），并定义 happens-before(先行发生关系)与累积性(cumulativity)。要能说清：为什么线程 A 写了 data 再 release 写 flag，线程 B acquire 读 flag 后一定能看到 data，而用 relaxed 就可能会出问题（因为硬件允许 store 的可见性重排(visibility reordering)）。
- **proxy(代理)** 概念：异步代理(asynchronous proxy)（`cp.async`、TMA）写的数据，对 generic proxy(通用代理) 需要 `fence.proxy.async.shared::cta` 才可见，因为异步代理并不参与同一套一致性协议(coherence protocol)。这是实际调试中最容易忽略的问题。
- 一致性协议本身：L1 与 SMEM 共享同一块物理 SRAM，所以“把 SMEM 调大”会挤掉 L1，自 Volta 起可以配置切分(configurable partitioning)。这是物理层面的耦合，不是软件可绕过的。
- 阅读材料：PTX ISA 中内存一致性章节、Lustig et al. 的正式分析(formal analysis)（ASPLOS 2019, “A Formal Analysis of the CUDA Programming Model”）、RISC-V RVWMO(RISC-V Weak Memory Ordering, 弱内存序模型) 规范——把 RISC-V 的 memory model 读懂后再回来看 PTX，会容易很多。

---

## 四、底层指令集：从 HLL 一路读到 SASS

要能看懂图并把这三层对应起来，才算真正理解：

```
CUDA C++ / Triton / TileLang / CUTLASS
        ↓  (nvcc / MLIR / ptxas)
PTX  (虚拟 ISA virtual ISA，稳定、可手写、有语义)
        ↓  (ptxas 后端调度 backend scheduling、寄存器分配 register allocation)
SASS (真实 ISA actual ISA，编码 encoding 难看但决定实际行为)
        ↓
硬件 scheduler / 执行单元(execution unit)
```

关键点：

1. **PTX 是“可编程的契约(contract)”，SASS 才是事实**。调试性能时两者都要看：`cuobjdump -sass` / `nvdisasm`。
2. **必须认识的核心指令族(instruction family)**（以 NVIDIA 为例）：`LDG/STG`、`LDS/STS`、`LDGSTS`(`cp.async`)、`UTMALDG`/TMA、`LDSM`（ldmatrix）、`mma.sync` / `wgmma.mma_async`、`SHFL.SYNC`、`BAR.SYNC`、`MEMBAR`/`FENCE`、`ELECT`（warp 内单线程发起）。理解每条指令对应哪条执行管线(execution pipeline)（INT32/FP32/HMMA/LSU/XU），就能解释为什么要追求双发射(dual-issue) 与指令 mix(instruction mix)。
3. **手写 PTX(hand-written PTX)** 是性价比最高的一步练习。哪怕只写一个 `shfl` 归约和一个 5 行的 `mma.sync.aligned.m16n8k16.row.col.f32.f16.f16.f32`，你会立刻明白 fragment(分片)的线程-元素映射(thread-element mapping)、为什么 A/B 是不同 layout(数据布局)、以及寄存器如何被重排(register rearrangement)——这些正是 CUTLASS 里所有“看不懂的魔术”。
4. **横向对照另一种 ISA**，会大幅提高理解层次：
   - **RISC-V Vector (RVV 1.0)**：length-agnostic(长度无关) 的向量模型 + `vsetvl`，理解向量长度与循环 strip-mining(条带挖掘)的解耦
   - **x86 AMX(Advanced Matrix Extensions) / AVX-512 VNNI(Vector Neural Network Instructions)**：2D tile register(二维瓦片寄存器) 与点积指令(dot-product instruction)，看 Intel 怎么把脉动阵列塞进通用 CPU
   - **Arm SME(Scalable Matrix Extension)/SVE(Scalable Vector Extension)**
   - **TPU 的 VLIW + MXU 指令**：两类指令分别驱动向量与矩阵单元，编译器采用全静态调度(static scheduling)
5. **编译栈(compiler stack)**：MLIR(Multi-Level Intermediate Representation, 多层中间表示)（多重 dialect(方言)的分层 IR）、Triton（块级语言(block-level language) + 自动 layout(auto layout)）、CUTLASS/CuTe（基于 layout algebra(布局代数)的张量代数）。**强烈建议**：读懂 CuTe 的 `Layout<Shape, Stride>` 代数——它是把“分块 + 交错 + swizzle”用类型系统表达的范本，一个 layout 就是一个 (coord → offset) 的仿射函数(affine function)，与内存模型那节完全对应。

---

## 五、动手实验清单（这是我建议的真正核心）

按顺序做，每一步都有可验证的产出：

1. **测机器**：写 microbenchmark 测本机峰值 FLOPS(Floating-Point Operations Per Second, 每秒浮点运算次数)（不同精度）、SMEM/L2/HBM 带宽、各级延迟。画出 roofline。**产出**：一张属于你手上这张卡的真实 roofline 图。
2. **手写 SGEMM(Single-precision GEMM, 单精度矩阵乘) 逐级优化**（global memory → SMEM tiling → register tiling → 双缓冲(double buffering) → Tensor Core）。每一级用 Nsight Compute 看 `sm__throughput`、`dram__throughput`、warp stall(线程束停顿) 原因分布（`stall_long_scoreboard` 占比说明在等内存）。**产出**：能自己解释每一级为什么提升、又遇到了什么限制。
3. **读编译器输出**：把 `-O3` 和手写 PTX 的 SASS 并排看，找“多出来的指令”。**产出**：知道为什么某个写法会破坏 128-bit 合并访存(coalesced memory access)。
4. **写一个内存模型反例**：用 relaxed 语义实现 producer/consumer(生产者/消费者)，证明它在弱序下会出错；再用 `release/acquire` 修好。**产出**：对 acquire/release 形成牢固记忆。
5. **写一个脉动阵列模拟器(systolic array simulator)**（Python 100 行足够）：实现 3×3 阵列、WS 数据流，输入一个卷积，数每个 PE 的 MAC 数和 SRAM 读次数。**产出**：亲手验证“计算量不变但访存量下降两个数量级”。
6. **读一篇开源 kernel(open-source kernel)**：FlashAttention 或 CUTLASS 的 `sm90_gemm`，逐个解释每条指令在微架构上对应什么。**产出**：能从源码预测性能瓶颈。

---

## 六、资料顺序（按“容易读进去”排序）

- 入门：Kirk & Hwu《Programming Massively Parallel Processors》；NVIDIA 各代 Architecture Whitepaper(架构白皮书)（Volta/Turing/Ampere/Hopper）
- 微架构真相：Jia et al., *Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking*；同系列 Hopper 剖析
- 脉动阵列：Jouppi et al. 的 TPU v1 论文（ISCA 2017，注意读它的 ROI(Return on Investment, 投资回报率) 论证与“为什么不用缓存”的讨论）；Parashar et al., *SCNN*（ISCA 2017，数据流对比 dataflow comparison）
- 内存模型：PTX ISA 内存一致性章；Lustig et al., ASPLOS 2019；RISC-V RVWMO
- 指令集与编译器：PTX ISA 全本（当字典）；CUTLASS 文档与 CuTe 教程；Triton 论文（PLDI 2023）
- 能量与物理约束：Horowitz, *Computing's Energy Problem*（ISSCC 2014）

---

## 七、三个常见误区

1. **只看白皮书不看微基准**。白皮书是市场材料，微基准论文才告诉你 warp scheduler 的真实策略和实际可达带宽。
2. **把“memory model”只当性能问题**。性能层面的 tiling 谁都会做，一致性(consistency)与作用域语义(scope semantics)才区分出真正懂硬件的工程师——而恰恰这一块几乎没人读。
3. **跳过指令集直接调框架**。用 Triton 或 CUTLASS 能跑出很好的性能，但无法回答“为什么这里要 swizzle”，于是遇到新架构、新形状就完全没思路。指令集是你唯一通用的信息来源。

一句话总结：**微架构决定“数据如何流动”，内存模型决定“什么顺序可被观察”，指令集决定“你如何向它下命令”。三者必须用同一个 GEMM 串起来学，而不是分三本书读。**

# 深入理解昇腾（Ascend / DaVinci）：微架构、内存模型、指令集

上一轮的方法论可以直接沿用；真正变的是**公开资料的结构**。昇腾不属于“cache + 硬件藏延迟”的 GPU 路线，而是“**软件管理的片上缓冲 + DMA 与计算解耦**”的路线，更像 TPU，但多了完整的向量流水。因此，你不能拿 GPU 的直觉（cache miss、occupancy）去套它；两边需要不同的解释框架。

---

## 一、微架构：DaVinci Core 的五个部件

公开的技术入口是华为在 Hot Chips 31（2019）的 *DaVinci: A Scalable Architecture for Efficient AI Processing*，再加上 910 的白皮书。一个 AI Core 由五部分组成：

1. **Cube Unit**：矩阵单元，一拍完成 `16×16×16`（FP16）矩阵乘累加，即 4096 MAC/拍。
2. **Vector Unit**：SIMD 引擎（公开论文描述为可达 256 字节宽量级，带谓词寄存器），负责逐元素、归约、激活等。
3. **Scalar Unit**：标量控制、地址生成和循环控制。
4. **Buffer（片上存储）**：L1（约 MB 级）、L0A/L0B（各约 64 KB）、L0C（约 256 KB，存放累加结果）和 UB（Unified Buffer，约 256 KB）。（以 910 为例，不同资料略有出入，以白皮书为准。）
5. **MTE（Memory Transfer Engine）**：专用 DMA，另加一条 **Fixpipe** 通路。MTE 按通路分为几类：GM↔L1、L1→L0A/L0B、UB/L0C→GM；Fixpipe 负责把 L0C 的输出搬出，并顺带完成量化、反量化与格式转换。

数据流长这样：

```
GM(HBM) ──MTE2──> L1 ──MTE1──> L0A/L0B ──Cube──> L0C ──Fixpipe──> UB ──Vector──> UB ──MTE3──> GM
```

**关键结论（决定了整个性能模型）**：Cube、Vector、MTE 是三条可以**并发**的流水线。因此，对昇腾而言，“算力峰值”从来不是可用算力；性能设计其实是**让三条流水同时不闲置**，即 Cube 在计算第 k 个块时，MTE2 预取第 k+1 个块，Vector 处理第 k-1 个块的输出。

---

## 二、用公开数字反推微架构（很值得做的一个自洽性检验）

Cube 一拍 4096 MAC = 8192 FLOP：

- Ascend 310：1 核，官方 8 TFLOPS FP16 / 16 TOPS INT8 → 8192 × 约 1 GHz ≈ 8 TFLOPS ✔
- Ascend 910：32 核，官方 256 TFLOPS FP16 / 512 TOPS INT8 → 32 × 8192 × 约 1 GHz ≈ 262 TFLOPS ✔

两个型号的公开数字互相对得上，说明 DaVinci 主频就在**约 1 GHz**附近（与 GPU 动辄 1.8 GHz 成鲜明对比：scratchpad 架构靠宽带宽度和面积堆吞吐，不靠频率）。INT8 恰好是 FP16 的 2 倍，也说明 Cube 的 INT8 路径是同类阵列的位宽加倍。

再算 ridge point（拐点）时，需要注意：如果按 910 公开规格约 256 TFLOPS FP16、HBM 约 1.2 TB/s 估算，**ridge point ≈ 210 FLOP/Byte**，比 H100 的约 300 更低，意味着昇腾**更依赖搬运效率**：搬不够快时，算力峰值会明显受限，因此 tiling 与预取做不好，性能就在 20% 以下。

---

## 三、内存模型 A：显式 scratchpad（性能视角）

这是理解昇腾的核心，但必须按“软件管理”的思路来读：

- **没有任何一级是硬件自动补的**。L1、L0A、L0B、L0C、UB 全部由程序显式搬运和复写；不存在“忘了搬就 cache miss”这回事——**漏搬就是错**，多搬就是纯损失（耗带宽、占 MTE 时间）。
- **容量直接固定 tile 尺寸**。L0A 约 64 KB 存 FP16 = 32768 元素 → 若 M 方向取 128，K 方向最多 256；L0C 约 256 KB 存 FP32 = 65536 元素 → 输出块最多 256×256。这就是全部“tuning 空间”的边界。
- **双缓冲是标配**：同一块缓冲做 ping-pong，让 MTE2 的下一块搬入与 Cube 的当前块计算重叠。性能极限由 `max(T_mte2, T_mte1, T_cube, T_fixpipe, T_vec)` 决定，你要会手算这五个时间。
- **搬运粒度与对齐**：DMA 以固定 burst 为单位，通常要求 32 字节对齐。非对齐或过小的搬运会把有效带宽砍掉一半以上，这是实践中最常见的性能损失。
- **UB 才是向量单元的“寄存器文件”**：向量指令读写 UB，因此 Vector 与 Cube 之间的数据要经 UB 中转（或经 Fixpipe 直通），这条中转账单也要算进时间模型里。

---

## 四、内存模型 B：顺序与可见性

昇腾**没有发布过像 PTX ISA 那样形式化的内存一致性模型**，但语义规则是可以推断并掌握的：

- **MTE 与计算是异步的**。一条搬移指令发出后立刻返回，必须靠显式的硬件事件同步（事件/标志位一类指令）建立“写在前、读在后”的序。也正因为如此，编译器/框架代码里会出现大量同步点——它们既是安全网，也是性能瓶颈的主要来源。
- **因为没有 cache 参与数据搬运**，问题就从“cache 一致性”变成了“**流水之间的先后与可见范围**”：GM↔L1/UB 的写何时对所有核可见、L0C 的累加结果何时能交给 Fixpipe、UB 里 Vector 写完何时能被 MTE3 拿走。这类问题在 CUDA 里对应 `fence` 与 proxy 语义，在昇腾里就对应同步指令的三种粒度（单通路内、核内、核间；具体粒度随代次不同）。
- **跨核通信必须经 GM**：910 没有 Hopper 那种 cluster + 分布式共享内存，多核协作的通信路径长、代价高。这直接决定了数据并行切分时，怎么切才能让每个核自己解决复用。
- **工程上的推论**：想验证一个同步直觉，就写个最小实验（两个搬运 + 一个消费，去掉同步看是否读旧值），这是把“模型”变成“知识”的唯一办法。

---

## 五、指令集：四类指令，以及“公开程度”的现实

对昇腾要接受一个事实：**它不像 NVIDIA 那样有 PTX ISA 手册 + `nvdisasm` 可读的 SASS**。可得的信息方法有：

1. **架构级指令类别**（公开论文与官方文档能确认）：标量指令、向量指令（带谓词）、Cube/矩阵指令（一条指令对应一整个 `16×16×16` 矩阵乘）、MTE 搬移指令、同步指令。要注意**指令粒度完全不同**：CUDA 的一条 `mma.sync.m16n8k16` 是 warp 级协同、32 线程各拿一部分 fragment；昇腾一条矩阵指令是整块 16×16×16 由单核流水发射。
2. **早期公开 DSL 暴露的原语名**：CANN 早期那套用 Python 写的算子开发接口（TIK）把搬运、矩阵乘、向量运算、事件同步都直接暴露成原语，这套文档是**反向观察 ISA 语义的一个窗口**——从每个原语的名字与参数（内存层级、块形状、对齐约束）几乎能直接列出指令表。后来的 C++ 算子开发接口把这一层包得更抽象，要理解硬件语义，看早期那一层反而更清楚。
3. **编译栈与 IR**：CANN 的编译器基于 LLVM 生态（BiSheng 系列），框架侧是 MindSpore；学界与社区还有基于 Triton / MLIR 的昇腾后端尝试。想研究“layout 如何被静态规划”，读这些比读手册更直接。
4. **微基准 + 计时**：没有权威手册时，你唯一的第一手信息源就是自己测量。测 L1/UB 带宽、HBM 有效带宽、Cube 实际可达比例、同步开销——有了这些数字，你的“架构模型”就不再是白皮书复述。

---

## 六、三方对照表（记住这张表，几乎所有问题都能定位）

| | GPU（H100 类） | TPU | 昇腾 910 类 |
|---|---|---|---|
| 计算组织 | SIMT warp + Tensor Core | 脉动阵列（WS） | Cube 16³ + 向量 SIMD + 标量 |
| 片上存储管理 | 硬件 cache + 可选 SMEM | 纯软件 scratchpad | 纯软件 scratchpad（L0A/L0B/L0C/UB/L1） |
| 搬运控制 | 线程访存 / `cp.async` / TMA | 显式 DMA | 显式 MTE + Fixpipe |
| 藏延迟方式 | 多为 warp、少量 OoO | 没有隐藏，靠静态调度流水 | 靠搬运与计算重叠（显式双缓冲） |
| 频率 | 高（约 1.8 GHz） | 中低 | 约 1 GHz |
| 编址/编程抽象 | 线程 + 指针 | 图 + 流水 | 核 + 缓冲层级 + 算子的显式流水 |

---

## 七、动手清单（把上一轮的六步搬到昇腾）

1. 先使用官方 profiler（CANN 的 msprof 一类工具）采集实际算子的数据，绘制 roofline，并确认 ridge point ≈ 210 FLOP/Byte 这一步是否成立。
2. 手写 microbenchmark：测 HBM 有效带宽、L1/UB 带宽、单核 Cube 可达峰值，以及同步指令的延迟。这四个数就构成你对这台机器的“物理常数”。
3. 建立时间模型：对一个 GEMM，算出在 L0A/L0B/L0C 容量限制下最优的 M/N/K block，以及 `T_cube` 和 `T_mte` 谁更长。**这步不用写代码，算出来就已经超过大多数人。**
4. 复用上一轮的脉动阵列模拟器，把 Cube 的结构参数化成 `16×16×16`、L0C 累加、Fixpipe 输出，验证“搬移次数降两个数量级”。
5. 找一个官方开源算子实现对着读：重点看“搬移在哪、同步在哪、双缓冲怎么排”，而不是语义。
6. 对照一篇 Hopper / CUTLASS 的实现读同一个算法，写成笔记：**同一算法在两个存储哲学下的代码形状差异**。这是最快建立“架构直觉”的办法。

---

## 八、资料与入口

- Hot Chips 31 (2019), *DaVinci: A Scalable Architecture for Efficient AI Processing* —— 目前最好的公开微架构来源。
- 华为昇腾 910/310 官方规格与白皮书；随后代次的更新（910B，以及外界多有报道的后续型号；具体数字以官方为准）。
- CANN / MindSpore 官方开发者文档（含架构说明、工具链、性能调优章节）；昇腾社区 hiascend.com。
- 学术界对 910 与 A100/V100 的实测对比论文（2021 年起陆续出现，多集中在算子利用率、带宽利用率、量化与稀疏支持）。
- 上一轮那批通用材料（Horowitz 的能量数据、PTX 内存模型、RVVWMO）仍然要读——**你有对照对象，才知道昇腾的每个取舍在替代什么**。

---

## 九、昇腾特有的三个误区

1. **拿 GPU 语言描述昇腾问题**。看到慢就喊“cache 没命中”——昇腾根本没有数据 cache，慢的原因只能是：tile 太大溢出、搬运未对齐、双缓冲没排上、同步太密。
2. **把 256 TFLOPS 当可用算力**。scratchpad 架构的可用算力等于 `min(峰值, 带宽×算术强度)`，而算术强度完全由你的 tiling 决定。昇腾上这个折扣通常比 GPU 更狠，因为 ridge point 更低而 MTE 是独木桥。
3. **只盯着 Cube，忽略 Vector 与 Fixpipe**。真实模型里量化、激活、规约、格式转换都在 Vector/Fixpipe 上，一个跑得好的 GEMM 可以因为后处理把整体拖掉三成。性能模型必须写全五条流水线的时间，而不是只算一条。

一句话收口：**昇腾把“数据怎么流”这件事从硬件交给了你**——微架构给你五块缓冲和三台搬运机器，内存模型告诉你谁先谁后全靠你显式声明，指令集则只有四类（标量/向量/矩阵/搬运）加同步。三者拼起来是一张“你必须自己当调度器”的地图，和 GPU 那张“硬件帮你调度”的地图，正好互为镜像。

# 深入理解寒武纪 AI 芯片：微架构、内存模型与指令集

这三层其实是同一套设计的三种呈现方式：微架构决定“有哪些计算单元和片上存储”，内存模型决定“数据如何在这些存储间流动、谁负责搬运”，指令集则把前两者的行为暴露成可编写的程序。理解顺序建议是 **微架构 → 内存模型 → ISA**，但学习手段始终是四条途径：学术论文、官方编程指南、**自己编译出的汇编**、以及性能计数器实测。

---

## 1. 微架构：从论文源头到商用芯片

**先读论文，这是寒武纪唯一相对完整的公开入口。** 陈云霁、陈天石团队的 DianNao 系列直接就是寒武纪架构的雏形：

- *DianNao* (ASPLOS'14)：NFU（Neural Functional Unit）加 Neuron/Synapse 两级片上 buffer，定点的分块计算流程。
- *DaDianNao* (MICRO'14)：多芯片放大，eDRAM 靠近计算，权重驻留的思路。
- *ShiDianNao* (ISCA'15)：靠近传感器的视觉处理。
- *PuDianNao* (ASPLOS'15)：支持多种机器学习算法的通用化。
- *Cambricon: An Instruction Set Architecture for Neural Networks* (ISCA'16)：**必读**，描述了 Cambricon-ISA 的指令分类与硬件的对应关系。
- *Cambricon-X* (MICRO'16)：稀疏、索引驱动的计算。
- *Cambricon-Q* (ISCA'21)：混合量化与训练。近年还有面向稀疏训练和大模型推理的后续版本。

**商用芯片（思元系列）**：MLU100（MLUv01）→ MLU270（MLUv02）→ MLU370（MLUv03，chiplet 双 die）→ MLU590，边缘侧有 MLU220。每一代都会扩大片上 SRAM、提高矩阵单元的位宽、增加 MTE 的通道数；具体核数、Cluster 数、SRAM 容量随版本变化，**要以你所用版本的《BANG C 编程指南》或架构白皮书为准，不要照抄网上二手参数。**

**真正要掌握的抽象结构**大致如下（各家 AI 芯片同构，只是比例不同）：

- **Cluster / Core 两级并行**：芯片由若干 Cluster 组成，每个 Cluster 包含若干 MLU Core；kernel 以 block/cluster 粒度调度，同一 Core 内的单元共享片上存储。
- **Core 内的功能单元**：标量单元（控制流、地址计算）、向量单元（定宽 SIMD，8/16 位 lane）、矩阵/卷积单元（吞吐主力，乘加在片上累加）、MTE（内存搬运引擎，独立于计算单元异步运行）。部分代际还有超越函数/规约单元。
- **本质是“显式解耦的访存-计算”**：没有 GPU 那种深缓存层级和硬件乱序，也没有大容量寄存器堆隐藏延迟；它要求程序员用 DMA 指令和双缓冲，把数据搬运与计算显式编排进流水。理解这一点，才算理解寒武纪。

---

## 2. 内存模型：这是最容易被忽视、也最决定性能的一层

典型层级（名称随版本略有差异）：

```
GDRAM (HBM/GDDR)  ──MTE/DMA──▶  片上 SRAM（每 Core 独占，Cluster 级共享取决于版本）
                                    ──load/store──▶ 寄存器（标量 GPR / 向量寄存器）
```

**要深入的问题清单：**

1. **可见性与作用域**：BANG 用内存域限定符划分 GDRAM 与片上 SRAM（类似 `__shared__`、`__local__` 的写法，具体关键字以编程指南为准），kernel 参数、常量、静态变量分别落在哪一层。
2. **搬运是一等公民**：数据进出片上 SRAM 全靠显式 MTI/DMA intrinsic。这里涉及对齐要求、最小搬运粒度、能否跨步搬运（stride/gather）、以及异步搬运和同步操作（barrier、event、wait）的语义。
3. **片上容量与 tiling**：SRAM 只有几十到几百 KB 量级，卷积/GEMM 必须沿 M、N、K 分块；权重驻留、复用顺序、ping-pong 双缓冲是否够用，直接决定实际达到的算力和带宽利用率。
4. **bank 冲突与访存模式**：向量 load/store 的连续性与步长对吞吐的影响，通常要自己做 microbenchmark 才能摸清。
5. **一致性**：多核写同一块 GDRAM 的行为、是否需要显式同步、原子操作的支持范围。

**学习手段**：写一个纯 copy kernel 测试真实带宽、写一个只做乘加、不访存的循环测试计算单元峰值，做出自己的 roofline 图。这一步比看十篇博客都管用；寒武纪各代芯片公开的“理论峰值”与实际可达值之间差距很大，必须靠实测来校准。

---

## 3. 指令集：用汇编对照理解比硬背手册有效

**知识源**：

- ISCA'16 那篇论文给出的是指令分类框架（控制、数据搬运、卷积/矩阵计算、逻辑、比较、标量运算等），是理解“为什么这样设计”的钥匙。
- 商用 BANG ISA 在其上做了大量扩展：`__bang_*` 系列向量/矩阵 intrinsic、MTE 搬运、同步、原子。**BANG C 的 intrinsic 与汇编指令基本是一一对应或一对多的关系**，可以把它当作 ISA 的可读映射表。

**工具链路径**（不同 Neuware 版本命名可能有出入，请以本机 `--help` 为准）：

```
BANG C kernel → cncc（LLVM 后端，可输出 .s 汇编）→ cnas 汇编器 → 二进制/fatbin
运行时：CNRT（driver/runtime API，对应 CUDA Runtime）→ CNNL（算子库，对应 cuDNN）
性能工具：cnPerf；调试：cnGDB
```

**推荐读法**：不要先读手册。先写一个最简单的 vector add，用 `cncc -S` 或编译器选项拿到 `.s`，逐条对照 intrinsic，弄清四件事：

1. 一条向量指令的 lane 数与元素位宽；
2. 矩阵指令一次吃多少数据、在哪个寄存器文件累加；
3. MTE 指令的异步语义如何用同步指令收尾；
4. 编译器插入了哪些 padding、对齐、mask。

然后逐步提升复杂度：vector add → softmax/reduce（考规约与同步）→ GEMM（考 tiling、双缓冲、流水）→ int8 量化卷积（考量化的 scale 与累加位宽处理）→ 与 CNNL 里的对应算子对比性能。每一步都把汇编和 cnPerf 报告放在一起看，一遍下来 ISA 和内存模型基本就会实际用起来。

---

## 4. 一条 6~8 周的实操路线

| 阶段 | 内容 | 产出 |
|---|---|---|
| 1 周 | 通读 DianNao 系列、ISCA'16 ISA 论文；查架构白皮书和 BANG 编程指南的架构章节 | 一页纸自绘微架构框图 |
| 1 周 | 申请开发者社区账号和云上 MLU 实例；用 Docker 配好 Neuware；跑通官方样例 | 本地可用的编译、运行、profiling 环境 |
| 1–2 周 | vector add 到 reduce；读 `.s`；用 cnPerf 看单元利用率 | 能独立读汇编、判断代码中的瓶颈 |
| 2 周 | GEMM 手写（分块、双缓冲、异步 MTE）与 CNNL 对比 | 提速比例与 roofline 图 |
| 1–2 周 | 把 int8 卷积和量化处理跑通；做带宽、算力、SRAM 容量三个 microbenchmark | 该代芯片的实测规格表 |
| 持续 | 对比 GPU SIMT 与昇腾达芬奇（标量/向量/矩阵 + 显式搬运）的取舍差异 | 判断“为什么寒武纪选这条路” |

---

## 5. 几个需要留意的点

- **公开资料有限**：BANG ISA 手册、硬件微架构细节大量在 NDA 范围内，网上参数错误率很高。凡是核数、SRAM 容量、lane 宽度这类数字，要么来自你手上的官方文档，要么来自你自己实测，不要引用二手来源。
- **“理论峰值”与“可达性能”差别很大**：寒武纪芯片的性能高度依赖显式 tiling 与流水编排，不会自动发挥。常态是：同样一份算子，写得好和写得差能差出好几倍。因此 microbenchmark 比文档更可信。
- **不要用 GPU 的思维惯性**：没有硬件 cache 帮你兜底，没有 warp 级延迟隐藏，一切靠静态调度加 DMA 预取。理解了“访存是显式编程行为”这一点，前面所有结构就都能说通。

如果你能告诉我具体是哪一代芯片（MLU270 / MLU370 / MLU590）以及手头能拿到哪些工具和文档，我可以把上面的路线细化成一份针对该代芯片的阅读清单和执行清单。