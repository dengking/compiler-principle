# Live Variables Analysis

Live variables analysis tells whether the value of variable $v$ at program point $p$ could be used along some path in CFG starting at $p$.
If so, $v$ is live at $p$; otherwise, $v$ is dead at $p$.

Information of **live variables** can be used for **register allocations**.

e.g., at some point all registers are full and we need to use one, then we should favor using a register with a **dead value**.

## 如何理解transfer function?

$$
\begin{aligned}
\text{OUT}[B] &= \bigcup_{\text{$S$ a successor of } B} \text{IN}[S] \\
\text{IN}[B] &= \text{use}_B \cup (\text{OUT}[B] - \text{def}_B)
\end{aligned}
$$


通过output来算input的活跃变量

为什么要减去def?因为因为def是当前bb才激活的，那么之前肯定是可以从register中干掉的，因此可以将input program point的消除。
在当前bb中的use，在input program point肯定是活跃的，因为只有这样它才能够被use。
