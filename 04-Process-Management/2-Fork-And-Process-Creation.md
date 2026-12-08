# 2. `fork()` and Process Creation

## 1. How `fork()` Works Under the Hood

In UNIX/Linux, `fork()` is the system call that creates a new process by **cloning the calling process**.

```c
#include <unistd.h>
#include <sys/types.h>

pid_t fork(void);
```

### The One-Call, Two-Return Rule (Crucial!)
You call `fork()` **once**, and it returns **twice** — once in the **Parent** and once in the **Child** (both resume at the **exact next instruction after `fork()`**!):

| Process | `fork()` Return Value | PID / PPID |
|---|---|---|
| **Parent Process** | **Child's PID (`> 0`)** | Keeps original PID |
| **Child Process** | **`0`** | Gets a brand-new unique PID; `getppid()` equals Parent's PID |
| **On Failure** (e.g., process limit hit) | **`-1`** (no child created) | `errno` set (`EAGAIN` / `ENOMEM`) |

### Copy-on-Write (CoW) — How `fork()` Stays Fast
Does `fork()` physically copy 1 GB of parent RAM immediately? **No!** Modern OS kernels use **Copy-on-Write (CoW)**:
1. Initially, Parent and Child **share the same physical memory pages** marked **read-only**.
2. The instant either Parent or Child tries to **modify** a variable/page, the OS traps and duplicates **only that 4 KB page** for the writer.
3. Result: Parent and Child have **completely independent variable values** after `fork()` — changing `x` in the child never changes `x` in the parent!

---

## 2. Basic `fork()` Example

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    int x = 10;
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork failed");
        return 1;
    } else if (pid == 0) {
        x += 5;   // triggers Copy-on-Write! Only child's x changes.
        printf("Child : PID=%d, PPID=%d, x=%d\n", (int)getpid(), (int)getppid(), x);
    } else {
        printf("Parent: PID=%d, Child=%d, x=%d\n", (int)getpid(), (int)pid, x);
    }

    return 0;
}
```
> **Concurrency Note:** The OS scheduler decides whether Parent or Child runs first — output order is **non-deterministic** unless you use `wait()`!

---

## 3. Tracing `fork()` Trees & Counting Processes (Exam #1 Topic!)

### Rule 1: `n` Sequential `fork()` Calls → $2^n$ Total Processes ($2^n - 1$ Children)
```c
fork();   // 1 -> 2 processes
fork();   // 2 -> 4 processes
fork();   // 4 -> 8 processes
printf("Hi\n");   // Prints 8 times!
```
**Process Tree for 3 `fork()` calls:**
```
                  P0
           /       |       \
         C1       C2        C3     (from 1st, 2nd, 3rd fork of P0)
        /  \       |
      C1a  C1b    C2a              (C1 forks twice more; C2 forks once more)
      /
    C1a_1                          (C1a forks once more)
Total = 1 + 3 + 3 + 1 = 8 processes (2^3 = 8; 7 newly created children).
```

### Rule 2: `fork() && fork() || fork()` (Short-Circuit Exam Favorite!)
Let's trace `if (fork() && fork()) fork();` or `fork() && fork() || fork();`:
1. Remember: **`fork()` returns `0` (false) in Child, non-zero PID (true) in Parent!**
2. Trace `fork() && fork() || fork();`:
   - **1st `fork()`:**
     - **Parent (`P`):** gets `PID > 0` (TRUE) → evaluates 2nd `fork()`:
       - `P` gets `PID > 0` (TRUE) → **`&&` result is TRUE**, so **`||` short-circuits and SKIPS 3rd `fork()`**! (`P` survives)
       - **Child `C2`:** gets `0` (FALSE) → **`&&` result is FALSE**, so `C2` **evaluates 3rd `fork()`** → spawns `C2_1`!
     - **Child `C1`:** gets `0` (FALSE) → **`&&` short-circuits and SKIPS 2nd `fork()`**, result is FALSE → **`C1` evaluates 3rd `fork()`** → spawns `C1_1`!
   - **Total Processes:** `P`, `C1`, `C1_1`, `C2`, `C2_1` = **5 processes** (4 children)!

---

## 4. Fan of Processes vs Chain of Processes (Lab Exam Classic!)

### A. Fan of `n` Processes (1 Parent creates `n` Direct Children)
```
        Parent
      /   |    \
    C1    C2    C3
```
**Key:** Child must **`break;` (or `_exit(0)`)** so children don't run the loop and fork grandchildren!
```c
for (int i = 0; i < 3; i++) {
    pid_t pid = fork();
    if (pid == 0) {
        printf("Fan Child %d: PID=%d, PPID=%d\n", i + 1, (int)getpid(), (int)getppid());
        break;   // <-- Child stops looping!
    }
}
```

### B. Chain of `n` Processes (Parent → Child1 → Child2 → Child3)
```
Parent ──▶ C1 ──▶ C2 ──▶ C3
```
**Key:** **Parent** breaks (`if (pid > 0) break;`), and only the newest child continues to the next iteration!
```c
for (int i = 0; i < 3; i++) {
    pid_t pid = fork();
    if (pid > 0) {
        break;   // <-- Parent stops looping; only child spawns next generation!
    }
    printf("Chain node %d: PID=%d, PPID=%d\n", i + 1, (int)getpid(), (int)getppid());
}
```

---

## 5. Two Subtle `fork()` Pitfalls

### Pitfall 1: Stdio Buffer Duplication (`printf` Without `\n`)
```c
printf("Hello ");   // NO '\n'! Stays inside user-space stdout buffer!
fork();             // Child COPIES parent's entire memory, INCLUDING buffered "Hello "!
printf("World\n");
```
When stdout is redirected to a file (or fully buffered), **`Hello ` prints TWICE**:
```
Hello World
Hello World
```
**Fix:** Always end lines with `\n` or call `fflush(stdout);` *before* `fork()`.

### Pitfall 2: Fork Bomb (Infinite Forking)
Forgetting `break` in a child loop or running `while (1) fork();` exponentially creates processes until the OS hits the per-user `RLIMIT_NPROC` limit and freezes the system. Always add `wait()` and clear termination conditions in children!

---

## 6. Viva Questions & Answers

1. **What does `fork()` return to the parent, child, and on error?**  
   Positive child PID to the parent, `0` to the child, and `-1` to the parent on failure (no child created).

2. **How many total processes exist after executing `fork(); fork(); fork();`?**  
   $2^3 = 8$ total processes ($7$ newly created children plus $1$ original parent).

3. **Why doesn't modifying a global/local variable in the child affect the parent?**  
   Parent and child have separate virtual address spaces. Modern OSes use Copy-on-Write (CoW), duplicating a memory page on the first write so each process sees its own private copy.

4. **How do you make a Fan vs a Chain of processes using a `for` loop with `fork()`?**  
   For a **Fan** (all children share one parent), the **child** breaks (`if (pid == 0) break;`). For a **Chain** (each child spawns the next), the **parent** breaks (`if (pid > 0) break;`).

5. **Why can `printf("Hi"); fork();` print `"Hi"` twice?**  
   `stdio` buffers output in user-space memory. Without `\n` or `fflush(stdout)`, `"Hi"` sits unflushed in the buffer when `fork()` clones memory, so both parent and child flush `"Hi"` when they exit.

---

## 7. Quick Revision Cheat Sheet

- **`fork()`:** 1 call → 2 returns (`>0` in parent, `0` in child, `-1` error).
- **CoW:** Pages shared read-only until modified.
- **`n` unconditional forks:** $2^n$ total processes, $2^n - 1$ children.
- **Fan:** `if (pid == 0) break;` | **Chain:** `if (pid > 0) break;`.
- **Buffer trap:** `fflush(stdout)` before `fork()`!
