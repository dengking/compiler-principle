[PLUTO - An automatic parallelizer and locality optimizer for multicores](https://www.ece.lsu.edu/jxr/pluto/index.html)

[polyhedral](http://polyhedral.info/)

wikipedia [Polytope model](https://en.wikipedia.org/wiki/Polytope_model)




# 学习深度学习编译器中的多面体模型：资源整合与学习路径

## 0. 先明确：多面体模型在 AI 编译器中的用途

把 n 层仿射循环嵌套的迭代空间看成 ℤⁿ 里的整数多面体，每次迭代是一个整数点；依赖是字典式多面体，循环变换是仿射调度函数，合法性由整数规划判定。深度学习算子（Conv、MatMul、GEMM 类）恰好是规则的仿射嵌套，因此多面体模型在这类算子上特别有效。

两个前提需要先说明，以免后面的学习方向走偏：

- **形状编译期已知**是最理想的情况：边界全是常量，SCoP（Static Control Part）完整确定，依赖分析和代价估算都能在编译期算到底，不需要运行时版本选择去猜参数。
- **它和“全展开”是两条互斥的路**：展开把迭代域逐点消解成指令流，循环没了，多面体也就没有可分析的对象；多面体保留域的几何结构，在循环层做 interchange、skewing、tiling、fusion、并行化，只在最内层配受控展开和向量化。
- **静态控制部分是边界**：非仿射下标（`a[i*j]`、gather/scatter 间接寻址）、数据决定的 if/while、指针别名不确定、函数调用、递归，都不在 SCoP 范围内。动态 shape 和动态控制流是 AI 编译器里最常遇到的限制。

记住这条边界，后面所有工具和论文的选择都会变得清晰。

---

## 1. 入门与数学基础：建立直觉

**三份总纲，按这个顺序读：**

- **《A Practical Introduction to the Polyhedral Model》**（常见署名 Tomofumi Yuki，出自 INRIA 这一系的讲义传统，常与 Albert Cohen 组的工作一起被引用）。这是最友好的第一份材料，迭代域、调度、访问关系三个概念讲得清楚，配合几何图示理解最快。
- **Verdoolaege《Presburger Formulas and Polyhedral Compilation》**。作者就是 isl 的作者，从 Presburger 公式、多面体运算、依赖、调度、代码生成一路讲到 isl，是唯一一份“能照着算”的完整教程。如果只读一份，读这份。
- **Cohen 在 MPRI、École Polytechnique 的编译课程讲义**。重点是 SCoP 的判定边界：哪些写法能进多面体、哪些一出界就整块退回通用路径。这决定了你以后判断“这个算子能不能进多面体”的直觉。

**视频与会议教程：** 在 YouTube、B 站搜索 “Polyhedral Compilation Tutorial”，重点看 PLDI、CGO、ACACES 暑期学校的 Tutorial 录像，配几何可视化的那几讲效果最好；**IMPACT workshop**（与 CGO 合办）的 slides 和论文集是关注前沿进展最快的地方。

**数学与历史源头：**

- Presburger 算术、Ehrhart 理论、Barvinok 计数（固定维数下多项式时间数整数点）。这是代价模型和依赖分析的基础，需要补几何时配《Polyhedral and Algebraic Methods in Computational Geometry》(Joswig & Theobald)。
- Karp–Miller–Winograd (1967) 均匀递归方程、Lamport (1974) DO 循环并行执行：依赖与合法重排的源头。
- Irigoin–Triolet (1988) supernode partitioning：tiling 的起点，后来所有多面体 tile 都来自这里。

---

## 2. 核心论文主线：五篇足够

按这个顺序读，每篇对应一个必须解决的问题：

1. **Feautrier 1991《Dataflow analysis of array and scalar references》+ 1992《Some efficient solutions to the affine scheduling problem》Part I/II**：数组依赖的精确分析、parametric integer programming、一维与多维仿射调度。整个领域的基础都在这。
2. **Bastoul 2004《Code Generation in the Polyhedral Model Is Easy If You Use Polytopes》**（及他的博士论文）：证明多面体代码生成可以组织成可实现的算法，而不是停留在纸面上的变换。
3. **Bondhugula 等 2008 PLDI《A Practical Automatic Polyhedral Parallelizer and Locality Optimizer》（PLUTO）**：permutable/coincident band、依赖距离最小化加局部性的目标函数，第一套能自动跑出好代码的实现。现代框架的自动调度算法基本都受它启发。
4. **Vasilache 等 2006《Polyhedral Code Generation in the Real World》**：参数化边界、余数循环、peeling、代码膨胀。这是从论文到编译器之间真正的工程难点。
5. **Grosser 的博士论文《Building Polyhedral Compiler Libraries for High-Performance Code Generation》**：isl + Polly 的完整工程视角，回答“怎么把它真正融入一个现代编译器”。做 AI 编译器的人最该读这本。

补充阅读：**Pouchet 的博士论文 /《Iterative optimization in the polyhedral model》I–II**（迭代式搜索调度空间，而不是一次算完，这是自动调度的另一条主干）；**PPCG**（Verdoolaege 等，TACO 2013，多面体 GPU 代码生成的完整实现，重点看参数化 tile 与余数循环）；**Griebl 的博士论文**（参数化代码生成，做后端时再读）；**Darte、Robert、Vivien《Scheduling and Automatic Parallelization》**（调度理论的系统化版本）；以及 **Allen & Kennedy《Optimizing Compilers for Modern Architectures》** 的依赖分析与循环变换章节——等你产生“为什么多面体的依赖分析更精确”这个疑问时再回头查。

---

## 3. 工业级核心库与动手实操

工程实现高度集中在少数底层库上，直接读文档加动手是最快的进阶方式。

- **isl (Integer Set Library)**：事实标准底层库。精读 Verdoolaege 的官方手册《Integer Set Library: Manual》，以及《An Integer Set Library for the Polyhedral Model》(ICMS 2010)。然后**立刻动手**：装 islpy（isl 的 Python 绑定），在 Jupyter Notebook 里用几行代码练习集合的交并补、投影、依赖提取、调度树（Schedule Tree）构造和代码生成。这是整个学习过程中投入产出比最高的一步。
- **barvinok**：整数点计数，代价模型的数值来源。数学证明可以先跳过，先学会把它当工具用。
- **Pluto / PoCC**：源码到源码的自动 tiling 与并行化，用来对照手推调度。
- **PPCG**：GPU 代码生成，看它怎么把参数化 tile 映射到 block/thread。
- **LLVM Polly**：LLVM 官方的多面体优化器。文档结构清晰，用它把 SCoP、依赖、调度、生成代码全部 dump 出来，就能看清多面体模型如何从传统编译器 IR 中提取循环信息并重新生成代码。
- **PolyBench/C 与 PolyBench/GPU**：所有论文的公共基准，先复现再谈别的。
- **polyhedral.info**：社区维护的资料站，工具、基准、论文、教程都在上面，查“这个工具还活着吗”最快。

---

## 4. 深度学习编译器中的工程实现

- **Tensor Comprehensions (TC)**：Meta（原 Facebook）开源，首次把多面体模型（基于 isl）与深度学习算子自动生成、自动调优深度结合。论文《Tensor Comprehensions: Framework-Agnostic High-Performance Machine Learning Abstractions》必读，是“从高层张量表达式下降到多面体调度”的代表。
- **Tiramisu**：MIT 的基于多面体的编译器框架（CGO 2019，另有稠密与稀疏两个版本）。算法与调度分离、tiling、并行、稀疏表示都在一套框架里，可以通过调度原语（Scheduling Commands）手动或自动控制多面体变换，生成高性能 CPU/GPU 代码。想学“多面体怎么用在深度学习上”，从这开始。
- **MLIR Affine Dialect**：当下 AI 编译器最主流的基础设施。学习 `affine.for`、`affine.apply`、`affine.map` 这套方言，配合官方 Toy 教程，能掌握现代 AI 编译器如何在多层 IR 架构中对多面体结构做降级（Lowering）与优化。这也是工业界把多面体思想工程化的落脚点。
- **AKG (Auto Kernel Generator)**：华为 MindSpore 生态下的算子自动生成编译器，调度核心是经过大幅改造和增强的 isl 与多面体调度器，针对昇腾 NPU 和 GPU 做了大量定制。代码开源、有中文社区资料，是少数能对照源码看“工业级多面体落地”的项目。
- **Halide 及其自动调度器**：算法与调度分离的思想源头（PLDI 2013），以及 Mullapudi 等 SIGGRAPH 2016 的自动调度器——用多面体式代价模型搜调度，是“不做合法性证明、改为搜索”的代表。
- **TVM / Ansor**：作为**对照路线**读。TVM 走的是调度原语加采样搜索，不靠整数规划证明合法性。读它是为了看清“证明合法”与“搜索空间”各自的取舍，不要指望从 TVM 学多面体。
- **R-Stream**（Reservoir Labs）：把多面体编译用于 ML/HPC 的商业实现，可以作为工业界视角的补充。

---

## 5. 建议学习路径

**第一阶段：读与手推**
读《A Practical Introduction to the Polyhedral Model》，手推一遍 2D 矩阵乘法的迭代空间、依赖向量与循环分块（tiling）变换。再用 islpy 写出来，验证手推的调度合法性。

**第二阶段：库级实操**
用 islpy 在 Jupyter 里系统练一遍：集合交并补、投影、依赖提取、调度树构造、代码生成；同一个循环交给 Pluto，比较它选的调度；再在 Polly 里 dump SCoP，观察参数化边界和余数循环的生成。

**第三阶段：工业级实现**
研究 MLIR Affine Dialect 的官方 Toy 教程，或阅读 AKG、Tensor Comprehensions 的调度源码，理解多面体模型如何映射到 GPU Shared Memory、Tensor Core 这类硬件特性上。

**第四阶段：读论文主干**
按第 2 节的顺序把五篇核心论文读完；如果偏自动调度算法，用 Pouchet 的论文收尾；如果偏工程实现，用 Grosser 的论文收尾。

---

## 6. 可以跳过和不必先读的内容

- **不要先读 Barvinok 的计数算法证明**：那是代价模型的事，不是入门内容，先会当工具用。
- **Griebl 的参数化代码生成**：做编译器后端时再读。
- **各种 code generation 变体论文**：读 Bastoul 那篇就够。
- **DL 编译器综述里的多面体小节**：信息量低，不如直接读 Tiramisu。
- **传统依赖测试文献**：等需要解释“为什么多面体更精确”时再查，提前读只会干扰重点。

真正的难点从来不在“多面体能不能分析”，而在 **SCoP 的边界判定** 和 **代码生成后的余数处理**——时间应集中在这两处。

---

## 7. 按背景选择路径

- **熟悉 LLVM**：直接从 Polly 入手，用它的 SCoP dump 反向理解理论；理论部分只补 Feautrier 的调度和 Bastoul 的代码生成。
- **熟悉 MLIR**：从 Affine Dialect 与 Toy 教程入手，再回补 isl 的集合、映射语义，最后看 AKG 的调度源码。
- **熟悉 TVM**：重点读 Tiramisu 和 TC，把“搜索”和“证明”两种调度范式对照清楚；用 islpy 补数学。
- **偏学术研究**：Verdoolaege 教程 + Feautrier 两篇 + Pouchet 的迭代优化 + IMPACT 近三年的论文，比读十篇综述更有效。
- **偏工程落地**：Grosser 论文 + PPCG + Tiramisu + AKG 源码 + PolyBench 复现实验，数学部分只补调度合法性判定和整数点计数。