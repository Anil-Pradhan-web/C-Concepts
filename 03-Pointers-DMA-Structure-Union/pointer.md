# Pointers in C

## 1. What is a Pointer? (Mental Model)

A **pointer** is a variable that stores the **memory address** of another variable (or function).

```
int age = 25;         // lives at address 0x1000
int *ptr = &age;      // lives at address 0x2000, stores 0x1000

Address:   0x1000              0x2000
Memory:   [  25  ]  ◀──────── [ 0x1000 ]
Name:       age                  ptr
```

- `&` (**Address-of operator**): Returns the memory address of a variable (`&age == 0x1000`).
- `*` (**Dereference / Indirection operator**): Reads or writes the value living at the stored address (`*ptr == 25`, `*ptr = 30` changes `age` to `30`).
- When printing an address with `%p`, cast to `(void *)` to satisfy strict C standard warnings: `printf("%p\n", (void *)ptr);`.

---

## 2. Why Does Pointer Type Matter If All Pointers Store Addresses?

**Critical Fact for Exams:** On a 64-bit machine, `sizeof(char *) == sizeof(int *) == sizeof(double *) == 8` bytes (4 bytes on 32-bit). **Every pointer is the same size** because an address is an address!

The data type (`int *` vs `char *`) tells the compiler **two vital things**:
1. **How many bytes to read/write** when you write `*ptr` (`char *` reads 1 byte; `int *` reads 4 bytes; `double *` reads 8 bytes).
2. **Pointer arithmetic step size:** `ptr + 1` adds `1 * sizeof(*ptr)` bytes to the address!

---

## 3. Pointer Arithmetic Rules

Suppose `int arr[4] = {10, 20, 30, 40};` starts at address `1000` (`sizeof(int) == 4`):

```
arr:     1000      1004      1008      1012
        [ 10 ]    [ 20 ]    [ 30 ]    [ 40 ]
          ▲                   ▲
          p = &arr[0]         q = &arr[2]
```

| Operation | Allowed? | Result / Meaning |
|---|---|---|
| `p + 2` | Yes | `1000 + 2 * 4 = 1008` (`&arr[2]`) |
| `p++` | Yes | Advances `p` by `sizeof(int)` (4 bytes) to next element |
| `q - p` | Yes (same array) | **`(1008 - 1000) / 4 = 2`** (number of **elements** between them, NOT bytes! Type is `ptrdiff_t`, printed with `%td`) |
| `p < q` | Yes (same array) | Compares positions within the same array |
| `p + q`, `p * 2`, `p / 2` | **Illegal** | Adding/multiplying two memory addresses makes no sense |

---

## 4. The 4 Special Pointer States (High Exam Frequency!)

| Pointer Kind | Example | Danger / Rule |
|---|---|---|
| **1. Wild Pointer** | `int *p;` (uninitialized local) | Holds a **garbage address**. Dereferencing (`*p = 5`) crashes or silently corrupts memory! Always initialize to `&var` or `NULL`. |
| **2. NULL Pointer** | `int *p = NULL;` | Points to nothing (`(void *)0`). Safe sentinel to check (`if (p != NULL)`), **never dereference it** (`*p` → Segfault). |
| **3. Dangling Pointer** | Pointer to `free()`d memory or a returned local variable's address | Address used to be valid, now reclaimed! Set `p = NULL;` immediately after `free(p);`. |
| **4. Void Pointer** | `void *vp = &x;` | **Generic pointer** (returned by `malloc()`). Can hold any data address, **cannot be dereferenced directly** (`*vp` is error) and standard C forbids `vp + 1` without casting first (`*(int *)vp`). |

---

## 5. `const` with Pointers (Read Right-to-Left!)

Read declarations backward from the variable name:

| Declaration | Read Right-to-Left | Can Change `*p` (Value)? | Can Change `p` (Address)? |
|---|---|---|---|
| `const int *p` (or `int const *p`) | `p` is a pointer to a `const int` | **No** (`*p = 5` error) | **Yes** (`p = &y` ok) |
| `int *const p` | `p` is a `const` pointer to `int` | **Yes** (`*p = 5` ok) | **No** (`p = &y` error) |
| `const int *const p` | `p` is a `const` pointer to a `const int` | **No** | **No** |

---

## 6. Double Pointers (`int **`), Arrays of Pointers, and `argc`/`argv`

### A. Pointer to Pointer (`int **`)
Stores the address of another pointer. Used when a function needs to change *where a caller's pointer points* (e.g., modifying the head pointer of a Linked List) or for dynamic 2D arrays.

```c
int val = 100;
int *p1 = &val;
int **p2 = &p1;
// *p2 == p1 (address of val), **p2 == val (100)
```

### B. Array of Pointers vs Pointer to an Array (Classic Confusion!)
- `int *a[3];` → **Array of 3 `int *` pointers** (`[]` binds tighter than `*`). Example: `char *names[] = {"Anil", "Ravi", "Neha"};` (ragged strings).
- `int (*p)[3];` → **Pointer to a 3-element `int` array** (`p + 1` jumps `3 * sizeof(int) = 12` bytes!).

### C. Command-Line Arguments (`argc` & `argv`)
```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("Program name: %s\n", argv[0]);
    printf("Argument count: %d\n", argc);
    for (int i = 1; i < argc; i++) {
        printf("argv[%d] = %s\n", i, argv[i]);
    }
    return 0;
}
```
Running `./app hello 42` sets `argc = 3`, `argv[0] = "./app"`, `argv[1] = "hello"`, `argv[2] = "42"`, `argv[3] = NULL`.

---

## 7. Exam Output Prediction Traps (`*p++` vs `(*p)++`)

Unary `*`, `++`, `--` share the **same precedence** and associate **Right-to-Left** (except postfix `++`/`--` has *higher* precedence than prefix `*`!):

Suppose `int a[] = {10, 20, 30}; int *p = a;`

| Expression | How Compiler Parses It | Value Produced | State Afterward |
|---|---|---|---|
| `*p++` | `*(p++)` (postfix `++` tighter than `*`) | `10` (dereferences old `p`) | `p` moves to `&a[1]` (`20`) |
| `(*p)++` | Value at `p` post-incremented | `10` | `a[0]` becomes `11`; `p` stays at `&a[0]` |
| `*++p` | `*(++p)` (right-to-left) | `20` (`p` moves first, then dereferenced) | `p` at `&a[1]` |
| `++*p` | `++(*p)` (right-to-left) | `11` | `a[0]` becomes `11`; `p` stays at `&a[0]` |

### Trace Challenge
```c
int a[] = {10, 20, 30};
int *p = a;
printf("%d ", *p++);
printf("%d ", (*p)++);
printf("%d\n", *p);
```
**Output:** `10 20 21`  
**Trace:**
1. `*p++` returns `a[0]` (`10`) and advances `p` to `&a[1]`.
2. `(*p)++` reads `a[1]` (`20`), prints `20`, and increments `a[1]` to `21`.
3. `*p` reads `a[1]` (`21`).

---

## 8. Viva Questions & Answers

1. **What is the size of an `int *` vs a `char *` on a 64-bit system?**  
   Both are **8 bytes** (4 bytes on 32-bit), because every pointer stores a memory address of the same machine width. The type controls dereference size and arithmetic stride, not the pointer's own size.

2. **What is the difference between a wild pointer and a dangling pointer?**  
   A **wild pointer** has never been initialized (holds garbage from creation). A **dangling pointer** used to point to valid memory that has since been freed (`free()`) or gone out of scope (returned stack variable).

3. **Why can't you dereference a `void *` pointer directly?**  
   Because `void` has no size or type interpretation, the compiler does not know how many bytes to fetch or how to decode the bits. You must cast it first, e.g., `*(int *)vp`.

4. **If `p` points to `arr[0]` and `q` points to `arr[4]` in an `int` array, what is `q - p`?**  
   `4` (the element count), NOT `16` (the byte difference). Pointer subtraction automatically divides the byte difference by `sizeof(*p)`.

5. **What is the difference between `const int *p` and `int *const p`?**  
   `const int *p` makes the *pointed-to data* read-only (`*p` cannot change, `p` can). `int *const p` makes the *pointer itself* constant (`p` cannot be reassigned, `*p` can change).

---

## 9. Quick Revision Cheat Sheet

- **`&x` = address; `*p` = value at address.**
- **All pointers = same size** (4B on 32-bit, 8B on 64-bit).
- **`p + 1` adds `sizeof(*p)` bytes; `q - p` returns element count.**
- **4 States:** Wild (uninit) | `NULL` (0) | Dangling (freed/dead) | `void *` (generic, cast before `*`).
- **Precedence:** `*p++` moves pointer; `(*p)++` increments value!
