表 1 新增一列「专业英文」：该列放在“目标”列之后，列出各目标在文献与业界最通行的英文术语；括号内是常见缩写或对应 PPA 语境中的说法。

### 表 1 · 目标层：九个目标分别在要什么

| 符号 | 目标 | 专业英文（术语 / 缩写） | 定义（到底想要什么） | 计量与形式 | 方向 | 地位 | 主要争用预算 |
|---|---|---|---|---|---|---|---|
| **P** | 算力 | **Compute / Throughput**（Peak Compute；PPA 中的 *Performance*） | 单位时间能完成的张量运算量，决定训练/推理的速度上限 | 峰值 TFLOPS（稠密/稀疏）、有效 tokens/s | 越大越好 | 主顶点 | ①②⑤ |
| **W** | 能效 | **Energy Efficiency**（Perf/Watt、perf/W；PPA 中的 *Power*，本文取其倒数） | 每瓦电换来的算力或吞吐，决定同一机柜里能放几张卡 | TFLOPS/W、tokens/J、PUE 后实测 | 越大越好 | 主顶点 | ①③⑤ |
| **B** | 带宽 | **Memory Bandwidth**（HBM bandwidth、off-chip I/O bandwidth） | 单位时间能搬进/搬出计算单元的数据量，含片外带宽与片上容量 | HBM TB/s、SRAM TB/s、容量 GB | 越大越好 | 主顶点 | ①②③⑤ |
| **G** | 通用 | **Generality / Programmability**（operator coverage、programmability） | 对未预见算子、数据类型、模型的编程支持面（注意：是“支持面的宽度”，不是性能） | 算子覆盖率、编程模型（CUDA/Triton/DSL）、模型迁移成本 | 越宽越好 | 主顶点 | ②④ |
| **C** | 成本 | **Cost**（TCO、cost-efficiency、$/TFLOP） | 客户侧采购与持有成本 / 厂商侧摊薄成本 | $/卡、$/TFLOP、tokens/$、TCO | 越低越好 | 主顶点 | ②④ |
| **Q** | 精度 | **Precision / Numerical Precision**（accuracy、bit-width、numerics） | 数值表示的准确度与动态范围，决定某个算法“能不能跑” | bits（FP16/FP8/FP4）、训练稳定性 | 够用且稳定（不是越高越好） | 副顶点 | ⑤ |
| **D** | 延迟 | **Latency**（end-to-end latency、tail latency） | 单请求端到端响应时间与尾延迟，决定交互式推理的可行性 | ms、P99、TTFT/TPOT | 越低越好 | 副顶点 | ②③ |
| **S** | 扩展 | **Scalability**（scale-up scalability、interconnect scaling） | 单一一致性域内可平扩的卡数（scale-up 域），决定大模型能否装进去 | 域规模（8→72…）、互连带宽与拓扑 | 越大越好 | 副顶点 | ②④ |
| **A** | 面积 | **Area**（die area、silicon area；PPA 中的 *Area*） | die 与封装占用的硅面积；在本框架里它既是目标，也是 ② 的镜像 | die/封装 mm²、良率 | 越小越好 | 副顶点 | ②④ |

**命名备注**：

1. 经典 **PPA** 三元组中，P = *Performance*（本文的算力 P）、A = *Area*（本文的 A），中间的 **P 项实际指 Power（功耗）**；本文改用其倒数，并称为“能效 W”，因此图中的 P–A–W 三角与文献中的 PPA 三角指向同一结构，只是坐标做了取倒数的变换。
2. **B、G、Q、D、S** 在文献里没有统一缩写，因此表中给出最通行的英文术语，而非缩写；若英文写作需要统一风格，可写作：*Compute · Energy Efficiency · Memory Bandwidth · Generality · Cost · Numerical Precision · Latency · Scalability · Area*。
3. 图 1 的节点标签仍保留“字母 + 中文名称”；如需中英对照，可把节点改为 `P 算力 Compute` 这样的双语形式。边数、强度均不变。