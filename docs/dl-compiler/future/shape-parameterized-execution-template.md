现代深度学习编译器从 **“静态算子拼接”** 向 **“动态图原生执行”** 演进的关键痛点：将**控制流**、**调度逻辑**和 **Kernel 启动（Launch）** 打包成 **形状参数化的执行模板（Shape-Parameterized Execution Template）**，从而彻底消除 Host 端反复分发（Dispatch）与重编译的开销。

要实现这一目标，编译器与运行时（Runtime）的边界需要重新划分，核心架构通常包含以下四个关键设计：

---

### 1. 符号化形状推导与常量折叠（Symbolic Shape & Guard）
编译器不能将张量维度（如 `Batch`、`SeqLen`）硬编码为字面量，而应将其提升为**符号变量（Symbolic Dimensions，如 $s_0, s_1$）**。

* **符号表达式计算图**：在编译期，所有依赖 Shape 的计算（如 `Stride`、`Grid/Block` 大小、共享内存分配量、Buffer 偏移量）都以符号代数表达式（如 `ceil(s0 * s1 / 256)`）的形式保留在 IR 中。
* **极简 Guard 生成**：编译器分析所有分支条件（如 `s0 % 16 == 0` 决定是否走向量化路径），仅生成最少的运行时断言（Guard）。只要输入的动态维度满足 Guard，同一份模板就能直接复用。

### 2. 模板的产物形态（Execution Template 的三种主流实现）
编译器产出的“模板”在工程上通常落地为以下三种形态之一，按性能与灵活性递增：

| 产物形态 | 核心机制 | 优点 | 缺点 / 适用场景 |
| :--- | :--- | :--- | :--- |
| **字节码 / 轻量级 VM** | 产出自定义的紧凑指令流（包含 `ALLOC`、`CALC_GRID`、`LAUNCH_KERNEL` 等指令）。 | 跨平台性极强，易调试，支持复杂控制流。 | 运行时仍有极微小的解释器开销（通常在微秒级）。 |
| **AOT 宿主侧胶水代码 (C++/LLVM JIT)** | 直接将整个子图调度逻辑编译成单个 Host 端原生函数 `void run_template(void** args, int64_t* sym_dims)`。 | **零 Dispatch 开销**，C++ 编译器可内联所有偏移与 Grid 计算，直接调用底层驱动 API（如 `cuLaunchKernel`）。 | 编译耗时略高，二进制体积随模板数量增加。 |
| **设备端持久化调度 / CUDA Graph Update** | 结合 `cudaGraphExecKernelNodeSetParams` 或 GPU 端 Persistent Kernel / Work-stealing 队列。 | 彻底消除 CPU-GPU 同步与多次 Launch 延迟，适合极小算子密集图。 | 对动态内存分配和变长循环支持较弱（需配合静态内存池）。 |

### 3. 运行时实例化（Runtime Instantiation）的关键环节
当运行时拿到模板并传入真实的 `sym_dims` 时，实例化过程必须做到**无锁、零动态内存申请（Zero-Allocation）**：

1. **符号求值（Symbolic Evaluation）**：代入具体维度，瞬间算出所有中间 Tensor 的字节大小和 Kernel 的启动参数。
2. **静态规划的动态内存池（Arena / Offset Table）**：编译器在编译期已完成生命周期分析（Liveness Analysis），模板中只记录每个中间张量的**相对偏移表达式**（如 `offset_B = align(s0 * s1 * 4, 128)`）。运行时只需向 Arena 申请一块总大小的显存，所有指针直接通过基址加偏移得出。
3. **参数包直接填装（In-place Arg Packing）**：模板预分配好 `void* kernel_args` 指针数组，实例化时仅更新发生变化的指针和标量参数，直接送入 Stream 执行。

### 4. Kernel 自身的“形状多态”能力
如果模板里的单个 Kernel 内部把循环边界写死，依然会导致重编译。因此需要配合：

* **边界处理下沉（Predicated Execution / Tile Masking）**：Tile 大小固定（如 `128x128`），但边界判断（`row < M && col < N`）通过硬件谓词指令或 TMA 边界填充在 Kernel 内部动态处理，使同一个二进制 CUBIN/HSACO 能通吃任意 Shape。
* **多版本分派（Multi-versioning）**：编译器针对对齐与非对齐场景（如 `K % 8 == 0` vs 通用情况）在同一个模板内编译两套 Kernel，运行时通过 Guard 毫秒级切换。

---

### 工业界参考标杆
* **PyTorch 2.x (TorchInductor + C++ Wrapper)**：正是采用 **“AOT 宿主侧 C++ 胶水代码 + 符号形状（SymInt）”** 的典型代表，将整张子图编译为一个自带动态 Shape 计算和 `cuLaunchKernel` 调用的 `.so` 函数。
* **IREE (MLIR)**：将整图编译为带符号参数的 **VM 字节码 + HAL Command Buffer**，实现了极致的跨端模板化执行。
* **TensorRT (Dynamic Shapes + ExecutionContext)**：通过 `setInputShape` 触发内部的符号表达式重算（`enqueueV3`），在固定的内存规划下复用底层 Kernel。
Use code with caution.
如果你需要直接下载 .md 文件，或者希望我针对特定编译器框架（如 MLIR、TVM）补充具体的 IR 伪代码与数据结构定义，请随时告诉我！
