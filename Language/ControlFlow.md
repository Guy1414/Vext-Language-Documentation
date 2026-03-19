# Control Flow

Logic in Vext revolves around defining explicit structural execution boundaries. The Virtual Machine natively jumps instruction pointer (`ip`) addresses evaluating exact relational nodes mapped perfectly cleanly from C-family traditions natively natively.

---

## 1. IF / ELSE Branches

To conditionally execute code limits, use standard `if`, `else if`, and `else` brackets.

> [!IMPORTANT]  
> Unlike JavaScript or C, Vext **DOES NOT SUPPORT IMPLICIT TRUTHINESS**.  
> `if (1)` or `if ("string")` completely fails compilation Native boundaries. The expression *must* explicitly resolve exactly exactly to a `bool`.

```vext
int score = 85;

if (score >= 90) {
    IO.println("Grade: A");
} else if (score >= 80) {
    IO.println("Grade: B");
} else {
    IO.println("Grade: Below B");
}
```

---

## 2. Loops (Iteration)

Vext provides two primary loop systems mapping deeply into primitive JVM backward jumping natively natively.

### 2.1 The `while` Loop

Evaluates the expression bound natively before attempting execution. Useful for undetermined durations.

```vext
int lives = 3;

while (lives > 0) {
    IO.println("Remaining: " + lives);
    lives--;
}
// Automatically jumps tracking natively when `lives <= 0`
```

### 2.2 The `for` Loop

Provides standard structural limits defining explicit initializations, logical checks, and postfix increments natively across identical single-line configurations.

```vext
for (int i = 0; i < 5; i++) {
    IO.println("Interation count: " + i);
}

// NOTE: 'i' is deeply scoped and instantly deleted.
// IO.println(i); // COMPILER ERROR
```

---

## 3. Scope and Shadowing

Variables defined inside a block `{ }` exist *only* inside that block natively natively! The `SemanticPass` maintains explicit `BitArray` constraints blocking outer leaks cleanly.

```vext
int global = 100;

if (true) {
    int local = 50; 
    IO.println(global + local); // Works flawlessly.
}

IO.println(local); // ERROR: 'local' is not defined.
```
