形式化
data: application specific data(abstraction)
over-approximation: 牺牲completeness-达到soundness

safe-approximation: over-approximation|under-approximation

transfer-function

data flow analysis application的要素:
- data abstraction(需要明确domain)
- flow safe-approximation strategy
- transfer function and control flow handling


In each data-flow analysis application, we associate with every program point a **data-flow value** that represents an _abstraction_ of the set of **all** possible **program states** that can be observed for that point.

domain: the set of **all** possible **program states** 



Data-flow analysis is to **find a solution** to a set of **safe-approximation-directed constraints** on the _IN[s]_’s and _OUT[s]_’s, for all _statements s_.

- constraints based on semantics of statements (_transfer functions_)
- constraints based on the _flows of control_
	- with basic block
	- among basic block

tips: data flow equation

The meet operator $\boldsymbol{\land}$ is used to summarize the contributions from different paths at the confluence of those paths

翻译: **交算子（∧）用于在多条路径的汇合点，汇总来自各条路径的信息贡献。**

## reaching definition analysis

intra-procedural CFG: 不涉及method call

两个核心问题:
1. halting problem(停机问题): while(changes to any OUT occur) 为什么能停
2. 为什么停止的时候就是最终解(safe to terminate by this condition)

Q1:
halting problem(停机问题): while(changes to any OUT occur) 的解释: 

![](compilers/compiler/books&courses/南京大学-软件分析/data-flow-analysis-I/halt-problem.png)

Q2:
从transfer function来进行解释: 对于每个basic block，它的kill、gen永远是固定的，因此如果input(输入)不变了，那么输出肯定不在变化；