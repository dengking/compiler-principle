# Equality Saturation
等式饱和(equality saturation)

为解决阶段顺序问题，**e-graph（等价图，Equivalence Graph）** 用等价类（E-Class）同时保存表达式的所有等价形式：先尽可能应用所有改写规则（Rewrite Rule），再用代价函数提取（Extraction）最优形式。研究工具有 `egg`（e-graphs good），工业应用有 Cranelift 的 aegraph。


**等式饱和（Equality Saturation）** 是一种程序与查询优化技术，它借助 **e-图（e-graph）** 把表达式或程序的所有等价改写版本同时保留下来，直到规则不再产生新信息（达到“饱和”）后再从中挑出最优解，从而避开传统优化里的“阶段排序（phase-ordering）”难题；你可以先看 [迈向关系型上下文等价饱和 - alphaXiv](https://alphaxiv.org) 了解其核心与前沿扩展。

### 为什么需要它
传统编译器或优化器常采用“改写一次、丢弃旧版本”的流水线。一旦先做了某步变换，可能堵死后续更优的改写路径。等式饱和的做法是**不丢弃旧形式**：比如把 `a × 2` 和 `a << 1` 放进同一个等价类（e-class），后续仍能继续化简或发现更高层结构。

### 核心工作流
1. **构建 e-图**：把初始表达式编码进 e-图，用 e-类（e-class）分组表示彼此等价的项。
2. **规则匹配与合并**：在只读阶段匹配重写规则的左侧，在写入阶段生成右侧并做等价合并（union），随后重建不变量（rebuild）。
3. **饱和判定**：当所有可用重写都无法再往 e-图里塞入新信息时停止（或达到步数/内存上限）。
4. **萃取（Extraction）**：按代价函数（cost function）从目标 e-类中选出最优表达式。

具体实现细节可参考 [egg教程（一）：e-graphs and equality saturation的概念](https://tencent.com) 的伪代码拆解，或结合 [Egg：一个基于E-Graph 优化Equality Saturation 的Rust 库（一）](https://zhihu.com) 理解工程实践。

### 常见痛点与演进方向
* **组合爆炸与终止性**：结合律、交换律（AC）等规则容易让 e-图膨胀甚至难收敛；[论文评述] Associativity and Commutativity in Equality Saturation 讨论了用多集存储等思路缓解 AC 爆炸，[等式饱和的语义基础｜arXiv 2501.02413 - arXivDaily](https://arxivdaily.com) 则从不动点语义与终止性切入。
* **上下文依赖与复杂程序**：全局等价假设在带条件/副作用的优化里会出错，长序列循环或张量优化也常需要引导策略（如草图引导或规则合成）。


## wikipedia [E-graph](https://en.wikipedia.org/wiki/E-graph)
