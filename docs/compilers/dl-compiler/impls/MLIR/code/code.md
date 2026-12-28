核心原则只有一条：**MLIR 的源码不能只靠“读”掌握，必须以“改”来驱动阅读**。先弄清 3 个抽象，再按 5 个阶段逐层推进，每个阶段都用一个可运行的练习来检验，比通读 `lib/IR/` 更有效。

## 0. 先建立三个核心概念（1–2 天）

读源码之前，先弄明白下面三件事，否则后面的代码都只是语法细节：

1. **Operation 是唯一的节点**，`Op<>` 只是对 `Operation*` 的零开销包装，没有虚函数表。
2. **Type 与 Attribute 都是 uniqued 的**（`MLIRContext` 里按 storage + KeyTy 哈希去重），因此指针相等就表示语义相等。
3. **所有变换都只有两条路径**：greedy pattern rewriter（重写并折叠）与 DialectConversion（跨 dialect 合法性转换）。

配套阅读：`docs/LangRef.md` 的 IR 结构一节、`docs/PatternRewriter.md`、`docs/DialectConversion.md`。这三份文档比任何源码都更能快速建立整体认识。

## 1. 阶段一：IR 核心（约 1 周）

**读**：`include/mlir/IR/Operation.h`、`Value.h`、`Type.h`、`Attribute.h`、`Block.h`、`Region.h`，然后 `lib/IR/Operation.cpp`、`MLIRContext.cpp` 的 storage uniquer 部分。

**练习（关键）**：写一个小工具或 pass，遍历函数里的所有 op，打印 op 名、operand 和 result 的类型，并用 `op->getAttr("...")` 读取一个属性。遇到不确定的行为时，就用 `mlir-opt -mlir-print-op-generic` 对比 generic 形式。

**验收**：能不看文档说出 `Value` 的两种来源、`OpResult` 与 `BlockArgument` 的区别、为什么 `Type` 可以 `==` 比较、`Operation` 的 properties 与 attributes 区别（这是较新的设计，容易忽略）。

## 2. 阶段二：ODS 与 TableGen（约 1 周）

这是 MLIR 最独特也最劝退的部分，建议**先运行 tblgen，再读源码**：

```bash
mlir-tblgen -gen-op-decls FooOps.td -I include
mlir-tblgen -gen-op-defs  FooOps.td -I include
```

打开生成的 `.h.inc` 和 `.cpp.inc`，对照 `.td` 看每个字段生成了什么。读一个最小 dialect 的完整链路：`include/mlir/Dialect/Arith/IR/ArithOps.td` → `ArithOps.cpp.inc` → `lib/Dialect/Arith/IR/ArithOps.cpp`。

**练习**：在 `examples/standalone`（或新建一个 toy dialect）里增加一个带自定义 assembly format、一个 verifier、一个 canonicalizer 的 op。让 `mlir-opt --show-dialects` 能列出它。

**验收**：能解释 `Op<...>` 的 traits 是编译期约束、interface 是运行期多态，以及为什么 assembly format 声明式写法比手写 parser 更好。

## 3. 阶段三：Pattern 与 Pass 机制（1–2 周）

**读**：`include/mlir/IR/PatternMatch.h`（重点是 `RewritePattern`、`PatternRewriter`、`ConversionPatternRewriter` 的差异）、`lib/Rewrite/PatternApplicator.cpp`、`lib/Transforms/Canonicalizer.cpp`、`lib/Pass/PassManager.cpp`。

**练习**：
- 写一个 `OperationPass<func::FuncOp>`，用 `applyPatternsAndFoldGreedily` 做一点替换，并跑 `-mlir-print-ir-after-all` 观察。
- 故意写一个会无限循环的 pattern，观察 greedy driver 的迭代上限与报错，这样就能理解 `GreedyRewriteConfig` 的 `maxIterations`、`useTopDownTraversal` 为什么存在。

**验收**：能说清 pass manager 为什么是**按 operation 嵌套**而非线性列表、`AnalysisManager` 的失效规则、`getDependentDialects()` 的作用（不声明会在动态加载时崩溃，这是很常见的问题）。

## 4. 阶段四：DialectConversion（1 周，最关键的实战）

**读**：`docs/DialectConversion.md` → `lib/Rewrite/DialectConversion.cpp` 的 `ConversionTarget`、`TypeConverter`、`ConversionPattern` 部分 → 再挑一个简单的 conversion：`lib/Conversion/ArithToLLVM/`。

**练习**：把 `arith.addi` 之类的 op 转成另一种表示，用 `ConversionTarget` 标 legal/illegal，观察 `unrealized_conversion_cast` 何时出现、何时消失。这能让你真正理解 full vs partial conversion。

**验收**：能说出 `ConversionPatternRewriter` 与普通 `PatternRewriter` 的三个本质差异（合法性检查、type conversion、in-place 修改限制）。

## 5. 阶段五：选一条主线 dialect 深入（2 周+）

不要全部看，选一条与你目标相关的：

| 方向 | 主线 | 入口 |
|---|---|---|
| 编译器前端 / 高层优化 | Linalg + Tensor + Tiling | `lib/Dialect/Linalg/Transforms/` |
| 内存与代码生成 | MemRef + Bufferization | `lib/Dialect/Bufferization/` |
| GPU / 加速器 | GPU + NVGPU/AMDGPU/ArmSME | `lib/Dialect/GPU/` |
| 异构与框架接入 | TOSA / StableHLO / Torch | `lib/Conversion/TosaToLinalg/` |
| 元编程与调度 | Transform dialect | `lib/Dialect/Transform/` |

## 具体方法：五个提效手段

1. **把 `test/` 当文档读**。每个 pass 都有 `test/Dialect/Foo/*.mlir` 和 `// RUN: mlir-opt ... | FileCheck`，从测试反推 pass 的行为，比读实现更快。
2. **用 `git log` 和 `git blame` 学习设计意图**。MLIR 的 commit message 质量很高，很多“为什么这样设计”只在 commit 里。
3. **用调试器代替猜测**。`--debug-only=dialect-conversion`、`-mlir-print-ir-after-all`、`-mlir-print-op-generic` 这三条命令能解决大部分困惑。
4. **在现有 dialect 里改一行，而不是新建一个**。最快的理解方式是给 `ArithOps.td` 加一个 trait，然后看哪些测试失败。
5. **用 LLVM 的 `-DMLIR_ENABLE_DUMP` 和单元测试**。`unittests/IR/` 里的测试是核心数据结构的最小可运行示例。

## 需要避免的常见问题

- **一开始就通读 `lib/IR/` 全部**：`Operation.cpp` 有几千行，其中大量是 assembly format 生成代码与边界情况，应先看头文件接口。
- **混淆 greedy 与 conversion**：两者混用会导致 legality 失效，这是初学者最常遇到的问题。
- **忽略 TableGen**：手写 op 会绕过 trait 与 interface 体系，之后无法与现有 pass 配合。
- **只读不写**：MLIR 的抽象设计只有在你亲手让它报错之后才能理解。

如果你想更具体，可以告诉我你的目标（例如“接入一个新硬件后端”、“写前端到 Linalg 的 lowering”、“做 IR 级优化 pass”），我可以给出一条针对性的、按文件排列的阅读顺序。