# Abstract interpretation

Abstract interpretation is ==a formal methods technique in computer science that approximates program behavior without running the program on every input==. Introduced by Patrick Cousot and Radhia Cousot in 1977, it computes a sound over-approximation of possible runtime states so tools can prove properties or find bugs in finite time.

## Why It Exists

Exact runtime behavior for arbitrary programs is **undecidable**, and testing or bounded model checking only covers a subset of executions. Abstract interpretation trades completeness for soundness: 
- **Soundness:** If an analysis proves no bad state is reachable in the **abstract model**, none can occur in actual execution. 
- **Imprecision:** Over-approximations can produce false alarms when abstract states overlap forbidden conditions without matching real executions. 

## Core Concepts

- **Abstract domains:** Simplified representations of concrete values, such as signs (`+`, `-`, `0`), numeric intervals (`[a, b]`), or relational constraints (octagons and polyhedra). 

- **Galois connections:** Abstraction (α) and concretization (γ) functions that link concrete and abstract domains safely. 

- **Fixpoint iteration:** Repeatedly applying abstract transfer functions across control flow until states stabilize. 

- **Widening and narrowing:** Operators that force termination on infinite or tall lattices and refine overly coarse bounds afterward. 

## Common Uses

- **Compilers:** Enabling safe optimizations, dead-code elimination, and type or range checks. Users on [r/Compilers](https://www.reddit.com/r/Compilers/comments/1gv4dbm/abstract_interpretation_in_a_nutshell/) agree that abstract interpretation lets compilers infer properties via abstract execution and support optimizations safely when abstractions are designed carefully. 

- **Static analysis and verification:** Detecting null dereferences, out-of-bounds accesses, integer overflows, and safety violations in critical software. 

## wikipedia [Abstract interpretation](https://en.wikipedia.org/wiki/Abstract_interpretation)

