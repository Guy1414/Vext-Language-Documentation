# Function Semantics

Functions (`function_declaration`) are the core encapsulation mechanics of Vext.

## Basic Layout
All functions MUST declare a return type (or `void`), a name, and parentheses for arguments.

```vext
int multiply(int a, int b) {
    return a * b;
}
```

## 1. Evaluation & Return Paths
Vext's compilation engine analyzes function bodies rigorously to catch undefined behaviors.

If a function declares a return type like `int`, **every possible logical completion path MUST yield an `int`**. The compiler traverses `if` and `else` branches natively during analysis.
```vext
int absolute(int a) {
    if (a > 0) {
        return a;
    }
    // [!] COMPILER ERROR: Not all code paths return a value. 
    // The compiler knows the 'else' fallback is missing.
}
```

## 2. Advanced Parameter Resolution

Vext supports highly flexible parameter definitions natively built for scripting environments.

### The `numeral` Keyword
If writing math wrappers, you don't need to write separate functions for `int` and `float` argument arrays. You can type parameters as `numeral`, enabling automatic casting logic.
```vext
float customPow(numeral base, numeral exponent) {
    return Math.pow(base, exponent); // Seamlessly forwards either type.
}
```

### The `auto` Keyword for Parameters
For truly generic parameters, specify `auto`. The function will accept any parameter (including strings or booleans). Inside the function, you often use the `.type` intrinsic to branch logic.
```vext
void inspect(auto item) {
    if (item.type == "string") {
        IO.println("String length: " + item.length);
    } else {
        IO.println("Primitive: " + item.ToString());
    }
}
```

### Default Arguments
Functions accept assignments inside the signature defining fallback targets.
Once a parameter provides a default, all subsequent parameters MUST also provide defaults.
```vext
string connect(string host, int port = 8080) {
    return host + ":" + port;
}

connect("localhost");       // Resolves to localhost:8080
connect("localhost", 3000); // Resolves to localhost:3000
```

## 3. Scoping & Variable Shadowing
Variables created inside `{ ... }` curly braces are exclusively bound to that block. Once the block terminates, the variable memory is freed.
If an inner block defines a variable mapping to the same name as an outer block, it "shadows" it. Reading the variable pulls the inner memory.

```vext
int speed = 100;
void testScope() {
    int speed = 50; // Shadows the original definition
    IO.println(speed); // Evaluates to 50
}
```
