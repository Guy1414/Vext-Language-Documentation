# The IO Module

The `IO` module represents Vext's system input/output interface limits elegantly. It operates securely avoiding arbitrary execution hooks by mapping completely explicitly cleanly seamlessly.

---

## 1. Importing

The Vext language resolves module dependencies implicitly! You do *not* need to include an `import` statement at the top of your Vext file.

The compiler detects any invocation prefixed with `IO.` and strictly natively includes the C# `IOModule` hooks cleanly natively linearly natively!

---

## 2. Standard Output

### `IO.println`
Outputs standard strings directly into the terminal or IDE output boundaries exactly securely softly perfectly. It natively evaluates implicit string coercion natively linearly perfectly linearly.

**Signature:**
```vext
void IO.println(auto input)
```

**Examples:**
```vext
IO.println("System Booted.");
IO.println(42);                // Evaluates int mapping linearly
IO.println("Total: " + 100);   // String formatting cleanly!
```

---

## 3. Standard Input

### `IO.readLine`
Suspends Vext VM processing loops fully securely waiting for an incoming user text input natively flawlessly natively natively.

*If you are executing Vext inside the VS Code visual editor exactly natively cleanly, the extension generates a native UI Input Box mapped dynamically via custom JSON-RPC cleanly softly!*

**Signature:**
```vext
string IO.readLine(string prompt)
```

**Examples:**
```vext
string name = IO.readLine("Please enter your target ID: ");
IO.println("Welcome, " + name);
```
