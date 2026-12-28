## 过程间优化

| 优化 | 作用 |
|---|---|
| IPSCCP（Interprocedural SCCP） | 跨函数的常量传播 |
| GlobalOpt（全局变量优化） | 优化全局变量，如只被赋值一次的全局变量变为常量 |
| 函数属性推断 | 推断 `readonly`、`nounwind` 等，帮助调用者（Caller）优化 |
| 参数提升（Argument Promotion） | 把只读的指针参数改为按值传递 |
| 死参数消除（Dead Argument Elimination） | 删除未使用的参数和返回值 |
| 函数特化（Function Specialization） | 为常量参数生成专门的函数版本 |
| 函数合并（MergeFunctions） | 合并完全相同的函数，减小体积 |
| GlobalDCE（全局死代码消除） | 删除未使用的函数和全局变量 |

### wikipedia [Interprocedural optimization](https://en.wikipedia.org/wiki/Interprocedural_optimization)


For languages that compile on a file-by-file basis, effective IPO across [translation units](https://en.wikipedia.org/wiki/Translation_unit_\(programming\) "Translation unit (programming)") (module files) requires knowledge of the "entry points" of the program so that a **whole program optimization** (**WPO**) can be run. In many cases, this is implemented as a **link-time optimization** (**LTO**) pass, because the whole program is visible to the linker.