# 3. Process Termination, `atexit()`, Zombies & Orphans

## 1. The 8 Ways a Process Can Terminate

| Normal Termination (5 ways) | Abnormal Termination (3 ways) |
|---|---|
| 1. `return` from `main()` | 6. Calling `abort()` (generates `SIGABRT`) |
| 2. Calling `exit(status)` | 7. Receiving a fatal signal (`SIGKILL`, `SIGSEGV`, `SIGTERM`) |
| 3. Calling `_exit(status)` or `_Exit(status)` | 8. Cancellation of the last thread (POSIX threads) |
| 4. Last thread returns from its start routine | |
| 5. Last thread calls `pthread_exit()` | |

---

## 2. `exit()` vs `_Exit()` vs `_exit()` (Exact Headers & Behavior!)

| Function | Standard & Header | Runs `atexit()` Handlers? | Flushes `stdio` Buffers (`printf`) & Closes Streams? | Best Use Case |
|---|---|---|---|---|
| `exit(status)` | ISO C (`<stdlib.h>`) | **Yes** (in LIFO reverse order) | **Yes** | Normal program termination |
| `_Exit(status)` | ISO C99 (`<stdlib.h>`) | **No** | **No** | Immediate exit in portable C |
| `_exit(status)` | POSIX (`<unistd.h>`) | **No** | **No** | **Inside child after `fork()`** and inside signal handlers |

> **Why Child Processes Should Use `_exit()` After `fork()` (Classic Trap!):**  
> If a parent has unflushed `printf` data in `stdout` buffer and a forked child fails (e.g., `exec` fails) and calls `exit()`, the child flushes a duplicate copy of the parent's `stdout` buffer AND runs the parent's `atexit` cleanup functions! Calling `_exit()` terminates immediately without touching user-space buffers.

---

## 3. Cleanup Registration with `atexit()` (`<stdlib.h>`)

`atexit()` registers up to at least 32 cleanup functions that execute automatically in **LIFO (Last-In, First-Out)** order when `main()` returns or `exit()` is called:

```c
#include <stdio.h>
#include <stdlib.h>

void cleanup1(void) { printf("1st registered -> runs LAST\n"); }
void cleanup2(void) { printf("2nd registered -> runs FIRST\n"); }

int main(void) {
    if (atexit(cleanup1) != 0 || atexit(cleanup2) != 0) {
        fprintf(stderr, "atexit registration failed\n");
        return 1;
    }

    printf("Main finishing...\n");
    exit(0);   // If _exit(0) were called here, NEITHER cleanup function would run!
}
```
**Output:**
```
Main finishing...
2nd registered -> runs FIRST
1st registered -> runs LAST
```

---

## 4. Zombie Process (`Z` State) — Theory + Runnable Code

### What is a Zombie?
When a child process terminates, the kernel releases its RAM/memory, **but keeps its PCB entry (PID + exit status) in the process table** until the parent reads it via `wait()` / `waitpid()`. During that window, the child is a **Zombie (`Z` / `<defunct>`)**.

- **Can `kill -9` kill a Zombie?** **No!** It is already dead — there is no running process to kill! Only the **parent** calling `wait()` (or the parent exiting so `init`/PID 1 reaps it) removes the Zombie entry.
- **Why are Zombies bad?** Too many Zombies exhaust the OS PID table (`EAGAIN` on new `fork()`s).

### Runnable Code: Creating & Observing a Zombie
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    pid_t pid = fork();

    if (pid == 0) {
        printf("Child (%d) exiting immediately -> becoming Zombie!\n", (int)getpid());
        _exit(0);
    } else if (pid > 0) {
        printf("Parent (%d) sleeping 15s WITHOUT calling wait()...\n", (int)getpid());
        printf("Run `ps -el | grep Z` in another terminal to inspect!\n");
        sleep(15);   // During these 15s, child is a Zombie!
    }
    return 0;
}
```

---

## 5. Orphan Process — Theory + Runnable Code

### What is an Orphan?
When a **parent terminates while its child is still running**, the living child becomes an **Orphan**. The kernel automatically re-parents the child to `init` (PID `1`) (or a systemd subreaper on modern Linux desktops), which automatically `wait()`s on it when it finishes so it never becomes a permanent zombie.

### Runnable Code: Creating an Orphan
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    pid_t pid = fork();

    if (pid > 0) {
        printf("Parent (%d) exiting right now!\n", (int)getpid());
        _exit(0);   // Parent dies first
    } else if (pid == 0) {
        printf("Child (%d): Original PPID = %d\n", (int)getpid(), (int)getppid());
        sleep(2);   // Wait for parent to exit
        printf("Child (%d): After parent died, New PPID = %d (re-parented!)\n",
               (int)getpid(), (int)getppid());
        _exit(0);
    }
    return 0;
}
```

---

## 6. Zombie vs Orphan Summary

| Feature | Zombie Process | Orphan Process |
|---|---|---|
| **Who died first?** | **Child** died; Parent still alive | **Parent** died; Child still running |
| **Process state** | Dead (`Z` / `<defunct>`), keeps PCB slot | Alive (`R` / `S`), keeps running normally |
| **Who adopts/reaps?** | Waits for Parent to call `wait()`/`waitpid()` | Adopted by `init` / `systemd` subreaper |
| **Impact if ignored** | Wastes PID slots in process table | Harmless (adopted process automatically reaps it) |

---

## 7. Viva Questions & Answers

1. **What is the difference between `exit()` and `_exit()`?**  
   `exit()` (`<stdlib.h>`) is a C library function that executes `atexit()` handlers and flushes all `stdio` buffers before terminating. `_exit()` (`<unistd.h>`) is a direct system call wrapper that terminates immediately without flushing user-space buffers or running `atexit()`.

2. **In what order do multiple `atexit()` callbacks execute?**  
   In **LIFO (Last-In, First-Out)** reverse order of registration.

3. **Why can't you kill a Zombie process using `kill -9 <pid>`?**  
   Because a Zombie is already terminated; signals cannot kill a dead process. You must make the parent call `wait()`/`waitpid()`, or terminate the parent so `init` adopts and reaps the zombie.

4. **How do you prevent Zombie processes in a real server?**  
   Either call `waitpid(-1, NULL, WNOHANG)` inside a loop (often inside a `SIGCHLD` handler), or set `signal(SIGCHLD, SIG_IGN)` (on POSIX/Linux).

5. **What happens to an Orphan process?**  
   The OS kernel immediately re-parents it to `init` (PID 1) or the nearest subreaper, which collects its exit status once it finishes.

---

## 8. Quick Revision Cheat Sheet

- **`exit()`** (`<stdlib.h>`): flushes `stdio` + runs `atexit()` (LIFO).
- **`_Exit()`** (`<stdlib.h>`) & **`_exit()`** (`<unistd.h>`): immediate exit, NO flush, NO `atexit()`.
- **Zombie:** Child dead, Parent alive without `wait()` (`ps` shows `Z`).
- **Orphan:** Parent dead, Child alive, adopted by PID 1 / subreaper.
- **Child after `fork()`:** Always exit with `_exit()`, NOT `exit()`.
