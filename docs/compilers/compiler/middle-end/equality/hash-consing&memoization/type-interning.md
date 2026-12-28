**类型内部化**（type interning / hash-consing，也叫“唯一化”）指编译器用类型自身的结构作为 key，维护一张全局表，使等价的类型在内存中只有一份。这样，判断两个结构相同的类型是否相等，就变成比较两个指针，只需一次指针比较。三种编译器对此的分歧，恰好展示了三种典型取舍。

## LLVM：context 级的结构唯一化

- 所有 `Type` 都由 `LLVMContext` 拥有，内存来自 context 的 `BumpPtrAllocator`；类型**不可变**，构造完成即唯一化，`Type` 上没有“替换”操作。
- 唯一化发生在构造入口：`IntegerType` 在 `LLVMContextImpl` 里用“小位宽数组 + DenseMap”按位宽缓存；`FunctionType`、`ArrayType`、`VectorType`、字面量 `StructType` 走 `TypeUniquer` / context 内的类型集合，用结构哈希（返回类型、参数、变参标志、元素类型等）查表，命中就返回已有指针。
- 因此 `Type::getInt32Ty(Ctx)` 每次返回同一个指针，`StructType::get(Ctx, {i32, i8})` 调用两次也是同一个指针，`cast<StructTy>(ty)` 也非常快。
- 两个例外一定要记住：命名结构体 `StructType::create(Ctx, "S")` 是**名义**（nominal）的，按名字区分，并且 `setBody` 可变，这正是表示递归类型的办法；指针类型自 LLVM 17 起是不透明（opaque）的，`ptr` 不再带元素类型，于是指针的唯一化空前简单。
- 代价：类型直到 `LLVMContext` 销毁才释放；跨 context 的两个 `Type*` 没有任何关系，不能比较。

## rustc：`'tcx` arena 上的 intern

- `Ty<'tcx>` 实质是 `Interned<'tcx, TyKind<'tcx>>`，即 arena 里 `&'tcx TyKind` 的薄包装；`'tcx` 是整个编译期的 arena 生命周期，所有类型活到编译结束。
- 构造走 `tcx.mk_ty(...)` 之类入口，经 `Interner` 实现把 `TyKind` 按结构哈希放进分片的 `InternedSet`（`rustc_data_structures::intern`），命中就返回同一指针。所以 `Ty` 是 `Copy` 的，`ty_a == ty_b` 就是指针比较。
- 收益很大：trait 选择、canonicalization、query key 的比较，以及大量以类型为键的记忆化，都从 O(size) 变成 O(1)，这是 rustc 能在泛型代码上做细粒度增量查询的前提。
- 一并 intern 的还有 `Region`、`GenericArgs`、`Const`、`Predicate`/`Clause` 等：泛型的每个参数也变成指针。
- 递归类型问题被 `Adt(DefId, GenericArgs)` 这类构造切断：intern 表里存的是指向 `DefId` 和已 intern 的泛型实参的指针，图可以自引用，因为构造是自底向上完成的。
- 代价方面：指针身份在跨进程时没有意义，因此增量编译和 dep-graph 序列化绝不能使用它，而是用 `HashStable` / 稳定哈希推导的 `DefPathHash`。另外 intern 表只增不减，对大 crate 来说，这部分内存相当显著。

## GHC：反面做法（把唯一化下沉）

- GHC 对核心 `Type` **不做**全局 hash-consing，它是普通 ADT：`TyVarTy` / `AppTy` / `TyConApp` / `ForAllTy` / `LitTy` / `CastTy` / `CoercionTy`。
- 唯一化下沉到 `TyCon`、`Name`、`Var`、`FastString` 这些“叶节点”上，各自带 `Unique`，比较时走指针相等。
- 因此类型相等判断主要靠 `eqType` 做结构比较，最快的路径是 `TyCon` 指针相等；它并非 O(1) 整体比较。作为交换，它避免了 arena 生命周期和“共享让 GC 长时间保留整张类型图”的问题，类型可以像普通值一样被 GC 回收，也可以自由地跨 binding 复用。
- 运行时的 `TypeRep`（`Typeable`）另有一套带 `Fingerprint` 和缓存的机制，跟编译器内部的 `Type` 是两回事，不要混。

## 共性与注意事项

- **构造顺序**：结构哈希要求子项已经 interned，所以只能自底向上建；递归类型必须靠 nominal 节点（LLVM 的命名 struct、rustc 的 `DefId`、GHC 的 `TyCon`）打破环。
- **成本转移**：把 O(n) 的比较换成构造时的 O(n) 哈希（通常配一个缓存的 hash 值），并使内存只增不减。
- **生命周期绑定**：intern 表天然依附于某个上下文（`LLVMContext`、`'tcx`、全局缓存），超出这个作用域后指针身份即失效。这决定了它不能直接用于序列化、确定性输出和跨模块指纹，必须另加一套稳定哈希。
- **别名/投影**：`TyKind::Alias`（rustc）、类型族（GHC）、类型别名（LLVM 无此概念）意味着“相等”要区分结构相等和规范化后相等。intern 只保证前者，通常还要配合 canonicalization 才有用。