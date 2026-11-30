# 形状传播：深度学习编译器的"量尺"

> 从"这个张量有多大"出发，理解编译器如何在不运行模型的情况下推导出每个中间结果的形状，以及 TVM、MLIR、XLA、PyTorch 2、ONNX、TensorRT 各自的做法。

---

## 目录

1. 从一个装修故事说起
2. 基本概念
3. 静态形状传播
4. 信息的清晰度：形状格
5. 动态形状：从算术到代数
6. 数据依赖形状
7. 主流编译器的实现
8. 形状信息如何驱动优化
9. 动手实现一个迷你符号形状传播器
10. 工程上的坑与经验
11. 总结

---

## 1. 从一个装修故事说起

假设你要给新房装水管。一个靠谱的水管工不会扛着一卷管子直接开干，而是先拿图纸量好：进水口直径 20mm，经过一个三通变成两路 15mm，再经过一个变径接头变成 10mm 接到水龙头。量完以后，他知道要买哪些尺寸的管件，知道哪里会接不上，也知道总共要多少材料。

深度学习编译器面对一张神经网络时也在做同样的事情：

- **管子**是张量（Tensor），**直径**是张量的形状（Shape）；
- **三通、变径接头**是各种算子（Operator），比如卷积、矩阵乘、reshape；
- **量尺寸的过程**就是形状传播（Shape Propagation）。

它的定义很简单：**已知输入张量的形状，根据每个算子的形状规则，沿着计算图把所有中间张量和输出张量的形状推导出来。**

为什么不直接跑一遍模型看看形状？因为编译发生在运行之前。编译器需要提前知道形状，才能做这些事：

| 需求 | 形状信息的作用 | 水管类比 |
|---|---|---|
| 内存规划（Memory Planning） | 提前算好每块缓冲区多大、何时可以复用 | 提前算好买多少米管子 |
| 算子融合（Operator Fusion） | 判断两个算子的迭代空间能否合并 | 判断两段管子能否一体成型 |
| 代码生成（Code Generation） | 决定循环边界、分块（Tiling）大小、向量化宽度 | 决定用多大的扳手 |
| 错误检查 | 在编译期发现维度不匹配 | 在开工前发现 20mm 接不上 15mm |
| 布局变换（Layout Transformation） | 选择 NCHW / NHWC 等内存排布 | 决定管子走墙内还是走地面 |

没有形状信息，编译器就只能生成"万能但慢"的代码。

---

## 2. 基本概念

先统一几个术语。

**张量（Tensor）**：多维数组。一个 `float32` 类型、形状为 `(8, 3, 224, 224)` 的张量，可以看作 8 张 3 通道、224×224 的图片。

**形状（Shape）**：每个维度的长度组成的元组，例如 `(8, 3, 224, 224)`。

**秩（Rank）**：维度的个数，上例的秩是 4。注意它不是线性代数里矩阵的秩。

**维度（Dimension）**：形状中的某一项，例如第 0 维长度为 8。

**元素类型（Element Type / dtype）**：`float32`、`int8` 等。形状传播通常和元素类型推断一起完成，两者合起来常被称为类型推断（Type Inference）。在 MLIR、TVM 里，`tensor<8x3x224x224xf32>` 就是一个包含形状和元素类型的完整类型。

**形状推断（Shape Inference）与形状传播（Shape Propagation）**：两个词经常混用。如果要细分：

- 形状推断偏重**单个算子**：给定输入形状，求输出形状；
- 形状传播偏重**整张图**：把单个算子的推断规则串起来，沿着图一路推下去。

本文不严格区分两者。

**静态形状（Static Shape）**：编译期每个维度都是确定的整数，例如 `(8, 3, 224, 224)`。

**动态形状（Dynamic Shape）**：某些维度在编译期未知，运行时才确定，例如 NLP 模型中的序列长度。

**符号形状（Symbolic Shape）**：用符号代替未知维度，例如 `(B, S, 768)`。它是处理动态形状最重要的工具。

---

## 3. 静态形状传播

### 3.1 计算图与拓扑序

神经网络在编译器里通常表示为计算图（Computational Graph），它是编译器的一种中间表示（Intermediate Representation, IR）：

- 节点是算子；
- 边是张量；
- 整张图是一个有向无环图（Directed Acyclic Graph, DAG），控制流的情况后面再讨论。

形状传播最朴素的做法只有两步：

1. 对计算图做拓扑排序（Topological Sort），保证处理每个节点时，它的所有输入都已经推导完毕；
2. 按顺序对每个节点调用它的形状函数（Shape Function）。

**形状函数**是每个算子自带的一条"换算公式"：输入是若干输入形状（以及算子属性，如 stride、padding），输出是输出形状。编译器框架的扩展性大多体现在这里：新增一个算子，就要为它注册一个形状函数。

### 3.2 常见算子的形状规则

| 算子 | 规则 | 例子 |
|---|---|---|
| 逐元素（Elementwise），如 ReLU | 输出 = 输入 | `(8,64)` → `(8,64)` |
| 广播（Broadcasting）二元运算，如 Add | 右对齐，每一维要么相等，要么其中一个为 1 | `(8,1,5)` + `(3,1)` → `(8,3,5)` |
| 矩阵乘（MatMul） | `(..., m, k) @ (..., k, n)` → `(..., m, n)`，batch 维做广播 | `(2,8,64)@(64,32)` → `(2,8,32)` |
| 卷积（Convolution） | `H_out = ⌊(H + 2p − d·(k−1) − 1) / s⌋ + 1` | 224, k=7, s=2, p=3 → 112 |
| 池化（Pooling） | 同卷积公式，但通道数不变 | `(8,64,112,112)` → `(8,64,56,56)` |
| 重排（Reshape） | 元素总数不变，`-1` 由其他维度反推 | `(8,768)` → `(8,12,-1)` = `(8,12,64)` |
| 转置（Transpose） | 按 perm 重排维度 | `(B,S,H,D)`, perm=(0,2,1,3) → `(B,H,S,D)` |
| 拼接（Concat） | 拼接轴相加，其余维度必须相等 | `(4,10)` ⊕ `(4,6)` 沿 axis=1 → `(4,16)` |
| 归约（Reduce），如 Sum | 被归约的轴消失，或在 keepdims 时变成 1 | `(8,64,7,7)` 沿 (2,3) → `(8,64)` |
| 切片（Slice） | `⌈(end − start) / step⌉` | `x[2:10:3]` → 长度 3 |

广播规则值得多说一句，可以把它想成**对齐两把尺子**：两个形状从右往左一位一位比较。长度为 1 的维度就像一根可以无限复制的牙签，能自动拉伸成对方的长度；两边都不为 1 且不相等，就报错。

```
A:      8 x 1 x 5
B:          3 x 1
-----------------
Out:    8 x 3 x 5
```

### 3.3 一次完整推导

以一个迷你 CNN 分类器为例，输入是 `(8, 3, 224, 224)`：

```
x       : (8, 3, 224, 224)
conv1   : Conv2d(3→64, k=7, s=2, p=3)
          H_out = ⌊(224 + 6 − 6 − 1)/2⌋ + 1 = ⌊223/2⌋ + 1 = 112
          → (8, 64, 112, 112)
pool1   : MaxPool(k=3, s=2, p=1)
          H_out = ⌊(112 + 2 − 2 − 1)/2⌋ + 1 = 56
          → (8, 64, 56, 56)
gap     : GlobalAvgPool → (8, 64, 1, 1)
flat    : Flatten       → (8, 64)
fc      : Linear(64→1000)，即 x @ Wᵀ，W 的形状是 (1000, 64)
          检查 64 == 64 ✓ → (8, 1000)
```

在这个过程中，编译器顺手完成了几件事：

- **校验**：`fc` 的 64 和 `flat` 的 64 匹配；
- **内存**：`conv1` 的输出有 8×64×112×112×4 B ≈ 25.7 MB；
- **调度**：`conv1` 的输出空间是 112×112，适合按 16×16 或 32×32 分块。

对于全静态形状，形状传播只是一遍拓扑遍历，非常简单。真正的挑战来自后面几节。

---

## 4. 信息的清晰度：形状格

### 4.1 像侦探一样逐步缩小范围

现实中，编译器拿到的形状信息往往是不完整的，比如 ONNX 模型的某个输入只标注了"4 维"。我们可以把对一个张量形状的了解程度分成几个等级：

```
            ⊤  完全未知              tensor<*xf32>        "不知道嫌疑人是谁"
            │
       秩已知，维度未知               tensor<?x?x?x?xf32>  "知道是个成年人"
            │
       部分维度已知                   tensor<?x3x224x224>  "知道身高 1 米 8"
            │
       完全已知                       tensor<8x3x224x224>  "知道身份证号"
            │
            ⊥  矛盾（不可能的形状）                        "证据互相冲突"
```

这种按信息量排列的偏序结构，在程序分析中叫做格（Lattice）。形状传播本质上是一种数据流分析（Data-Flow Analysis），每一步都让信息变得更具体，也就是在格上向下走。

### 4.2 控制流：合并两条路的信息

当图里有条件分支（If）时，输出形状来自两个分支之一。编译器需要把两条路的信息合并（Join）：

```
then 分支输出: (8, 128)
else 分支输出: (8, 256)
合并结果     : (8, ?)     ← 第 0 维一致，保留；第 1 维冲突，退化为未知
```

类比：两位证人一个说嫌疑人穿红衣服，一个说穿蓝衣服，但都说他 1 米 8。那么能确定的只有身高。

### 4.3 循环：不动点与加宽

循环（While Loop）更麻烦。设想一个在循环里不断拼接的张量：

```python
x = zeros(1, 16)
while cond:
    x = concat([x, y], axis=0)   # 每轮第 0 维增加
```

第一轮推出 `(1,16)`，第二轮 `(2,16)`，第三轮 `(3,16)`……永远不会收敛。编译器的解决办法是迭代到不动点（Fixed Point）：发现某一维在迭代中不断变化，就把它直接加宽（Widening）成 `?`，得到 `(?, 16)`。之后再迭代一次，结果不变，于是收敛。

TensorFlow 1.x 的 `tf.while_loop` 中的 `shape_invariants` 参数就是让用户手动声明这种"循环不变形状"。如果不声明，循环变量形状一变就会报错。

### 4.4 反向推断

信息不一定只能从输入流向输出。例如：

- `reshape(x, [-1, 64])` 已知输出是 `(32, 64)`，可以反推 `x` 的元素数是 2048；
- `add(a, b)` 已知 `a` 是 `(8, ?)`、`b` 是 `(?, 128)`，且不允许广播，则两者都可以被细化为 `(8, 128)`。

这种前向推断（Forward Inference）与反向推断（Backward Inference）结合的方式，在 TVM Relay 的类型推断中体现得最明显：它把形状约束当作方程，通过合一（Unification）求解，信息可以双向流动。

---

## 5. 动态形状：从算术到代数

### 5.1 为什么需要动态形状

- **NLP**：每个请求的句子长度不同；
- **推理服务**：batch size 随流量变化；
- **检测与分割**：输入图片分辨率不同，检测出的框数也不同；
- **LLM 推理**：KV Cache 长度每生成一个 token 就加 1。

如果每遇到一个新形状就重新编译一次，编译时间会远远超过运行时间。

### 5.2 符号形状：用代数代替算术

做菜的类比很直观：

- **静态形状**像一份写死了"4 人份"的菜谱：鸡蛋 4 个，面粉 200 克；
- **符号形状**像一份"n 人份"的菜谱：鸡蛋 n 个，面粉 50n 克。拿到人数后代入即可，不需要重写菜谱。

用符号推导一遍 Transformer 自注意力：

```
x           : (B, S, 768)
q = x @ Wq  : (B, S, 768)
q4 = reshape(q, (B, S, 12, -1))
            : -1 = (B·S·768) / (B·S·12) = 64  →  (B, S, 12, 64)
qh = transpose(0,2,1,3)        : (B, 12, S, 64)
kt = transpose(k4, 0,2,3,1)    : (B, 12, 64, S)
score = qh @ kt                : (B, 12, S, S)     ← 注意 S²
ctx = softmax(score) @ vh      : (B, 12, S, 64)
out = reshape(transpose(ctx), (B, S, -1)) : (B, S, 768)
```

这样，编译器在不知道 B 和 S 具体取值的情况下就能得出几个结论：

1. `score` 的内存是 `48·B·S²` 字节，随序列长度平方增长，这正是 FlashAttention 要解决的问题；
2. `q`、`k`、`v`、`out` 的形状**符号上相等**，所以它们的缓冲区可以互相复用；
3. reshape 中的 `-1` 被化简成了常数 64，所以后续的 kernel 可以针对 `head_dim = 64` 特化（Specialization）。

### 5.3 符号运算的难点

从算术换到代数后，判断两个量是否相等就不再简单了。

**(1) 等价判断。** `(S + 1) − 1` 和 `S` 相等吗？`B·S/S` 等于 `B` 吗？`⌊(2S)/2⌋` 等于 `S` 吗？编译器需要一个符号化简器。PyTorch Inductor 和不少 MLIR 项目直接使用 SymPy；TVM 有自己的 `arith::Analyzer`，支持区间分析和整除推理；XLA 和 MLIR 常用仿射表达式（Affine Expression）。

**(2) 广播中的"1"。** 这是一个经典陷阱：`(S,) + (T,)` 的结果是什么？

- 如果 `S == T`，结果是 `(S,)`；
- 如果 `S == 1`，结果是 `(T,)`；
- 如果 `T == 1`，结果是 `(S,)`；
- 否则报错。

符号本身不知道自己是不是 1。PyTorch 2 的应对方法叫 **0/1 特化（0/1 Specialization）**：假设动态维度不会是 0 或 1，遇到这两个值就单独编译一份。这样广播语义就变得确定了。

**(3) 整除与取整。** 卷积输出 `⌊(H − 1)/2⌋ + 1` 中的 floor 让表达式难以继续化简；`reshape((S,), (2, -1))` 要求 S 必须是偶数，否则非法。

### 5.4 约束与守卫

推导过程中，有些等式在编译期无法证明，比如两个输入 `(B, S, 768)` 和 `(B, T, 768)` 相加，就要求 `S == T`。编译器有两种选择：

- **悲观**：报错，要求用户保证；
- **乐观**：假设 `S == T`，在生成的代码前插入一个守卫（Guard）。运行时检查这个条件，不满足就回退或者重编译（Recompilation）。

守卫就像食品包装上的"保质期"标签：这份编译好的代码只在标签条件成立时有效。PyTorch 2 的整个动态形状机制都建立在守卫之上。

---

## 6. 数据依赖形状

到目前为止，形状虽然未知，但至少由**输入的形状**决定。还有一类更难的情况：输出形状由**输入的数值**决定，这叫数据依赖形状（Data-Dependent Shape）。

```python
idx  = torch.nonzero(mask)        # (?, 2)  ? = mask 中非零元素个数
uniq = torch.unique(labels)       # (?,)
sel  = x[mask]                    # (?, D)
n    = int(t.item()); y = x[:n]   # 由某个张量的值决定
keep = nms(boxes, scores)         # 检测框经过 NMS 后的个数
```

这就像拆快递：不拆开箱子，你无法知道里面有几件东西。

常见的处理手段有这几种：

1. **引入新符号**：PyTorch 中叫无支撑符号整数（Unbacked SymInt），通常记作 `u0`、`u1`。所谓"无支撑"，是指它连一个用于推测的示例值都没有。用户可以用 `torch._check(u0 > 0)` 提供额外的约束。
2. **上界与填充**：如果知道输出最多 N 个元素，就分配 N 个元素的空间，再附带一个真实长度。这就是 XLA 的有界动态（Bounded Dynamism），形状写作 `f32[<=100, 4]`，它非常适合 TPU 这种偏好静态形状的硬件。
3. **显式断言**：TVM Relax 提供 `R.match_cast`，在运行时把未知形状"捕获"成一个新符号，此后的推导就可以继续用这个符号。
4. **图切分**：TensorRT、ONNX Runtime 等会在这类算子处把图切开，前一段算完、拿到真实形状后再执行后一段。

---

## 7. 主流编译器的实现

### 7.1 ONNX：形状函数随算子定义一起注册

ONNX 在每个算子的定义（OpSchema）中附带一个 `TypeAndShapeInferenceFunction`。动态维度既可以用 `dim_param`（字符串符号，例如 `"batch"`）表示，也可以干脆留空。

```python
import onnx
from onnx import shape_inference

model = onnx.load("model.onnx")
inferred = shape_inference.infer_shapes(model, strict_mode=True)
for vi in inferred.graph.value_info:
    print(vi.name, vi.type.tensor_type.shape)
```

官方推断器的符号能力较弱，遇到 `Reshape` 的 shape 来自另一个张量这类情况时，常常只能得到未知维度。ONNX Runtime 因此提供了一个基于 SymPy 的增强版 `symbolic_shape_infer.py`，TensorRT 和 ORT 的优化流程经常依赖它。

### 7.2 TVM：从类型关系到一等公民的符号形状

**Relay** 把形状当作类型的一部分，用类型关系（Type Relation）描述算子的约束。类型推断器收集所有关系后，通过合一统一求解，所以支持双向推断：

```cpp
// 简化自 TVM 的 BroadcastRel
bool BroadcastRel(const Array<Type>& types, int num_inputs,
                  const Attrs& attrs, const TypeReporter& reporter) {
  // types = [lhs, rhs, out]
  if (auto* t0 = types[0].as<TensorTypeNode>())
    if (auto* t1 = types[1].as<TensorTypeNode>()) {
      reporter->Assign(types[2], ConcreteBroadcast(GetRef<TensorType>(t0),
                                                    GetRef<TensorType>(t1),
                                                    t0->dtype));
      return true;
    }
  return false;   // 信息不足，稍后再试
}
```

Relay 对动态形状的支持比较粗糙。未知维度用 `Any` 表示，而 `Any` 和 `Any` 之间没有任何关系，编译器连"两个未知维度相等"都表达不了。运行时还需要用 `register_shape_func` 注册额外的形状函数，交给 Relay VM 在运行时计算形状。

**Relax**（TVM Unity）正是为解决这个问题而设计的。它用结构信息（StructInfo）描述张量，维度是 TIR 的符号表达式，符号可以跨算子、跨函数共享：

```python
from tvm.script import relax as R

@R.function
def attn_proj(x: R.Tensor(("n", 768), "float32"),
              w: R.Tensor((768, 3072), "float32")):
    y = R.matmul(x, w)        # 自动推导为 R.Tensor((n, 3072), "float32")
    z = R.reshape(y, (-1, 12, 256))   # 推导为 (n, 12, 256)
    return z
```

每个算子通过 `FInferStructInfo` 属性注册推导逻辑；`R.match_cast` 用于数据依赖场景。符号形状一直保留到 TIR 阶段，因此可以生成对 `n` 参数化的 kernel，内存规划也能基于符号表达式做复用。

### 7.3 MLIR：类型系统 + 接口 + 专门的形状方言

MLIR 把形状直接写进类型：

```mlir
tensor<8x3x224x224xf32>   // 静态
tensor<?x768xf32>         // 秩已知，第 0 维动态
tensor<*xf32>             // 秩未知（Unranked）
```

它的形状推断能力由几个接口（Interface）提供：

- `InferTypeOpInterface` / `InferShapedTypeOpInterface`：在构建算子时推出返回类型，对应 `inferReturnTypes` 和 `inferReturnTypeComponents`；
- `ReifyRankedShapedTypeOpInterface`：具化（Reification），也就是生成**在运行时计算形状的 IR**，用于动态形状的代码生成。

MLIR 的 Toy 教程第 4 章是理解形状传播的绝佳入门材料。每个算子实现一个 `inferShapes()`，再由一个基于工作表（Worklist）的 Pass 不断挑出"所有输入形状都已知"的算子进行推导，这就是第 3 节拓扑序算法的增量版：

```cpp
void TransposeOp::inferShapes() {
  auto arrayTy = llvm::cast<RankedTensorType>(getOperand().getType());
  SmallVector<int64_t, 2> dims(llvm::reverse(arrayTy.getShape()));
  getResult().setType(RankedTensorType::get(dims, arrayTy.getElementType()));
}
```

对于动态形状，MLIR 提供了 `shape` 方言（Dialect），把形状计算本身表示成 IR，并且把约束和计算分开：

```mlir
%s0 = shape.shape_of %a : tensor<?x?xf32> -> tensor<2xindex>
%s1 = shape.shape_of %b : tensor<?x?xf32> -> tensor<2xindex>
%w  = shape.cstr_broadcastable %s0, %s1 : tensor<2xindex>, tensor<2xindex>
%r  = shape.assuming %w -> (tensor<?x?xf32>) {
  ...   // 在"可广播"这一前提成立时执行计算
}
```

`cstr_broadcastable` 加上 `assuming` 正是第 5.4 节中守卫思想的 IR 化。此外，StableHLO 提供 `stablehlo-refine-shapes` Pass，在已知部分输入形状后把整个程序中的 `?` 尽量细化为常数。阿里的 BladeDISC、Google 的 IREE 等动态形状编译器都建立在这套机制之上。

### 7.4 XLA / JAX：偏爱静态，谨慎地开放动态

XLA 的 `ShapeInference` 模块为每种 HLO 指令提供推导函数，例如 `InferBinaryOpShape`、`InferConvolveShape`。它的设计哲学是**以静态形状为主**，因为 TPU 的脉动阵列（Systolic Array）非常依赖编译期确定的尺寸。

- **JAX** 默认按具体形状追踪（Tracing）。形状一变，`jit` 就重新编译一次，这本质上就是形状特化加缓存。
- **有界动态**：`f32[<=128, 768]` 表示第 0 维最多为 128。`DynamicPadder` Pass 会把这类张量填充到上界，并用掩码保证语义正确。
- **形状多态（Shape Polymorphism）**：`jax.export` 支持导出带符号维度的程序：

```python
import jax, jax.numpy as jnp
from jax import export

b, = export.symbolic_shape("b")
f = lambda x: jnp.tanh(x @ jnp.ones((768, 256)))
exp = export.export(jax.jit(f))(jax.ShapeDtypeStruct((b, 768), jnp.float32))
print(exp.out_avals)   # (ShapedArray(float32[b,256]),)
```

### 7.5 PyTorch 2：FakeTensor + SymInt + 守卫

PyTorch 2 的形状传播是"借用 eager 执行"的路线，设计非常巧妙。

**(1) 元张量（Meta Tensor）与伪张量（FakeTensor）**：只带形状、类型和设备信息，不分配真实内存的张量。用它"运行"模型，就能得到所有形状：

```python
import torch
x = torch.empty(8, 3, 224, 224, device="meta")
conv = torch.nn.Conv2d(3, 64, 7, stride=2, padding=3).to("meta")
print(conv(x).shape)   # torch.Size([8, 64, 112, 112])，几乎不耗时
```

每个算子的形状函数叫 Meta Kernel，位于 `torch/_meta_registrations.py` 和 `torch/_refs`。它们本质上就是 Python 写的形状函数。

**(2) 符号整数（SymInt）与形状环境（ShapeEnv）**：开启动态形状后，`x.size(0)` 返回的不再是 `int`，而是一个 SymInt，内部包着一个 SymPy 表达式，例如 `s0`。`ShapeEnv` 负责管理所有符号、化简表达式、记录守卫。

**(3) 守卫**：Dynamo 追踪时遇到依赖形状的分支，比如 `if x.size(0) > 16:`，会利用当前示例值做出判断，并记下守卫 `s0 > 16`。下次调用时，如果守卫不成立，就触发重编译。

**(4) 几个工程细节**：

- **鸭子尺寸（Duck Sizing）**：示例值相同的两个维度，会被假定为同一个符号，以减少符号数量；
- **0/1 特化**：见 5.3 节；
- **自动动态（Automatic Dynamic）**：第一次按静态形状编译；发现某个维度变化后，下次自动把它标记为动态。也可以用 `torch._dynamo.mark_dynamic(x, 0)` 显式声明。

```python
@torch.compile(dynamic=True)
def f(x):
    return x.view(x.size(0), -1, 64).softmax(-1)
# 设置 TORCH_LOGS="dynamic,guards" 可以看到符号的创建过程和生成的守卫
```

到了 Inductor 阶段，SymPy 表达式会一路流入生成的 Triton / C++ 代码，作为循环边界和索引计算的参数。

此外，`torch.fx.passes.shape_prop.ShapeProp` 是 FX 图上的一个简单形状传播工具。它需要真实的示例输入，适合做图分析和调试。

### 7.6 TensorRT：用优化配置框定范围

TensorRT 的动态形状需要用户提供优化配置（Optimization Profile），也就是每个输入的最小、最优、最大形状：

```python
profile = builder.create_optimization_profile()
profile.set_shape("input", min=(1, 3, 224, 224),
                           opt=(8, 3, 224, 224),
                           max=(32, 3, 224, 224))
config.add_optimization_profile(profile)
```

构建引擎时，TensorRT 在 `[min, max]` 区间内传播形状，用 `max` 规划内存，用 `opt` 挑选最快的 kernel。图中计算形状的部分（`IShapeLayer` 以及 shape tensor）会被单独识别出来，放在主机端执行。

### 7.7 横向对比

| 框架 | 动态维度表示 | 符号能否共享 | 符号化简 | 数据依赖形状 | 运行时形状计算 |
|---|---|---|---|---|---|
| ONNX | `dim_param` / 空 | 名字相同即视为相同 | 弱（ORT 工具用 SymPy） | 未知维度 | 由运行时负责 |
| TVM Relay | `Any` | 否 | 弱 | `Any` | VM 中的 shape func |
| TVM Relax | TIR 符号变量 | 是 | `arith::Analyzer` | `match_cast` | 编译生成 |
| MLIR | `?` + shape 方言 | 通过 SSA 值共享 | 仿射 / 自定义 | 引入 `?` | reify 接口 |
| XLA / JAX | `<=N` 上界、符号维度 | 是（export） | 内建 | 有界动态 + 填充 | 填充 + 掩码 |
| PyTorch 2 | SymInt (SymPy) | 是（含鸭子尺寸） | SymPy | Unbacked SymInt | 守卫 + 重编译 |
| TensorRT | `-1` + Profile | 有限 | 内建 | 插件 / 切图 | Shape Layer |

可以看到一条清晰的演进路线：

**未知维度互不相关（`?` / `Any`）→ 可共享的符号 → 符号 + 约束 + 守卫**

---

## 8. 形状信息如何驱动优化

### 8.1 常量折叠

形状一旦推出来，很多"计算形状的子图"就可以在编译期被常量折叠（Constant Folding）掉。PyTorch 导出的 ONNX 模型里常见这样的模式：

```
Shape(x) → Gather(idx=0) → Unsqueeze → Concat → Reshape
```

如果 `x` 是静态形状，这一串在编译期就能算完，最后只剩下一个 `Reshape`。这种清理通常能让图里的节点数大幅减少。

### 8.2 内存规划

内存规划的核心问题是：哪些缓冲区的生命周期互不重叠，而且大小相容，从而可以共用一块内存？

在符号形状下，即便只知道大小是 `B·S·768·4` 字节，只要两个缓冲区的大小表达式**符号上相等**，就可以安全复用。这正是 Relax 和 Inductor 引入符号形状的重要动机之一。

### 8.3 算子融合

判断两个算子能否融合，需要知道它们的迭代空间是否一致。`(B, S, 768)` 的 Add 和紧随其后的 GELU，形状完全相同，可以融合成一个循环；如果中间夹着一个会改变形状的广播，融合策略就要随之调整。

### 8.4 代码生成与特化

形状信息越具体，生成的代码就越快：

- **全静态**：循环边界全是常数，可以完全展开、精确分块、省掉边界检查；
- **部分静态**，比如 `(?, 768)`：内层维度 768 已知，依然可以针对它向量化和分块，外层维度留成参数；
- **全动态**：只能生成带边界检查的通用代码。

这也是为什么在 5.2 节里，reshape 推出常数 64 很重要：它让 attention kernel 可以针对 `head_dim = 64` 特化。

### 8.5 分桶与填充

在完全动态和完全静态之间，工程上有一个折中方案，叫分桶（Bucketing），类似衣服的 S / M / L 尺码：

- 序列长度为 1~128 的请求，统一填充（Padding）到 128；
- 129~256 的统一填充到 256；
- 以此类推。

每个桶编译一次静态版本，编译次数有限，性能接近静态，代价是一部分填充带来的浪费。TensorRT 的多个 Profile、XLA 的有界动态都是这种思路的变体。

---

## 9. 动手实现一个迷你符号形状传播器

下面用不到一百行 Python 加 SymPy，实现一个支持符号维度、自动推导 `-1`、能记录守卫的形状传播器，基本就是 PyTorch `ShapeEnv` 的极简版。

```python
import sympy as sp
from itertools import zip_longest

class ShapeError(Exception):
    pass

class ShapeEnv:
    """管理符号维度，记录推导中无法静态证明的约束（guards）"""
    def __init__(self):
        self.guards = []

    def sym(self, name):
        # 告诉 SymPy：维度是正整数，这有助于化简
        return sp.Symbol(name, integer=True, positive=True)

    def expect_eq(self, a, b, where):
        diff = sp.simplify(sp.sympify(a) - sp.sympify(b))
        if diff == 0:
            return                                   # 可以证明相等
        if diff.is_number:
            raise ShapeError(f"[{where}] 维度不匹配: {a} vs {b}")  # 可以证明不等
        self.guards.append(sp.Eq(a, b))              # 无法判定 → 运行时检查

def numel(shape):
    return sp.Mul(*shape)

# ---------------- 形状函数（Shape Functions） ----------------
def broadcast(env, a, b):
    out = []
    for x, y in zip_longest(reversed(a), reversed(b), fillvalue=1):
        if x == 1:   out.append(y)
        elif y == 1: out.append(x)
        else:        # 假设符号维度不为 1（0/1 特化）
            env.expect_eq(x, y, "broadcast"); out.append(x)
    return tuple(reversed(out))

def matmul(env, a, b):
    env.expect_eq(a[-1], b[-2], "matmul")
    return broadcast(env, a[:-2], b[:-2]) + (a[-2], b[-1])

def reshape(env, a, target):
    target = list(target)
    if target.count(-1) > 1:
        raise ShapeError("reshape 最多只能有一个 -1")
    if -1 in target:
        known = sp.Mul(*[d for d in target if d != -1])
        inferred = sp.simplify(numel(a) / known)
        if inferred.is_number and not inferred.is_integer:
            raise ShapeError(f"[reshape] {a} 无法整除重排为 {target}")
        target[target.index(-1)] = inferred
    env.expect_eq(numel(a), numel(target), "reshape")
    return tuple(target)

def transpose(env, a, perm):
    return tuple(a[p] for p in perm)

def softmax(env, a):
    return a

def add(env, a, b):
    return broadcast(env, a, b)

def conv2d(env, x, w, stride=1, padding=0, dilation=1):
    n, c, h, wd = x
    o, ci, kh, kw = w
    env.expect_eq(c, ci, "conv2d channels")
    f = lambda i, k: sp.floor((i + 2*padding - dilation*(k - 1) - 1) / stride) + 1
    return (n, o, f(h, kh), f(wd, kw))

OPS = dict(matmul=matmul, reshape=reshape, transpose=transpose,
           softmax=softmax, add=add, conv2d=conv2d)

# ---------------- 图上的传播 ----------------
def propagate(graph, inputs, env):
    shapes = dict(inputs)
    for out, op, args, attrs in graph:      # 假设 graph 已按拓扑序排列
        shapes[out] = OPS[op](env, *[shapes[a] for a in args], **attrs)
        print(f"{out:>6} = {op:<9} -> {shapes[out]}")
    return shapes
```

用它推导一遍多头注意力：

```python
env = ShapeEnv()
B, S = env.sym("B"), env.sym("S")
inputs = {"x": (B, S, 768), "Wq": (768, 768), "Wk": (768, 768), "Wv": (768, 768)}

graph = [
    ("q",     "matmul",    ["x", "Wq"], {}),
    ("k",     "matmul",    ["x", "Wk"], {}),
    ("v",     "matmul",    ["x", "Wv"], {}),
    ("q4",    "reshape",   ["q"],  {"target": (B, S, 12, -1)}),
    ("k4",    "reshape",   ["k"],  {"target": (B, S, 12, -1)}),
    ("v4",    "reshape",   ["v"],  {"target": (B, S, 12, -1)}),
    ("qh",    "transpose", ["q4"], {"perm": (0, 2, 1, 3)}),
    ("kt",    "transpose", ["k4"], {"perm": (0, 2, 3, 1)}),
    ("vh",    "transpose", ["v4"], {"perm": (0, 2, 1, 3)}),
    ("score", "matmul",    ["qh", "kt"], {}),
    ("prob",  "softmax",   ["score"], {}),
    ("ctx",   "matmul",    ["prob", "vh"], {}),
    ("ctx_t", "transpose", ["ctx"], {"perm": (0, 2, 1, 3)}),
    ("out",   "reshape",   ["ctx_t"], {"target": (B, S, -1)}),
]
shapes = propagate(graph, inputs, env)
print("score 内存(bytes):", numel(shapes["score"]) * 4)
```

输出：

```
     q = matmul    -> (B, S, 768)
     k = matmul    -> (B, S, 768)
     v = matmul    -> (B, S, 768)
    q4 = reshape   -> (B, S, 12, 64)
    k4 = reshape   -> (B, S, 12, 64)
    v4 = reshape   -> (B, S, 12, 64)
    qh = transpose -> (B, 12, S, 64)
    kt = transpose -> (B, 12, 64, S)
    vh = transpose -> (B, 12, S, 64)
 score = matmul    -> (B, 12, S, S)
  prob = softmax   -> (B, 12, S, S)
   ctx = matmul    -> (B, 12, S, 64)
 ctx_t = transpose -> (B, S, 12, 64)
   out = reshape   -> (B, S, 768)
score 内存(bytes): 48*B*S**2
```

再试两个边界情况：

```python
env2 = ShapeEnv()
B, S, T = env2.sym("B"), env2.sym("S"), env2.sym("T")
add(env2, (B, S, 768), (B, T, 768))
print(env2.guards)          # [Eq(S, T)]  ← 无法证明，生成守卫

matmul(env2, (B, S, 768), (512, 768))
# ShapeError: [matmul] 维度不匹配: 768 vs 512  ← 编译期就能发现的错误
```

这一百行代码已经包含了工业级实现的骨架：**形状函数注册表、拓扑序传播、符号化简、可证明 / 可证伪 / 需守卫的三分法，以及 0/1 特化假设**。

真正的系统还需要处理控制流的合并与不动点、数据依赖符号、守卫的去重与化简、整除性推理等问题，但核心思想不变。

---

## 10. 工程上的坑与经验

1. **守卫爆炸与重编译风暴**：每个形状相关的 Python 分支都可能产生守卫。守卫太多会让检查本身变慢，太严格又会频繁重编译。PyTorch 默认限制同一函数的重编译次数（`torch._dynamo.config.recompile_limit`，旧版本中叫 `cache_size_limit`）。超出上限后就回退到 eager 执行。

2. **符号化简不完备**：带 floor、mod 的表达式往往无法化简成规范形式，两个本质相等的形状可能被判为"不知道是否相等"。这会导致本可以复用的缓冲区无法复用，本可以融合的算子不能融合。

3. **广播中的 1 是万恶之源**：动态维度恰好等于 1 时，语义会改变。需要特化处理，或者生成兼容两种情况的代码。

4. **reshape 的连锁反应**：一个 `reshape(x, (-1, 64))` 会把维度的"乘积关系"引入系统。例如 `S·12` 这样的复合维度出现后，后面的推理和化简都会变得更难。

5. **形状计算与数据计算的分离**：在 GPU 上，形状计算应该在主机端（Host）完成。如果形状计算被放进 GPU kernel，再同步回 CPU 去决定下一个 kernel 的启动参数，就会引入昂贵的设备同步。BladeDISC、TensorRT、Relax 都会显式地把形状子图划分到 host 侧。

6. **导出格式的信息丢失**：从 PyTorch 导出 ONNX 时，符号之间的关系常常丢失。例如两个输入的 batch 维本来相同，导出后变成了两个互不相关的 `dim_param`，导致下游编译器无法做复用和融合。用 `dynamic_axes` 给它们取同一个名字可以缓解这个问题。

7. **调试技巧**：

   - PyTorch：`TORCH_LOGS="dynamic,guards,recompiles"`
   - TVM：`print(mod)` 查看每个 binding 上的 StructInfo
   - MLIR：`--mlir-print-ir-after-all`，观察 `?` 何时被细化成常数
   - ONNX：用 Netron 打开推断后的模型，逐个节点检查形状

---

## 11. 总结

形状传播看起来只是"量尺寸"这样的小事，但它是深度学习编译器所有优化的地基：

- **静态形状**时，它是一次按拓扑序调用形状函数的简单遍历；
- **信息不完整**时，它是格上的数据流分析，需要处理合并、不动点和加宽；
- **动态形状**时，它从算术变成代数，需要符号表达式、化简器、约束和守卫；
- **数据依赖形状**时，它要引入新的符号或上界，甚至在运行时把图切开。

各家编译器的选择各有侧重：

| 编译器 | 核心思路 |
|---|---|
| XLA / TPU | 偏爱静态，用有界动态兜底 |
| TensorRT | 用 min / opt / max 框定范围 |
| TVM Relax 与 MLIR | 把符号形状作为 IR 的一等公民 |
| PyTorch 2 | 借用 eager 执行加 SymPy 和守卫，在易用性与性能之间做动态平衡 |

理解了形状传播，你就能看懂很多编译器行为背后的原因：为什么 `torch.compile` 会突然重编译，为什么 ONNX 模型里有一堆 `Shape → Gather → Concat`，为什么 TensorRT 非要你填 min / opt / max。说到底，它们都在回答同一个问题：**在不运行模型之前，我们能对每个张量的大小知道多少，以及如何利用这些知识生成更快的代码。**

---

**延伸阅读**

- MLIR Toy Tutorial, Chapter 4: *Enabling Generic Transformation with Interfaces*
- TVM Relax 论文：*Relax: Composable Abstractions for End-to-End Dynamic Machine Learning*
- PyTorch 文档：*Dynamic Shapes*，以及 `torch/fx/experimental/symbolic_shapes.py` 源码
- XLA 源码：`xla/service/shape_inference.cc`，以及 Dynamic Padder 的相关设计
- BladeDISC 论文：*BladeDISC: Optimizing Dynamic Shape Machine Learning Workloads via Compiler Approach*
- ONNX Runtime：`onnxruntime/python/tools/symbolic_shape_infer.py`