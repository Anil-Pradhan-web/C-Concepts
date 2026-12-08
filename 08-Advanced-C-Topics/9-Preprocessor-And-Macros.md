# 9. C Preprocessor, Macros & Include Guards

## 1. What is the C Preprocessor (`cpp`)?

The **Preprocessor** runs **before the compiler** (`gcc -E`) and performs pure **text transformations** based on lines starting with `#`. Notice preprocessor directives do **not** obey C scope rules and do **not** end with `;`!

---

## 2. `#include <file.h>` vs `#include "file.h"`

| Directive | Search Order | Used For |
|---|---|---|
| `#include <stdio.h>` | Searches **system/standard include directories** first | Standard library & installed headers |
| `#include "my_header.h"` | Searches **current file's directory first**, then falls back to system directories | Your own project's local `.h` files |

---

## 3. `#define` Macros & The 3 Famous Expansion Traps (Very High Exam Weight!)

Because `#define` performs **blind copy-paste text substitution** before compilation, missing parentheses or side effects cause notorious bugs:

### Trap 1: Missing Inner Parentheses
```c
#define SQUARE(x) x * x
int ans = SQUARE(2 + 3);
// Expands to: 2 + 3 * 2 + 3  ==>  2 + 6 + 3 = 11  (NOT 25!)
```

### Trap 2: Missing Outer Parentheses
```c
#define ADD(a, b) (a) + (b)
int ans = 10 * ADD(2, 3);
// Expands to: 10 * (2) + (3)  ==>  20 + 3 = 23  (NOT 50!)
```
**Fix for Traps 1 & 2:** Always wrap *every parameter* AND the *entire macro body* in parentheses:
```c
#define SQUARE(x)  ((x) * (x))
#define ADD(a, b)  ((a) + (b))
```

### Trap 3: Macro Side-Effect Double Evaluation (`SQUARE(i++)`)
Even with parentheses:
```c
int i = 3;
int res = SQUARE(i++);
// Expands to: ((i++) * (i++))  ==>  Evaluates i++ TWICE (and causes Undefined Behavior!)
```
**Modern C Fix:** Use a **`static inline`** function instead of function-like macros — you get type checking, single argument evaluation, and zero function-call overhead!
```c
static inline int square(int x) { return x * x; }
```

### Multi-Line Macro Trick (`do { ... } while (0)`)
If a macro contains multiple statements, wrapping it in `{ stmt1; stmt2; }` breaks inside `if (cond) MY_MACRO(); else ...` (the `;` after `}` leaves a dangling `else` syntax error!). Always wrap multi-statement macros in:
```c
#define LOG_ERR(msg) do { fprintf(stderr, "ERR: %s\n", (msg)); } while (0)
```

---

## 4. Stringification (`#`), Token Pasting (`##`) & Built-In Macros

- **`#x` (Stringizing):** Converts macro argument into a string literal:
  ```c
  #define PRINT_VAR(v) printf(#v " = %d\n", v)
  int score = 95;
  PRINT_VAR(score);   // Expands to: printf("score" " = %d\n", score); -> prints: score = 95
  ```
- **`##` (Token Pasting):** Glues two tokens into one identifier:
  ```c
  #define VAR(n) value_##n
  int VAR(1) = 42;    // Declares: int value_1 = 42;
  ```
- **Predefined Standard Macros:** `__FILE__` (current filename string), `__LINE__` (current line integer), `__DATE__`, `__TIME__`, and `__func__` (C99 identifier holding current function name).

---

## 5. Conditional Compilation & Header Include Guards

### Conditional Compilation (`#ifdef`, `#ifndef`, `#if`)
Selectively includes or skips code before compilation (great for debug logs or OS-specific code):
```c
#define DEBUG 1

#if DEBUG
    printf("Debug trace at line %d\n", __LINE__);
#endif

#ifdef _WIN32
    // Windows-specific code
#elif defined(__linux__)
    // Linux-specific code
#endif
```

### Header Include Guards (Prevents Duplicate Definition Errors!)
If `a.h` and `b.h` both `#include "common.h"`, `main.c` sees `common.h`'s `struct` definitions twice and fails to compile! Guard every `.h` file like this:
```c
// common.h
#ifndef COMMON_H
#define COMMON_H

typedef struct {
    int id;
} User;

#endif // COMMON_H
```
*(How it works: On the 1st `#include`, `COMMON_H` isn't defined yet, so the compiler defines `COMMON_H` and reads `User`. On the 2nd `#include`, `#ifndef COMMON_H` is false, so the preprocessor skips the body completely!)*

---

## 6. Viva Questions & Answers

1. **What is the difference between `#include <stdio.h>` and `#include "my.h"`?**  
   Angle brackets `<...>` search system/compiler header paths first (for standard/external libraries). Double quotes `"..."` search the directory of the current `.c`/`.h` file first before falling back to system paths.

2. **Why does `#define MUL(a, b) a * b` evaluate `MUL(1 + 2, 3 + 4)` to `11` instead of `21`?**  
   Macros do literal text substitution: `1 + 2 * 3 + 4` = `1 + 6 + 4 = 11` due to `*` having higher precedence than `+`. Always write `((a) * (b))`.

3. **Why is `static inline` preferred over function-like macros for small computations in modern C?**  
   `static inline` functions check parameter types at compile time, evaluate each argument exactly once (avoiding `SQUARE(i++)` bugs), and obey normal C scope rules.

4. **What problem do header include guards (`#ifndef HEADER_H`) solve?**  
   They prevent a header file's contents (like `struct` definitions or `typedef`s) from being pasted multiple times into the same `.c` translation unit when included transitively across multiple headers.

5. **Why are multi-statement macros wrapped inside `do { ... } while (0)`?**  
   So the macro acts as a single statement that safely takes a trailing semicolon (`MY_MACRO();`) inside unbraced `if (...) MY_MACRO(); else ...` blocks without breaking the `if-else` syntax.

---

## 7. Quick Revision Cheat Sheet

- **Preprocessor (`gcc -E`):** Pure text transformation before compilation; NO `;` at end!
- **Macro parentheses:** `#define SQ(x) ((x) * (x))` (watch out for `SQ(i++)`!).
- **Include guard:** `#ifndef X_H` / `#define X_H` / `...` / `#endif`.
- **Stringify `#x`** | **Token paste `a##b`** | **Debug macros:** `__FILE__`, `__LINE__`, `__func__`.
