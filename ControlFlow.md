# Control Flow & Logic Branching

Vext utilizes boolean evaluation blocks (`{}`) to selectively skip or loop over sections of code mechanically. 

## The `if` / `else if` / `else` Sequence
Branching paths depend explicitly upon `bool` logic evaluations yielding `true`. 

```vext
int statusCode = 404;

if (statusCode == 200) {
    IO.println("System OK.");
} else if (statusCode == 404) {
    IO.println("Not Found.");
} else {
    IO.println("Unknown Error.");
}
```

### Tricky Edge Case: Falsy Values 
Unlike Python or JavaScript, Vext completely rejects implicit truthiness. A condition MUST be explicitly boolean.
```vext
int count = 1;
// [!] COMPILER ERROR: Cannot evaluate 'int' as 'bool' condition.
// if (count) { ... } 

// CORRECT: explicitly evaluating the integer.
if (count > 0) { ... } 
```

## Loops
Iterative evaluations loop across logic repeatedly.

### `while`
A `while` loop checks the boolean requirement before initiating any execution. It evaluates indefinitely until the expression reports `false`. If the expression is initially false, it executes exactly 0 times.
```vext
auto buffer = 10;
while (buffer > 0) {
    IO.println("Buffer size: " + buffer);
    buffer--;
}
```

### `for`
The `for` loop consolidates declaration arrays into a single mechanical line, separated by semicolons.
1.  **Init**: Executes exactly once prior to checking.
2.  **Condition**: Evaluated every cycle before looping.
3.  **Iteration**: Evaluates natively at the very bottom of the loop container block.

```vext
// Generates output purely tracking 1, 2, 3, 4, 5.
for (int i = 1; i <= 5; i++) {
    IO.println("Index: " + i);
}
```

#### Loop Scope Bounds
If a variable is declared entirely inside the parameter blocks of a `for` loop, its map is instantly garbage-collected at the closure of the loop.
```vext
for (int j = 0; j < 5; j++) {
    int cache = j * 2;
}

// [!] COMPILER ERROR: Variable 'cache' does not exist in current scope.
// IO.println(cache); 

// [!] COMPILER ERROR: Variable 'j' does not exist either!
// IO.println(j);
```
