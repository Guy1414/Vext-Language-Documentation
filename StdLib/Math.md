# The Math Module

The `Math` module provides high-performance mathematical functions that map directly to the underlying CPU logic. All functions accept `numeral` inputs (both `int` and `float`) and return a `float` unless otherwise specified.

---

## 1. Function Reference

| Function | Parameters | Return | Description |
| :--- | :--- | :--- | :--- |
| **`Math.Sqrt`** | `(numeral n)` | `float` | Square root of `n`. |
| **`Math.Pow`** | `(numeral b, numeral p)` | `float` | `b` raised to the power of `p`. |
| **`Math.Abs`** | `(int n)`<br>`(float n)` | `int`<br>`float` | Absolute value of `n`. |
| **`Math.Log`** | `(numeral n)` | `float` | Natural logarithm (base *e*) of `n`. |
| **`Math.Exp`** | `(numeral n)` | `float` | *e* raised to the power of `n`. |
| **`Math.Sin`** | `(numeral a)` | `float` | Sine of angle `a` (in radians). |
| **`Math.Cos`** | `(numeral a)` | `float` | Cosine of angle `a` (in radians). |
| **`Math.Tan`** | `(numeral a)` | `float` | Tangent of angle `a` (in radians). |
| **`Math.Round`** | `(numeral n)` | `float` | Rounds `n` to the nearest whole number. |
| **`Math.Floor`** | `(numeral n)` | `float` | Returns the largest integer <= `n`. |
| **`Math.Ceil`** | `(numeral n)` | `float` | Returns the smallest integer >= `n`. |
| **`Math.Min`** | `(int a, int b)`<br>`(float a, float b)` | `int`<br>`float` | Returns the smaller of two numbers. |
| **`Math.Max`** | `(int a, int b)`<br>`(float a, float b)` | `int`<br>`float` | Returns the larger of two numbers. |
| **`Math.Random`** | `()` | `float` | Random value between `0.0` and `1.0`. |
| **`Math.Random`** | `(numeral min, numeral max)` | `float` | Random float between `min` and `max`. |

---

## 2. Examples

### Trigonometry & Power
```vext
float angle = 0.5;
float result = Math.Sin(angle) * Math.Cos(angle) + Math.Pow(angle, 2);
IO.Println("Complex calculation: " + result);
```

### Randomization
```vext
// Simple random float
float r = Math.Random();

// Random integer for a game
int damage = Math.Random(10, 20);
IO.Println("You dealt " + damage + " damage!");
```

### Rounding & Min/Max
```vext
float value = 3.75;
IO.Println("Floor: " + Math.Floor(value)); // 3.0
IO.Println("Ceil: " + Math.Ceil(value));   // 4.0

int bestScore = Math.Max(100, 150);
IO.Println("Best Score: " + bestScore);    // 150.0
```
