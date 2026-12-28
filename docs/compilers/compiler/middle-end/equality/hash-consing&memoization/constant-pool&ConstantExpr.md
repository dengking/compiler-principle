“常量池 / ConstantExpr”这两个词放在一起，通常指向 LLVM IR 里常量的表示方式。简要说明如下：

**常量池（常量唯一化）**
LLVM 中常量不在函数体里分配，也不单独建表：每个常量按值唯一化（uniqued），整个 `Module` 里同一个值只有一份实例。`ConstantInt::get(i32, 5)` 多次调用返回同一个对象；复合常量（`ConstantStruct`、`ConstantArray`、`ConstantAggregateZero` 等）也按结构和元素唯一化。所以你看到的“常量池”其实是 `LLVMContext` 内部的常量唯一化表，而不是像 JVM 那样显式的 constant pool 索引表。

**`ConstantExpr`**
它是 `Constant` 的子类，表示“编译期对一个或多个常量做运算得到的结果”，例如：

```llvm
@x = global i32 0
@y = global ptr getelementptr (i32, ptr @x, i32 1)   ; 这里的 gep 就是 ConstantExpr
```

常见形式有 `getelementptr`、`bitcast`、`ptrtoint`/`inttoptr`、`trunc`/`zext` 以及算术/比较运算。关键点：

- 它是**常量**，可以出现在全局初始化器、数组长度、指令操作数等任何要求常量的位置。
- 它会做常量折叠（constant folding）：能算出具体值的（如 `add i32 1, 2`）直接折成 `ConstantInt 3`；但涉及指针的（GEP、bitcast）通常保留为 `ConstantExpr`，因为优化器需要它们来改写指针表达式。
- 相关 API 是 `ConstantExpr::get...`（如 `ConstantExpr::getGetElementPtr`），判断时用 `isa<ConstantExpr>` / `dyn_cast`。
- LLVM 近年在收缩 `ConstantExpr` 的适用范围，倾向用普通指令加常量替代，因此不同版本行为会有差别，写 pass 时最好按 `Constant` 基类处理，而不是假定一定是 `ConstantExpr`。

你具体想了解哪一块：某个 pass 里怎么处理它们、某个版本的 API，还是某个自定义 IR 里的常量池设计？告诉我场景，我再展开。