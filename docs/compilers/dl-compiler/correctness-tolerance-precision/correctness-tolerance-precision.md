# 容差之内：深度学习编译器的正确性、验证与本质

> **术语说明**：每个术语首次出现时给出中文与专业英文（如"数值容差（numerical tolerance）"），后文一般沿用中文。文末附参考文献与链接。

## 导言：一个括号

在一门通用编程语言里，下面两行代码是不是同一个程序？

```
(a + b) + c
a + (b + c)
```

对整数，是。对浮点数，**不是**。

取 $a=10^{20}$、$b=-10^{20}$、$c=1$，左边得 0，右边得 1.0。IEEE 754 的浮点加法不满足**结合律**（associativity），而一个承认自己遵守标准的编译器，无权擅自加这个括号。`-ffast-math`（快速数学优化开关）之所以存在，正是为了让程序员**明确签字放弃**这层保护（见 [GCC 关于浮点优化的文档](https://gcc.gnu.org/wiki/FloatingPointMath)）。

深度学习（deep learning, DL）编译器做的第一件事，就是把这个**签字环节**默认省略了。

这篇长文的主题，是它凭什么、付出了什么代价，以及这件事的本质究竟是什么。整体分三层推进：先建立直觉（第 1–4 节），再看清代价与工程应对（第 5–11 节），最后抵达本质（第 12–19 节）。

---

# 第一部分：直觉

## 1. 编译器是函数，而分歧落在三个词上

把编译器看成一个函数是极有用的抽象：

$$\mathcal{C}: P_{\text{src}} \rightarrow P_{\text{tgt}}$$

它要同时满足两条要求：

- **语义保持（semantic preservation，或称正确性 correctness）**：对所有合法输入，目标程序 $P_{\text{tgt}}$ 的 **可观察行为（observable behavior）** 与源程序 $P_{\text{src}}$ 所规定的一致。
- **代价优化（cost optimization）**：在所有语义一致的目标程序里，挑某个 **代价模型（cost model）** 下最优的那个。

这个定义对传统编译器（conventional compiler）和深度学习编译器同样适用。两者的分歧，恰好落在定义里的三个关键词上：

| 关键词 | 传统编译器 | 深度学习编译器 |
| --- | --- | --- |
| **程序**是什么 | 通用语言写的任意程序 | 以张量算子（tensor operator）为节点的**计算图（computation graph / dataflow graph）** |
| **一致**指什么 | 严格遵守**语言标准（language standard）**语义 | 往往允许在**数值容差（numerical tolerance）**内一致 |
| **好**指什么 | 单机执行时间、代码体积 | 吞吐（throughput）、延迟（latency）、显存占用（memory footprint）、能耗，常涉及多设备 |

本文只谈第二行。它的准确定义是把判据从

$$\mathcal{C}(P_{\text{src}})(x) \;=\; P_{\text{tgt}}(x) \qquad \text{（逐位相等，bit-exact equality）}$$

换成

$$\bigl\|\,\mathcal{C}(P_{\text{src}})(x) - P_{\text{tgt}}(x)\,\bigr\| \;\le\; \underbrace{\text{atol}}_{\text{绝对容差}} + \underbrace{\text{rtol}}_{\text{相对容差}}\cdot\bigl\|P_{\text{src}}(x)\bigr\|$$

看起来只是"判据松了一点"。但请记住导言里那个括号：**这一点松动会改变整个正确性论证的数学结构。**

## 2. 为什么必然要放宽：优化就是代数重写

先说一个硬事实：**深度学习编译器的主要优化手段，几乎全部是代数重写（algebraic rewriting），而代数重写几乎全部改变浮点结果。**

- **算子融合（operator fusion / kernel fusion）**：conv + bias + ReLU 融成一个 kernel，中间结果不再落回内存舍入一次，误差路径就变了。
- **循环分块与重排（loop tiling / reordering）**：长度 4096 的 **归约（reduction）** 被拆成若干 block 归约再合并，**归约树（reduction tree）** 从线性变二叉树。这是分块的必然后果，也是性能的来源。
- **算法替换（algorithm substitution）**：Winograd 卷积用更少的乘法算同一个卷积（[Lavin & Gray, 2016](https://arxiv.org/abs/1509.09308)）；FFT 卷积在频域相乘。数学等价，浮点不等价。
- **混合精度（mixed precision）**：fp16/bf16 输入、fp32 累加、TF32 截断、int8 量化（quantization）。fp16 的 **机器精度（machine epsilon）** 约 $2^{-10}\approx 9.8\times10^{-4}$，bf16 约 $2^{-7}\approx 7.8\times10^{-3}$，比 fp32 的 $2^{-23}\approx1.2\times10^{-7}$ 差三到五个数量级。这不是"微扰"，是换了计算本身。
	- 参见: [[compilers/dl-compiler/pipeline/graph-optimizer/precision-and-quantization/mixed-precision/FP16-BF16-input+FP32-accumulation+TF32-truncation+INT8-quantization/FP16-BF16-input+FP32-accumulation+TF32-truncation+INT8-quantization|FP16-BF16-input+FP32-accumulation+TF32-truncation+INT8-quantization]]
- **近似内在函数（approximate intrinsic）**：`__expf`、`rsqrt` 的硬件近似版本，直接放弃末几位。
- **张量核（tensor core）**：要求特定的数据布局与累加器位宽，重排本身就是硬性前提。

用一句话概括：**在浮点世界里，"保持逐位等价"和"做一个有用的 DL 编译器"是不相容的。**

### FMA：一个完美的缩影

在所有这些手段里，**融合乘加（fused multiply-add, FMA）**最适合用来说明问题的形状。

FMA 是一条硬件指令，一次完成 $d = a\cdot b + c$。关键词是"一次"：乘法与加法在同一个**舍入（rounding）**步骤里完成。

普通写法 `a*b + c` 是两条指令、两次舍入。FMA 保留乘法的完整中间精度，**只在最后舍入一次**。少掉的那次舍入，就意味着结果不同：

```
a = 1 + 2^-23    （fp32 里紧邻 1.0 的那个数）
b = 1 - 2^-23
c = -1.0
```

真值 $a\cdot b = 1 - 2^{-46}$，但 fp32 存不下，先乘后加会在 $a\cdot b$ 处舍入成精确的 `1.0`，减 1 得 `0.0`；FMA 最后才舍入，得 $-2^{-46}$。同一个表达式，一个得 0，一个得非 0。

FMA 之所以值得单独说，因为它在三个方面同时成立：

- **标准上合法**：C 标准本身允许这种"收缩"（**contraction**），`a*b+c` 合成 FMA 即使改变结果也不违规。这是标准里少数几个默认就给的浮点自由度（`#pragma STDC FP_CONTRACT` 是它的开关）。参见 [GCC 的 `-ffp-contract` 说明](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)。
- **精度上更优**：单次舍入的误差界是 $\frac12\text{ulp}$（**unit in the last place，末位单位**），两次是 $\text{ulp}$ 量级。FMA 在点积、求和的**数值稳定性（numerical stability）**上其实更好。
- **复现上不友好**：它改变了结果。如果你的程序依赖"先乘后加"的两次舍入（比如要逐位复现某个旧版本，或做**可复现训练（deterministic / reproducible training）**），FMA 收缩就是纯粹的不一致来源。

**技术上更优、标准上允许、复现上不友好**——这就是容差契约必须存在的那种事。而它几乎无处不在：卷积、矩阵乘、batchnorm、attention score，全都是 `a*b+c` 的形状。所以 FMA 收缩不是边角情况，它发生在每一个乘加对上。

## 3. 为什么"可以"放宽：规格本来就是统计性的

技术上必要，还需要正当性。正当性来自一个常被忽略的事实：**训练好的神经网络，其"规格"从一开始就不是精确数值。**

### 没有测试预言

问一个朴素的问题：对这张图片，模型输出的 logit 向量应该是多少？

没有人能回答。标签只是"这张图里是猫"这一个比特，剩下 999 个维度没有任何权威答案。对生成任务更彻底——一段翻译可以有无穷多种正确译法，"逐位正确的输出"这个概念根本不成立。

**神经网络不存在一个可以逐位比对的真值函数。** 所以逐位相等在这里失去了锚点：你可以要求目标程序等于源程序的某个实现，但那只是"跟自己一致"，不是"跟规格一致"。这两件事在传统编译器里恰好是同一件事，在这里被拆开了。

### 统计规格的形状

规格（**specification, spec**）只能建立在另一层东西上：**大量样本上的平均表现**。严格写出来是四元组：

$$\big\langle\, \mathcal{D},\; M,\; \theta,\; \delta \,\big\rangle \quad\Longleftrightarrow\quad \Pr_{S\sim\mathcal{D}^n}\Big[\, M(f,S) \ge \theta \,\Big] \;\ge\; 1-\delta$$

| 成分 | 含义 | 例子 |
| --- | --- | --- |
| $\mathcal{D}$ | **输入分布（input distribution）** | 评测集所代表的那一类输入 |
| $M$ | **聚合度量（aggregate metric）** | 准确率（accuracy）/ **困惑度（perplexity, PPL）** / BLEU / mAP / FID |
| $\theta$ | **验收阈值（acceptance threshold）** | top-1 ≥ 76.1%、PPL ≤ 5.2、BLEU ≥ 30 |
| $\delta$ | **抽样容错（sampling error bound）** | 有限测试集带来的置信区间（confidence interval） |

对比一下就清楚了：

> 传统程序的规格像**合同条款**——逐条写明每一笔该怎么算。
> 神经网络的规格像**产品合格率**——没法逐件规定，只能规定"抽检一千件，合格率不低于 99%"。

而编译器优化，相当于**生产线的工艺改革**：只要抽检合格率没变，你换什么设备、调什么顺序，都算"没有改变产品"。**容差契约保护的从来不是每件产品，而是合格率。**

### 模型本身高度冗余（有实证）

最有力的证据来自实践：把 fp32 权重量化成 int8，数值精度砍掉两个数量级，ImageNet top-1 通常只掉不到一个点（参见 [Jacob et al., 2018](https://arxiv.org/abs/1712.05877)）；蒸馏（distillation）、**剪枝（pruning）**、稀疏化能大面积删参数而指标基本不动。

**如果比特级信息真的属于规格，这些技术一个都不该 work。** 这是经验层面的判决：尾部比特确实不是契约的一部分。

### 一条严格的判据：间隔

"差不多就行"这个说法太粗。其实有一条可计算、可证明的充分条件。

设某层输出的误差为 $\varepsilon$，top-1 与 top-2 的 logit **间隔（margin）**为 $m$。只要

$$\varepsilon < \frac{m}{2}$$

**argmax** 就必然不变。于是"行为稳定"有了一个可验证的充分条件：**误差小于决策间隔**。真正的风险恰恰藏在 $m$ 很小的地方——那些模型本来就拿不准的样本。

### 度量的"形状"决定了容差能开多大

这一点把"容差"从一个数字变成了一种有结构的判断：

| 度量 | 对扰动的形状 | 容差能开多大 |
| --- | --- | --- |
| 困惑度 / 均方误差（MSE） | 光滑、满足 **Lipschitz 条件** | 大。有解析换算，可预算 |
| 准确率 | 阶跃函数，只在间隔处跳变 | 中。取决于间隔分布的密度 |
| BLEU（[Papineni et al., 2002](https://aclanthology.org/P02-1040/)） | 离散 n-gram 计数，无 Lipschitz 性 | 很小。一个 token 翻转可能掉好几分 |

困惑度甚至可以做精确换算：设每个概率有相对误差 $\eta$，$p̃_i = p_i(1+\eta_i)$，则

$$\log p̃_i \approx \log p_i + \eta_i \;\Longrightarrow\; \frac{\widetilde{\text{PPL}}}{\text{PPL}} \approx e^{\bar\eta} \approx 1+\bar\eta$$

**概率上 0.1% 的相对误差，就是困惑度上 0.1% 的相对误差。**

而 BLEU 尤其凶险：它被解码器放大过。自回归（autoregressive）生成里，一个 token 因为 1e-6 的扰动被换掉，后续序列可能整段走岔——这不是数值误差被放大，而是**离散决策把连续扰动变成了不可逆的分支**。这也解释了大模型评测分数为什么天生抖得厉害：**规格的敏感度主要由度量决定，而不由数值容差决定。**

## 4. 为什么"不得不"放宽：多后端

还有一层更硬的约束。

同一个计算图要编译到 NVIDIA、AMD、Apple、各类 NPU 上执行。这些硬件的 FMA 行为、归约树、累加器宽度、**非正规数（denormal / subnormal）**处理、舍入模式都不相同。**跨架构的逐位一致在工程上基本无法实现。**

这意味着：一个声称支持多后端（multi-backend）的编译器，如果它的正确性契约是逐位相等，那它在第二个目标上就已经不成立了。容差不是"顺手放松"，而是多后端编译器**唯一自洽的选择**——它必须在设计阶段就把"正确"定义成与目标无关的东西。

---

# 第二部分：代价与应对

## 5. 代价一：等价关系退化为不可传递的近似

严格等价是一个**等价关系（equivalence relation）**：自反、对称、**传递（transitive）**。传递性是编译器正确性论证的骨架。因为传递，你才能说：

> 每个 pass 都保持语义 ⇒ pass 的组合保持语义

这个归纳成立，编译器才可以被拆成几十个能独立测试、独立推理的小变换。

**"在容差内一致"不传递。** $A \approx B$、$B \approx C$，推不出 $A \approx C$。误差会累积：单算子 1e-4 的偏差，经过几百层、上百个 pass，可能远超端到端预算。

后果是根本性的：正确性从**证明问题**变成了**误差预算分配问题（error budgeting）**。它更像数值分析，而不像**编译验证（compiler validation）**。你要回答"第 3 个 pass 允许吃掉多少误差额度""融合在什么条件下会放大抵消误差"，而不再是"这个局部变换是否等价"。

这解释了一个现象：深度学习编译器几乎不可能有 [CompCert](https://compcert.org/) 那样的**机器验证（machine-verified）**实现。不是没人想做，而是**要验证的东西已经不是那个可以被形式化的东西了**。

还有一个推论：传统编译器的测试靠**覆盖率（coverage）**（走到每条路径），DL 编译器的测试靠**输入分布上的采样**。对浮点误差来说，100% 的分支覆盖毫无意义；你需要覆盖的是小间隔样本、极端值、长序列。它更像机器学习评估，而不像软件测试。

## 6. 代价二：数值差小 ≠ 行为差小

这是容差契约最危险的漏洞，有三张脸。

**第一张脸：离散断点。** argmax、比较、top-k、量化取整、ReLU 在 0 附近。输入差 1e-7，输出可以从 0.4999 跳到 0.5001，从类别 A 跳到类别 B。数值度量看到"误差极小"，行为度量看到"全错"。

**第二张脸：灾难性抵消（catastrophic cancellation）。** softmax、**层归一化（LayerNorm）**、大归约里，大数相减会吞掉有效位。重排归约顺序的误差最坏是 $O(N\varepsilon)$，随机模型下约 $O(\sqrt N\varepsilon)$。均值归一化和方差归一化对归约顺序尤其敏感，一次"等价"的重排能让 LayerNorm 输出在第 4 位有效数字上漂移。

**第三张脸：迭代放大。** 自回归解码、采样、训练中的长链。初始 1e-6 的差异会被逐步放大，最终生成完全不同的序列。**这不违反容差契约**——契约只在单次**前向传播（forward pass）**上定义。这就是"同一个 prompt，换个 batch size 输出就变了"的根源；它不是 bug，是契约的边界。

三张脸合起来说明一件事：**"数值接近"是连续世界的度量，而程序行为是离散的。** 两者之间不存在一般性的蕴含关系，只有在你额外证明了间隔条件时才存在。

## 7. 代价三：规格漂移成了参考实现

传统编译器的正确性相对于**抽象规格**——标准文本，一个不依赖任何机器的靶子。

深度学习没有这样的规格。于是实践中，很多框架把 **PyTorch eager 模式（eager execution）的执行结果**当**黄金参考（golden reference）**；[ONNX](https://onnx.ai/) 与 [StableHLO 的规范](https://github.com/openxla/stablehlo/blob/main/docs/spec.md)各自定义逐算子（per-op）的**参考语义（reference semantics）**，本质上是同一思路。

问题在于：参考实现自己依赖平台。同一个算子在不同 GPU、不同 cuDNN 版本上结果就不一样。于是"一致"退化成"与某个特定运行时、在某台特定机器上、于某个特定版本时一致"——一个会漂移的靶子。你测出来的 pass，明年可能因为基线变了而失败。

这是一个安静但重要的转变：**规格从"应该做什么"变成了"上次做了什么"。**

## 8. 代价四：分布之外，规格根本不存在

规格里挂着 $\mathcal{D}$。**落在 $\mathcal{D}$ 支撑集（support）之外的输入，这条契约不覆盖。**

一个融合 kernel 在正常输入上误差 1e-6、指标分毫不动，但遇到空序列、极大值、NaN、超长输入就崩——它完全"符合规格"，因为规格压根没提这些输入。这不是数值误差，是**契约的盲区**。

于是就出现一种别扭的状态：编译器在分布内是"经过验证"的，在**分布外（out-of-distribution, OOD）**是**完全未经约束**的。而生产环境的输入分布会漂移、会被对抗构造、会包含训练时没想到的边角——此时你依赖的，是一个从来没被承诺过的东西。

## 9. 工程应对之一：容差怎么设计

到这里，问题变成：既然契约是弱的，怎么把它变得可用？

一套可用的容差设计必须同时回答四个问题：

| 问题 | 含义 | 选错的后果 |
| --- | --- | --- |
| **跟谁比** | 参考结果从哪来 | 拿一把不准的尺子量另一把不准的尺子 |
| **比什么** | 用什么度量衡量差异 | 度量对真实风险不敏感 |
| **多大算对** | 阈值怎么定 | 拍脑袋的数字，不是误报就是漏报 |
| **在哪一层比** | 算子 / 子图 / 模型 / 任务指标 | 局部全过，整体失败 |

### 跟谁比

最朴素的做法是跟 eager 比，但它本身也有误差。更好的是用**升精度（higher-precision）**重算（fp64 跑 fp32、fp32 跑 fp16），使参考误差比被测误差小几个数量级。

真正巧妙的是**相对于基线的误差（error relative to a baseline）**：同时引入 $y_{\text{ref}}$（原始实现）、$y_{\text{res}}$（编译结果）、$y_{\text{hi}}$（高精度参考），判据不是"$y_{\text{res}}$ 离 $y_{\text{ref}}$ 多近"，而是

$$\text{err}(y_{\text{res}}, y_{\text{hi}}) \;\le\; \alpha\cdot\text{err}(y_{\text{ref}}, y_{\text{hi}}) + \beta$$

即：**编译结果离真值的距离，不应显著大于原实现离真值的距离。**

这个设计的价值在于，它**不需要人为指定绝对阈值**。阈值自动随问题的病态程度伸缩：病态（**病态条件 ill-conditioned**）的算子原实现误差也大，编译结果自然被放宽；良态的算子则被要求几乎精确。容差从"经验常数"变成了"相对于基线的自适应量"。（PyTorch 的 `torch._dynamo` 做模型级精度检查时大致就是这个思路。）

### 多大算对：从误差分析推出来

**第一层，按数据类型（dtype）的默认值。** PyTorch [`torch.testing.assert_close`](https://docs.pytorch.org/docs/stable/testing.html) 的默认值是业界常用参考：

| dtype | rtol | 单位舍入 $u$ | 说明 |
| --- | --- | --- | --- |
| float64 | 1e-7 | $\approx1.1\times10^{-16}$ | 宽松 |
| float32 | 1.3e-6 | $\approx6.0\times10^{-8}$ | 约 $u$ 的 20 倍 |
| float16 | 1e-3 | $\approx4.9\times10^{-4}$ | 约 $u$ 的 2 倍 |
| bfloat16 | 1.6e-2 | $\approx3.9\times10^{-3}$ | 约 $u$ 的 4 倍 |

rtol 大致是 $u$ 的几倍到几十倍。这张表适合逐元素（elementwise）算子，但对归约明显不够，因为它没考虑**累加长度**。

**第二层，按算子结构推导。** 点积的经典误差界出自 Higham 的《Accuracy and Stability of Numerical Algorithms》（[SIAM, 2002](https://doi.org/10.1137/1.9780898718027)）：

$$\bigl|\mathrm{fl}(a^\top b) - a^\top b\bigr| \;\le\; \gamma_K\,|a|^\top|b|, \qquad \gamma_K = \frac{Ku}{1-Ku}\approx Ku$$

这是最坏情况；在舍入误差近似独立的假设下，典型误差更接近 $\sqrt K u$。由此得到两条设计结论：

**其一，容差要随 $K$ 缩放。** 同样是 fp32 矩阵乘，$K=64$ 和 $K=16384$ 的合理容差可以差一个数量级以上。用固定 rtol 测所有 matmul，要么小 $K$ 太松，要么大 $K$ 误报。

**其二，误差的尺度是 $|a|^\top|b|$，不是 $|a^\top b|$。** 这一点极其关键——它正是"接近 0 时相对误差爆表"的根源。当 $a^\top b$ 因为正负抵消接近 0，误差并不会同步变小，它仍然与各项绝对值之和成正比。用结果本身做 rtol 的分母，抵消发生时必然误报。

于是更合理的逐元素容差是：

$$\text{tol}_{ij} = c\cdot\sqrt K\cdot u_{\text{acc}}\cdot\bigl(|A||B|\bigr)_{ij} + \text{（输入量化误差项）}$$

其中 $c$ 是经验安全系数（几到十几）。$|A||B|$ 可以在测试时用参考精度直接算出来。

**用这个公式看清混合精度的真实代价。** 代入几个数字，很多工程决策就自明了：

| 配置 | 主导误差来源 | $K=4096$ 时的量级 |
| --- | --- | --- |
| fp32 输入，fp32 累加 | 累加，$\sqrt K u_{32}$ | $64\times6\times10^{-8}\approx4\times10^{-6}$ |
| fp16 输入，fp32 累加 | 输入舍入，约 $u_{16}$ | $\approx5\times10^{-4}$（与 $K$ 弱相关） |
| fp16 输入，fp16 累加 | 累加，$\sqrt K u_{16}$ | $64\times4.9\times10^{-4}\approx3\times10^{-2}$ |

最后一行解释了为什么张量核 GEMM（通用矩阵乘）几乎默认 fp32 累加：fp16 累加在长归约上的误差已到百分之几，不再是"微扰"。中间一行说明，混合精度的误差主要来自**输入被截断那一刻**，而不是计算过程——所以测混合精度 kernel 时，参考结果应该用"先把输入转成 fp16 再转回来"的数据去算，否则测到的主要是量化误差，而不是 kernel 本身的误差。

**第三层，超越函数按 ULP 定。** `exp`、`tanh`、`erf` 这类**超越函数（transcendental function）**，自然的度量是 **ULP 距离**。数学库会给每个函数标注最大 ULP 误差，快速内在函数版本明显更大（见 [CUDA Math API 的精度表](https://docs.nvidia.com/cuda/cuda-math-api/)）。编译器把 `expf` 换成快速版，容差就该相应放宽到文档给出的 ULP 上界。

### 比什么：度量的选择

| 度量 | 定义 | 擅长发现 | 盲区 |
| --- | --- | --- | --- |
| `allclose`（逐元素） | $\lvert x-y\rvert\le\text{atol}+\text{rtol}\lvert y\rvert$ 处处成立 | 局部错误、索引错误 | 抵消处误报；一个离群点即失败 |
| 最大绝对误差（max abs error） | $\max_i\lvert x_i-y_i\rvert$ | 最坏情况 | 不反映整体分布 |
| 失配比例（mismatch ratio） | 超容差元素占比 | 允许少数离群点 | 可能掩盖系统性小偏差 |
| 均方根误差 / 相对 L2（RMSE / relative L2） | $\lVert x-y\rVert_2/\lVert y\rVert_2$ | 整体漂移 | 对稀疏大错不敏感 |
| 余弦相似度（cosine similarity） | $\frac{x\cdot y}{\lVert x\rVert\lVert y\rVert}$ | 方向是否一致 | 对整体缩放完全不敏感 |
| **信噪比 SQNR** | $10\log_{10}\frac{\lVert y\rVert^2}{\lVert x-y\rVert^2}$ (dB) | 量化质量 | 同 L2 |
| ULP 距离 | 相隔的可表示数个数 | 超越函数精度 | 不适合归约 |

经验法则：**逐元素 `allclose` 用于抓 bug，统计度量用于评估精度。** 编译器错误（越界、错误的 tile 边界、漏掉的 mask）往往表现为少数元素完全错误，统计度量会把它平均掉；合法的数值漂移表现为所有元素都有一点偏差，逐元素检查又过于严格。所以成熟测试两者并用：要求相对 L2 小于某阈值，**同时**要求最大误差不超过一个宽松得多的上界。

### 在哪一层比：分层与预算

因为容差不传递，单靠算子级测试无法保证整体正确。实际系统采用**分层校验（layered validation）**：

```
层级 4：任务指标       accuracy / PPL / BLEU 不低于基线的 X%
   ↑
层级 3：模型输出       logits 的相对 L2、top-k 一致率
   ↑
层级 2：子图 / pass    融合前后、pass 前后的局部比较
   ↑
层级 1：单算子 / kernel 按上面公式推导的逐元素容差
```

顶层几乎都用**相对基线百分比**来定义。最典型的是 [MLPerf Inference](https://mlcommons.org/benchmarks/inference-datacenter/)：要求被测系统精度达到 FP32 参考模型精度的 99%，部分基准有 99.9% 档位。这实际上就是把统计规格 $\langle\mathcal{D},M,\theta,\delta\rangle$ 落成了一个可执行数字，其中 $\theta = 0.99\times M(\text{ref})$。

中间层的预算分配通常是经验性的：先测各层的误差敏感度（给某层注入噪声，看最终指标掉多少），然后把较多额度分给不敏感的层。量化工具链对此做得最系统——逐层计算量化前后的 SQNR 或 **KL 散度（KL divergence）**，识别敏感层（第一层、最后一层、softmax 输入、LayerNorm），把这些层回退到高精度，其余用 int8。这本质上是一个**带约束的误差预算优化问题**。

### 容差作为 API 上的显式契约

更上游的设计问题是：**编译器被允许多大误差，由谁决定？**

成熟系统的答案是把它做成用户可见的开关：PyTorch 的 [`torch.set_float32_matmul_precision`](https://docs.pytorch.org/docs/stable/generated/torch.set_float32_matmul_precision.html)（`"highest"` / `"high"` / `"medium"`）、`torch.backends.cuda.matmul.allow_tf32`、JAX/XLA 的 `precision` 参数（见 [JAX 的 `jax.default_matmul_precision`](https://docs.jax.dev/en/latest/jax.html)）、[TensorRT](https://developer.nvidia.com/tensorrt) 的 **builder flag（构建器标志）**。DL 编译器生成代码时，仍然要决定是否传 `-ffast-math`、`-ffp-contract=fast`、`--use_fast_math`。

值得注意的是 PyTorch 的那次改动：`matmul.allow_tf32` 的默认值从 True 改成了 False（约 1.12 版本，见 [PyTorch 发布说明](https://github.com/pytorch/pytorch/releases)）。改之前大量用户发现 fp32 矩阵乘"莫名不准"、损失曲线对不上；改之后又有大量用户抱怨性能掉了。而 `cudnn.allow_tf32` 至今仍默认 True。这次变动本身说明：**默认的容差等级是一个需要权衡的产品决策**，卷积和矩阵乘的容差判断可以不一致。

### 需要单独处理的部分

容差体系建立在"输出对输入连续"的假设上，有几类算子直接违反它：

- **离散算子（discrete operator）**（argmax、top-k、sort、量化取整）：比较"决策是否一致"，并考虑间隔——当参考中 top-1 与 top-2 的差距小于容差两倍时，两种选择都接受。
- **随机性（randomness）**（dropout、采样）：编译后可能用不同的**伪随机数生成器（PRNG）**策略，种子相同序列也不同。调试时用 `fallback_random` 一类开关强制对齐路径。
- **非确定性归约（non-deterministic reduction）**（原子加法 atomic add）：同输入多次运行结果都可能不同。先测"自身与自身"的差异作为**噪声底（noise floor）**，或开启 `use_deterministic_algorithms` 放弃部分性能。
- **特殊值（special value）**（NaN、Inf、非正规数、空张量）：用精确规则检查（NaN 位置一致、Inf 符号一致），而不是塞进 `allclose`。`equal_nan` 该不该开，本身就是一个规格决策。

## 10. 工程应对之二：差分测试

### 没有测试预言

测试需要两样东西：输入和判断对错的依据，即**测试预言（test oracle）**。DL 编译器两样都难。给你一个随机生成的、包含 200 个算子的计算图和一组随机输入，它的输出"应该"是多少？没人能手写。而前面说过，神经网络本身也没有逐点规格。

**差分测试（differential testing）**用一个朴素的办法绕开困难：

> **我不知道正确答案是什么，但我知道两个正确的实现应该给出相同的答案。如果它们不同，至少有一个错了。**

这个思路最早由 McKeeman 在 [1998 年发表于 *Digital Technical Journal*](https://www.cs.tufts.edu/~mcikeema/differential.pdf) 时用于编译器测试。它不回答"输出对不对"，只回答"是否一致"。

```
           ┌──> 实现 A ──> y_A ─┐
  程序 P ──┼──> 实现 B ──> y_B ─┼──> 比较 ──> 一致 / 可疑
   输入 x  └──> 实现 C ──> y_C ─┘
```

"实现"可以沿很多轴选，每条轴抓不同的 bug：

| 比较轴 | 例子 | 主要抓什么 |
| --- | --- | --- |
| 跨编译器（cross-compiler） | [TVM](https://tvm.apache.org/) vs [XLA](https://openxla.org/xla) vs [ONNX Runtime](https://onnxruntime.ai/) vs TensorRT | 前端转换、算子语义理解错误 |
| 跨优化等级（cross-optimization-level） | 全关 pass vs 全开；逐个开关 | 优化 pass 引入的错误 |
| 跨后端/设备 | CPU vs CUDA vs ROCm | **代码生成（codegen）**与 kernel 实现错误 |
| 跨版本 | 上一版本 vs 当前版本 | 回归（regression） |
| 跨精度 | fp64 参考 vs fp32/fp16 编译结果 | 数值精度退化 |
| 编译 vs 解释 | `torch.compile` vs eager | 图捕获（graph capture）、融合、代码生成的整体正确性 |

其中"跨优化等级"最有价值：两边共享同一前端和同一套算子语义，差异几乎只能来自优化本身，定位范围天然很窄。跨编译器比较覆盖更广，但差异常来自两家对某算子定义的理解不同（`resize` 的坐标变换模式、`pad` 的边界语义），需要人裁决。

### 深度学习带来的扭曲

传统差分测试的判据很干净：输出不同就可疑。[Csmith](https://github.com/csmith-project/csmith) 甚至会刻意生成**没有未定义行为（undefined behavior, UB）**的程序，保证"不同"一定意味着有一方错了（[Yang et al., PLDI 2011](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf)）。

DL 编译器打破了这个前提。判据必须变成：

$$\text{可疑} \iff \text{差异超出合法数值漂移的范围}$$

这带来三个难题：

**第一，误报代价急剧上升。** 容差紧则大量合法漂移被报成 bug，工程师很快对报告失去信任；容差松则真正的错误（比如 tile 边界少算一行，只影响 0.1% 元素）被漏掉。第 9 节那套容差设计，在这里直接决定测试是否可用。

**第二，随机输入很容易产生无效数值。** `log` 遇负数出 NaN，一串 `exp` 溢出成 Inf。一旦 NaN 出现，它会传遍全图，两个实现都输出一片 NaN，比较失去意义。更麻烦的是 NaN 的传播方式本身可能不同（`max(NaN,1)` 的结果、融合后是否跳过分支），于是产生大量"不一致但不是 bug"的报告。代表性的解法（如 [NNSmith](https://arxiv.org/abs/2207.13066)）是把"寻找合法输入"当成优化问题：沿导致 NaN 的算子反向求梯度，调输入把它推回**定义域（domain）**。

**第三，离散算子会放大差异。** argmax、topk、sort 会把 1e-7 的差异变成完全不同的输出。测试器必须识别这类情况，否则会反复报同一类伪 bug。

### 测试用例从哪来

生成一张有意义的随机计算图，比生成随机 C 代码难得多，核心难点是**形状约束（shape constraint）**：`matmul` 要求内维相等，`conv2d` 要求通道匹配，`reshape` 要求元素总数不变。随机连算子，绝大多数图在形状检查阶段就被拒，根本到不了优化器。

成熟生成器的做法是：

1. 把每个算子的形状规则写成**符号约束（symbolic constraint）**（如 $H_{out}=\lfloor (H+2p-k)/s\rfloor+1>0$）；
2. 逐步加算子，每加一个就把新约束交给 **SMT 求解器（SMT solver）**（如 [Z3](https://github.com/Z3Prover/z3)），只保留**可满足（satisfiable）**的选择；
3. 由求解器给出具体形状取值。

除了合法性，还要追求**能触发优化的结构**——完全随机的图很少恰好形成 `conv+bn+relu` 这种可融合模式。所以工具会有意偏向这些模式，或以真实模型为种子做**变异（mutation）**。

还有一个常被忽视的维度是**形状本身**：维度为 1（触发广播或 squeeze 的特殊路径）、不能被 tile 大小整除（触发尾部处理）、维度为 0（空张量）、非常大（触发不同 kernel 选择）。好的生成器会刻意在这些边界上采样。

### 没有第二个实现时：蜕变测试

思路是：不知道 $f(x)$ 是多少，但知道 $f(x)$ 与 $f(T(x))$ 之间**应满足某种关系**。这叫**蜕变测试（metamorphic testing）**。

- **插入恒等结构**：`x+0`、`x*1`、`transpose(transpose(x))`、`reshape` 后还原。编译器应该消掉它们，至少结果不变。
- **等价模输入（equivalence modulo inputs, EMI）**：加入在当前输入下永不执行的分支，或结果被丢弃的子图。改变优化器看到的图结构，但不应改变输出。参见 [Le et al., PLDI 2014](https://doi.org/10.1145/2594291.2594334)。
- **利用数学性质**：`softmax(x+c)=softmax(x)`；无偏置卷积满足 $f(2x)=2f(x)$；**batch 维相互独立，所以同一样本在 batch=1 和 batch=32 里应得到相同结果**。

最后一条特别有用，它检测的正是"换 batch size 结果就变了"的问题，能区分这是合法的归约顺序变化，还是某个 kernel 在不同 batch 下走了错路。

局限是：它只能检测**违反关系**的错误。如果编译器在两种形式上犯了同样的错，就检测不出来。

### 共模失效

这是差分测试最根本的盲区，称为**共模失效（common-mode failure）**。判据是"不一致"，所以它对**一致的错误**是瞎的。如果两个实现共享同一个底层库（很多框架的 GPU 路径最终都调同一个 cuDNN/cuBLAS），或照抄了同一份有问题的参考实现，它们会给出相同的错误答案，测试愉快地报告"通过"。

缓解办法是刻意引入独立性：加入一个用 NumPy 在 fp64 下写的、完全不做优化的朴素实现（慢，但错误来源几乎不相关）；选择路径真正不同的对象比较；采用多方投票。但要清楚，投票解决不了规范层面的分歧——多数派一致只说明大家理解相同，不说明理解是对的。

### 从"不一致"到"可修复的 bug"

一晚上可能产生上千个不一致，把差异变成工程师能处理的报告，往往比找到它们更费工夫：

```
发现差异
  ↓ 过滤：是数值漂移？NaN 传播差异？小间隔翻转？
  ↓ 缩减：把 200 个算子的图缩成能复现问题的 3 个算子
  ↓ 归因：二分关闭 pass，找出哪一个引入
  ↓ 去重：多个报告是否同一根因
  ↓ 裁决：编译器错、参考错，还是规范有歧义
```

**缩减（test-case reduction）**基于 **delta debugging**（[Zeller & Hildebrandt, 2002](https://doi.org/10.1145/566171.566191)）：反复删掉图中一部分，只要差异仍在就保留这次删除。关键细节是：每次删完都要检查"差异是否仍**超出容差**"，而不是"差异是否仍存在"——否则会把真 bug 缩成一个合法漂移，最后得到毫无意义的最小用例。

**归因（attribution）**用的正是"跨优化等级"那条轴：逐个关 pass，找让差异消失的那一个。如果全关时差异仍在，问题多半在前端转换或 kernel 实现。

### 它实际能找到什么

从已发表的 DL 编译器 fuzzing 工作看（具体比例因工具和被测系统而异；参见 [NNSmith, ASPLOS 2023](https://arxiv.org/abs/2207.13066) 与 [Tzer, ICSE 2022](https://doi.org/10.1145/3510003.3510088)）：

**崩溃类 bug 占多数**——某些形状或算子组合直接抛异常、断言失败、段错误。这类 bug 的测试预言最简单，不需要比较输出。真正起作用的是**生成大量多样化的合法输入**，"比较"那部分几乎没派上用场。

**结果错误类 bug 更少但更危险**——静默产生错误结果，无任何报错。只有差分测试能稳定发现，且最容易出现在优化 pass 中：融合时漏掉某中间结果的另一个使用者、常量折叠时用错广播规则、布局变换时搞反维度顺序。

**前端转换是重灾区**——把模型导入**中间表示（intermediate representation, IR）**时，对算子属性（默认值、可选参数、版本差异）处理出错的情况非常多，而这类问题恰好最适合跨编译器比较来发现。

## 11. 工程应对之三：精度回归

### 先分清两个概念

前面讨论的都是**数值误差（numerical error）**：单算子、单 kernel 与参考之间的偏差，用 atol/rtol、ULP、SQNR 度量，单位是"1e-6"。

**精度回归（accuracy regression）**是另一层东西：系统在**任务指标**上的退化，比如 ImageNet top-1 从 76.1% 掉到 75.4%，单位是"个百分点"。

两者是因与果，但**因果链不是一一对应的**。一个算子有 1e-4 的误差可能毫无影响，另一个只有 1e-6 的误差却可能让某个子群整体崩掉。这就是为什么任务指标层不能被下面任何一层替代——**你无法从局部数值误差直接推出端到端指标**。

### 为什么天生难判定：信号淹没在噪声里

算个量级。ImageNet 验证集 50000 张，76% 准确率模型的标准误：

$$se = \sqrt{\frac{p(1-p)}{n}} = \sqrt{\frac{0.76\times0.24}{50000}} \approx 0.19\%$$

95% 置信区间约 $\pm0.37\%$。**0.3 个百分点的下降在 5 万张上根本不可区分。** 而 CI（持续集成，continuous integration）为了快往往只用 1000–5000 张，此时标准误变成 1.3%–3%，几乎什么都测不出来。

矛盾很尖锐：**要检测小回归需要大测试集，要跑得快需要小测试集。** 破解它的关键不是把测试集变大，而是换比较方式。

### 配对比较：灵敏度提高一个数量级

绝对准确率比较的方差，主要来自"这批样本的难度构成"。如果两个模型在**同一批样本**上比较，难度构成固定了，剩下的方差只来自"有多少样本发生翻转"。

设基线错而新模型对的样本数为 $b$，反之（基线对而新模型错）为 $c$。净变化 $b-c$，在"两者等价"的原假设下波动约 $\sqrt{b+c}$。**McNemar 检验**（[McNemar, 1947](https://doi.org/10.1007/BF02295996)）：

$$\chi^2 = \frac{(|b-c|-1)^2}{b+c}$$

自由度 1，$\chi^2>3.84$ 即在 0.05 水平**统计显著（statistically significant）**。

若差异只涉及 2% 样本（$b+c\approx1000$），可检测的净差异门槛约 32 个样本，即 $32/50000\approx0.06\%$——**比绝对比较灵敏 5–6 倍**，数据量完全相同。

这是精度回归检测最重要的工程技巧：**永远做配对比较（paired comparison），不做独立比较。** 配套要求是固定评测集版本、固定评估脚本、固定随机性（数据增强、dropout 都关掉或固定）。

### 多指标、分组、尾部

只看总准确率会掩盖大量问题：

| 维度 | 例子 | 抓什么 |
| --- | --- | --- |
| 总体均值 | top-1 / PPL | 整体漂移 |
| 分组指标 | 逐类（per-class）、逐语言、逐长度桶 | 某类输入系统性退化 |
| 尾部指标（tail metric） | 最差 per-class、p99 误差 | 尖锐的小范围问题 |
| 一致性 | top-5 与 top-1 的秩序、置信度分布 | 概率校准（calibration）是否被破坏 |
| 鲁棒性（robustness） | 扰动/对抗（adversarial）下的表现 | 数值裕度是否被吃掉 |

常见真实情况：总体只掉 0.05%（不显著），但某个类别掉 4 个点（显著）。只盯总体就漏了。

### 回归从哪里来

| 路径 | 机制 | 特征 |
| --- | --- | --- |
| 数学等价但数值不等价的变换 | 融合、Winograd/FFT、归约重排 | 误差随规模按 $\sqrt K u$ 增长，均匀散布 |
| 精度降级滥用 | TF32、bf16、fp16 累加用在需高精度处 | 长归约上误差可达 $10^{-2}$，归一化处崩 |
| 溢出/下溢/特殊值 | fp16 上限 65504、exp 在 11 就 Inf、小梯度变 0 | 个别样本灾难性崩坏，均值影响小 |
| 离散决策翻转 | argmax、采样、NMS 阈值、beam 剪枝 | 指标抖动大、不可复现、换 batch 就变 |
| 长尾与子群（long tail / subgroup） | 长尾走了不同代码路径（尾部 tile、非整除形状） | 总体几乎不动，特定切片掉得厉害 |

第二条里最有名的教材是 softmax 的 **max 减法（max subtraction）**。数学上 $\text{softmax}(x)=\text{softmax}(x-\max x)$，但一个省掉这步的"等价优化"在 fp16 下会大面积溢出——**fp32 下完全正常，只有换 fp16 才暴露**。

### 定位：从"掉了 0.7 点"到"第三个 pass 的第 142 行"

**切片分析（slice analysis）先行。** 拿到回归的第一件事不是打开编译器，而是看**哪些样本翻转了**。把 $b$、$c$ 两个集合拉出来看共同特征：某类别集中？某长度区间集中？某 batch 位置集中？某特征值范围集中？若 $c$ 集合高度集中（比如全是"输入值大于 100"），基本锁定数值范围问题；若均匀散布，更可能是整体漂移。

**pass 二分（pass bisection）。** 关掉一半，看回归是否消失，递归。最可靠、最不需要理解细节。

**误差注入（error injection）。** 从基线出发，只把某一层的输出替换成编译版本，看最终指标掉多少。掉落最剧烈的就是"敏感层"，同时也给出了修复方向。

**区分 bug 与合法漂移：**

| 特征 | 更可能是合法漂移 | 更可能是 bug |
| --- | --- | --- |
| 误差随规模 | 按 $\sqrt K u$ 增长 | 与规模无关，突然跳变 |
| 空间分布 | 所有元素均匀 | 集中在 tile 边界、尾部、最后一维 |
| 输入依赖 | 平滑随输入变化 | 特定输入范围内绝对错误 |
| dtype 依赖 | 换低精度才出现 | 与 dtype 无关 |
| 可复现性 | 稳定 | 时有时无（竞态 race、未初始化内存） |

**自动化缩减。** 用 **minifier（最小化器）**迭代删子图、缩 shape、简化输入，只要"回归仍显著"就保留简化。判据同样必须是"仍超出阈值"而非"仍有差异"。

### 修复：在误差预算框架下做

按代价排序：调整精度策略（敏感算子固定高精度，收益/代价比最高）→ 修正数值不稳定写法（max 减法、log-sum-exp、Kahan 求和、pairwise 求和）→ 约束变换适用条件（只在 $K$ 小于阈值时低精度累加）→ 回退该 pass → 接受并重设基线（re-baseline）。

关键原则：**修复应在"误差预算"框架下做，而不是逐案打补丁。** 每次回归单独修一下，系统会逐渐变成一堆互不知情的保护性判断，性能被零零碎碎吃掉。

### 门禁失效的真实风险

很多团队踩过的坑：**假阳性（false positive）会杀死门禁（gate）。**

如果门禁偶尔误报，工程师会开始重跑 CI 直到通过——一旦这个行为被允许，门禁就死了。实际系统需要：明确的**隔离（quarantine）**机制（可疑 PR 标记后人工复核，而非无限重试）；可解释的报告（哪个切片掉了多少、置信区间多大，而不是一个孤零零的红叉）；允许"已知合法漂移"白名单，附原因和跟踪单号。

### 训练侧

训练（或微调 fine-tuning）的精度回归形态不同。判定方式不是比某一步的 loss（噪声太大），而是比较固定步数后的 loss 区间（用多种子估方差）、检查**梯度范数（gradient norm）**分布是否漂移、检查参数更新相对误差是否随时间增长、检查梯度下溢和 **loss scaling** 回退频率（见 [Micikevicius et al., 2018](https://arxiv.org/abs/1710.03740)）。

更要命的是训练**天然迭代放大**：1e-6 的单步差异几千步后可能变成完全不同的模型。所以判定若不做对齐（同样数据顺序、同样随机数、确定性 kernel），几乎无法区分"编译器引入误差"和"混沌（chaos）放大微小差异"。

---

# 第三部分：本质

## 12. "放松相等"这个说法是错的

最省事的解释是：容差就是把"相等"放松一点，允许差一点点。

这个说法有个致命漏洞：**如果只是放松，它应该还保留等价关系的骨架。** 前两条性质（自反、对称）放松后还勉强保得住，但**传递性彻底没了**——而那恰恰是编译器正确性论证赖以成立的唯一一条。

一个仅仅"把阈值调大"的判据，不该丢掉传递性。所以丢掉了，说明变化不发生在阈值上，而发生在**逻辑结构**上。

## 13. 第一层本质：容差是"同一性"所依据的谓词集的收缩

**同一者不可分辨原则（identity of indiscernibles）**——莱布尼茨（Leibniz）——给了一个精确表述（参见 [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/identity-indiscernible/)）：

$$x = y \iff \forall P,\; P(x) \leftrightarrow P(y)$$

两个东西相同，当且仅当**在所有性质上都不可区分（indiscernible）**。

这条定律的实践含义是：**同一性不是内在属性，它由你手上那套谓词（predicate）决定。** 谓词集越小，被判为"相同"的东西就越多。

现在看两种编译器：

- **传统编译器**的谓词集是 $\{$第 0 位是否相同, 第 1 位是否相同, ...$\}$。取全集，于是同一性退化回逐位相等，容差恒为 0。这不因为它"要求高"，而因为它**没有权利删掉任何一个谓词**——它不知道下游会拿这些数干什么，任何一个比特都可能被观察。
- **深度学习编译器**的谓词集是 $\{$argmax 是否相同, 指标是否达标, top-5 是否一致, ...$\}$。一套很小、很粗的谓词。谓词集一旦收缩，正容差就自然出现了。

由此可以**结构性地**推出前面遇到的所有怪现象，而不是事后归纳：

- **为什么容差是经验数字而非可推导的量？** 因为真正起作用的是那套谓词，而谓词集没法直接写成一个数。`rtol=1e-3` 只是这套谓词的**粗糙代理（crude proxy）**，是投影到实数轴上的影子，不是事情本身。
- **为什么不可传递？** 因为谓词集**不封闭于 pass 的组合**（此即**同余性 congruence** 的失效）。两个程序在"argmax 相同"下不可区分，不代表它们的中间张量也如此。合成一步，谓词就变了。
- **为什么强烈依赖下游？** 因为谓词集本来就是观察者给的。同一份数值差异，对 argmax 不可观察，对 `x>0` 可观察，对求导更可观察。
- **为什么"近似相等"在实现里往往不对称？** `rtol` 以参考值做分母，交换两边结果会变。真正的等价关系不可能不对称——**不对称本身就暴露了它是代理，不是关系**。

第一层的答案：**容差不是"允许多大误差"，而是"承认哪些观察"。它是关于同一性的声明，不是关于精度的参数。**

## 14. 第二层本质：可观察性被上提，而比特层本来就没有标准

有人会说：那不就是把可观察性放宽了吗？不完全是。这里有更锋利的一点。

传统编译器要求"可观察行为不变"，而"可观察"由语言标准定义，标准把浮点结果算作可观察的。这有道理：语言面对任意程序，无法预知下游用法，所以把可观察性定义在最底层——**最保守的定义总是安全的**。

DL 编译器面对的情况不同。前面论证过：神经网络的规格是统计性的，**不存在逐输入的真值函数**。没有真值函数，就意味着"这个 logit 应该是 0.3728153..."这句话**根本无真假可言**。

于是出现一个关键的不对称：

> 在比特层，不是"标准太严"，而是**没有标准**。

你不能说编译结果"违反"了某个比特级规格，因为那个规格从来不存在。既然不存在，逐位相等就不是"过于严格的要求"，而是一句**无定义的话**——它只是在要求"跟自己的某个实现一致"，而不是"跟规格一致"。

第二层的答案：**可观察性不是被"放宽"，而是被"安放"到了唯一有定义的那一层。容差正是这个安放位置的坐标。**

## 15. 第三层本质：容差是"有效信息量"的声明

换个角度，容差是一个信息论陈述。

量化给了最干净的证据：fp32 权重降到 int8，精度砍两个数量级，指标只掉不到一个点。反过来，训练中的误差放大、科学计算的迭代求解，1e-7 的偏差就能毁掉结果。

这两组事实指向同一件事：**一个计算里"承重的信息"有多少，与它用了多少比特，是两个独立的量。**

fp32 网络的实际**有效精度（effective precision）**可能只有 fp16 甚至更少——剩下那些比特是训练噪声、是冗余、是优化器的历史沉积。容差就是把这个事实**写成契约**：它声明"这份计算承诺的精度只到这里，再往下的比特不承重"。

这个视角解释三件事：

1. **为什么同一算子在不同上下文该有不同容差。** matmul 用在特征提取里可以很松，用在 logits 输出、loss 累加、归一化分母上必须很紧。容差随"这个结果的承重程度"变化——这正是误差注入实验在测的东西。
2. **为什么训练侧和推理侧（inference）容差差别巨大。** 推理是单向、有限步；训练是迭代、反复放大。承重比特更多。
3. **为什么容差不可能是一个全局常数。** 全局常数等价于假设"所有位置承重程度相同"，这在任何真实网络里都不成立。

第三层的答案：**容差是对"这段计算承诺了多高精度"的显式声明，它把隐含的有效信息量变成了可检查的契约。**

## 16. 第四层本质：容差是面对不可判定问题的可执行代理

现在到了最底下。

理想判据是 $\forall O\in\mathcal{O}:\ O(P_1)=O(P_2)$。这个判据在实践中**不可用**：$\mathcal{O}$ 里的谓词没法穷举，加上"对所有输入"，问题本身落进**不可判定（undecidable）**区域。

于是只能退：**把不可判定的谓词合取，投影成一个可计算的实数，再和一个阈值比较。**

$$\Big(\forall O\in\mathcal{O}\Big) \;\leadsto\; \Big(\|y-y_{\text{ref}}\|\le\text{atol}+\text{rtol}\|y_{\text{ref}}\|\Big)$$

这一步是本质性的。关键在于：**投影（projection）必然同时丢掉信息和引入信息。**

- **丢掉的**是没被这个范数捕捉到的失败模式。tile 边界少算一行，只影响 0.1% 元素，L2 会把它平均掉——这就是**漏报（false negative）**。
- **引入的**是这个范数自己的敏感度。抵消区域里相对误差爆表，但什么也没坏——这就是**误报（false positive）**。

**误报和漏报不是工程做得不够好，而是"用标量代替谓词集"这个动作本身的代价。** 换任何一个代理（`allclose`、RMSE、余弦、ULP、任务指标）都只是换了误报漏报的分布，不会消灭它们。这解释了为什么真实系统总是组合多个代理——不是因为图省事，而是因为**没有任何单一代理能覆盖谓词集**。

在这个框架下，"好的代理"有了可判定的标准，而不是品味问题：

| 要求 | 含义 | 反例 |
| --- | --- | --- |
| **随尺度正确伸缩** | 误差界应随真实尺度变化 | 用 $\lvert a^\top b\rvert$ 而非 $\lvert a\rvert^\top\lvert b\rvert$ 做分母 |
| **可预算** | 能从算子误差推出组合误差 | 有 $\gamma_K$ 那样的解析界，而非只能实测 |
| **自适应** | 随病态程度自动调整 | 相对于基线的误差比，而不是绝对阈值 |
| **单调（monotone）** | 更差的结果不会被判为更好 | 多指标加权和，权重随意 |

第 9 节那套做法——随 $K$ 缩放、用 $|A||B|$ 做尺度、比较"相对高精度参考的误差"而非绝对差值——本质上都是在给代理加约束，让它更接近它想代理的东西。

一个副产品：**容差把二值逻辑换成了三值逻辑（three-valued logic）。** 判据变成"通过 / 失败 / 落在模糊带"。真实系统里第三态必须被显式处理（隔离、人工复核、多 seed 重测），否则它会在实践中自己塌缩成两态——要么全部重跑，要么全部忽略。

## 17. 容差的另一面：它是风险的定价

还有一个不常被说出口的层面。

容差规定了误差**在系统哪一层被吸收**：定紧 → 误差必须被编译器吸收，代价是放弃优化；定松 → 误差被推给下游，代价是可能翻转决策、可能溢出、可能在长尾崩掉。

所以容差不是技术参数，是**责任分配（allocation of blame）**——它是"谁为这点误差买单"的书面约定。

这解释了为什么成熟系统把精度等级做成用户可见的 API 开关。不是因为实现者不知道该选什么，而是因为**这个决定不该由编译器单方面做出**。PyTorch 那次 TF32 默认值的翻转，以及卷积和矩阵乘两个开关默认值至今不一致的现状，本质上都是同一件事：**默认值是一个定价决策，而定价权归谁，是要谈的。**

## 18. 回收：为什么不可传递，从结构上说清楚

现在可以给"不可传递"一个干净的解释，而不是只说"它就是这样"。

容差可以理解成一次**粗化（coarsening）**：把精确结果量化到粗糙网格上，然后判断"是否落在同一格"。

- A 和 B 同格，B 和 C 同格，A 和 C 完全可以跨格。
- 所以粗化后的"相同"天然不传递。

这不是特例，而是粗化的普遍性质：**$\varepsilon$-邻域（$\varepsilon$-neighborhood）**关系不传递，任何"足够接近"的关系都不传递。**传递性是精确相等才有的性质，而精确相等要求谓词取全集——那正是容差放弃的东西。**

结构上的**错配（mismatch）**在于：**观察在上层，合成在局部。** 容差相对于观察者定义，但 pass 的合成发生在观察者之下。你在低分辨率下看到两张图一样，不代表把各自放大后拼在一起也一样——**分辨率是观察者的属性，不是图像之间关系的属性**。一旦合成的链条穿过了分辨率，结论就断了。

## 19. 最后：把统计规格再往下推一层

还有一个层次的不可判定性值得点出：连"是否满足规格"本身都不精确。

- 测试集有限，准确率差 0.3% 在 10k 样本上落在噪声内；
- 测试集构成是个选择，换一个划分结论可能反过来；
- 基准会漂移（分布变化、测试集污染 data contamination、榜单过拟合 overfitting）。

所以"精度不降"不是一个能判定的谓词，而是一个**带置信区间的经验判断**。不确定性的层数：

> 数值容差 → 聚合度量 → 有限样本估计 → 分布漂移

传统编译器的不确定性只有第一层，且可以消掉。DL 编译器四层全占，只有第一层是它能控制的。

---

# 结语：一条光谱

回到那句话："往往允许在数值容差内一致。"

如果非要压缩成一个定义，我会这样说：

> **数值容差不是"允许多大误差"的阈值，而是"在哪个观察层级上定义同一性"的声明。** 它是把"是否相同"换成"是否可区分"（从 equality 到 indistinguishability）；是把不可判定的谓词集投影成可计算的标量；是为表示层与语义层之间那条无法填平的沟，架一座宽度和承重都由观察者决定的桥。

三个推论，构成了本文的全部结论：

1. **容差依赖下游，所以不可组合。** 谓词集由观察者给，观察者不在合成链里。因此正确性从"证明问题"退化为"误差预算问题"，CompCert 式的机器验证成为不可能。
2. **容差是代理，所以必然不完备。** 任何标量都是高维误差场的投影，误报与漏报是投影的代价，不是实现缺陷。这解释了为什么工程上必须组合多种度量、分层校验、把第三态显式处理。
3. **容差是定价，所以必须显式。** 谁来吸收误差、由谁决定、出问题谁负责——这些不该隐式存在于编译器作者的直觉里，而应该写成 API、写进门禁、写进基线管理。

由此可以给整件事一个统一的图景。正确性不是二值属性，而是**一条光谱（spectrum）**，位置由三个参数决定：

| 参数 | 光谱左端 | 光谱右端 |
| --- | --- | --- |
| 判据强度 | 逐位相等 | 范数有界 | 任务指标不降 |
| 量化范围 | 所有输入 | 某分布上的高概率 |
| 可组合性 | 可归纳证明 | 只能端到端测试 |

传统编译器站在最左端，因为它对下游一无所知；深度学习编译器站在右端，因为它对下游知道得太多。而在右端，验证手段也必然变成统计的——差分测试、蜕变测试、配对比较、分层门禁，它们给出的保证都是同一句话：

> **在我们测过的分布上，系统的表现没有退化到我们能测出来的程度。**

这句话的分量，取决于测试集有多大、切片切得多细、噪声底有多低。它永远不是"编译正确"的证明。但在缺少形式化规格的世界里，这大概就是所能达到的最好状态——**而认识到它是代理而非真理，恰恰是把它用好的前提。**

---

# 参考文献（References）

**浮点与数值分析**

1. IEEE 754-2019, *Standard for Floating-Point Arithmetic*. <https://ieeexplore.ieee.org/document/8766229>
2. N. J. Higham, *Accuracy and Stability of Numerical Algorithms*, 2nd ed., SIAM, 2002. <https://doi.org/10.1137/1.9780898718027>
3. GCC Wiki, *Floating Point Math*（`-ffast-math` 与相关开关）. <https://gcc.gnu.org/wiki/FloatingPointMath>
4. GCC Manual, *Optimize Options*（`-ffp-contract` 与 FP contraction）. <https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html>
5. NVIDIA, *CUDA Math API — Mathematical Functions Accuracy*. <https://docs.nvidia.com/cuda/cuda-math-api/>

**深度学习编译器与算子**

6. A. Lavin, S. Gray, "Fast Algorithms for Convolutional Neural Networks", CVPR 2016. <https://arxiv.org/abs/1509.09308>
7. B. Jacob et al., "Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference", CVPR 2018. <https://arxiv.org/abs/1712.05877>
8. P. Micikevicius et al., "Mixed Precision Training", ICLR 2018. <https://arxiv.org/abs/1710.03740>
9. K. Papineni et al., "BLEU: a Method for Automatic Evaluation of Machine Translation", ACL 2002. <https://aclanthology.org/P02-1040/>
10. Apache TVM. <https://tvm.apache.org/>
11. OpenXLA / XLA. <https://openxla.org/xla>
12. StableHLO Specification. <https://github.com/openxla/stablehlo/blob/main/docs/spec.md>
13. ONNX. <https://onnx.ai/>
14. ONNX Runtime. <https://onnxruntime.ai/>
15. NVIDIA TensorRT. <https://developer.nvidia.com/tensorrt>
16. NVIDIA Polygraphy（TensorRT 精度调试与逐层比较工具）. <https://github.com/NVIDIA/TensorRT/tree/main/tools/Polygraphy>

**验证与测试**

17. CompCert（经过机器验证的 C 编译器）. <https://compcert.org/>
18. W. M. McKeeman, "Differential Testing for Software", *Digital Technical Journal*, 10(1), 1998. <https://www.cs.tufts.edu/~mcikeema/differential.pdf>
19. X. Yang, Y. Chen, E. Eide, J. Regehr, "Finding and Understanding Bugs in C Compilers"（Csmith）, PLDI 2011. <https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf>
20. Csmith 项目主页. <https://github.com/csmith-project/csmith>
21. V. Le, M. Afshari, Z. Su, "Compiler Validation via Equivalence Modulo Inputs", PLDI 2014. <https://doi.org/10.1145/2594291.2594334>
22. J. Liu et al., "NNSmith: Generating Diverse and Valid Test Cases for Deep Learning Compilers", ASPLOS 2023. <https://arxiv.org/abs/2207.13066>
23. J. Liu et al., "Tzer: A Fuzzing Framework for Deep Learning Compilers", ICSE 2022. <https://doi.org/10.1145/3510003.3510088>
24. A. Zeller, R. Hildebrandt, "Simplifying and Isolating Failure-Inducing Input"（delta debugging）, *IEEE TSE*, 2002. <https://doi.org/10.1145/566171.566191>
25. Z3 Theorem Prover. <https://github.com/Z3Prover/z3>

**统计、指标与哲学**

26. Q. McNemar, "Note on the sampling error of the difference between correlated proportions or percentages", *Psychometrika*, 1947. <https://doi.org/10.1007/BF02295996>
27. MLCommons, *MLPerf Inference Benchmarks*. <https://mlcommons.org/benchmarks/inference-datacenter/>
28. Stanford Encyclopedia of Philosophy, "Identity of Indiscernibles". <https://plato.stanford.edu/entries/identity-indiscernible/>

**框架文档**

29. PyTorch, `torch.testing.assert_close`（默认容差表）. <https://docs.pytorch.org/docs/stable/testing.html>
30. PyTorch, `torch.set_float32_matmul_precision`. <https://docs.pytorch.org/docs/stable/generated/torch.set_float32_matmul_precision.html>
31. PyTorch Releases（TF32 默认值变更记录）. <https://github.com/pytorch/pytorch/releases>
32. JAX Documentation（`precision` 与 `default_matmul_precision`）. <https://docs.jax.dev/en/latest/jax.html>

---

**关于引用可靠性的说明**：文中的定量结论（PyTorch 默认容差数值、TF32 默认值变更的版本、MLPerf 的 99%/99.9% 门槛、`torch._dynamo` 的精度检查方式等）为按记忆复述，具体版本与数值请以对应官方文档为准；第 22、23 条文献的会议归属与第 18 条的具体卷期，建议按 DOI/arXiv 页面再核对一次。