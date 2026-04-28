# The IO Module

The `IO` module provides the standard input and output interface for Vext. It allows your programs to communicate with the user via the terminal or integrated editor components.

---

## 1. Usage

Vext resolves module dependencies implicitly. You do not need to import the `IO` module. The compiler automatically includes the necessary hooks when it detects an `IO.` prefix.

---

## 2. Standard Output

The output functions handle implicit string conversion for all primitive types.

### `IO.Print`
Outputs a value to the standard output stream without a trailing newline.

**Signatures:**
```vext
void IO.Print(auto value)
void IO.Print() // Prints an empty string
```

### `IO.Println`
Outputs a value followed by a newline.

**Signatures:**
```vext
void IO.Println(auto value)
void IO.Println() // Prints a blank line
```

**Examples:**
```vext
IO.Print("Loading: ");
IO.Println(75 + "%"); // "Loading: 75%"
```

---

## 3. Standard Input

Input functions suspend execution until the user provides a value.

### `IO.ReadLine`
Reads a line of text from the input stream.

**Signature:**
```vext
string IO.ReadLine()
```

### `IO.ReadInt`
Reads an integer from the input stream.

**Signature:**
```vext
int IO.ReadInt()
```

### `IO.ReadFloat`
Reads a floating-point number from the input stream.

**Signature:**
```vext
float IO.ReadFloat()
```

**Example:**
```vext
IO.Print("Enter your age: ");
int age = IO.ReadInt();
IO.Println("Next year you will be " + (age + 1));
```
