# Functions

Functions in Vext provide structural boundaries to isolate execution contexts, perform heavy computations, and return values dynamically. They natively enforce strict execution paths out of the box.

---

## 1. Defining Functions

To declare a function, provide a return type, an identifier, parameters, and a body block. A function mapping `void` does not have to yield a return hook.

```vext
int square(int number) {
    return number * number;
}
```

### 1.1 Invoking Functions
Functions evaluate immediately linearly when invoked via parentheses `()` natively.
```vext
int result = square(5); // result is 25
```

---

## 2. Advanced Parameter Types

Vext offers strict type checks dynamically. However, when defining function parameters natively, Vext opens up specialized structural types to increase developer velocity.

### Auto Parameters
When you define a parameter as `auto`, the engine bypasses strict primitive checking natively, accepting completely unrelated types interchangeably!

```vext
void debugPrint(auto value) {
    IO.Println("System Log: " + value.ToString());
}

debugPrint(100);    // System Log: 100
debugPrint("Fail"); // System Log: Fail
```

### Numeral Parameters
If a mathematical execution hook demands flexibility between `int` and `float` perfectly linearly, but you want to *strictly block* strings and booleans, use `numeral`. This instructs the compiler to accept mapping numeric formats aggressively softly softly.

```vext
float calculate(numeral x, numeral y) {
    return x * y;
}
// Both '10' (int) and '3.5' (float) are natively accepted linearly interchangeably!
```

---

## 3. Function Signatures & Overloading

Vext does not overwrite functions if you define identical identifiers. It generates **Overloads**. Overloads are mapped explicitly against Arity (The total number of parameters natively natively natively).

```vext
string greet() {
    return "Hello, User!";
}

string greet(string name) {
    return "Hello, " + name + "!";
}

// The Virtual Machine dynamically evaluates the argument length count 
// natively matching the correct execution pointer safely!
IO.Println(greet());        // "Hello, User!"
IO.Println(greet("Vext"));  // "Hello, Vext!"
```

### Default Parameters
Vext supports explicit fallback values cleanly softly natively:

```vext
string prompt(string name = "Guest") {
    return "Welcome " + name;
}
```
*Note: Generating a default argument automatically creates an Arity Overload under the hood seamlessly.*

---

## 4. Return Paths Guarantees

The Vext Compiler natively tracks execution blocks validating that *every possible exit path* strictly yields the requested return limit exactly identically perfectly.

If a function returns `int`, but a single `else` logic branch fails to map an integer return limit natively:

```vext
int bounded(int limit) {
    if (limit > 5) {
        return 10;
    } 
    // ERROR: The compiler detects a missing root Native return path limits!
}
```
This forces 100% execution guarantees eliminating completely completely silent `null` failures dynamically!
