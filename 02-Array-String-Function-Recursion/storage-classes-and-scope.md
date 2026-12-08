# Storage Classes, Scope & Lifetime in C

## 1. Three Concepts Students Confuse: Scope vs Lifetime vs Linkage

1. **Scope (Where can I write this variable's name?):**
   - **Block Scope:** Inside `{ ... }` (e.g., local variables, `for` counters).
   - **File Scope:** Declared outside all functions (global variables).
   - **Function Scope:** Only applies to `goto` labels.
2. **Lifetime / Storage Duration (How long does it stay in RAM?):**
   - **Automatic:** Created when block starts, destroyed when block ends (lives on **Stack**).
   - **Static:** Created once before `main()`, lives until program ends (lives in **Data/BSS segment**).
   - **Dynamic:** Lives from `malloc()` until `free()` (lives on **Heap**).
3. **Linkage (Can other `.c` files see it during linking?):**
   - **None:** Local variables.
   - **Internal:** Visible only inside the current `.c` file (`static` global).
   - **External:** Visible across multiple `.c` files (`extern` / normal globals).

---

## 2. The 4 Storage Classes Comparison Table (Exam Must-Know!)

| Storage Class | Keyword | Storage Location | Default Initial Value | Scope | Lifetime |
|---|---|---|---|---|---|
| **Automatic** | `auto` (default for locals) | Stack | **Garbage** (indeterminate) | Block | Until block exits |
| **Register** | `register` | CPU Register (hint) / Stack | **Garbage** | Block | Until block exits |
| **Static (local)** | `static` | Data / BSS segment | **`0`** | Block | Entire program run |
| **Static (global)** | `static` | Data / BSS segment | **`0`** | Current `.c` file only (Internal linkage) | Entire program run |
| **External** | `extern` | Data / BSS segment | **`0`** | Global across files (External linkage) | Entire program run |

---

## 3. Deep Dive Into Each Storage Class

### 1. `auto` (Default for Local Variables)
Every normal variable inside a function is `auto` by default:
```c
void f(void) {
    auto int x = 5;   // identical to: int x = 5;
}                     // x is destroyed here
```
Note: `auto` **cannot** be used at global (file) scope!

### 2. `register`
Requests the compiler to keep a heavily used local variable inside a **CPU register** instead of RAM for faster access:
```c
register int i;
// int *p = &i;   <-- COMPILE ERROR! Registers do not have RAM addresses!
```
**Exam Trap:** You **cannot apply `&` (address-of)** to a `register` variable in C, even if the compiler decides to place it in RAM anyway.

### 3. `static` (Two Completely Different Effects Depending on Placement!)

#### A. Local `static` (Preserves Value Between Function Calls)
Initialized **only once**; keeps its value after the function returns:
```c
#include <stdio.h>

void counter(void) {
    static int calls = 0;   // initialized ONCE before/at first call
    int normal = 0;         // re-initialized EVERY call
    calls++;
    normal++;
    printf("static calls = %d, normal = %d\n", calls, normal);
}

int main(void) {
    counter();   // static calls = 1, normal = 1
    counter();   // static calls = 2, normal = 1
    counter();   // static calls = 3, normal = 1
    return 0;
}
```
> **Compile Rule:** A `static` variable can only be initialized with a **compile-time constant** (`static int x = 5;` is valid; `static int x = func();` is a **compile error** in C!).

#### B. Global `static` (Information Hiding / Internal Linkage)
When placed outside `main()` (on a variable OR a function), `static` restricts visibility to **only that `.c` file** — preventing naming conflicts when linking multiple `.c` files together.

### 4. `extern` (Sharing Globals Across Multiple Files)
`extern` **declares** a global variable without allocating new memory, telling the compiler *"this variable exists in another `.c` file (or later in this file); the linker will connect it."*

```c
// file1.c (Definition — allocates memory)
int sharedCount = 42;

// file2.c (Declaration — refers to file1.c's variable)
#include <stdio.h>
extern int sharedCount;   // Do NOT assign `= 10` here, or it becomes a duplicate definition!

void show(void) {
    printf("%d\n", sharedCount);   // prints 42
}
```

---

## 4. Variable Shadowing (Exam Output Trap)

When an inner block declares a variable with the same name as an outer/global variable, the inner variable **shadows (hides)** the outer one inside that block:

```c
#include <stdio.h>

int x = 100;   // global

int main(void) {
    int x = 20;   // shadows global x
    {
        int x = 5;   // shadows main's x
        printf("%d ", x);   // 5
    }
    printf("%d\n", x);      // 20 (inner block's x is gone!)
    return 0;
}
```
**Output:** `5 20`

---

## 5. Exam Output Prediction Traps

### Trap 1: `for` Loop Re-entering `static` Initialization
```c
#include <stdio.h>

int main(void) {
    for (int i = 0; i < 3; i++) {
        static int s = 10;
        s += 5;
        printf("%d ", s);
    }
    return 0;
}
```
**Output:** `15 20 25 `  
**Why:** `static int s = 10;` executes its initialization **only once**, NOT on every loop iteration!

### Trap 2: Uninitialized Global vs Uninitialized Local
```c
#include <stdio.h>

int g;         // lives in BSS -> guaranteed 0
static int s;  // lives in BSS -> guaranteed 0
int main(void) {
    int local; // lives on Stack -> GARBAGE (UB if read/printed!)
    (void)local;
    printf("%d %d\n", g, s);   // prints: 0 0
    return 0;
}
```

### Trap 3: `extern` Inside Function + No Definition Anywhere
```c
#include <stdio.h>

int main(void) {
    extern int magic;      // Compiler trusts you that magic exists somewhere...
    printf("%d\n", magic); // LINKER ERROR: undefined reference to `magic`!
    return 0;
}
```

---

## 6. Viva Questions & Answers

1. **Where are `auto`, `static`, and global variables stored in process memory?**  
   `auto` variables live on the **Stack**. Initialized `static`/global variables live in the **Data segment**; uninitialized (or zero-initialized) `static`/global variables live in the **BSS segment**.

2. **What is the default value of an uninitialized `static` variable vs an `auto` variable?**  
   `static` defaults to `0`; `auto` contains an indeterminate **garbage** value.

3. **Why can't you use `&` on a `register` variable?**  
   Because CPU registers do not have memory addresses in RAM.

4. **What does `static` do on a global function or global variable?**  
   It gives it **internal linkage**, making it private to that `.c` translation unit so other `.c` files cannot access or collide with it during linking.

5. **What is the difference between declaration and definition for `extern` variables?**  
   `extern int x;` is a **declaration** (allocates zero bytes, points to an existing definition). `int x;` or `extern int x = 5;` is a **definition** (allocates storage in Data/BSS).

---

## 7. Quick Revision Cheat Sheet

- **`auto`:** Default local, stack, garbage value, block lifetime.
- **`register`:** Local CPU register hint, garbage value, **`&x` illegal**.
- **`static` (local):** Data/BSS, defaults to `0`, persists across calls, compile-time constant init only.
- **`static` (global/fn):** File-private (internal linkage).
- **`extern`:** Shares global variable across `.c` files (declaration only).
