# 3. Memory Leaks in C

## What is a Memory Leak?

A **memory leak** happens when your program allocates memory using `malloc()`, `calloc()`, or `realloc()` but **never frees it** using `free()`.

The memory stays reserved even though your program no longer uses it. If your program runs for a long time (like a server), leaked memory keeps growing until the system runs out of RAM.

---

## Example: Memory Leak

```c
#include <stdio.h>
#include <stdlib.h>

void leaky_function() {
    int *ptr = (int *) malloc(100 * sizeof(int));
    // ptr is used but never freed
    // When this function ends, ptr is lost, but memory is still allocated
}

int main() {
    int i;
    for (i = 0; i < 100000; i++) {
        leaky_function();   // leaks memory every call
    }
    printf("Program finished.\n");
    return 0;
}
```

Every call to `leaky_function()` leaks 400 bytes (100 ints × 4 bytes). After 100,000 calls, that's ~40 MB lost.

---

## Correct Version: Free the Memory

```c
void safe_function() {
    int *ptr = (int *) malloc(100 * sizeof(int));
    // use ptr
    free(ptr);   // memory returned to system
    ptr = NULL;  // good practice: avoid dangling pointer
}
```

---

## Detecting Memory Leaks: Valgrind

**Valgrind** is a tool that detects memory leaks and invalid memory access.

Install: `sudo apt install valgrind` (Ubuntu/Debian)

Run:
```bash
gcc program.c -o program
valgrind --leak-check=full ./program
```

Valgrind output tells you:
- How many bytes were leaked.
- Which line allocated the leaked memory.
- Whether all memory was freed.

---

## Key Points for Interview

- Memory leak = allocated memory not freed.
- C does **not** have automatic garbage collection (like Java/Python).
- Every `malloc`/`calloc` must have a matching `free`.
- Long-running programs (servers, daemons) are most affected.
- `free()` does not delete the pointer variable; it frees the memory it points to.
- Setting pointer to `NULL` after `free()` prevents accidental use (dangling pointer).

---

## Common Mistakes

1. Calling `free()` twice on same pointer (**double free** — crash).
2. Using pointer after `free()` (**dangling pointer** — undefined behavior).
3. Forgetting to free in error/early-return paths.
4. Losing the only pointer to allocated memory (reassigning without freeing).

---

## Real World Use

- **Web servers:** Handle thousands of requests; one leak per request crashes the server over time.
- **Desktop apps:** Browsers, editors must manage memory carefully or they slow down.
- **Embedded systems:** Limited RAM — leaks are critical.
- **Corporate codebases:** Memory leaks found in code review are high-priority bugs.

---

## Viva Questions

1. What is a memory leak?
2. Does C have garbage collection?
3. What happens if you call `free()` twice?
4. Which tool can detect memory leaks in C?
5. Why set pointer to `NULL` after `free()`?

---

## Quick Revision

- `malloc` → must `free`.
- No garbage collection in C.
- Valgrind detects leaks.
- Long-running programs suffer most.
- Double free and use-after-free are dangerous bugs.
