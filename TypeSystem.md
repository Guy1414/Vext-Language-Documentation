# Type System Rules

Vext leverages a rigid Type System that isolates the user from direct memory management while strictly enforcing runtime safety.

## 1. Native Types

1. **`int`**: A standard 64-bit signed integer. 
2. **`float`**: A standard 64-bit double-precision floating-point.
3. **`bool`**: A standard boolean (`true` / `false`).
4. **`string`**: A UTF-16 character sequence.

Variables assigned explicitly to a type are bound permanently. Assigning mismatched types throws a fatal semantic checking error BEFORE execution begins.
```vext
int age = 10;
age = "Hello"; // [!] COMPILER ERROR: Cannot assign string to int
```

## 2. Global Inference via `auto`

The `auto` keyword is syntactical sugar telling the compiler to infer the strictest possible type based on the assignment expression.

```vext
auto temperature = 98.6; // Inferred explicitly as 'float'
auto score = 100;        // Inferred explicitly as 'int'

// The type is still locked post-inference!
score = 4.5; // [!] COMPILER ERROR: Cannot assign float to int.
```

## 3. Coercion & Arithmetic Casting

Vext aims to seamlessly integrate numerical work. When binary operations involve mixed variable types, Vext follows specific arithmetic upcasting rules:

*   `int` + `int` -> results in purely fast `int` arithmetic.
*   `int` + `float` -> `int` is safely up-cast automatically to `float`. The result natively collapses back into a `float`.

### String Concatenation Coercion
The `+` operator has a special overload. If attempting to add a primitive variable to a `string`, Vext immediately coerces the primitive into its `ToString()` representation organically.
```vext
int target = 42;
string result = "The target is: " + target; // Evaluates properly
```

## 4. Intrinsic Properties

Rather than forcing users to use global functions, primitives expose member data directly.
*   **`<variable>.type`**: Returns a `string` naming the root structural type. Often used in debugging polymorphic functions.
*   **`<numeric>.ToString()`**: Translates `int` and `float` into strings bypassing concatenation hacks.
*   **`<string>.length`**: Exposes the internal character array length linearly.
```vext
auto myVar = 3.14;
IO.println(myVar.type); // "float"
```
