# Standard Library Module Index

Vext features core embedded utility modules. These are globally mapped and require zero import lines, existing organically to bridge script evaluations to external host environments natively.

## The `IO` Operations Pipeline
`IO` maps purely cross-environment inputs and terminal writes.

*   `IO.print(auto value)` -> `void`: Dispatches string to console dynamically without carriage return.
*   `IO.println(auto value)` -> `void`: Prints with appended system line break.
*   `IO.readLine()` -> `string`: Freezes execution blocking execution pipeline until a string line payload triggers a carriage map return natively.
*   `IO.readInt()` -> `int`: Scans explicitly to an integer target natively throwing an internal string exception parser mismatch cleanly.
*   `IO.readFloat()` -> `float`: Scans an underlying numerical block map precisely.

### Realistic Use Case: User Prompts
```vext
IO.print("Please enter your age: ");
int age = IO.readInt();
if (age >= 18) {
    IO.println("Access granted.");
}
```

## The `Math` Computation Wrapper
The `Math` map invokes native numerical implementations. Every function accepts the hybrid `numeral` typing argument, accepting explicit `int` or `float` elements globally returning `float` structural guarantees.

### Pure Exponents
*   `Math.pow(numeral bas, numeral exp)` -> `float`
*   `Math.sqrt(numeral value)` -> `float`
*   `Math.log(numeral value)` -> `float`
*   `Math.exp(numeral value)` -> `float`

### Algebraic Bounds
*   `Math.abs(numeral value)` -> `float`: Removes negative prefixations natively.
*   `Math.round(numeral value)` -> `float`: Closest bounds integer matching.
*   `Math.floor(numeral value)` -> `float`: Lowest bounded integer rounding limit.
*   `Math.ceil(numeral value)` -> `float`: Peak bounds limit.
*   `Math.min(numeral a, numeral b)` -> `float`
*   `Math.max(numeral a, numeral b)` -> `float`

### Trigonometry Bounds
*   `Math.sin(numeral rad)` -> `float`
*   `Math.cos(numeral rad)` -> `float`
*   `Math.tan(numeral rad)` -> `float`

### Execution Modeling Arrays
*   `Math.random()` -> `float`: Iterates pseudorandom seeds generating values exclusively inside `0.0` - `1.0`.
*   `Math.random(numeral min, numeral max)` -> `float`: Scales dynamically.

### Example: Finding Hypotenuse
```vext
float calculateHypotenuse(float a, float b) {
    return Math.sqrt(Math.pow(a, 2) + Math.pow(b, 2));
}

IO.println("Result: " + calculateHypotenuse(3.0, 4.0)); // Evaluates to 5.0
```
