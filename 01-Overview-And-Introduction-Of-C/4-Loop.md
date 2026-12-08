# 4. Loops & Iteration Control in C

## 1. Entry-Controlled vs Exit-Controlled Loops

Loops repeat a block of code until a termination condition is reached.

| Loop | Type | Condition Checked | Minimum Runs | Best Used When |
|---|---|---|---|---|
| `for` | **Entry-controlled** | Before each iteration | `0` times | Iteration count is known (arrays, counters `1..n`) |
| `while` | **Entry-controlled** | Before each iteration | `0` times | Iteration count is unknown (read until `EOF` or sentinel) |
| `do-while` | **Exit-controlled** | **After** each iteration | **At least 1 time** | Menus, input validation prompts |

---

## 2. How `for` Loop Actually Executes (Step-by-Step)

```c
for (initialization; condition; update) {
    body;
}
```
Execution sequence:
1. **`initialization`** runs **once** at the very start.
2. **`condition`** is tested: if `0` (false), exit loop immediately.
3. **`body`** executes.
4. **`update`** executes.
5. Repeat from Step 2!

### Variations of `for` (Common in Output Questions)
- **Multiple variables using comma operator (`,`):**
  ```c
  for (int i = 0, j = 10; i < j; i++, j--) {
      printf("(%d, %d) ", i, j);
  }
  // Prints: (0, 10) (1, 9) (2, 8) (3, 7) (4, 6)
  ```
- **Omitted expressions:** All 3 parts are optional, though the two semicolons are mandatory:
  ```c
  for (;;) { /* infinite loop until break or return */ }
  ```

---

## 3. `while` vs `do-while`

```c
int i = 10;

while (i < 5) {          // Entry-controlled: 10 < 5 is false immediately -> runs 0 times
    printf("while\n");
}

do {                     // Exit-controlled: runs body FIRST, checks (10 < 5) AFTER
    printf("do-while\n");
} while (i < 5);         // <-- Notice mandatory semicolon!
```
**Output:** `do-while`

---

## 4. `break`, `continue`, and `goto`

### `break` vs `continue`
- **`break`:** Immediately terminates the **innermost** enclosing loop (or `switch`) and jumps to the statement after it.
- **`continue`:** Skips the remaining lines of the **current iteration** and jumps to the next round.

### Critical Exam Trap: `continue` in `for` vs `while`!
- In a **`for` loop**, `continue` jumps to the **`update` step (`i++`)**, then checks `condition`.
- In a **`while` loop**, `continue` jumps **directly back to `while (condition)`** — skipping any `i++` placed at the bottom of the loop!

```c
int i = 1;
while (i <= 5) {
    if (i == 3) {
        continue;   // INFINITE LOOP! i stays 3 forever because i++ below is skipped!
    }
    printf("%d ", i);
    i++;
}
```
**Fix:** Increment `i` *before* `continue` in `while` loops, or use a `for` loop.

### `goto` (Only Mentioned for Exam Awareness)
`goto label;` jumps unconditionally within the same function. Avoid it in normal logic (spaghetti code), though systems C sometimes uses it cleanly for **centralized error cleanup** (freeing multiple resources before returning).

---

## 5. Nested Loops & Dry-Run Trace Table

In a nested loop, **for every 1 iteration of the outer loop, the inner loop runs completely from start to finish**.

### Example: Right-Angled Number Triangle
```c
#include <stdio.h>

int main(void) {
    for (int i = 1; i <= 4; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        printf("\n");
    }
    return 0;
}
```

#### Dry-Run Trace Table
| Outer `i` | Inner `j` values | What Prints on That Row |
|---|---|---|
| `1` | `1` (`j <= 1`) | `1 ` |
| `2` | `1, 2` (`j <= 2`) | `1 2 ` |
| `3` | `1, 2, 3` (`j <= 3`) | `1 2 3 ` |
| `4` | `1, 2, 3, 4` (`j <= 4`) | `1 2 3 4 ` |
| `5` | Loop ends (`5 <= 4` false) | — |

---

## 6. Classic Exam Coding Problems (With Dry Runs)

### Problem 1: Reverse a Number & Check Palindrome
```c
#include <stdio.h>

int main(void) {
    int n = 121, original = n, rev = 0;

    while (n > 0) {
        int digit = n % 10;       // extract last digit
        rev = rev * 10 + digit;   // append digit to reversed number
        n /= 10;                  // drop last digit
    }

    printf("Reversed = %d\n", rev);
    if (rev == original)
        printf("%d is a Palindrome\n", original);
    else
        printf("%d is NOT a Palindrome\n", original);

    return 0;
}
```
**Trace (`n = 121`):**
- Round 1: `digit = 1`, `rev = 0*10 + 1 = 1`, `n = 12`
- Round 2: `digit = 2`, `rev = 1*10 + 2 = 12`, `n = 1`
- Round 3: `digit = 1`, `rev = 12*10 + 1 = 121`, `n = 0` (stop!)

### Problem 2: Efficient Prime Number Check ($O(\sqrt{n})$)
```c
#include <stdio.h>

int main(void) {
    int n = 29, isPrime = 1;

    if (n <= 1) {
        isPrime = 0;
    } else {
        for (int i = 2; i * i <= n; i++) {   // check only up to sqrt(n)
            if (n % i == 0) {
                isPrime = 0;
                break;                       // no need to check further
            }
        }
    }

    printf("%d is %s\n", n, isPrime ? "Prime" : "Not Prime");
    return 0;
}
```
**Why `i * i <= n`?** If `n` has a factor $> \sqrt{n}$, the paired factor must be $< \sqrt{n}$, so checking up to $\sqrt{n}$ guarantees finding one if `n` is composite (and avoids `<math.h>`/`sqrt()` floating-point issues).

---

## 7. Exam Output Prediction Traps

### Trap 1: Semicolon After `for` or `while`
```c
int i;
for (i = 1; i <= 5; i++);
printf("%d\n", i);
```
**Output:** `6`  
**Why:** The trailing `;` creates an empty loop body. `i` counts `1, 2, 3, 4, 5, 6`, stops when `i <= 5` is false, and then `printf` runs once printing `6`!

### Trap 2: Post-Decrement Inside Condition
```c
int x = 3;
while (x--) {
    printf("%d ", x);
}
```
**Output:** `2 1 0 `  
**Why:**
- Check `3` (true) → `x` becomes `2` → prints `2`.
- Check `2` (true) → `x` becomes `1` → prints `1`.
- Check `1` (true) → `x` becomes `0` → prints `0`.
- Check `0` (false) → `x` becomes `-1` → exits loop! *(If you print `x` after the loop, it is `-1`!)*

### Trap 3: Unsigned Loop Counter Underflow
```c
for (unsigned int i = 3; i >= 0; i--) {
    // INFINITE LOOP!
}
```
**Why:** An `unsigned int` can never be negative! When `i == 0` and `i--` runs, `i` wraps around to `4294967295` (`UINT_MAX`), which is still `>= 0`!

---

## 8. Viva Questions & Answers

1. **What is the key difference between `while` and `do-while`?**  
   `while` is entry-controlled (condition checked first; body may execute `0` times). `do-while` is exit-controlled (condition checked at the end; body executes at least `1` time).

2. **How does `continue` behave differently inside `for` vs `while`?**  
   In a `for` loop, `continue` jumps to the update expression (`i++`) before re-evaluating the condition. In `while`/`do-while`, it jumps straight to the condition check, so updating the counter after `continue` gets skipped (risking an infinite loop).

3. **In nested loops, what does `break` terminate?**  
   `break` exits only the **innermost** loop (or `switch`) directly containing it — outer loops continue running.

4. **How do you write an infinite loop cleanly in C?**  
   Either `while (1)` or `for (;;)`.

5. **Why is `i * i <= n` better than `i <= n / 2` for checking primes?**  
   Checking up to $\sqrt{n}$ reduces time complexity from $O(n)$ to $O(\sqrt{n})$ — e.g., for $n = 1{,}000{,}000$, it runs ~1,000 iterations instead of 500,000.

---

## 9. Quick Revision Cheat Sheet

- **`for` flow:** `init` (once) → `cond` → `body` → `update` → `cond`...
- **`do-while`:** Always runs $\ge 1$ time; ends with `;`.
- **Trap check:** `for (...);` executes empty body; `while(x--)` leaves `x == -1`; `unsigned i >= 0; i--` never ends!
- **Prime check:** `for (int i = 2; i * i <= n; i++)`.
- **Reverse / Palindrome:** `digit = n % 10; rev = rev * 10 + digit; n /= 10;`.
