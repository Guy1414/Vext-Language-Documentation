# Expressions and Operators

Vext natively supports a deep, comprehensive set of mathematical and logical operators. These map directly down to C# `Math` native functions and primitive CPU branches for phenomenal speed.

---

## 1. Operator Precedence

When multiple operators map across a single mathematical boundary, the Vext Parser evaluates expressions mapped across the exact priority sequence defined below (Highest to Lowest). 

You may always override priority limits explicitly using parentheses `( )`.

| Priority | Operator | Name | Example |
| :--- | :--- | :--- | :--- |
| **8** | `**` | Exponentiation | `2 ** 3` (Yields `8`) |
| **7** | `*`, `/`, `%` | Multiplicative | `10 % 3` (Yields `1`) |
| **6** | `+`, `-` | Additive | `5 - 2` (Yields `3`) |
| **5** | `<`, `>`, `<=`, `>=` | Relational | `a <= 10` |
| **4** | `==`, `!=` | Equality | `name == "Guy"` |
| **3** | `&&` | Logical AND | `true && false` |
| **2** | `\|\|` | Logical OR | `true \|\| false` |
| **1** | `=`, `+=`, `-=`, `*=`, `/=` | Assignment | `x += 5` |

---

## 2. Mathematical Operations

All standard arithmetic operates natively on `int` and `float` variables.

- **Addition (`+`)**
- **Subtraction (`-`)**
- **Multiplication (`*`)**
- **Division (`/`)**: Division operates accurately across floats. Using division directly between integers will utilize raw C# integer truncation implicitly (`10 / 3` yields `3`).
- **Modulo (`%`)**: Returns remainder boundaries.
- **Power (`**`)**: Shorthand wrapper directly bypassing `Math.pow(x, y)`.

```vext
int a = 10;
float b = 3.5;
auto complexCalc = ((a + 5) * (10 - b) / 2) + 2 ** 3;
```

---

## 3. Unary and Compound Modifiers

To quickly modify variables without retyping Identifiers, Vext supports Unary increments and Assignments. 

> [!NOTE]  
> Vext **does not** natively support prefix incrementing `++x`. It only supports postfix increment sequences `x++` resolving as independent standalone structural statements natively natively natively.

```vext
int counter = 0;
counter++; // Adds 1

float speed = 10.5;
speed += 5.0; // Automatically injects '15.5'
speed *= 2;   // Speed is now '31.0'
```

---

## 4. Logical Comparisons

Logic operators strictly demand `bool` combinations across borders natively.

```vext
bool isRunning = true;
int limit = 100;

// The AND branch (`&&`) halts implicitly safely.
if (isRunning && limit < 150) { 
    IO.println("Proceeding...");
}

// Logical NOT inversion
if (!isRunning) {
    IO.println("System Stopped");
}
```
