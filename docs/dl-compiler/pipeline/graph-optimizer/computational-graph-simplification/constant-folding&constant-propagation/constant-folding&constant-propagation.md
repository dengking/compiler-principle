# 深度学习编译器中的常量子图识别与常量折叠

> **导读**：本文分为五部分。
> 1. **直觉**：用 Excel 表格、墨水扩散、宜家家具、面馆备菜四个比喻建立概念；
> 2. **原理**：常量的三个层次、常量子图的来源、识别算法（拓扑扫描、边界替换、SCCP、不动点迭代）；
> 3. **权衡**：能不能折叠与该不该折叠，以及折叠时机的选择（编译期、加载期、运行期）；
> 4. **实现**：TVM、XLA、TensorFlow Grappler、ONNX Runtime / TensorRT、OpenVINO、PyTorch、MLIR、IREE；
> 5. **实践**：约 100 行 Python 实现一个支持形状常量的迷你折叠器，最后附排查清单。

---

## 一、直觉：一张 Excel 表

打开一张 Excel 表：

| 单元格 | 内容 |
|---|---|
| A1 | `100`（每月存款，**由用户填写**） |
| B1 | `0.03`（年利率，固定） |
| B2 | `= B1 / 12`（月利率） |
| B3 | `= (1 + B2) ^ 12`（年复利系数） |
| C1 | `= A1 * B3`（一年后的本息） |

用户每次修改 A1，C1 都要重算。B2、B3 则完全不依赖 A1，用户填什么都不影响它们的值。合理的做法是：**把 B2、B3 提前算成数字，只保留 C1 的公式。**

把 Excel 换成深度学习模型，对应关系如下：

| Excel | 深度学习模型 |
|---|---|
| 单元格 | 计算图 (computation graph) 中的节点 (node)，即算子 (operator) |
| 单元格引用 | 数据依赖边 (data dependency edge)，即张量 (tensor) 的流向 |
| 用户填写的 A1 | 运行时输入 (runtime input)，如图片、token |
| 固定的 B1 | 常量 (constant)，如冻结的权重 (frozen weights)、超参数 |
| B2、B3 | **常量子图 (constant subgraph)** |
| 把公式换成数字 | **常量折叠 (constant folding)** |

本文围绕两个问题展开：

1. **识别 (identification)**：哪些节点不依赖运行时输入？
2. **折叠 (folding)**：把它们提前算掉，是否真的划算？什么时候算？

第一个问题看上去是全部工作，但工程上第二个问题更难处理。

---

## 二、术语地图

常量折叠很少单独运行，它总是和下面这些变换配合使用：

| 术语 | 英文 | 一句话解释 |
|---|---|---|
| 常量折叠 | constant folding | 对输入全为常量的计算在编译期求值，并用结果替换 |
| 常量传播 | constant propagation | 把已知常量沿数据流往下游传递，使更多节点可折叠 |
| 常量提升 | constant hoisting | 不在编译期算，而是挪到模型加载时 (load time) 只算一次 |
| 代数化简 | algebraic simplification | 用数学恒等式改写，如 `x * 1 → x`、`x + 0 → x` |
| 重结合 | reassociation | `(x + c1) + c2 → x + (c1 + c2)`，把分散的常量聚到一起 |
| 公共子表达式消除 | common subexpression elimination, CSE | 合并重复计算 |
| 死代码消除 | dead code elimination, DCE | 删除结果无人使用的节点 |
| 部分求值 | partial evaluation | 已知程序的部分输入时，把程序特化成更简单的程序 |

从程序变换理论看，常量折叠是**部分求值**在计算图上最朴素的形式：已知"权重"这一半输入，就把模型特化成一个只接受"数据"的新模型。

---

## 三、常量的三个层次

很多人以为常量就是"值已知的张量"。编译器关心的常量其实有三个层次，越往下越容易被忽视，用处也越大。

### 3.1 值常量 (value constant)

张量的每个元素都已知，例如权重 `W`、字面量 (literal) `1e-5`，以及 `Transpose(W)` 这类只依赖它们的计算结果。

### 3.2 形状常量 (shape constant / metadata constant)

张量的值未知，但它的元信息 (metadata)，即形状 (shape)、秩 (rank)、数据类型 (dtype)，已经确定：

```
x: float32[1, 3, 224, 224]    ← x 的值要等运行时才知道

Shape(x) = [1, 3, 224, 224]   ← 但这个结果在编译期就确定了
```

这类常量非常多。PyTorch 导出 ONNX 时，一句 `x.view(x.size(0), -1)` 常会展开成：

```
Shape → Gather → Unsqueeze → Concat → Reshape
```

只要形状是静态的 (static shape)，前四个节点全是常量。用 Netron 打开导出的 ONNX 模型，常能看到大片这样的形状计算子图 (shape computation subgraph)。

### 3.3 部分 / 符号常量 (partial / symbolic constant)

在动态形状 (dynamic shape) 下，形状里有未知维度，但仍然能推出不少信息：

```
x: float32[N, 3, 224, 224]      (N 是动态的 batch size)

Shape(x)              → [N, 3, 224, 224]   不是常量
Gather(Shape(x), 1)   → 3                   常量！取的是静态维
Shape(x)[1:] 的乘积   → 150528              常量！
```

更进一步，TVM Relax 和 PyTorch Inductor（基于 SymPy）用**符号形状 (symbolic shape)** 把 `N` 当作符号变量参与推导。例如 `Reshape(x, [N, -1])` 的输出形状可以推导为 `[N, 150528]`，相关形状计算在编译期就能化简。

> **小结**：值常量节省计算，形状常量清理"胶水"代码。在导出的 ONNX 模型里，后者往往占常量节点的大多数。

---

## 四、常量子图从哪里来

### 4.1 前端导出的胶水代码

主要是第三节提到的 `Shape / Gather / Unsqueeze / Concat` 这类形状计算。

### 4.2 模型代码中本来就有的常量计算

```python
# Transformer 中常见的写法
mask = torch.triu(torch.full((L, L), float("-inf")), diagonal=1)   # 因果掩码 (causal mask)
inv_freq = 1.0 / (10000 ** (torch.arange(0, d, 2) / d))             # RoPE 频率
W_t   = self.weight.t()                                              # 线性层的权重转置
W_eff = g * v / v.norm(dim=1, keepdim=True)                          # 权重归一化 (weight normalization)
W_fp  = (W_int8.float() - zero_point) * scale                        # 反量化 (dequantize)
```

只要 `L`、`d` 在编译期已知、权重已冻结，这些都是常量子图。

### 4.3 由其他优化"制造"的常量子图

这一类最重要，也最容易被忽略。**很多优化 pass 自己并不修改权重，而是把计算改写成"常量子图 + 更简单的主干"，再由常量折叠完成最后一步。**

**例 1：卷积-批归一化融合 (Conv-BN fusion)**

推理时，批归一化 (Batch Normalization, BN) 是逐通道的仿射变换 (affine transform)：

$$
y = \gamma\cdot\frac{(W * x + b) - \mu}{\sqrt{\sigma^2+\epsilon}} + \beta
$$

令 $s = \gamma / \sqrt{\sigma^2+\epsilon}$，可以改写为：

$$
y = \underbrace{(W\cdot s)}_{W'} * x + \underbrace{(b-\mu)\cdot s + \beta}_{b'}
$$

$W'$ 与 $b'$ 只依赖常量（$W, b, \gamma, \beta, \mu, \sigma^2, \epsilon$），构成一个标准的常量子图。

**例 2：布局变换 (layout transformation)**

TVM 的 `AlterOpLayout` 想让卷积使用 `NCHW16c` / `OIHW16i16o` 这类分块布局 (blocked layout)，做法是在权重前插入 `layout_transform` 节点。OpenVINO、oneDNN 的权重重排 (weight reorder)、PyTorch Inductor 的权重预打包 (weight prepacking) 原理相同。插入的这些节点全是**常量子图**。

**例 3：重参数化 (re-parameterization)**

RepVGG 训练时有 3×3、1×1、identity 三个分支，推理时把三者的权重相加，合并成一个 3×3 卷积。权重相加的部分就是常量子图。

所以优化流水线中常见这样的模式：

```
改写 pass（制造常量子图） → 常量折叠（消除常量子图） → DCE（清理残留节点）
```

**常量折叠的作用不只是消除模型里的冗余计算。很多优化都依赖它来完成最后一步。**

---

## 五、识别算法

### 5.1 墨水扩散：前向可达性

比"所有输入都是常量"这条规则更直观的理解方式是：

> **在每个非确定性源头滴一滴墨水，墨水沿数据流向下游扩散。最后没被染色的节点就是常量。**

墨水源不只有运行时输入，还包括：

- **运行时输入** (runtime input / placeholder)；
- **随机算子** (random operator)：`RandomNormal`、训练态 `Dropout`；
- **有状态算子** (stateful operator)：读写变量 (variable)、队列、计数器；
- **有副作用的算子** (side-effecting operator)：打印、断言、集合通信 (collective communication)、I/O。

```
   [x] ●墨水                      [W]        [0.5]
    │                              │           │
    │                         Transpose        │
    │                              └──► Mul ◄──┘     ← 干净：常量
    │                                    │
    └────────────────► MatMul ◄──────────┘          ← 被染色：变量
                          │
       [RandomNormal] ●墨水
                          │
                         Add                          ← 被染色：变量
```

更准确的表述是：

> **一个节点是常量，当且仅当它不能从任何非确定性源到达，并且它自身是纯函数 (pure function)。**

计算图通常是有向无环图 (Directed Acyclic Graph, DAG)，按**拓扑序 (topological order)** 扫描一遍即可：

```python
def identify_constants(graph):
    is_const = {}
    for node in graph.topological_order():
        if node.is_literal() or node.is_frozen_weight():
            is_const[node] = True
        elif node.is_input() or not node.is_pure():
            is_const[node] = False
        else:
            is_const[node] = all(is_const[i] for i in node.inputs)
    return is_const
```

拓扑序保证访问一个节点时，它的所有输入都已判定完毕，时间复杂度为 $O(V+E)$。

### 5.2 只替换边界，其余交给 DCE

识别出所有常量节点后，并不需要把每个常量节点的结果都存下来，只需处理**边界节点 (frontier node)**：自身是常量，但至少有一个使用者 (user) 是变量，或者它本身是图的输出。

```
W ──► Transpose ──► Mul ══► MatMul ◄── x
             0.5 ───┘
                    ↑ 边界：只存这一个结果
```

用 `Mul` 的计算结果替换它之后，`Transpose`、`W`、`0.5` 都没有使用者了，交给 DCE 删除即可。这样做有两个好处：

1. **只存储必要的结果**：中间结果 `Transpose(W)` 不必保存，模型体积不会无谓增加；
2. **可以整体求值**：整个常量子图可以作为一个单元交给执行器一次算完，而不必逐节点调用。

### 5.3 控制流：稀疏条件常量传播

图中有控制流 (control flow)，例如 `If`、`While`、TensorFlow 的 `Switch/Merge` 时，朴素算法会过于保守：

```python
if use_bias:          # 编译期已知为 False
    y = x + b
else:
    y = x
z = y * 3
```

朴素算法在 `y` 的汇合点 (merge point) 看到两条路径，只能悲观地放弃，而且 `then` 分支作为死代码也删不掉。

经典解法是**稀疏条件常量传播 (Sparse Conditional Constant Propagation, SCCP)**（Wegman & Zadeck, 1991）。它基于一个三层的**格 (lattice)** 做**数据流分析 (data-flow analysis)**：

```
                 ⊤        未定 (undefined)：尚无信息，乐观地当作"可能是常量"
            /    |    \
          c1    c2    c3  某个确定常量
            \    |    /
                 ⊥        非常量 (Not-A-Constant, NAC)
```

规则如下：

- 所有值从 ⊤ 出发，只能沿格向下移动，因此算法必然收敛 (converge)；
- 汇合点做**交汇 (meet)** 运算：`⊤ ∧ c = c`，`c ∧ c = c`，`c1 ∧ c2 = ⊥`（c1≠c2），`任意 ∧ ⊥ = ⊥`；
- 同时追踪控制流边的**可执行性 (executability)**：分支条件为常量时，只把对应的一条边标为可达，不可达分支产生的值不参与交汇。

> **比喻**：朴素算法像只看监控录像的保安，录像里出现过的人都算嫌疑人；SCCP 会先查门禁记录，从没刷卡进过大楼的人根本不进嫌疑名单。

MLIR 的 `-sccp` pass 就是在其数据流分析框架 (dataflow analysis framework) 上组合 `DeadCodeAnalysis` 与 `SparseConstantPropagation` 实现的。不过深度学习计算图的主体大多是无控制流的 DAG，所以各家的图级常量折叠多数采用 5.1 的线性扫描。

### 5.4 不动点迭代与重结合

一轮折叠往往不够，常见做法是与其他 pass 交替执行，直到图不再变化，即达到**不动点 (fixed point)**：

```
repeat:
    changed  = constant_fold(g)
    changed |= algebraic_simplify(g)   # 可能暴露新常量
    changed |= reassociate(g)          # 把分散的常量聚拢
    changed |= cse(g)
    changed |= dce(g)
until not changed
```

举例来说，`Reshape(x, Concat(Shape(x)[0], -1))` 需要先折叠 `Shape`，再折叠 `Concat`，然后代数化简可能发现这个 `Reshape` 是恒等变换 (identity)，于是直接删除。每一步都依赖前一步的结果。

**重结合**值得单独说明：

```
(x + 1) + 2   →   x + (1 + 2)   →   x + 3
```

改写前，没有任何节点的输入全是常量；改写后，`1 + 2` 就能折叠了。TensorFlow Grappler 的 `ConstantPushDown` 做的就是这件事。需要注意的是，**浮点数加法不满足结合律**，`(a + b) + c` 与 `a + (b + c)` 的舍入结果可能不同，因此浮点重结合通常要在放宽精度要求时（类似 `-ffast-math`）才开启，整数类型则可以放心做。

---

## 六、能不能折叠 vs 该不该折叠

### 6.1 宜家家具的比喻

宜家为什么卖扁平包装 (flat pack) 的家具，而不是组装好的成品？

- 组装好的柜子省去了顾客拧螺丝的时间，相当于节省"运行时计算"；
- 但体积可能大十倍，运输和仓储成本大幅上升，相当于增加"存储与加载代价"。

常量折叠面对同样的权衡：

```python
mask = torch.zeros(1).expand(8192, 8192)
```

折叠前，模型只需存 1 个数和一个 `expand` 节点；折叠后，需要存 6400 万个 float32，也就是 256 MB。运行时省下的那次 `expand` 几乎没有成本，换来的却是更慢的加载、更多的显存占用和更差的缓存命中率。

因此工业实现一般对**放大型算子 (expanding op)**，如 `Broadcast`、`Expand`、`Tile`、`Iota`、`Full/Fill`、`ConstantOfShape`，保持克制，并为折叠结果设置大小上限。

### 6.2 完整判定清单

"所有输入都是常量"只是必要条件。工业级实现还会检查以下维度：

| 维度 | 问题 | 典型处理 |
|---|---|---|
| 纯函数性 (purity) | 是否随机、有状态、有副作用？ | 一律不折叠 |
| 体积 (size) | 折叠后常量是否显著变大？ | 放大型算子跳过；超过阈值放弃 |
| 编译时间 (compile time) | 在参考实现上求值是否很慢？ | 限制规模；输出警告；改为加载期执行 |
| 数值一致性 (numerical consistency) | 编译期在 host CPU 上算，与目标设备（GPU / NPU / DSP）结果是否一致？ | 注意 fp16/bf16 舍入方式 (rounding mode)、次正规数清零 (flush-to-zero)、整数溢出 (integer overflow)、超越函数精度 |
| 模式保留 (pattern preservation) | 折叠是否会破坏后端要匹配的模式？ | 量化 `DequantizeLinear`、权重解压 `Convert` 等主动不折 |
| 可变性 (mutability) | 权重是否真的不会再变？ | 训练时不折；推理时需显式冻结 (freeze) |

关于纯函数性，`Assert` 有一个细节：断言条件在编译期确定为真时可以直接删除；确定为假时则不应悄悄折叠掉，而应报错，因为这说明模型本身有问题。

### 6.3 最常见的问题：量化模式被折叠

**模式保留**最容易出问题。看一个 QDQ 格式 (Quantize-DeQuantize format) 的量化模型：

```
W_int8 ──► DequantizeLinear ──► Conv ◄── x
```

`DequantizeLinear(W_int8)` 的输入全是常量，按规则可以折叠成 fp32 权重。但折叠之后，后端（TensorRT、ONNX Runtime 的 QDQ 融合）再也识别不出"这是一个 int8 卷积"，结果是**模型体积变成原来的 4 倍，计算也退化成 fp32**。这和宜家的比喻对应：扁平包装被提前组装，就再也拆不回去了。

> **能否折叠由语义决定，该不该折叠则要看后续 pass 和目标后端的需要。**

---

## 七、折叠的时机：编译期、加载期、运行期

常量子图不一定要在编译期算掉。用面馆来比喻：

- **中央厨房提前做好、冷冻配送**（编译期）：门店直接加热，但冷库和运输成本高；
- **每天开门前在店里熬汤**（加载期）：配送的只是原料，开门前花点时间备好；
- **每来一位顾客现熬一锅**（运行期）：显然不合理，但最省事。

| 时机 | 做法 | 优点 | 缺点 | 代表实现 |
|---|---|---|---|---|
| 编译期 (compile time) | 求值后把结果写进模型 | 加载即用 | 模型可能变大，编译变慢 | TVM `FoldConstant`、XLA、Grappler、ORT、OpenVINO |
| 加载期 (load time) | 拆出"权重预处理"函数，加载时执行一次 | 模型文件小，编译快，可换权重 | 首次加载变慢 | TVM Relax `LiftTransformParams`、FX `split_const_subgraphs`、AOTInductor 运行时常量折叠、IREE 全局初始化器 |
| 运行期 (runtime) | 不处理，每次推理都算 | 最简单 | 重复计算 | — |

加载期方案即第二节的**常量提升**，特别适合大语言模型 (Large Language Model, LLM) 部署：权重可能有几十 GB，在编译期把权重变换算一遍再另存一份成本太高，不如把变换逻辑编译好，在加载权重时顺便执行。MLC-LLM 基于 TVM Relax 的流程就大量使用了 `LiftTransformParams`。

---

## 八、主流深度学习编译器的实现

### 8.1 TVM

#### Relay：`FoldConstant`

代码位于 `src/relay/transforms/fold_constant.cc`：

- 核心类 `ConstantFolder` 继承自 `MixedModeMutator`，按后序遍历 (post-order traversal) 重写表达式；
- 对一个算子调用 (`Call`)，如果所有参数都是 `Constant` 且算子无状态，就把这一小段表达式编译到 `llvm` (CPU) target 上执行，用得到的 `NDArray` 构造新的 `Constant`；
- 对 `shape_of`、`ndarray_size` 做特殊处理：只要输入类型 (type) 中的形状是静态的，就直接从类型信息生成常量，不需要输入的值（即第三节的形状常量）；
- `fold_qnn` 参数默认为 `False`，不折叠 QNN 量化算子，用于保留量化模式（即 6.3 节的情况）。

```python
import tvm
from tvm import relay

mod, params = relay.frontend.from_onnx(onnx_model, shape={"input": (1, 3, 224, 224)})
# 关键一步：权重原本是函数参数 (parameter)，必须先绑定为常量，否则无从折叠
mod["main"] = relay.build_module.bind_params_by_name(mod["main"], params)

seq = tvm.transform.Sequential([
    relay.transform.SimplifyInference(),  # BN 展开为 multiply/add，制造常量子图
    relay.transform.FoldConstant(),
    relay.transform.FoldScaleAxis(),      # 把逐通道缩放挪到权重上，再次制造常量子图
    relay.transform.FoldConstant(),       # 再折叠一次
])
with tvm.transform.PassContext(opt_level=3):
    mod = seq(mod)
```

`FoldConstant` 出现了两次，这正对应 5.4 节"制造常量 → 折叠 → 再制造 → 再折叠"的迭代过程。

#### Relax：`FoldConstant` 与 `LiftTransformParams`

- `relax.transform.FoldConstant` 主要作用于 `call_tir`：张量参数全为常量时，编译对应的 TIR `PrimFunc` 并在 CPU 上执行。所以通常先执行 `LegalizeOps`，把高层算子降低 (lower) 为 `call_tir`，再折叠；
- 权重绑定使用 `relax.transform.BindParams`；
- `relax.transform.LiftTransformParams` 走加载期路线：把只依赖权重的计算拆进独立的 `transform_params` 函数，部署时执行一次。

### 8.2 XLA：`HloConstantFolding` + `HloEvaluator`

- 位于 HLO (High Level Operations) 层，代码为 `hlo_constant_folding.cc`，使用 HLO 的参考解释器 (reference interpreter) `HloEvaluator` 求值；
- 跳过本身就是 `kConstant` / `kParameter` 的指令，跳过随机数 (`kRng`) 及有副作用的指令，要求所有操作数都是常量；
- **刻意不折叠 `broadcast` 和 `iota`**，结果过大时也会放弃，这就是宜家原则；
- 求值耗时过长时会输出"常量折叠某条指令耗时超过 1 秒"一类的警告。JAX 用户在 `jit` 中对很大的 NumPy 常量做运算时经常遇到；
- 与 `AlgebraicSimplifier` 在 pass pipeline 中交替执行：后者负责暴露常量，前者负责算掉常量。

### 8.3 TensorFlow Grappler：`ConstantFolding`

Grappler 是 TensorFlow 的图优化器，其中 `grappler/optimizers/constant_folding.cc` 是功能最全面的常量折叠实现之一：

- **`IsFoldable` 判定**：排除 `Const` 本身、有状态算子、需要保留的节点 (nodes to preserve) 等；
- **大小上限**：单个折叠结果默认不超过约 10 MB；
- **形状物化 (shape materialization)**：`MaterializeShapes` 把可静态推导的 `Shape / Size / Rank` 直接替换为常量；
- **部分折叠 (partial folding)**：`AddN`、`ConcatV2` 只有部分输入是常量时，先把这些常量合并；
- **`ConstantPushDown`**：即 5.4 节的重结合；
- **控制流折叠**：`Switch` 的谓词 (predicate) 为常量时，裁剪死分支，思路与 SCCP 一致；
- **代数化简**：`x * 1`、`x + 0` 等；
- 求值直接复用 TF 的 CPU kernel，因此编译期结果与 CPU 运行期结果一致。

### 8.4 ONNX 生态：ONNX Runtime、onnxsim、Polygraphy、TensorRT

**ONNX Runtime** 在 Level 1（Basic）图优化中包含 `ConstantFolding` 这个 `GraphTransformer`：

- 用 `OptimizerExecutionFrame` 搭建临时执行环境，**复用 CPU Execution Provider (EP) 的 kernel** 求值；
- 排除非确定性算子（如 `RandomUniform`、`RandomNormal`）；输入形状静态时直接折叠 `Shape`；
- 提供跳过 `DequantizeLinear` 的机制，以保护 QDQ 模式。

```python
import onnxruntime as ort

so = ort.SessionOptions()
so.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_BASIC
so.optimized_model_filepath = "model.opt.onnx"   # 把优化后的图写出来，便于检查
ort.InferenceSession("model.onnx", so)
```

**离线工具**：

```bash
# onnx-simplifier：借助 ORT 求值常量子图，再写回模型
onnxsim model.onnx model.sim.onnx

# NVIDIA Polygraphy：常用于送进 TensorRT 之前的预处理
polygraphy surgeon sanitize model.onnx --fold-constants -o model.folded.onnx
```

**TensorRT** 的 builder 内部同样会做常量折叠。但 ONNX parser 遇到某些形状计算组合时可能直接报不支持，所以通常先用上述工具离线折叠一遍。

### 8.5 OpenVINO：节点自带折叠能力

- 每个 `ov::Node` 可以重写 `constant_fold()` 和 `can_constant_fold()`，由 `ov::pass::ConstantFolding` 统一调度；
- 用 `ov::pass::disable_constant_folding(node)` 在节点的运行时信息 (runtime info) 上打标记，阻止该节点被折叠；
- 典型应用是**压缩权重 (compressed weights)**：FP16 / INT8 权重后面跟一个解压用的 `Convert`（以及减零点、乘 scale），这些节点被标记为 decompression，不会被折叠。模型因此保持"扁平包装"，由设备插件 (plugin) 在 kernel 内部完成解压。

### 8.6 PyTorch：四个入口

**① TorchScript：`torch.jit.freeze`**

```python
frozen = torch.jit.freeze(torch.jit.script(model.eval()))
```

`freeze` 把参数和属性内联 (inline) 为图中的常量，并执行常量传播 (`_jit_pass_constant_propagation`)、冻结态 Conv-BN 折叠 (`_jit_pass_fold_frozen_conv_bn`) 等优化，对应第四节"先改写，再折叠"的流程。`torch.jit.optimize_for_inference` 在此基础上还会做更多面向推理的变换。

**② torch.fx：`split_const_subgraphs`**

`torch/fx/experimental/const_fold.py` 是"识别常量子图"最直接的实现。它把一个 `GraphModule` 拆成"只含常量计算的子模块"和"依赖输入的主模块"，返回 `FoldedGraphModule`，在首次运行或显式调用 `run_folding()` 时计算并缓存常量结果，属于加载期提升：

```python
from torch.fx.experimental.const_fold import split_const_subgraphs

folded = split_const_subgraphs(model.eval())   # 接受 nn.Module 或 GraphModule
folded.run_folding()                            # 计算并缓存常量
out = folded(x)
```

**③ TorchInductor：freezing + `constant_folding.py`**

```python
import torch._inductor.config as config
config.freezing = True

with torch.no_grad():
    compiled = torch.compile(model.eval())
```

- `torch/_inductor/constant_folding.py` 中的 `ConstantFolder` 继承自 `torch.fx.Interpreter`，在 FX 图上"解释执行"，遇到输入全为已知常量的节点就执行并记录结果；
- 跳过随机等不纯节点，并提供 `skip_constructors` 选项，不折叠 `full` 这类构造型算子，以避免体积膨胀；
- freezing 流程（`torch/_inductor/freezing.py`）结合常量折叠，完成 Conv-BN 折叠、mkldnn 权重预打包等工作。

**④ AOTInductor：运行时常量折叠**

在提前编译 (ahead-of-time, AOT) 部署场景中，AOTInductor 提供 `aot_inductor.use_runtime_constant_folding` 选项，把常量计算拆成独立部分，在加载或更新权重时执行。这同样是加载期路线，便于在不重新编译的情况下替换权重。

### 8.7 MLIR：去中心化的 `fold` 钩子

MLIR 没有一个包含大量 `if-else` 的中心化折叠器，而是**让每个 op 自己定义如何折叠**（以下为示意代码）：

```cpp
OpFoldResult arith::AddIOp::fold(FoldAdaptor adaptor) {
  // x + 0 → x：代数化简，返回一个已有的 Value
  if (matchPattern(adaptor.getRhs(), m_Zero()))
    return getLhs();
  // c1 + c2 → c3：常量折叠，返回一个 Attribute
  return constFoldBinaryOp<IntegerAttr>(
      adaptor.getOperands(),
      [](APInt a, const APInt &b) { return std::move(a) + b; });
}
```

关键基础设施如下：

| 组件 | 作用 |
|---|---|
| `OpFoldResult` | 要么是 `Attribute`（编译期常量值），要么是已有的 `Value`（化简结果）。同一接口统一了"折叠"与"化简" |
| `FoldAdaptor` | 操作数以 `Attribute` 形式传入，非常量操作数为空，天然支持部分常量 |
| `ConstantLike` trait + `m_Constant` | 标记与匹配常量 op |
| `Dialect::materializeConstant` | 方言 (dialect) 级钩子，把 `Attribute` 重新物化 (materialize) 为本方言的常量 op |
| `Pure` / `MemoryEffectOpInterface` | 描述副作用，是判定能否折叠的基础 |
| canonicalize / `createOrFold` | 贪心模式重写驱动 (greedy pattern rewrite driver) 自动调用 `fold`；构建 op 时也能立即尝试折叠 |
| `-sccp` | 带控制流的稀疏条件常量传播 |

张量层面也有专门的折叠工具，例如 Linalg 的常量折叠 pattern（`populateConstantFoldLinalgOperations`）、TOSA 的常量折叠 pass。它们通常允许传入**控制函数 (control function)** 或选项来决定"该不该折"，这是宜家原则在 API 层面的体现。

这种设计的好处是可扩展：新增一个方言时，只要为它的 op 实现 `fold`，就能自动接入所有通用优化。

### 8.8 IREE：常量表达式提升 + JIT 求值

基于 MLIR 的 IREE 用三步处理大规模常量计算：

1. **`ConstExprAnalysis`**：识别常量表达式 (const-expr)，判定标准就是第五节的可达性；
2. **`HoistIntoGlobals`**：把常量表达式提升为全局变量 (global) 的初始化器 (initializer)，提升策略会尽量避开放大型的叶子节点（如广播）；
3. **ConstEval JIT**（`iree-consteval-jit-globals`）：**用 IREE 自己把初始化器编译成可执行程序**，在编译期运行，再把结果写回为常量。

与用参考解释器逐个 op 求值相比，JIT 求值运行的是优化过的代码，处理大张量时快得多。如果关闭编译期求值，初始化器会在模块加载时执行一次，相当于自动切换到加载期路线。

### 8.9 横向对比

| 编译器 | 入口 | 求值引擎 | 时机 | 值得关注的设计 |
|---|---|---|---|---|
| TVM Relay | `FoldConstant` | 编译到 llvm 执行 | 编译期 | `shape_of` 静态折叠；`fold_qnn` 开关 |
| TVM Relax | `FoldConstant` / `LiftTransformParams` | TIR 编译执行 | 编译期 / 加载期 | 作用于 `call_tir`；权重变换提升 |
| XLA | `HloConstantFolding` | `HloEvaluator` | 编译期 | 不折 broadcast / iota；慢折叠警告 |
| TF Grappler | `ConstantFolding` | TF CPU kernel | 编译期 | 形状物化、部分折叠、`ConstantPushDown`、Switch 裁剪 |
| ONNX Runtime | `ConstantFolding` | CPU EP kernel | 会话初始化 | 保护 QDQ |
| OpenVINO | `pass::ConstantFolding` | 节点自带 `constant_fold` | 编译期 | `disable_constant_folding`；保留解压 `Convert` |
| PyTorch TorchScript | `freeze` | JIT 解释器 | 编译期 | 冻结后 Conv-BN 折叠 |
| PyTorch FX | `split_const_subgraphs` | Python 执行 | 首次运行 | 显式拆分常量子图 |
| PyTorch Inductor | `constant_folding.py` | `fx.Interpreter` | 编译期 / 加载期 | `skip_constructors`；权重预打包 |
| MLIR | `fold()` / `-sccp` | 每个 op 自定义 | 编译期 | 去中心化；折叠与化简统一 |
| IREE | `HoistIntoGlobals` + ConstEval | JIT 编译执行 | 编译期 / 加载期 | 大张量高效求值 |

各家实现都在回答四个问题：

1. **怎么认**：可达性分析 + 纯函数判定（白名单 / 黑名单 / trait）；
2. **该不该**：体积、编译时间、数值一致性、模式保留；
3. **用什么算**：参考解释器、复用 kernel、JIT 编译；
4. **何时算、怎么写回**：编译期或加载期；替换边界节点 + DCE。

---

## 九、动手实现：带形状常量的迷你折叠器

下面用纯 Python + NumPy 实现一个迷你 IR 和折叠器，覆盖本文的主要概念：值常量、形状常量、部分形状常量、不纯算子、宜家阈值、只替换边界和 DCE。

```python
import numpy as np
from dataclasses import dataclass, field

# ------------------------- 迷你 IR -------------------------
@dataclass(eq=False)                       # eq=False：节点按身份 (identity) 哈希
class Node:
    op: str
    inputs: list = field(default_factory=list)
    attrs: dict = field(default_factory=dict)
    name: str = ""

EVAL = {                                   # 纯算子的求值规则
    "transpose":    lambda a: a.T,
    "mul":          np.multiply,
    "add":          np.add,
    "matmul":       np.matmul,
    "gather":       lambda x, i: np.asarray(x[int(i)]),
    "broadcast_to": lambda x, s: np.broadcast_to(x, tuple(s)).copy(),
}
IMPURE    = {"random", "print"}            # 墨水源：不纯
EXPANDING = {"broadcast_to"}               # 宜家原则：放大型算子

# ------------------------- 折叠器 -------------------------
def fold_constants(nodes, outputs, size_limit=1024):
    val = {}                                                  # node -> 常量值

    # ① 识别 + 求值（nodes 已按拓扑序排列）
    for n in nodes:
        if n.op == "const":
            val[n] = n.attrs["value"]; continue
        if n.op == "input" or n.op in IMPURE:
            continue                                          # 墨水源
        if n.op == "shape":                                   # 形状常量
            shp = n.inputs[0].attrs.get("shape")
            if shp is not None and None not in shp:
                val[n] = np.array(shp, dtype=np.int64)
            continue
        if (n.op == "gather" and n.inputs[0].op == "shape"    # 部分形状常量
                and n.inputs[1] in val):
            shp = n.inputs[0].inputs[0].attrs.get("shape")
            i = int(val[n.inputs[1]])
            if shp is not None and shp[i] is not None:
                val[n] = np.array(shp[i], dtype=np.int64)
                continue
        if all(i in val for i in n.inputs):                   # 一般情况
            out = EVAL[n.op](*[val[i] for i in n.inputs])
            if n.op in EXPANDING and out.size > size_limit:
                continue                                      # 能折，但不该折
            val[n] = out

    # ② 找边界：常量节点中，被变量使用或作为图输出的
    users = {n: [] for n in nodes}
    for n in nodes:
        for i in n.inputs:
            users[i].append(n)
    frontier = [n for n in nodes
                if n in val and n.op != "const"
                and (n in outputs or any(u not in val for u in users[n]))]

    # ③ 替换：边界节点就地变成 const
    for n in frontier:
        n.op, n.inputs, n.attrs = "const", [], {"value": val[n]}

    # ④ DCE：从输出和不纯节点（副作用必须保留）出发做可达性分析
    live, stack = set(), list(outputs) + [n for n in nodes if n.op in IMPURE]
    while stack:
        n = stack.pop()
        if n not in live:
            live.add(n)
            stack.extend(n.inputs)
    return [n for n in nodes if n in live]

# ------------------------- 解释器（用于验证） -------------------------
def run(nodes, outputs, feeds, seed=0):
    rng, env = np.random.default_rng(seed), {}
    for n in nodes:
        if   n.op == "input":  env[n] = feeds[n.name]
        elif n.op == "const":  env[n] = n.attrs["value"]
        elif n.op == "shape":  env[n] = np.array(env[n.inputs[0]].shape)
        elif n.op == "random": env[n] = rng.standard_normal(n.attrs["shape"])
        else:                  env[n] = EVAL[n.op](*[env[i] for i in n.inputs])
    return [env[o] for o in outputs]

def dump(nodes, title):
    print(f"--- {title}: {len(nodes)} nodes ---")
    for n in nodes:
        print(f"  {n.name:>6} = {n.op}({', '.join(i.name for i in n.inputs)})")

# ------------------------- 构造一个模型 -------------------------
def C(name, v):
    a = np.asarray(v)
    return Node("const", attrs={"value": a.astype(np.float32) if a.dtype.kind == "f" else a},
                name=name)

x     = Node("input", attrs={"shape": (None, 8)}, name="x")     # batch 维动态
W     = C("W", np.random.randn(4, 8))
half  = C("half", 0.5)
Wt    = Node("transpose", [W], name="Wt")
Ws    = Node("mul", [Wt, half], name="Ws")                      # 值常量子图
y     = Node("matmul", [x, Ws], name="y")
b     = C("b", np.random.randn(4))
one   = C("one", 1.0)
b1    = Node("add", [b, one], name="b1")                        # 值常量子图
y2    = Node("add", [y, b1], name="y2")

s     = Node("shape", [x], name="s")                            # 不是常量（含 None）
idx1  = C("idx1", 1)
feat  = Node("gather", [s, idx1], name="feat")                  # 部分形状常量 → 8

big_s = C("big_s", [512, 512])
zero  = C("zero", 0.0)
big   = Node("broadcast_to", [zero, big_s], name="big")         # 能折但不该折
noise = Node("random", attrs={"shape": (4,)}, name="noise")     # 不纯
nz    = Node("mul", [noise, zero], name="nz")
out   = Node("add", [y2, nz], name="out")

nodes   = [x, W, half, Wt, Ws, y, b, one, b1, y2, s, idx1, feat,
           big_s, zero, big, noise, nz, out]
outputs = [out, feat, big]

feeds = {"x": np.random.randn(3, 8).astype(np.float32)}
ref = run(nodes, outputs, feeds)
dump(nodes, "before")

nodes = fold_constants(nodes, outputs)
dump(nodes, "after")

res = run(nodes, outputs, feeds)
print("all close:", all(np.allclose(a, b) for a, b in zip(ref, res)))
print("feat folded to:", feat.attrs.get("value"))
```

折叠后的输出（节点数从 19 降到 12）：

```
--- after: 12 nodes ---
       x = input()
      Ws = const()                     ← Transpose + Mul 合并为一个常量；W、half、Wt 被 DCE
       y = matmul(x, Ws)
      b1 = const()                     ← b + 1 被折叠
      y2 = add(y, b1)
    feat = const()                     ← Gather(Shape(x), 1)：batch 维动态，但第 1 维是 8
   big_s = const()
    zero = const()
     big = broadcast_to(zero, big_s)   ← 26 万元素超过阈值，保留扁平包装
   noise = random()                    ← 不纯，保留
      nz = mul(noise, zero)
     out = add(y2, nz)
all close: True
feat folded to: 8
```

几个值得注意的细节：

1. **`Wt` 没有被单独保存**：它不是边界节点，只有 `Ws` 被写回，这是"只替换边界 + DCE"的效果；
2. **`Shape(x)` 不是常量，`Gather(Shape(x), 1)` 却是**：这是部分形状常量。如果只做值折叠，这类胶水计算会原样保留；
3. **`big` 被保留**：语义上可以折叠，但按宜家原则不该折叠；
4. **`noise * 0` 没有被化简为 0**：常量折叠只看输入是否全为常量，而 `noise` 不是。要做 `x * 0 → 0` 需要代数化简，而且必须处理 `NaN * 0 = NaN`、`inf * 0 = NaN` 的语义，所以严谨的编译器默认不做这条化简，或只在 fast-math 下开启。这也说明了为什么工业实现总是把常量折叠和代数化简组合使用，并对化简规则十分谨慎。

**扩展练习**：

- 加一个 Conv-BN 改写 pass，体会"先制造常量子图，再折叠"；
- 实现 `(x + c1) + c2 → x + (c1 + c2)` 的重结合，只对整数类型开启；
- 把 `fold_constants` 改成返回一个 `transform_params` 函数（加载期提升版本），对比两种做法的模型大小与加载时间；
- 移植到 `torch.fx`：遍历 `gm.graph.nodes`，把 `get_attr` 视为常量、`placeholder` 视为墨水源，边界结果用 `register_buffer` 写回，最后调用 `eliminate_dead_code()` 和 `recompile()`。

---

## 十、排查清单

**Q1：明明是常量，为什么没被折叠？** 按顺序检查：

1. 权重是否真的成了常量？TVM 需要 `bind_params_by_name` / `BindParams`；PyTorch 需要 `freeze` 或 `config.freezing = True`；
2. 输入形状是否声明为静态？导出时是否用了 dynamic axes？
3. 算子是否被标记为有状态或不纯？
4. 是否超过了体积阈值，或者属于放大型算子？
5. 折叠器是否支持该算子？自定义算子 (custom op) 往往没有可用于求值的 CPU kernel。

**Q2：折叠后模型反而变大了？**

检查 `Expand`、`Tile`、`ConstantOfShape`、`DequantizeLinear`、解压 `Convert` 是否被折叠，用 Netron 对比折叠前后最大的几个 initializer。

**Q3：折叠后精度对不上？**

检查编译期求值的精度是否与目标设备一致（fp16 / bf16、flush-to-zero、超越函数实现），以及量化节点是否被误折叠，导致后端选择了不同的 kernel。

**Q4：编译特别慢，或者看到常量折叠耗时过长的警告？**

大矩阵乘或大卷积被放在参考解释器上求值了。可以改为加载期提升（`LiftTransformParams`、`split_const_subgraphs`、IREE initializer），或者改用 JIT 求值。

---

## 结语

回顾本文的四个比喻：

- **Excel 表格**说明要做什么：不依赖用户输入的单元格，可以提前算成数字；
- **墨水扩散**说明怎么识别：从所有非确定性源出发做可达性分析，没被染色的就是常量。在此基础上，SCCP 处理控制流，形状常量和符号常量进一步扩大识别范围；
- **宜家家具**说明该不该折叠：组装好的柜子省了顾客的力气，但运费和仓储可能更贵。体积阈值、量化模式保护都源于这一权衡；
- **面馆备菜**说明什么时候算：编译期、加载期、运行期各有代价，大模型时代加载期提升越来越常用。

TVM 的 `FoldConstant`、XLA 的 `HloEvaluator`、Grappler 的形状物化、OpenVINO 的解压保护、PyTorch 的 freezing、MLIR 的 `fold()` 钩子、IREE 的 JIT 求值，实现方式各不相同，但都在处理识别、权衡、求值、写回这几个问题。带着这些问题去读源码，就比较容易看清每一段代码在做什么。