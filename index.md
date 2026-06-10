# Vext Language Documentation

Welcome to the official documentation for the **Vext Programming Language**.

Vext is an implicitly yet statically typed, bytecode-compiled language designed for speed, predictable memory usage, and natural expression. It features an intuitive C-style syntax structure, allowing developers to build robust scripts and applications with minimal boilerplate. 

---

## 📚 What is Vext?

Vext is built around a few core philosophies:
1. **Safety and Predictability:** Vext uses a stack-based Virtual Machine and handles its own robust value lifecycles, reducing the reliance on aggressive garbage collection pauses.
2. **Familiar Syntactical Sugar:** If you know C, C++, or C#, you know Vext. Control flow (`if`, `while`, `for`), blocks `{ }`, and standard logic follow standard C-family traditions.
3. **Automated Typings:** The `auto` keyword handles complex inferences, while you can easily drop down to raw primitives like `int` and `float` for strict mathematical domains.
4. **Deep Math and IO Integration:** The Vext Standard Library provides direct, natively hyper-optimized access to core mathematical functions (`Math.Sin()`, `Math.Sqrt()`) and system interactions (`IO.Println()`).

---

## 📖 Using these Docs

These documents are structured sequentially to take you from a beginner to an advanced Vext developer.

### [1. Lexical Structure](Language/LexicalStructure.md)
Discover the fundamental tokens of Vext. Learn about valid identifiers, whitespace behaviors, single-line comments (`//`), string interpolations, and reserved keywords.

### [2. Types and Variables](Language/TypesAndVariables.md)
Master Vext's robust intrinsic typing system (`int`, `float`, `bool`, `string`). Discover how the `auto` keyword infers memory mapping, and how strings coerce numbers cleanly without manual casting.

### [3. Expressions and Operators](Language/ExpressionsAndOperators.md)
Dive deep into the order of operations. View the comprehensive operator precedence table covering everything from unary postfix (`i++`) to complex logical `||` branches.

### [4. Control Flow](Language/ControlFlow.md)
Navigate logic using `if/else`, bounding `while` loops, and fully realized `for` loops. Understand boolean truthiness and exact scoping limits.

### [5. Functions](Language/Functions.md)
Build robust, reusable components. Understand `auto` parameters, `numeral` types, return path enforcement, default arguments, and shadow recursion.

### [6. Standard Library Reference](StdLib/)
- **[IO Module](StdLib/IO.md):** Printing and formatting to output streams.
- **[Math Module](StdLib/Math.md):** Advanced trigonometry and exponentiation mapping directly to the underlying CPU logic.

### [7. Execution Model & Errors](ExecutionModel.md)
Learn how the stack-based Virtual Machine reads your code and how compiler diagnostic errors are thrown.

### [8. Formal Language Grammar (EBNF)](LanguageGrammar.md)
The strict technical syntax rules defining valid Vext source files.

---

*Ready to start? Dive into the **[Lexical Structure](Language/LexicalStructure.md)** to begin executing Vext.*
