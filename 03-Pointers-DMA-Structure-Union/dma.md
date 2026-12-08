# Dynamic Memory Allocation (DMA) in C

## 1. Static vs Dynamic Memory Allocation (Stack vs Heap)

| Feature | Static / Automatic (`int a[100];`) | Dynamic (`malloc` / `calloc`) |
|---|---|---|
| **When size is decided** | Compile time (or stack entry for VLAs) | **Runtime** (exact size from user/file/network) |
| **Memory segment** | **Stack** (or Data/BSS for globals) | **Heap** |
| **Size limit** | Small (Stack typically ~1–8 MB) | Large (limited mainly by RAM/virtual memory) |
| **Lifetime** | Freed automatically when function returns | Persists **until `free()` is called** or program exits |
| **Speed** | Very fast (stack pointer bump) | Slightly slower (allocator metadata + fragmentation) |

```
Stack (grows ↓) : [ main frame ] -> [ local vars auto-freed on return ]
                     ... free virtual address space ...
Heap  (grows ↑) : [ malloc block 1 ] [ calloc block 2 ]  <-- managed by YOU!
```

---

## 2. The 4 Heap Functions (`<stdlib.h>`)

| Function | Prototype | Initial Contents | On Failure |
|---|---|---|---|
| `malloc` | `void *malloc(size_t bytes);` | **Garbage** (uninitialized!) | Returns `NULL` |
| `calloc` | `void *calloc(size_t count, size_t elem_size);` | **All bits zero (`0`)** | Returns `NULL` |
| `realloc` | `void *realloc(void *ptr, size_t new_bytes);` | Existing bytes kept; new tail garbage | Returns `NULL` (**old `ptr` remains valid!**) |
| `free` | `void free(void *ptr);` | Releases block back to allocator | `free(NULL)` is safe no-op |

### Should You Typecast `malloc()` in C?
- **In C:** `malloc` returns `void *`, which converts implicitly to any pointer type: `int *p = malloc(n * sizeof *p);`. Many modern C engineers **avoid casting** because in old C89 forgetting `<stdlib.h>` would hide a compiler warning if you cast `malloc`.
- **In C++ (or older university labs using C++ compilers):** Explicit cast `(int *)malloc(...)` is required. Know both so you aren't caught off-guard in vivas!

---

## 3. Safe Usage Patterns & Classic Pitfalls

### Pattern 1: Always Check `NULL` & Avoid Overflow in `malloc`
```c
int *arr = malloc((size_t)n * sizeof(*arr));
if (arr == NULL) {
    perror("malloc failed");
    return 1;
}
```
Notice `sizeof(*arr)`: if you later change `arr` from `int *` to `double *`, the byte size updates automatically!

### Pattern 2: The `realloc()` Memory Leak Trap (Fixes Common Textbook Bug!)
**WRONG (Memory Leak if `realloc` fails):**
```c
ptr = realloc(ptr, 100 * sizeof(int));   // If realloc returns NULL, old address in ptr is LOST!
```
**RIGHT (Temporary pointer):**
```c
int *tmp = realloc(ptr, 100 * sizeof(*ptr));
if (tmp == NULL) {
    perror("realloc failed");
    free(ptr);   // We STILL have ptr so we can clean up cleanly!
    return 1;
}
ptr = tmp;       // Only overwrite ptr after verifying success!
```
**Extra Exam Facts about `realloc`:**
- `realloc` may expand the block **in place** OR **allocate a brand-new block**, copy the old bytes, and auto-free the old block! Therefore, any other pointers pointing inside the old block become **dangling pointers**.
- `realloc(NULL, size)` behaves identically to `malloc(size)`.

### Pattern 3: Dynamic 1D Array Example (Complete & Safe)
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n;
    printf("How many elements? ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Invalid count.\n");
        return 1;
    }

    int *arr = calloc((size_t)n, sizeof(*arr));   // zero-initialized
    if (arr == NULL) {
        perror("calloc failed");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        arr[i] = (i + 1) * 10;
    }

    // Resize array to hold n + 2 elements safely
    int *bigger = realloc(arr, (size_t)(n + 2) * sizeof(*arr));
    if (bigger == NULL) {
        free(arr);
        return 1;
    }
    arr = bigger;
    arr[n] = 999;
    arr[n + 1] = 1000;

    for (int i = 0; i < n + 2; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");

    free(arr);
    arr = NULL;   // prevent dangling pointer
    return 0;
}
```

---

## 4. Dynamic 2D Array Using Double Pointer (`int **`) (Practical Exam Favorite)

When neither `rows` nor `cols` is known at compile time:
```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int rows = 3, cols = 4;

    // Step 1: Allocate array of row pointers
    int **mat = malloc((size_t)rows * sizeof(*mat));
    if (!mat) return 1;

    // Step 2: Allocate each row
    for (int i = 0; i < rows; i++) {
        mat[i] = calloc((size_t)cols, sizeof(*mat[i]));
        if (!mat[i]) {
            for (int k = 0; k < i; k++) free(mat[k]);  // rollback on failure
            free(mat);
            return 1;
        }
    }

    mat[1][2] = 42;
    printf("mat[1][2] = %d\n", mat[1][2]);

    // Step 3: Free in REVERSE order (rows first, THEN row-pointer array!)
    for (int i = 0; i < rows; i++) {
        free(mat[i]);
    }
    free(mat);
    mat = NULL;
    return 0;
}
```
> **Trap:** Calling `free(mat);` *before* freeing each `mat[i]` leaks all the row arrays!

---

## 5. The 4 Classic Heap Memory Bugs

1. **Memory Leak:** Allocating with `malloc` and losing the pointer (e.g., returning from function without freeing, or overwriting `p = malloc(...)` before `free(p)`).
2. **Dangling Pointer / Use-After-Free:** Accessing `*p` after `free(p);` (fix: `p = NULL;`).
3. **Double Free:** Calling `free(p); free(p);` corrupts heap metadata and crashes (`SIGABRT`). Note: `free(NULL)` is guaranteed safe!
4. **Heap Buffer Overflow:** Writing `arr[n] = 5;` on an `n`-element block corrupts adjacent heap chunk headers.

---

## 6. `malloc()` vs `calloc()`

| Feature | `malloc(size)` | `calloc(n, size)` |
|---|---|---|
| **Arguments** | 1 argument (total bytes) | 2 arguments (count, size of 1 element) |
| **Memory Initialization** | **Garbage** (uninitialized) | **Zeroed (`0`)** |
| **Overflow Protection** | None (`n * size` can wrap!) | Built-in integer overflow check in modern implementations |
| **Speed** | Slightly faster | Slightly slower (writes zeros) |

---

## 7. Viva Questions & Answers

1. **Where does dynamically allocated memory live?**  
   On the **Heap** segment, whereas local variables and function call frames live on the **Stack**.

2. **What is the difference between `malloc()` and `calloc()`?**  
   `malloc(bytes)` takes one argument and leaves memory uninitialized (garbage). `calloc(n, size)` takes two arguments and initializes every byte to `0`.

3. **Why should you assign `realloc()`'s return value to a temporary pointer first?**  
   If `realloc()` fails, it returns `NULL` *without freeing* the original block. Overwriting `ptr = realloc(ptr, ...)` directly loses the only reference to the original block, causing a memory leak.

4. **What happens if you call `free(NULL)` vs calling `free(p)` twice?**  
   `free(NULL)` is defined by the C standard to safely do nothing. Calling `free(p)` twice on a non-NULL pointer (**double free**) causes Undefined Behavior and typically crashes with heap corruption.

5. **Why set `ptr = NULL;` right after `free(ptr);`?**  
   `free()` only returns the heap block to the allocator; `ptr` still holds the old address (dangling pointer). Setting `ptr = NULL;` prevents accidental use-after-free and makes an accidental second `free(ptr)` harmless.

---

## 8. Quick Revision Cheat Sheet

- **Header:** `#include <stdlib.h>`.
- **`malloc(n * sizeof *p)`** → uninitialized | **`calloc(n, sizeof *p)`** → zeroed.
- **`realloc` rule:** `tmp = realloc(p, sz);` → check `tmp != NULL` before `p = tmp`.
- **Always check `NULL`**, **always `free()`**, **set `p = NULL`**, **never double-free**.
- **2D dynamic array:** Allocate `rows` pointers → allocate each row; free rows **first**, then outer pointer.
