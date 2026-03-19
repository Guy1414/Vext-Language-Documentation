# Lexical Structure

The lexical structure of Vext defines how raw characters are grouped into meaningful "tokens." The Vext compiler reads source code character by character, translating spaces, identifiers, operators, and literals into a format the parser understands.

## Overview

A Vext program is composed of UTF-8 text. During the Lexing phase, this text is translated into a sequence of:
- **Identifiers** (`myVar`, `calc`)
- **Keywords** (`if`, `return`, `int`)
- **Numbers** (`42`, `3.14`)
- **Strings** (`"Hello"`, `'World'`)
- **Operators** (`+`, `==`, `++`)
- **Punctuation** (`{`, `}`, `;`)

---

## 1. Whitespace and Comments

**Whitespace** (spaces, tabs, newlines) is used to separate tokens but is otherwise ignored entirely by the Vext compiler. Standard line endings (`\n`, `\r\n`) dictate the end of a single-line comment, but not the end of an expression (you must use a semicolon `;`).

**Comments** are ignored during Lexing and do not produce tokens. Currently, Vext supports single-line comments using the standard C-style double slash:

```vext
// This is a comment. It is ignored by the parser.
int x = 42; // Comments can trail after code
```

---

## 2. Identifiers

Identifiers name variables, modules, and functions. They must begin with a letter or an underscore (`_`), followed by any number of letters, digits, or underscores.

**Valid Identifiers:**
- `age`
- `_dataQueue`
- `user123_temp`

**Invalid Identifiers:**
- `123user` (Starts with a digit)
- `my-var` (Contains a hyphen, which is parsed as the subtraction operator)

---

## 3. Keywords

Keywords are reserved identifiers that have special meaning to the Vext compiler. They cannot be used as variable or function names:

| Return Types | Types      | Control Flow | Matching  |
|--------------|------------|--------------|-----------|
| `void`       | `int`      | `if`         | `is`      |
| `return`     | `float`    | `else`       | `as`      |
|              | `bool`     | `while`      |           |
|              | `string`   | `for`        |           |
|              | `auto`     |              |           |
|              | `numeral`  |              |           |

---

## 4. Literals (Primitives)

Vext provides four explicit primitive literal forms:

### 4.1. Booleans
The boolean literals are explicitly `true` and `false`.

### 4.2. Numeric Literals
Numbers can be integers or floating-point values. If a number contains a decimal point, it is tokenized as a floating-point literal. 

```vext
auto myInt = 45;      // Integer literal
auto myFloat = 3.14;  // Float literal
```

### 4.3. String Literals
Strings are sequences of characters enclosed in either double quotes (`" "`) or single quotes (`' '`). A string must be closed on the same line it starts. Multi-line string literals without escape sequences will trigger an **Unterminated string literal** error.

**Escape Sequences Supported:**
- `\n` (Newline)
- `\r` (Carriage Return)
- `\t` (Tab)
- `\"` (Double Quote)
- `\'` (Single Quote)
- `\\` (Backslash)

```vext
string greeting = "He said, \"Hello!\"";
string raw_path = 'C:\\temp\\file.txt';
```

---

## 5. Operators and Punctuation

Vext relies on C-style punctuation for logical boundaries and structural mapping.

### Multi-Character Operators
The Lexer merges the following combinations into single structural operators rather than distinct characters:
- **Math:** `+=`, `-=`, `*=`, `++`, `--`, `**`
- **Logic:** `==`, `!=`, `<=`, `>=`, `&&`, `||`

### Punctuation Characters
- `;` Statement terminator (Mandatory)
- `,` Argument separator
- `.` Member access (`IO.println`)
- `( )` Function definitions, calls, and expression precedence bounds
- `{ }` Block scopes
- `|` Unused bitwise hook (Reserved)
