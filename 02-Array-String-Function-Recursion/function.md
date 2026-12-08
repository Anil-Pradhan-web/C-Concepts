# Functions in C

## 1. What is a Function & Why Use Them?

A **function** is a named, self-contained block of code designed to perform one specific task. Breaking a large program into functions gives:
- **Modularity & Readability:** Smaller, testable units instead of a giant `main()`.
- **Reusability:** Write once, invoke anywhere with different arguments.
- **Stack Isolation:** Each function gets its own local variables on the call stack, preventing accidental variable collisions.

---

## 2. Three Parts of a Function

1. **Function Prototype (Declaration):** Tells the compiler the function's **name, return type, and parameter types** *before* it is called.
   ```c
   int add(int a, int b);   // parameter names are optional in prototype: int add(int, int);
   ```
2. **Function Definition:** Contains the actual body `{ ... }`.
3. **Function Call:** Transfers execution to the function and optionally captures its return value.

> **Why Prototypes Matter (Exam Point):** If you define a function *below* `main()` without declaring a prototype above `main()`, C99/C11 triggers a compile error/warning because the compiler must verify argument types and return type at the call site! (Old C89 assumed an implicit `int` return type, which caused subtle bugs with `float` or pointers.)

---

## 3. What Happens in Memory When You Call a Function? (Call Stack Trace)

Every time a function is called, the CPU pushes a new **Stack Frame (Activation Record)** onto the **Call Stack** containing:
1. Copies of parameter values
2. Function's local variables
3. The **Return Address** (where to resume in the caller)

```c
#include <stdio.h>

int square(int n) {
    int ans = n * n;
    return ans;
}

int main(void) {
    int num = 7;
    int res = square(num);   // Step 1: call square(7)
    printf("%d\n", res);     // Step 3: resume here with 49
    return 0;
}
```

```
Call Stack while square(7) is running:        After `return ans;` executes:
+------------------------------+              +------------------------------+
| square() Stack Frame         |              | (square's frame is POPPED!)  |
|   n   = 7   (copy of num)    |              | Return value 49 passed back  |
|   ans = 49                   |              +------------------------------+
|   return addr -> main() L11  |              | main() Stack Frame           |
+------------------------------+              |   num = 7                    |
| main() Stack Frame           |              |   res = 49  (updated!)       |
|   num = 7                    |              +------------------------------+
|   res = ???                  |
+------------------------------+
```
Because `square`'s stack frame is **destroyed** upon `return`, local variables inside `square` cease to exist!

---

## 4. The 4 Function Categories (Classic University Syllabus Question)

| Category | Arguments? | Return Value? | Example Prototype |
|---|---|---|---|
| **1. No arguments, no return** | No (`void`) | No (`void`) | `void printMenu(void);` |
| **2. Arguments, no return** | Yes | No (`void`) | `void printSum(int a, int b);` |
| **3. No arguments, with return** | No (`void`) | Yes | `int readPositiveInt(void);` |
| **4. Arguments, with return** | Yes | Yes | `int isEven(int num);` |

> **C-Specific Detail (`func()` vs `func(void)`):** In C (prior to C23), `void foo()` in a declaration means *"takes an unspecified number of arguments"*, whereas `void foo(void)` strictly means *"takes zero arguments"*. Always write `(void)` for zero-parameter functions!

---

## 5. Actual Arguments vs Formal Parameters & Parameter Passing

- **Formal Parameters:** Variables declared in the function header (`int a, int b`).
- **Actual Arguments:** Expressions/values passed in the function call (`add(x, 10)`).

### Pass by Value (C's Default) vs Pass by Reference (Simulated with Pointers)

**C strictly uses Pass by Value** for all non-array types: a **copy** of each argument is pushed onto the callee's stack frame. Modifying the copy never changes the caller's original variable.

To let a function modify the caller's variables (or "return" multiple values), pass **pointers (addresses)** — commonly called **Pass by Reference / Pass by Address**:

```c
#include <stdio.h>

// Call by Value: swaps local copies only!
void swapByValue(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}

// Call by Address (Pointers): modifies caller's variables directly
void swapByPointer(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(void) {
    int x = 10, y = 20;

    swapByValue(x, y);
    printf("After swapByValue:   x=%d, y=%d\n", x, y);   // 10, 20 (unchanged!)

    swapByPointer(&x, &y);
    printf("After swapByPointer: x=%d, y=%d\n", x, y);   // 20, 10 (swapped!)
    return 0;
}
```

### Summary Comparison
| Feature | Pass by Value | Pass by Pointer (Address) |
|---|---|---|
| What is passed | Copy of the value | Memory address (`&x`) |
| Original modified? | No (safe) | Yes (via dereference `*a`) |
| Memory cost for huge structs | High (copies entire struct) | Low (copies only 4/8-byte pointer) |
| Return multiple outputs | Not possible directly | Yes (`minMax(arr, n, &min, &max)`) |

---

## 6. Function Traps & Rules

### Trap 1: Returning Address of a Local Variable (Dangling Pointer UB!)
```c
int *badFunc(void) {
    int x = 42;
    return &x;   // DANGER! x is on stack and is destroyed when badFunc() returns!
}
```
Using the returned pointer in `main()` is **Undefined Behavior**. If you need memory that outlives the function, allocate on the heap with `malloc()` or return the value directly (`int`).

### Trap 2: Missing `return` in a Non-`void` Function
Reaching the closing `}` of a non-`void` function (other than `main` in C99+) without executing `return value;` and using the return value in the caller is **Undefined Behavior** (usually returns garbage from a CPU register).

### Trap 3: Arrays Always Act Like Pass-by-Reference
Unlike `int` or `struct`, passing an array `arr` passes the address of `arr[0]`. Modifying `arr[i]` inside the function modifies the original array! Use `const int arr[]` when the function should only *read* the array.

---

## 7. Quick Intro: Function Pointers (Bonus for Advanced Exams)

Functions live in the Text (Code) segment and also have memory addresses! A **function pointer** stores a function's address so you can pass functions as callbacks (used by `qsort()` in `<stdlib.h>` and `signal()` in `<signal.h>`):

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int compute(int x, int y, int (*op)(int, int)) {
    return op(x, y);
}

int main(void) {
    printf("Add: %d\n", compute(4, 5, add));   // 9
    printf("Mul: %d\n", compute(4, 5, mul));   // 20
    return 0;
}
```

---

## 8. Viva Questions & Answers

1. **What is the difference between a function declaration (prototype) and definition?**  
   A declaration tells the compiler the function's name, return type, and parameter types (no body, ends with `;`). A definition provides the actual implementation block `{ ... }`.

2. **What is the difference between `void foo()` and `void foo(void)` in C?**  
   In C89/C11, `void foo()` declares a function accepting an unspecified number of arguments (no argument-count checking), whereas `void foo(void)` explicitly specifies zero parameters.

3. **Does C support Pass by Reference natively?**  
   No. C strictly passes all arguments by value. We *simulate* pass by reference by passing memory addresses (pointers) by value and dereferencing them inside the function.

4. **Can a C function return more than one value?**  
   Not directly via `return` (which returns at most one value), but you can pass output pointers (`int *min, int *max`) or return a `struct` containing multiple fields.

5. **Why is returning `&local_var` from a function dangerous?**  
   Local variables live in the function's stack frame, which is popped/invalidated as soon as the function returns. The caller receives a **dangling pointer** pointing to reclaimed stack memory.

---

## 9. Quick Revision Cheat Sheet

- **3 Parts:** Prototype (`int f(int);`) → Definition (`int f(int x) { ... }`) → Call (`f(5);`).
- **Call Stack:** Push frame on call → Pop frame on `return`.
- **Pass by Value:** Copy sent; original untouched.
- **Modify Caller Variable:** Pass pointer (`&x`) and use `*p`.
- **Never return `&local`**; never omit `return` in non-`void` functions.
