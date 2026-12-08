# 2. Basics of C: Variables, Data Types, Operators & I/O

## 1. Variables, Identifiers & L-value vs R-value

A **variable** is a named region in RAM whose value can change while the program runs.

```
Declaration:   int age = 20;
               ───┬───  ─┬─
           Data Type   Value stored at address (say 0x1000)

Name (Identifier): age  ──▶  Memory Address 0x1000  ──▶  [ 00000000 00000000 00000000 00010100 ] (4 bytes = 20)
```

### Rules for Naming Identifiers
1. Allowed characters: letters (`a-z`, `A-Z`), digits (`0-9`), and underscore (`_`).
2. **Must start** with a letter or `_` (cannot start with a digit: `1num` is invalid).
3. Cannot be a C keyword (`int`, `for`, `return`).
4. Case-sensitive (`marks`, `Marks`, and `MARKS` are three separate variables).
5. Avoid leading underscores like `_temp` or `__val` in your own code — names starting with `_` are often reserved for the compiler and standard library.

### L-value vs R-value (Crucial for Assignment Errors)
- **L-value (Locator value):** Has a persistent memory address; can appear on the **left** of `=` (e.g., `x`, `arr[0]`, `*ptr`).
- **R-value:** A temporary value without an assignable address; can only appear on the **right** of `=` (e.g., `10`, `a + b`).
- `a + b = 10;` produces `error: lvalue required as left operand of assignment`.

---

## 2. Data Types, Sizes & Exact Ranges

A **data type** tells the compiler **how many bytes** to reserve and **how to interpret the bits** (signed two's complement, unsigned, or IEEE-754 floating point).

| Type | Format Specifier | Typical Size (64-bit LP64/LLP64) | Typical Range |
|---|---|---|---|
| `char` / `signed char` | `%c` / `%hhd` | 1 byte | `-128` to `127` |
| `unsigned char` | `%hhu` | 1 byte | `0` to `255` |
| `short int` | `%hd` | 2 bytes | `-32,768` to `32,767` |
| `int` | `%d` or `%i` | 4 bytes | `-2,147,483,648` to `2,147,483,647` ($\approx \pm 2.14 \times 10^9$) |
| `unsigned int` | `%u` | 4 bytes | `0` to `4,294,967,295` ($\approx 4.29 \times 10^9$) |
| `long int` | `%ld` | 4 (Windows) or 8 (Linux) bytes | Platform-dependent (`LLP64` vs `LP64`) |
| `long long int` | `%lld` | 8 bytes | $\approx \pm 9.22 \times 10^{18}$ |
| `float` | `%f` | 4 bytes | ~6–7 decimal digits precision |
| `double` | `%lf` (scanf) / `%f` (printf) | 8 bytes | ~15–16 decimal digits precision |
| `size_t` | `%zu` | 4 or 8 bytes (unsigned) | Returned by `sizeof()` and `strlen()` |

> **Important:** Exact sizes depend on architecture/compiler. Always use `sizeof(type)` (which is evaluated at **compile time**) and check `<limits.h>` (`INT_MAX`, `INT_MIN`) instead of assuming sizes.

### Signed Overflow vs Unsigned Wraparound (Exam Trap)
- **Unsigned overflow** wraps modulo $2^n$: for `unsigned char u = 255; u = u + 1;` → `u` reliably becomes `0`.
- **Signed overflow** (e.g., `INT_MAX + 1`) is **Undefined Behavior (UB)** in C — never assume it wraps cleanly!

---

## 3. Constants: `const` vs `#define`

| Feature | `const int MAX = 100;` | `#define MAX 100` |
|---|---|---|
| **Processed by** | Compiler | Preprocessor (simple text substitution before compilation) |
| **Type checking** | Yes (`int`) | No (typeless text macro) |
| **Scope** | Follows block/file scope rules | Global from the line defined until `#undef` or EOF |
| **Memory & Address** | May occupy memory; `&MAX` works | No memory address; `&MAX` is a syntax error (`&100`) |
| **Semicolon** | Required (`;`) | **Do NOT** put `;` (otherwise `;` gets pasted into expressions!) |

### Number Literals & Escape Sequences
- **Decimal:** `25` | **Octal (leading `0`):** `025` (= $2\times8 + 5 = 21$) | **Hex (`0x`):** `0x1A` (= $26$).
- **Common Escape Sequences:** `\n` (newline), `\t` (tab), `\0` (null byte `0`), `\\` (literal `\`), `\"` (literal `"`).

---

## 4. Operators & Evaluation Rules

### A. Arithmetic Operators (`+`, `-`, `*`, `/`, `%`)
- **Integer Division Rule:** Dividing two integers **truncates** toward zero: `5 / 2` evaluates to `2`, NOT `2.5`.
  - Even `float ans = 5 / 2;` gives `2.000000` because `5 / 2` finishes *before* assignment!
  - Fix with explicit casting: `float ans = (float)5 / 2;` → `2.500000`.
- **Modulus (`%`):** Works **only on integers** (`5.0 % 2` is a compile error). Result keeps the sign of the **left** operand (`-7 % 3 == -1`, `7 % -3 == 1`).

### B. Relational (`==`, `!=`, `<`, `>`, `<=`, `>=`) & Logical (`&&`, `||`, `!`)
- Return `1` (true) or `0` (false).
- **Short-Circuit Evaluation (Very High Exam Frequency!):**
  - In `A && B`: If `A` is `0` (false), **`B` is NOT evaluated at all**.
  - In `A || B`: If `A` is non-zero (true), **`B` is NOT evaluated at all**.
  ```c
  int a = 0, b = 5;
  int res = (a != 0) && (++b > 5); // a != 0 is false, so ++b NEVER runs! b stays 5.
  ```

### C. Increment / Decrement (`++` and `--`)
- **Prefix (`++a`):** Increment `a` *first*, then use the new value.
- **Postfix (`a++`):** Use the current value of `a` in the expression *first*, then increment `a`.
  ```c
  int a = 5;
  int x = ++a;   // a becomes 6, x becomes 6
  int y = a++;   // y gets 6, then a becomes 7
  ```
- **UB Warning:** Never modify the same variable more than once between sequence points (e.g., `printf("%d %d", i++, ++i);` or `x = i++ + i++;` is **Undefined Behavior** — different compilers produce different outputs!).

### D. Bitwise Operators (Work on Individual Bits)
Suppose `a = 5` (`0101` in binary) and `b = 3` (`0011` in binary):

| Operator | Name | Example (`a=5, b=3`) | Binary Result | Decimal |
|---|---|---|---|---|
| `&` | Bitwise AND | `a & b` | `0101 & 0011 = 0001` | `1` |
| `\|` | Bitwise OR | `a \| b` | `0101 \| 0011 = 0111` | `7` |
| `^` | Bitwise XOR | `a ^ b` | `0101 ^ 0011 = 0110` | `6` |
| `~` | Bitwise NOT | `~a` | Flips all 32 bits (`~x == -(x+1)` in 2's complement) | `-6` |
| `<<` | Left Shift | `a << 1` | `0101 << 1 = 1010` (multiplies by $2^1$) | `10` |
| `>>` | Right Shift | `a >> 1` | `0101 >> 1 = 0010` (divides by $2^1$) | `2` |

> **Exam Tip:** Use `(n & 1)` to check odd/even quickly; `x ^ x == 0`; swapping without temp uses `^` (only when addresses are distinct).

### E. Operator Precedence & Associativity (Top to Bottom)

| Priority | Category | Operators | Associativity |
|---|---|---|---|
| 1 (Highest) | Postfix | `()`, `[]`, `->`, `.`, `a++`, `a--` | Left → Right |
| 2 | Unary | `++a`, `--a`, `!`, `~`, `+`, `-`, `(type)`, `*`, `&`, `sizeof` | Right → Left |
| 3 | Multiplicative | `*`, `/`, `%` | Left → Right |
| 4 | Additive | `+`, `-` | Left → Right |
| 5 | Shift | `<<`, `>>` | Left → Right |
| 6 | Relational | `<`, `<=`, `>`, `>=` | Left → Right |
| 7 | Equality | `==`, `!=` | Left → Right |
| 8–10 | Bitwise | `&` then `^` then `\|` | Left → Right |
| 11–12 | Logical | `&&` then `\|\|` | Left → Right |
| 13 | Ternary | `?:` | Right → Left |
| 14 | Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=` | Right → Left |
| 15 (Lowest) | Comma | `,` | Left → Right |

---

## 5. Type Conversion (Implicit vs Explicit)

1. **Implicit Promotion (Usual Arithmetic Conversions):** When mixing types in an expression, smaller integer types (`char`, `short`) promote to `int`, and operands generally convert toward the wider/floating type:
   `char / short` → `int` → `unsigned int` → `long` / `unsigned long` → `long long` → `float` → `double` → `long double`.
   *(Platform note: On 64-bit Windows `LLP64` where `long` is 4 bytes, `unsigned int + long` promotes to **`unsigned long`**, not `long`; and `int + float` produces `float`, not `double`.)*
2. **Explicit Type Casting:** `(target_type) expression` forces conversion *before* the operation.

### Fixed Program: Basic Arithmetic Calculator
```c
#include <stdio.h>

int main(void) {
    int a, b;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input!\n");
        return 1;
    }

    printf("Sum        = %d\n", a + b);
    printf("Difference = %d\n", a - b);
    printf("Product    = %d\n", a * b);

    if (b != 0) {
        printf("Int Div    = %d\n", a / b);
        printf("Float Div  = %.2f\n", (float)a / b); // cast BEFORE dividing!
        printf("Remainder  = %d\n", a % b);
    } else {
        printf("Division by zero is undefined!\n");
    }

    return 0;
}
```
**Sample Input/Output (`5` and `2`):**
```
Enter two integers: 5 2
Sum        = 7
Difference = 3
Product    = 10
Int Div    = 2
Float Div  = 2.50
Remainder  = 1
```

---

## 6. `printf()` and `scanf()` Essentials (Exam Traps)

- **`scanf()` needs `&` (address)** so it knows *where in RAM* to write the user's input.
- **`scanf(" %c", &ch)` (leading space!):** If you read an `int` and then a `char`, pressing `Enter` leaves `'\n'` in the input buffer. `scanf("%c", &ch)` reads that leftover `'\n'`! Adding a space `" %c"` tells `scanf` to skip any whitespace/newlines first.
- **`scanf()` return value:** Returns the number of items successfully matched (or `EOF` on end-of-input). Checking `scanf("%d", &n) == 1` prevents garbage loops on bad input.
- **`sizeof` does NOT evaluate side effects:** `int a = 5; sizeof(a++);` returns `4` and **`a` stays `5`**, because `sizeof` is resolved at compile time!

---

## 7. Exam Output Prediction Traps

### Trap 1: Chained Comparison (`a < b < c`)
```c
int x = 5;
printf("%d\n", 10 > x > 2);
```
**Output:** `0` (NOT `1`!)  
**Why:** `<` and `>` associate **left-to-right**. First `10 > 5` evaluates to `1` (true). Then `1 > 2` evaluates to `0` (false)! Always write `(x > 2 && x < 10)`.

### Trap 2: Short-Circuit + Post-Increment
```c
int a = 1, b = 1, c;
c = ++a || b++;
printf("a=%d b=%d c=%d\n", a, b, c);
```
**Output:** `a=2 b=1 c=1`  
**Why:** `++a` makes `a = 2` (non-zero = true). Because left operand of `||` is true, `b++` is skipped completely, and `||` produces `1`.

### Trap 3: Octal Literal Surprise
```c
int x = 012;
printf("%d\n", x);
```
**Output:** `10`  
**Why:** Leading `0` tells C the literal is **octal** (base 8): $1 \times 8^1 + 2 \times 8^0 = 10$.

---

## 8. Viva Questions & Answers

1. **What is the difference between `=` and `==`?**  
   `=` is the assignment operator (stores right value into left variable and evaluates to the assigned value). `==` is the equality operator (compares two values and returns `1` or `0`).

2. **Why does `5 / 2` give `2` even when stored in a `float`?**  
   Because both `5` and `2` are `int`, C performs integer division first (`2`), and only converts `2` to `2.0` during assignment. Casting one operand `(float)5 / 2` triggers floating-point division.

3. **Why is `&` required in `scanf("%d", &x)` but not in `printf("%d", x)`?**  
   `printf` only needs to read the *value* of `x`, whereas `scanf` must modify `x` in memory, so it needs `x`'s memory address (`&x`).

4. **What is the difference between `&` (bitwise AND) and `&&` (logical AND)?**  
   `&` operates bit-by-bit on integers and always evaluates both operands (`5 & 3 == 1`). `&&` treats operands as boolean (`0` vs non-zero), always returns `0` or `1`, and short-circuits if the left side is `0`.

5. **Does `sizeof(x++)` increment `x`?**  
   No. `sizeof` inspects the type at compile time and does not evaluate the expression at runtime (except for C99 Variable Length Arrays).

---

## 9. Quick Revision Cheat Sheet

- **Integer Division Fix:** `(float)a / b` (cast *before* `/`).
- **Bitwise Check Odd:** `n & 1` | **Multiply/Divide by $2^k$:** `n << k` / `n >> k`.
- **Short-circuit:** `0 && expr` skips `expr`; `1 || expr` skips `expr`.
- **Left-to-right comparison trap:** `10 > 5 > 2` means `(10 > 5) > 2` → `1 > 2` → `0`.
- **Char after number in `scanf`:** Always use `" %c"` with a leading space.
