# 3. Conditions & Decision Making in C

## 1. Truthiness in C

C89 has no native `boolean` keyword (C99 added `<stdbool.h>` with `bool`, `true`, `false`, which are just `1` and `0` under the hood). Every condition in C follows one simple rule:
- **`0`** (or `0.0`, `'\0'`, `NULL`) → **False**
- **ANY non-zero value** (including `1`, `-5`, `'A'`, `0.001`) → **True**

```c
if (-10) {
    printf("This EXECUTES because -10 is non-zero!\n");
}
```

---

## 2. `if`, `if-else`, `else-if` Ladder, and Nested `if`

### Syntax Overview
```c
// 1. Simple if
if (condition) { /* runs when non-zero */ }

// 2. if-else
if (condition) { /* true branch */ } else { /* false branch */ }

// 3. else-if ladder (mutually exclusive — first true branch wins, rest skipped!)
if (cond1) { ... }
else if (cond2) { ... }
else { ... }
```

### Example: Nested `if` (Driving Eligibility — Fixed)
```c
#include <stdio.h>

int main(void) {
    int age = 25;
    int hasLicense = 1;   // 1 = yes, 0 = no

    if (age >= 18) {
        if (hasLicense) {
            printf("You can drive.\n");
        } else {
            printf("You need a license to drive.\n");
        }
    } else {
        printf("You are too young to drive.\n");
    }

    return 0;
}
```

### The Dangling `else` Problem (Classic Exam Question!)
When braces `{ }` are omitted in nested `if` statements, **every `else` automatically attaches to the nearest unmatched `if` above it** — indentation does NOT matter to the compiler!

```c
int a = 5, b = 10;
if (a > 10)
    if (b > 5)
        printf("X");
else                    // Visually aligned with outer if,
    printf("Y");        // BUT actually belongs to `if (b > 5)`!
```
**Output:** Nothing prints! Because `a > 10` is false, execution never enters the inner `if-else` at all.  
**Rule:** Always wrap `if`/`else` bodies in `{ }` even for single lines.

---

## 3. Common `if` Traps

1. **Semicolon after `if`:**
   ```c
   if (x > 10);            // <-- Empty statement ends the `if`!
   {
       printf("Big\n");    // ALWAYS runs regardless of x!
   }
   ```
2. **Assignment `=` instead of Equality `==`:**
   ```c
   int x = 5;
   if (x = 0)              // Assigns 0 to x; value of (x = 0) is 0 (FALSE)!
       printf("Zero\n");
   else
       printf("Not zero, x is now %d\n", x); // Prints: Not zero, x is now 0!
   ```
   *(Exam tip: Writing `if (0 == x)` — called Yoda conditions — turns an accidental `=` into a compile error.)*

---

## 4. The `switch` Statement (Deep Dive)

`switch` performs **multi-way branching** based on an integer value, often compiled into a fast jump table.

```c
switch (expression) {
    case constant1:
        // statements
        break;
    case constant2:
        // statements
        break;
    default:
        // runs if no case matches
}
```

### Strict Rules for `switch` (Frequently Tested in Exams!)
1. **Only integer types allowed:** `expression` must evaluate to `int`, `char`, `short`, `long`, or `enum`. **`float`, `double`, and strings (`"abc"`) are compile errors.**
2. **Case labels must be compile-time constants:** `case 5:`, `case 'A':`, `case 2 + 3:` are valid. `case x:` (a variable) or `case 1..5:` is **illegal** in standard C.
3. **No duplicate case values:** Two `case 65:` and `case 'A':` in the same `switch` cause a compile error (since `'A'` is ASCII `65`).
4. **Fall-through Behavior:** Without `break;`, execution falls straight into the next `case` *without checking its label*!
5. **Variable declaration inside `case`:** Declaring `int temp = 5;` directly after `case 1:` without `{ }` is a syntax error in C before C23 because a label cannot precede a declaration directly. Wrap the case body in `{ ... }` if declaring local variables.

### Intentional Fall-Through Example: Vowel vs Consonant
```c
#include <stdio.h>

int main(void) {
    char ch = 'E';

    switch (ch) {
        case 'a': case 'e': case 'i': case 'o': case 'u':
        case 'A': case 'E': case 'I': case 'O': case 'U':
            printf("%c is a Vowel\n", ch);
            break;
        default:
            printf("%c is a Consonant (or non-vowel)\n", ch);
    }

    return 0;
}
```
**Output:** `E is a Vowel`

### `if-else` vs `switch`

| Feature | `if-else` / `else-if` | `switch` |
|---|---|---|
| **Conditions tested** | Any expression (`marks >= 80`, `a && b`, `float`, `strcmp`) | Equality (`==`) against **integer/char constants** only |
| **Ranges** | Ideal (`marks >= 60 && marks < 80`) | Impractical |
| **Execution speed** | Linear evaluation top-to-bottom | Often $O(1)$ jump table for dense cases |
| **Fall-through** | Never happens | Happens automatically unless `break` is present |

---

## 5. Ternary (Conditional) Operator `?:`

`condition ? expr_if_true : expr_if_false` is the **only ternary operator** in C. Unlike `if-else` (a statement), `?:` is an **expression that evaluates to a value**.

```c
int a = 15, b = 22;
int max = (a > b) ? a : b;   // max becomes 22
```
**Associativity Trap:** `?:` is **right-to-left** associative:
`a > b ? a > c ? a : c : b > c ? b : c` finds the max of 3 numbers (though parentheses make it much safer to read!).

---

## 6. Exam Output Prediction Traps

### Trap 1: `switch` Without `break` + `default` in the Middle
```c
int x = 2;
switch (x) {
    default: printf("D ");
    case 1:  printf("1 ");
    case 2:  printf("2 ");
    case 3:  printf("3 ");
}
```
**Output:** `2 3 `  
**Why:** `x == 2` jumps directly to `case 2:`, prints `2 `, then falls through `case 3:` and prints `3 `. `default` is skipped because `case 2` matched! *(If `x = 9`, it enters `default:` and prints `D 1 2 3 ` because there is no `break`!)*

### Trap 2: Floating-Point Precision Inside `if`
```c
float f = 0.1f;
if (f == 0.1)
    printf("Equal\n");
else
    printf("Not Equal\n");
```
**Output:** `Not Equal`  
**Why:** `0.1` without `f` is a `double`. `0.1` cannot be represented exactly in binary, so `float` (`0.1f`) and `double` (`0.1`) differ at lower bits! Compare floats with `fabs(a - b) < 1e-6`, never `==`.

### Trap 3: `else-if` Short-Circuiting
```c
int n = 95;
if (n >= 40) printf("Pass ");
else if (n >= 90) printf("Topper ");
```
**Output:** `Pass ` (NOT `Pass Topper`!)  
**Why:** In an `else-if` ladder, the **first** matching condition (`n >= 40`) runs and skips the rest. Always order range checks from strictest (`>= 90`) to loosest (`>= 40`).

---

## 7. Viva Questions & Answers

1. **What is the dangling `else` problem and how do you prevent it?**  
   In nested `if`s without braces, an `else` binds to the nearest preceding unmatched `if`, even if indentation suggests otherwise. Prevent it by always using `{ }` braces.

2. **Why can't we use `float` or strings in a `switch` statement?**  
   C requires `switch` expressions and `case` labels to be integral constant expressions so the compiler can generate fast jump tables or integer comparisons; floating-point equality is imprecise and strings are arrays/pointers.

3. **Does `default` have to be the last case in a `switch`?**  
   No, `default` can appear anywhere inside `switch`, though if it isn't last, you must put `break;` at the end of `default` to avoid falling through into the next `case`.

4. **How does `if (-5)` evaluate in C?**  
   True. In C, `0` is false and every non-zero value (positive or negative) is true.

5. **What is the difference between `if-else` and the `?:` ternary operator?**  
   `if-else` is a control-flow statement that executes blocks of statements; `?:` is an expression that computes and returns a single value, so it can be used inside assignments or `return` statements.

---

## 8. Quick Revision Cheat Sheet

- **Truthiness:** `0` = False; any non-zero (`-1`, `42`, `'a'`) = True.
- **Dangling `else`:** Attaches to nearest unmatched `if` — always use `{ }`.
- **`switch` rules:** `int`/`char`/`enum` only; constant `case` labels; no duplicates; add `break` to stop fall-through.
- **Ladder order:** Check highest/strictest condition first (`>= 90` before `>= 40`).
- **Float comparison trap:** `0.1f != 0.1` — avoid `==` on floats.
