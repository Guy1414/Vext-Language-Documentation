# Core Syntax & Declarations

Vext syntax heavily mirrors C and Java but eliminates boilerplate by incorporating semantic type inference. Code blocks execute linearly. 

Every statement must conclude with a semicolon `;`. Whitespace and line breaks are universally ignored by the compiler outside of explicit string literals.

```vext
int a = 1; int b = 2; // Perfectly valid 
```

## Primitive Types
All data in Vext evaluates down to four primitive structs:
1.  **`int`**: 64-bit signed integer. 
2.  **`float`**: 64-bit double-precision floating point.
3.  **`bool`**: A binary `true` or `false` flag.
4.  **`string`**: A UTF-16 text block enclosed explicitly in `"` double quotes.

## Variables & Declaration Initialization

You allocate memory by specifying a type map and a unique identifier (which must begin with a letter or underscore, and may contain numbers).
```vext
int playerHealth;       // Declared without explicit initialization (Defaults internally to 0)
playerHealth = 100;     // Assigned

string userName = "Admin"; // Initialized inline
```

### Type Inference (`auto`)
If you supply an immediate value during declaration, you can bypass explicit typing by invoking `auto`. The compiler aggressively deduces the required map.
```vext
auto temperature = 98.6;   // Evaluates locally to 'float'
auto isLoggedIn = false;   // Evaluates locally to 'bool'
```

## Operators and Precedence

Vext executes mathematical expressions using strict precedence climbing.

1.  **Grouping**: `()`
2.  **Exponentiation**: `**`
3.  **Unary**: `-`, `+`, `!` (Logical NOT)
4.  **Multiplication/Division**: `*`, `/`, `%`
5.  **Addition/Subtraction**: `+`, `-`
6.  **Comparisons**: `<`, `>`, `<=`, `>=`, `==`, `!=`
7.  **Logical**: `&&` (AND), `||` (OR)

### Tricky Edge Case: Order of Operations

Mathematical evaluation honors standard arithmetic precedence over literal chronological layout.

```vext
// Evaluates internally to: 5 + ( 10 * 2) = 25
auto result = 5 + 10 * 2; 

// Evaluates internally to: (5 + 10) * 2 = 30
auto fixedResult = (5 + 10) * 2; 
```

### Unary Incrementing
If you need to rapidly increase a number or update a counter in a loop, you can append `++` or `--` postfix evaluators, or bypass full assignment using compound operators (`+=`).
```vext
int counter = 0;
counter++;  // Resolves counter to 1
counter += 5; // Resolves counter to 6
```
