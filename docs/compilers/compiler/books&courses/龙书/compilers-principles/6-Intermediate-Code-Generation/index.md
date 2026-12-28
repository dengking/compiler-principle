# 6 Intermediate-Code Generation

- [6.1 Variants of Syntax Trees](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.1-Variants-of-Syntax-Trees.md)
- [6.10 Summary of Chapter 6](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.10-Summary-of-Chapter-6.md)
- [6.11 References for Chapter 6](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.11-References-for-Chapter-6.md)
- [6.2 Three-Address Code](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.2-Three-Address-Code.md)
- [6.3 Types and Declarations](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.3-Types-and-Declarations.md)
- [6.4 Translation of Expressions](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.4-Translation-of-Expressions.md)
- [6.5 Type Checking](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.5-Type-Checking.md)
- [6.6 Control Flow](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.6-Control-Flow.md)
- [6.7 Backpatching](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.7-Backpatching.md)
- [6.8 Switch-Statements](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.8-Switch-Statements.md)
- [6.9 Intermediate Code for Procedures](compilers/compiler/books&courses/龙书/compilers-principles/6-Intermediate-Code-Generation/6.9-Intermediate-Code-for-Procedures.md)

## 章首内容

Intermediate-Code
Generation
In the analysis-synthesis model of a compiler, the front end analyzes a source program and creates an intermediate representation, from which the back end generates target code. Ideally, details of the source language are confined to the front end, and details of the target machine to the back end. With a suitably defined intermediate representation, a compiler for language i and machine j can then be built by combining the front end for language i with the back end for machine j. This approach to creating suite of compilers can save a considerable amount of effort: m 2 n compilers can be built by writing just m front ends and n back ends.
This chapter deals with intermediate representations, static type checking, and intermediate code generation. For simplicity, we assume that a compiler front end is organized as in Fig. 6.1, where parsing, static checking, and intermediate-code generation are done sequentially; sometimes they can be combined and folded into parsing. We shall use the syntax-directed formalisms of
Chapters 2 and 5 to specify checking and translation. Many of the translation schemes can be implemented during either bottom-up or top-down parsing, using the techniques of Chapter 5. All schemes can be implemented by creating a syntax tree and then walking the tree.
Intermediate
Static intermediate Code
Parser Code
Checker code Generator
Generator front end back end
Figure 6.1: Logical structure of a compiler front end
Static checking includes type checking, which ensures that operators are applied to compatible operands. It also includes any syntactic checks that remain after parsing. For example, static checking assures that a break-statement in
C is enclosed within a while-, for-, or switch-statement; an error is reported if such an enclosing statement does not exist.
The approach in this chapter can be used for a wide range of intermediate representations, including syntax trees and three-address code, both of which were introduced in Section 2.8. The term “three-address code” comes from instructions of the general form x = y op z with three addresses: two for the operands y and z and one for the result x.
In the process of translating a program in a given source language into code for a given target machine, a compiler may construct a sequence of intermediate representations, as in Fig. 6.2. High-level representations are close to the source language and low-level representations are close to the target machine. Syntax trees are high level; they depict the natural hierarchical structure of the source program and are well suited to tasks like static type checking.
High Level Low Level
Source Target
Intermediate 1 1 1 Intermediate
Program Code
Representation Representation
Figure 6.2: A compiler might use a sequence of intermediate representations
A low-level representation is suitable for machine-dependent tasks like register allocation and instruction selection. Three-address code can range from high- to low-level, depending on the choice of operators. For expressions, the differences between syntax trees and three-address code are superficial, as we shall see in Section 6.2.3. For looping statements, for example, a syntax tree represents the components of a statement, whereas three-address code contains labels and jump instructions to represent the flow of control, as in machine language.
The choice or design of an intermediate representation varies from compiler to compiler. An intermediate representation may either be an actual language or it may consist of internal data structures that are shared by phases of the compiler. C is a programming language, yet it is often used as an intermediate form because it is flexible, it compiles into efficient machine code, and its compilers are widely available. The original C++ compiler consisted of a front end that generated C, treating a C compiler as a back end.
