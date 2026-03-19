# Vext Language Reference

Welcome to the **Vext Language Specification**. Vext is a statically-analyzed, dynamically-typed scripting language designed for fast execution, seamless tool integration (like VS Code), and high developer ergonomics.

## Philosophy
Vext is built on a C-style syntax but aims to eliminate boilerplate through type inference (`auto`) and automatic coercion for safe primitives while remaining strictly typed under the hood. It compiles entirely Ahead-Of-Time (AOT) to a custom virtualization bytecode, guaranteeing syntax correctness before execution begins.

## Documentation Index

Explore the core features of the language through the following deep-dive guides:

1.  **[Language Overview & Syntax](SyntaxAndVariables.md)**: Variables, Primitive constraints, Operators.
2.  **[Formal Grammar (EBNF)](LanguageGrammar.md)**: The strict technical syntax rules defining valid Vext source files.
3.  **[Type System Behavior](TypeSystem.md)**: Deep dive into the mechanics of `auto`, data types, implicit casting, and type extraction.
4.  **[Control Flow & Loops](ControlFlow.md)**: Detailed evaluation semantics for branching and iterative bounds.
5.  **[Functions & Scoping](Functions.md)**: Encapsulation rules, parameter inference (`numeral`), and shadowing algorithms.
6.  **[Standard Library Reference](StandardLibrary.md)**: Exhaustive manual for the built-in `IO` and `Math` modules.
7.  **[Execution Model & Errors](ExecutionModel.md)**: Learn how the stack-based Virtual Machine reads your code and how compiler diagnostic errors are thrown.
