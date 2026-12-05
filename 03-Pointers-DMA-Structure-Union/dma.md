# Dynamic Memory Allocation (DMA) in C

## What is DMA?

**Dynamic Memory Allocation (DMA)** means allocating memory **while the program is running** (at runtime), not before.

In normal arrays, we must declare size at compile time:
```c
int marks[100];   // fixed size, decided before running
```

But what if we don't know how many students there will be? DMA solves this — we ask memory from the system during execution.

---

## Why we need DMA?

- We don't know the exact size needed before running the program.
- We can allocate only as much memory as we need (no wastage).
- We can free memory when no longer needed.
- Used to create linked lists, trees, graphs, dynamic arrays.

---

## DMA Functions (`stdlib.h`)

To use DMA, include `#include <stdlib.h>`.

| Function | Purpose |
|----------|---------|
| `malloc()` | Allocate memory block |
| `calloc()` | Allocate and initialize to zero |
| `realloc()` | Change size of allocated memory |
| `free()` | Release memory back to system |

---

## 1. malloc() — Memory Allocation

`malloc` stands for **memory allocation**.

### Syntax:
```c
ptr = (dataType *) malloc(size_in_bytes);
```

### Example:
```c
int *ptr;
ptr = (int *) malloc(5 * sizeof(int));   // memory for 5 integers
```

- `sizeof(int)` gives size of one integer (usually 4 bytes).
- `5 * sizeof(int)` = 20 bytes.
- `(int *)` is called **type casting** — tells C to treat this memory as integers.
- `malloc` returns `NULL` if memory is not available.

---

## 2. calloc() — Contiguous Allocation

`calloc` stands for **contiguous allocation**.

### Syntax:
```c
ptr = (dataType *) calloc(number_of_elements, size_of_each_element);
```

### Difference from malloc:
- `calloc` initializes all allocated memory to **zero**.
- `malloc` does not initialize (garbage values).

### Example:
```c
int *ptr;
ptr = (int *) calloc(5, sizeof(int));   // 5 integers, all initialized to 0
```

---

## 3. realloc() — Reallocate Memory

`realloc` changes the size of previously allocated memory.

### Syntax:
```c
ptr = (int *) realloc(ptr, new_size_in_bytes);
```

### Example:
```c
int *ptr = (int *) malloc(5 * sizeof(int));
// later, need 10 integers
ptr = (int *) realloc(ptr, 10 * sizeof(int));
```

---

## 4. free() — Release Memory

Memory allocated with DMA stays allocated until the program ends OR we manually free it.  
We must use `free()` to avoid **memory leak** (memory wasted and not available).

```c
free(ptr);
ptr = NULL;   // good practice after free
```

---

## Example Code: Dynamic Array using malloc

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n, i;
    int *ptr;

    printf("How many numbers do you want to store? ");
    scanf("%d", &n);

    // Allocate memory dynamically
    ptr = (int *) malloc(n * sizeof(int));

    // Check if memory allocated
    if (ptr == NULL) {
        printf("Memory not allocated!\n");
        return 1;
    }

    printf("Enter %d numbers:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &ptr[i]);
    }

    printf("You entered:\n");
    for (i = 0; i < n; i++) {
        printf("%d ", ptr[i]);
    }

    // Free the memory
    free(ptr);
    ptr = NULL;

    return 0;
}
```

### Output:
```
How many numbers do you want to store? 3
Enter 3 numbers:
10
20
30
You entered:
10 20 30
```

---

## Difference between malloc and calloc

| malloc | calloc |
|--------|--------|
| `malloc(size)` — one argument | `calloc(n, size)` — two arguments |
| Does not initialize memory | Initializes all bytes to zero |
| Faster | Slightly slower (because of initialization) |
| Used when you will set values yourself | Used when you want clean zeroed memory |

---

## Key Points for Exam

- DMA = memory allocated at runtime.
- Header file: `#include <stdlib.h>`.
- `malloc()` allocates memory but does not initialize.
- `calloc()` allocates and initializes to zero.
- `realloc()` changes size of existing memory.
- `free()` releases memory to avoid memory leak.
- Always check if `ptr == NULL` after malloc/calloc.
- `sizeof()` gives size of data type in bytes.

---

## Common Mistakes by Beginners

1. **Forgetting to include `stdlib.h`.**
2. **Not type casting malloc result** — in C, `malloc` returns `void *`, cast to needed type.
3. **Forgetting to free memory** — causes memory leak.
4. **Using memory after freeing** — causes crash or undefined behavior.
5. **Not checking if malloc returned NULL.**

---

## Real World Use in Software Engineering

- **Dynamic arrays:** Grow or shrink based on user input.
- **Video games:** Allocate memory for enemies, bullets, objects while playing.
- **Web browsers:** Allocate memory for tabs, images, pages dynamically.
- **Database systems:** Allocate memory for records as they are read.
- **Embedded systems:** Limited memory — DMA helps use only what is needed.

---

## Viva Questions

1. What is the difference between static and dynamic memory allocation?
2. What is the purpose of `free()` in C?
3. What is memory leak?
4. What is the difference between `malloc()` and `calloc()`?
5. Which header file is needed for DMA functions?
6. What happens if we don't free dynamically allocated memory?

---

## Quick Revision

- DMA = memory at runtime.
- `malloc(n * sizeof(int))` — allocate n integers.
- `calloc(n, sizeof(int))` — allocate and zero-initialize.
- `realloc()` — resize memory.
- `free()` — release memory.
- Always check for `NULL` after allocation.
- Header: `#include <stdlib.h>`.
