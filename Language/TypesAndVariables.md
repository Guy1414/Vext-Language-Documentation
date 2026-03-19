# Types and Variables

Vext is a statically typed language that features "implicit" typing conventions via the `auto` keyword. This ensures predictable memory usage and Type Safety, while saving you from writing C++ style variable definitions. 

---

## 1. The Core Primitive Types

Vext fundamentally supports four distinct primitive value types. 
Unlike weakly typed languages (like Javascript), you cannot map strings onto integers at runtime without generating an error. The Vext VM statically stores variables in distinct memory structures utilizing Union patterns.

| Type | Description |
| :--- | :--- |
| **`int`** | A highly-optimized 64-bit signed integer. (`1`, `-42`) |
| **`float`** | A highly-optimized 64-bit double-precision floating point number. (`3.14`, `-0.001`) |
| **`bool`** | A binary boolean representing `true` or `false`. |
| **`string`** | Standard UTF-8 text strings (`"Hello"`, `'World'`). |

---

## 2. Variable Initialization

You configure variables by denoting the type, the identifier, and an immediate assignment (mandatory).

```vext
int currentHealth = 100;
float acceleration = 9.8;
bool isJumping = false;
string playerName = "Guy";
```

### 2.1 The `auto` Type Inference
Typing primitives out explicitly is tedious. Vext supports the `auto` keyword, instructing the Semantic Pass to analyze the compilation tree to dynamically stamp the exact correct primitive form:

```vext
auto maxSpeed = 300;       // Infers `int` 
auto friction = 0.95;      // Infers `float`
auto debugMode = true;     // Infers `bool`
auto userAlias = "Player"; // Infers `string`
```

> [!CAUTION]  
> Because typing is static, once a variable is explicitly defined or inferred as an `int`, you cannot natively assign a `string` to it sequentially:  
> ```vext
> auto score = 100;
> score = "Won!"; // CRITICAL SEMANTIC ERROR! Type mismatch between int and string
> ```

---

## 3. Structural Properties (Intrinsics)

Every intrinsic variable in Vext has access to built-in structural properties. Because the VM manages variables directly in high-performance memory slots, you can pull distinct runtime metrics immediately using the Member Access operator (`.`).

Currently, Vext supports:
- **`.type`** : Yields a string representing the structural type ("int", "float", "bool", "string").
- **`.ToString()`** : Explicitly casts a variable to a string literal.
- **`.length`** : Yields the length of the string representation of any variable.

*Example:*
```vext
auto f = 3.14;
IO.println(f.type);       // prints "float"
IO.println(f.ToString()); // prints "3.14"
IO.println(f.length);     // prints 4
```

---

## 4. Advanced: Type Coercion 

Vext features strict Type Safety, but relaxes those rules exclusively during safe mathematical bridging to prevent unnecessary development friction.

### Integer -> Float Coercion
If you run an operation mixing an `int` with a `float`, Vext dynamically forces the execution to upcast the `int` to a `double` during runtime calculation.

```vext
int a = 2;
float b = 3.5;
auto c = a + b; // Result is 5.5. The 'auto' inference guarantees `c` is a float.
```

### Number -> String Coercion (Concatenation)
If you utilize the `+` operator, and *either* the left branch or the right branch is a `string`, the VM explicitly overrides mathematical addition and forces massive implicit string conversions!

```vext
int hp = 100;
string message = "Current HP: " + hp;
// Vext executes 'hp.ToString()' natively on execution. 
// Yields: "Current HP: 100"
```
