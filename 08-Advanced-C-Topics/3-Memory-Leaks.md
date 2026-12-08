# 3. Memory Leaks, Heap Bugs & Detection Tools (Valgrind & ASan)

## 1. What is a Memory Leak?

Because C has **no automatic garbage collector**, every block allocated on the Heap with `malloc()`, `calloc()`, or `realloc()` stays reserved until **you explicitly call `free()`** (or the process exits).

A **memory leak** occurs when your program loses all pointers to an allocated heap block without calling `free()` — leaving unusable RAM permanently occupied during long-running server/daemon execution until the OS OOM-killer terminates the process.

---

## 2. The 4 Most Common Leak & Heap Bug Patterns

1. **Forgetting `free()` in a loop/function:**
   ```c
   void process(void) {
       int *buf = malloc(1024);
       // ... return without calling free(buf)!
   }   // buf (on stack) disappears, 1024-byte heap block is leaked forever!
   ```
2. **Leaking on an early error `return` path:**
   ```c
   int load(void) {
       char *buf = malloc(512);
       FILE *fp = fopen("missing.txt", "r");
       if (!fp) return -1;   // BUG! Forgot free(buf) before returning -1!
       // ...
   }
   ```
3. **Overwriting the only pointer (`p = malloc(...)` or `p = realloc(p, ...)`):**
   Assigning a new address to `p` without freeing the old block (or without saving a temporary pointer on `realloc`) orphans the old block.
4. **Use-After-Free & Double-Free:**
   Reading/writing `*p` after `free(p)`, or calling `free(p)` twice, corrupts the heap allocator (`SIGABRT`).

### Clean Solution: Single-Exit Cleanup Pattern (`goto cleanup;`)
Used heavily in the Linux kernel and production C to guarantee zero leaks across multiple error paths:
```c
int load_file(const char *path) {
    int status = -1;
    char *buf = NULL;
    FILE *fp = NULL;

    buf = malloc(512);
    if (!buf) goto cleanup;

    fp = fopen(path, "r");
    if (!fp) goto cleanup;

    // ... do work ...
    status = 0;   // success!

cleanup:
    if (fp) fclose(fp);
    free(buf);    // free(NULL) is guaranteed safe!
    return status;
}
```

---

## 3. Detecting Leaks & Corruptions Automatically

### Tool 1: AddressSanitizer + LeakSanitizer (`-fsanitize=address`) — Built Into GCC/Clang!
Fast (~2x slowdown), catches **memory leaks, out-of-bounds heap/stack reads, use-after-free, and double-free** immediately:
```bash
gcc -g -fsanitize=address,undefined app.c -o app
./app
```
On exit (or on bug), ASan prints the exact line number where the leaked block was allocated or where invalid memory was accessed!

### Tool 2: Valgrind (`valgrind --leak-check=full`) (Linux)
Runs the unmodified binary under a virtual CPU — detects leaks, uninitialized reads (`--track-origins=yes`), and double frees:
```bash
gcc -g app.c -o app
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./app
```

### Reading Valgrind's Leak Categories (Great for Interviews!)
| Valgrind Category | Meaning |
|---|---|
| **`definitely lost`** | **Real leak!** No pointer anywhere points to the block (must fix!) |
| **`indirectly lost`** | Child nodes leaked *because* their parent (e.g., linked-list head) was definitely lost |
| **`possibly lost`** | Pointer points into the *middle* of an allocated block |
| **`still reachable`** | Pointer still exists at exit (e.g., global variable), program just didn't `free()` before exit |

---

## 4. Viva Questions & Answers

1. **Does a memory leak persist after the C program finishes and exits?**  
   In a normal OS (Linux/Windows/macOS), when a process terminates, the OS reclaims **all** its virtual memory pages (including leaked heap blocks). Leaks matter critically in **long-running processes** (servers, browsers, embedded firmware) that don't exit for days/months.

2. **What is the difference between a memory leak and a dangling pointer?**  
   A **memory leak** is allocated heap memory that no pointer points to anymore (cannot be freed). A **dangling pointer** is a pointer that *still* holds the address of memory that has already been freed (`free()`) or popped off the stack.

3. **How does `valgrind` report a leak vs AddressSanitizer (`-fsanitize=address`)?**  
   Valgrind instruments an existing binary dynamically (~10–30x slower, no recompile required, catches uninitialized value usage too). AddressSanitizer compiles checks directly into the executable (~2x slower, also catches stack/global buffer overflows).

4. **Why is `goto cleanup;` considered good style in C even though `goto` is generally discouraged?**  
   Because C lacks RAII/destructors or `try-finally`. Jumping forward to a single `cleanup:` label ensures all allocated buffers, locks, and file descriptors are released cleanly without duplicating `free()`/`close()` calls before every `return -1;`.

5. **What does `free(ptr)` actually do? Does it set `ptr` to `NULL` or zero out memory?**  
   `free(ptr)` returns the block to the heap allocator's free list. It does **not** set `ptr` to `NULL` (you must write `ptr = NULL;` manually) and does **not** wipe the memory bytes (use `memset` / `explicit_bzero` for secrets before freeing).

---

## 5. Quick Revision Cheat Sheet

- **Rule:** Every `malloc`/`calloc` needs one `free`, including on error return paths.
- **Safety habit:** `free(p); p = NULL;`.
- **GCC Sanitizers:** `gcc -g -fsanitize=address,undefined prog.c -o prog`.
- **Valgrind:** `valgrind --leak-check=full ./prog` (`definitely lost` = true leak).
- **Clean pattern:** Single `goto cleanup;` block at end of multi-resource functions.
