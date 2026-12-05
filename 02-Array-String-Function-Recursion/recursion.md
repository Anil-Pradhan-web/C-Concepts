# Recursion in C

## What is Recursion?

**Recursion** is when a function calls itself to solve a problem.  
It is like looking into a mirror that reflects another mirror — the image repeats inside itself.

A recursive function keeps calling itself with a smaller or simpler version of the problem until it reaches a condition where it stops.

---

## Why we need Recursion?

- Some problems are naturally recursive (like factorial, Fibonacci, tree traversal).
- Code becomes shorter and cleaner than using loops.
- Useful for problems that can be broken into similar sub-problems.

---

## Two Important Parts of Recursion

### 1. Base Case
The condition where the function **stops calling itself**. Without a base case, recursion never ends and causes a crash.

### 2. Recursive Case
The part where the function **calls itself** with a simpler input.

---

## Example Code: Factorial using Recursion

Factorial of `n` (written as `n!`) = `n × (n-1) × (n-2) × ... × 1`  
For example: `5! = 5 × 4 × 3 × 2 × 1 = 120`

```c
#include <stdio.h>

// Recursive function
int factorial(int n) {
    // Base case
    if (n == 0 || n == 1) {
        return 1;
    }
    // Recursive case
    return n * factorial(n - 1);
}

int main() {
    int num = 5;
    printf("Factorial of %d is %d\n", num, factorial(num));
    return 0;
}
```

### Output:
```
Factorial of 5 is 120
```

### How it works (step by step):
```
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1     (base case reached)
= 120
```

---

## Example Code: Fibonacci Series using Recursion

Fibonacci: 0, 1, 1, 2, 3, 5, 8, 13...  
Each number is sum of the previous two.

```c
#include <stdio.h>

int fibonacci(int n) {
    // Base cases
    if (n == 0) {
        return 0;
    }
    if (n == 1) {
        return 1;
    }
    // Recursive case
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n = 6;
    printf("Fibonacci(%d) = %d\n", n, fibonacci(n));
    return 0;
}
```

### Output:
```
Fibonacci(6) = 8
```

---

## Recursion vs Iteration (Loop)

| Recursion | Iteration (Loop) |
|-----------|------------------|
| Function calls itself | Loop repeats code |
| Needs base case | Needs condition to stop |
| Can be shorter and cleaner | Usually faster and uses less memory |
| Uses more memory (stack) | Uses less memory |
| Good for tree, factorial, Fibonacci | Good for simple repetition |

---

## What happens inside memory?

Each function call is kept in a region of memory called the **call stack**.  
Every recursive call adds a new layer to the stack. When the base case returns, layers are removed one by one.

If recursion goes too deep (no base case or base case never reached), the stack becomes full and the program crashes with **"Stack Overflow"**.

---

## Key Points for Exam

- Recursion = function calling itself.
- Must have a **base case** to stop recursion.
- Without base case → infinite recursion → stack overflow.
- Recursion uses stack memory.
- Recursion can be replaced by loops, but some problems are easier with recursion.
- Factorial and Fibonacci are classic recursion examples.

---

## Common Mistakes by Beginners

1. Forgetting the base case — causes infinite recursion and crash.
2. Base case never reached because input doesn't change properly.
3. Using recursion for very large numbers — slow and uses too much memory.
4. Not understanding that each call has its own copy of local variables.

---

## Real World Use in Software Engineering

- **File systems:** traversing folders and sub-folders.
- **Compilers:** parsing expressions and code structure.
- **AI and games:** searching game moves (like chess) recursively.
- **Data structures:** tree traversal, graph traversal, sorting algorithms (quick sort, merge sort).

---

## Viva Questions

1. What is recursion?
2. What is a base case? Why is it necessary?
3. What happens if there is no base case in recursion?
4. What is the difference between recursion and iteration?
5. Give one example of a problem solved by recursion.

---

## Quick Revision

- Recursion = function calling itself.
- Needs base case to stop.
- Uses stack memory.
- Classic examples: factorial, Fibonacci.
- No base case = stack overflow crash.
- Can be replaced by loops but is cleaner for some problems.
