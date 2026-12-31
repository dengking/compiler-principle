从内耗角度理解当今microarchitecture。
## Mark-Horowitz-computing's-energy-problem
斯坦福大学教授 Mark Horowitz 在 **ISSCC 2014** 主题演讲（_Computing's Energy Problem (and what we can do about it)_）中发布的 **45 nm、0.9 V 工艺下的经典能耗数据表（Figure 1.1.9）**，是计算机体系结构、AI 芯片（ASIC/TPU/NPU）及存算一体领域估算**计算与访存能耗比**的黄金基准。 [1](https://gwern.net/doc/cs/hardware/2014-horowitz-2.pdf), [2](https://www.zte.com.cn/content/dam/zte-site/res-www-zte-com-cn/mediares/magazine/publication/com_cn/article/202604/10.pdf), [3](https://mlq.ai/academy/custom-ai-silicon-asics-and-accelerators/gpu-vs-asic-the-flexibility-efficiency-tradeoff/), [4](https://blog.csdn.net/agito_cheung/article/details/169834731)

### 1 算术运算能耗 (Arithmetic Operations)

|操作类型|数据位宽|典型能耗|相对倍率（以 INT8 加法为基准）|
|---|---|---|---|
|**整数加法 (INT Add)**|8-bit|**0.03 pJ**|1×|
|**整数加法 (INT Add)**|32-bit|**0.1 pJ**|~3.3×|
|**整数乘法 (INT Mult)**|8-bit|**0.2 pJ**|~6.7×|
|**浮点加法 (FP Add)**|16-bit|**0.4 pJ**|~13.3×|
|**浮点加法 (FP Add)**|32-bit|**0.9 pJ**|30×|
|**浮点乘法 (FP Mult)**|16-bit|**1.1 pJ**|~36.7×|
|**整数乘法 (INT Mult)**|32-bit|**3.1 pJ**|~103×|
|**浮点乘法 (FP Mult)**|32-bit|**3.7 pJ**|~123×|

### 2 存储访问与控制开销 (Memory Access & Control Overhead)

|操作类型|访问规模 / 容量|典型能耗|对比 32-bit 整数加法 (0.1 pJ)|
|---|---|---|---|
|**片上缓存读取 (SRAM Cache Read)**|64-bit（8 KB 缓存）|**10 pJ**|100×|
|**片上缓存读取 (SRAM Cache Read)**|64-bit（32 KB 缓存）|**20 pJ**|200×|
|**片上缓存读取 (SRAM Cache Read)**|64-bit（1 MB 缓存）|**100 pJ**|1,000×|
|**片外内存读取 (DRAM Read)**|64-bit（DDR3 级别）|**1.3 ~ 2.6 nJ**（1,300 ~ 2,600 pJ）|**13,000× ~ 26,000×**|
|**通用处理器单条指令总开销**|简单顺序执行 CPU（含取指、译码、寄存器读写、控制）|**~70 pJ**|700×|

_(注：1 nJ = 1,000 pJ；部分文献中也按单 bit 折算，如 64-bit DRAM 读取约合 20 ~ 40 pJ/bit。)_ [1](https://dcblueprint.com/insights/landauer-limit-ai-chips)

### 3 这组数据的核心启发

- **访存墙（Memory Wall）决定系统能效**：一次 64-bit DRAM 访存的能耗是 32-bit 浮点乘法（3.7 pJ）的 **350 ～ 700 倍**，更是 INT8 加法（0.03 pJ）的 **4 万 ～ 8 万倍**。现代 AI 芯片设计的核心在于通过脉动阵列、大容量的片上 SRAM 缓冲以及数据复用（Data Reuse），尽可能减少片外 DRAM 搬运。 这就是为什么所有 DSA（Domain-Specific Architecture，领域专用架构）都极力把数据复用做在寄存器或 SRAM 里，以及为什么脉动阵列的数据流设计（dataflow design）比"算得快"更重要。[1](https://mlq.ai/academy/custom-ai-silicon-asics-and-accelerators/gpu-vs-asic-the-flexibility-efficiency-tradeoff/) 

- **通用计算的“控制税”极高**：在传统标量 CPU 上执行一条简单的 32-bit 加法（仅需 0.1 pJ），仅指令译码、时钟与寄存器文件读写等控制逻辑就要消耗约 70 pJ，真正用于算术计算的能量占比不足 **0.15%**。这也是 GPU（SIMT）、SIMD 以及领域专用架构（DSA/ASIC）通过“一条指令驱动成百上千次运算”来大幅提升能效比的根本原因。 [1](https://www.csl.cornell.edu/~zhiruz/5997/pdf/lecture03.pdf), [2](https://mlq.ai/academy/custom-ai-silicon-asics-and-accelerators/gpu-vs-asic-the-flexibility-efficiency-tradeoff/), [3](https://dcblueprint.com/insights/landauer-limit-ai-chips)

- **量化的物理收益**：从 FP32 乘法（3.7 pJ）降至 INT8 乘法（0.2 pJ），单次计算能耗直接下降约 **18.5 倍**，同时数据位宽缩小 4 倍也成比例削减了更昂贵的存储与总线搬运能耗。 [1](https://mlq.ai/academy/custom-ai-silicon-asics-and-accelerators/gpu-vs-asic-the-flexibility-efficiency-tradeoff/)

tips: 慢且能耗高
### 先进工艺的能耗

**先进工艺节点（如 7 nm / 5 nm）的等比例缩放数据对比**（例如 Jouppi 等人在 TPU 论文中的更新数据）**原始论文（ISSCC 2014）的完整 BibTeX 引用格式**

