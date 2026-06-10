# Vext Language Reference

Welcome to the **Vext Language Specification**. Vext is a statically-analyzed, dynamically-typed scripting language designed for fast execution, seamless tool integration (like VS Code), and high developer ergonomics.

---

## Activity
![Alt](https://repobeats.axiom.co/api/embed/9745b2ecd17b8ca3ef8d5fbbebf6beb6f7c979ca.svg "Repobeats analytics image")

---

## Philosophy
Vext is built on a C-style syntax but aims to eliminate boilerplate through type inference (`auto`) and automatic coercion for safe primitives while remaining strictly typed under the hood. It compiles entirely Ahead-Of-Time (AOT) to a custom virtualization bytecode, guaranteeing syntax correctness before execution begins.

## Documentation Index

Explore the core features of the language through the following deep-dive guides:

1.  **[Lexical Structure](Language/LexicalStructure.md)**: Discover the fundamental tokens of Vext, comments, literals, and keywords.
2.  **[Types and Variables](Language/TypesAndVariables.md)**: Master Vext's robust intrinsic typing system (`int`, `float`, `bool`, `string`) and the `auto` keyword.
3.  **[Expressions and Operators](Language/ExpressionsAndOperators.md)**: Dive deep into the order of operations and the comprehensive operator precedence table.
4.  **[Formal Grammar (EBNF)](LanguageGrammar.md)**: The strict technical syntax rules defining valid Vext source files.
5.  **[Control Flow](Language/ControlFlow.md)**: Navigate logic using `if/else`, bounding `while` loops, and fully realized `for` loops.
6.  **[Functions](Language/Functions.md)**: Build robust components, understand `auto`/`numeral` parameters, default arguments, and shadow recursion.
7.  **[Standard Library Reference](index.md#6-standard-library-reference)**: Exhaustive manual for the built-in `IO` and `Math` modules.
8.  **[Execution Model & Errors](ExecutionModel.md)**: Learn how the stack-based Virtual Machine reads your code and how compiler diagnostic errors are thrown.
