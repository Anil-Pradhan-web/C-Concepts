# Recursion in C

## 1. What is Recursion?

**Recursion** is a technique where a function calls itself directly or indirectly to solve a problem by breaking it down into smaller, identical sub-problems.

Every valid recursive function **must** have two parts:
1. **Base Case:** The smallest/simplest input whose answer is known immediately — stops the recursion.
2. **Recursive Case:** Reduces the input toward the base case and calls itself.

> **Golden Rule:** If the recursive step does **not** move closer to the base case (or there is no base case), calls keep piling onto the Call Stack until it hits **Stack Overflow** (Segmentation Fault).

---

## 2. How Recursion Works in Memory (Stack Push & Unwind Trace)

Consider `factorial(4)`:
```c
int factorial(int n) {
    if (n <= 1) return 1;            // Base case
    return n * factorial(n - 1);     // Recursive case (work happens AFTER child returns!)
}
```

### Phase 1: Winding / Pushing Frames onto Call Stack
```
main() calls factorial(4)
  ├── factorial(4): waits for 4 * factorial(3)
        ├── factorial(3): waits for 3 * factorial(2)
              ├── factorial(2): waits for 2 * factorial(1)
                    └── factorial(1): BASE CASE! returns 1
```
### Phase 2: Unwinding / Popping Frames & Returning Results
```
factorial(1) returns 1   ──▶  factorial(2) computes 2 * 1 = 2,   returns 2
                         ──▶  factorial(3) computes 3 * 2 = 6,   returns 6
                         ──▶  factorial(4) computes 4 * 6 = 24,  returns 24 to main()
```
Each call has its **own independent copy** of `n` inside its stack frame — `factorial(3)`'s `n` does not overwrite `factorial(4)`'s `n`!

---

## 3. Types of Recursion

| Type | Definition | Example Pattern |
|---|---|---|
| **Direct Recursion** | Function calls itself directly | `f()` calls `f()` |
| **Indirect Recursion** | Function A calls B, and B calls A | `isEven(n)` ↔ `isOdd(n)` |
| **Tail Recursion** | Recursive call is the **very last action** (no work left after return) | `return gcd(b, a % b);` |
| **Non-Tail Recursion** | Work remains *after* the recursive call returns | `return n * factorial(n - 1);` (must multiply after return) |
| **Tree Recursion** | Function calls itself **more than once** per invocation | `fib(n - 1) + fib(n - 2)` |

*(Exam Tip: Modern compilers like GCC with `-O2` optimize **Tail Recursion** into a loop — called **Tail Call Optimization (TCO)** — using $O(1)$ stack space!)*

---

## 4. Fibonacci Tree Recursion & Why Naive Recursion Can Be Slow

```c
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```
Look at the call tree for `fib(4)`:
```
                  fib(4)
                /        \
           fib(3)         fib(2)
          /      \       /      \
      fib(2)   fib(1)  fib(1)  fib(0)
      /    \
   fib(1) fib(0)
```
Notice `fib(2)` is computed **twice** and `fib(1)` **three times**! Because the tree branches in two at every level, time complexity explodes to **$O(2^n)$** (exponential), whereas a simple `for` loop takes **$O(n)$** time and **$O(1)$** space.

---

## 5. Classic Exam Recursive Programs (With Traces)

### Program 1: Euclidean GCD (`gcd(a, b)`)
```c
#include <stdio.h>

int gcd(int a, int b) {
    if (b == 0) return a;        // Base case
    return gcd(b, a % b);        // Tail recursive step!
}

int main(void) {
    printf("GCD(48, 18) = %d\n", gcd(48, 18));   // Output: 6
    return 0;
}
```
**Trace:** `gcd(48, 18)` → `gcd(18, 12)` → `gcd(12, 6)` → `gcd(6, 0)` → returns `6`.

### Program 2: Sum of Digits
```c
int sumDigits(int n) {
    if (n == 0) return 0;
    return (n % 10) + sumDigits(n / 10);
}
// Trace for 472: 2 + sumDigits(47) -> 2 + 7 + sumDigits(4) -> 2 + 7 + 4 + 0 = 13
```

### Program 3: Tower of Hanoi ($2^n - 1$ Moves — High Exam Weight!)
Move `n` disks from `src` rod to `dest` rod using `aux` rod (never place a larger disk on a smaller one):
```c
#include <stdio.h>

void hanoi(int n, char src, char aux, char dest) {
    if (n == 0) return;
    hanoi(n - 1, src, dest, aux);                        // 1. Move n-1 disks src -> aux
    printf("Move disk %d: %c -> %c\n", n, src, dest);    // 2. Move largest disk src -> dest
    hanoi(n - 1, aux, src, dest);                        // 3. Move n-1 disks aux -> dest
}

int main(void) {
    hanoi(3, 'A', 'B', 'C');   // Takes 2^3 - 1 = 7 moves
    return 0;
}
```

---

## 6. Recursion vs Iteration

| Dimension | Recursion | Iteration (`for` / `while`) |
|---|---|---|
| **Termination** | Stops at Base Case | Stops when loop condition turns false |
| **Memory Space** | **$O(\text{depth})$** — allocates new stack frame per call | **$O(1)$** — reuses same variables |
| **Speed** | Slower (function call push/pop overhead) | Faster |
| **Failure Mode** | Stack Overflow crash if depth too high | Infinite loop hangs CPU |
| **Best Used For** | Trees, DFS, Backtracking, Merge/Quick Sort, Tower of Hanoi | Linear array scans, Factorial, Fibonacci, Counting |

---

## 7. Exam Output Prediction Traps (Code Before vs After Call!)

### Trap 1: Pre-call vs Post-call Print
```c
void fun(int n) {
    if (n == 0) return;
    printf("%d ", n);     // runs during WINDING (going down)
    fun(n - 1);
    printf("%d ", n);     // runs during UNWINDING (coming back up)
}
```
What does `fun(3)` print?  
**Output:** `3 2 1 1 2 3 `  
**Trace:**
- `fun(3)` prints `3`, calls `fun(2)`
  - `fun(2)` prints `2`, calls `fun(1)`
    - `fun(1)` prints `1`, calls `fun(0)` (returns), then prints `1`!
  - `fun(2)` resumes and prints `2`!
- `fun(3)` resumes and prints `3`!

### Trap 2: Static Variable Inside a Recursive Function!
```c
int count(int n) {
    static int x = 0;   // Shared across ALL recursive calls (lives in .data, NOT stack!)
    if (n > 0) {
        x++;
        int prev = count(n - 1);
        return prev + x;
    }
    return 0;
}
```
What does `count(3)` return?  
**Answer:** **`9` (NOT `1 + 2 + 3 = 6`!)**  
**Why:** There is only **ONE** `x`. Going down: `count(3)` sets `x=1`, `count(2)` sets `x=2`, `count(1)` sets `x=3`, `count(0)` returns `0`. During **unwinding**, `+ x` reads `x` *after* all increments finished (`x == 3`), so it computes `0 + 3 + 3 + 3 = 9`!  
*(Exam Standard Trap: Some textbook problems write `return count(n - 1) + x;` directly. In C, the evaluation order of `+` operands is **unspecified** — left-to-right evaluation gives `9`, whereas a compiler reading `x` first gives `6`! Splitting `prev = count(n - 1);` guarantees `9` across all compilers.)*

---

## 8. Viva Questions & Answers

1. **Why must every recursive function have a base case?**  
   Without a base case, the function calls itself indefinitely until the call stack exceeds its memory limit, crashing the program with a Stack Overflow.

2. **What causes a Stack Overflow in recursion?**  
   Each active recursive call pushes a frame (parameters, local variables, return address) onto the call stack. Missing or unreachable base cases, or extremely deep inputs (e.g., `n = 1000000`), exhaust stack space.

3. **Why is recursive Fibonacci inefficient compared to iterative Fibonacci?**  
   Recursive `fib(n)` recomputes the same subproblems repeatedly ($O(2^n)$ calls), whereas an iterative loop computes each value once in $O(n)$ time and $O(1)$ space.

4. **What is Tail Recursion?**  
   A recursion where the recursive call is the final operation in the function — no computation happens after it returns. Optimizing compilers can convert it into a loop to eliminate extra stack usage.

5. **How many moves does Tower of Hanoi take for `n` disks?**  
   $2^n - 1$ moves (e.g., 3 disks = 7 moves, 4 disks = 15 moves).

---

## 9. Quick Revision Cheat Sheet

- **2 Mandatory Parts:** Base Case (stops recursion) + Recursive Case (shrinks input).
- **Winding vs Unwinding:** Code *before* `f(n-1)` runs descending; code *after* `f(n-1)` runs ascending.
- **Stack Frame:** Local variables are private per call; `static` variables are shared across all calls!
- **Complexities:** `factorial(n)` = $O(n)$ stack; naive `fib(n)` = $O(2^n)$ time; `gcd(a, b)` = $O(\log(\min(a,b)))$.
