# 3. POSIX Named Semaphores

## 1. Why Named Semaphores?

An **unnamed semaphore** (`sem_init`) has no system-wide name — unrelated programs cannot easily find it unless you also set up shared memory for the `sem_t` object.

A **POSIX named semaphore** is registered by a **kernel-managed name** (starting with `/`, e.g., `"/db_lock"`), allowing **completely unrelated programs** (started from separate terminals) to synchronize immediately by opening the same name.

---

## 2. Named Semaphore API (`<semaphore.h>`, `<fcntl.h>`)

```c
#include <fcntl.h>       // O_CREAT, O_EXCL
#include <sys/stat.h>    // mode constants (0666)
#include <semaphore.h>

// Variant 1: Create or open (4 arguments)
sem_t *sem_open(const char *name, int oflag, mode_t mode, unsigned int value);

// Variant 2: Open an ALREADY existing semaphore (2 arguments)
sem_t *sem_open(const char *name, int oflag);

int sem_wait(sem_t *sem);
int sem_post(sem_t *sem);
int sem_getvalue(sem_t *sem, int *sval);
int sem_close(sem_t *sem);
int sem_unlink(const char *name);
```

### Critical Rules for `sem_open()`
1. **Name MUST start with a single `/`:** e.g., `"/my_sem"` (no extra slashes inside like `"/tmp/sem"` on Linux!).
2. **Error return is `SEM_FAILED`, NOT `NULL`!** Always check `if (sem == SEM_FAILED)`.
3. **`value` only applies when CREATING:** If the semaphore already exists and you call `sem_open("/my_sem", O_CREAT, 0666, 1)`, the existing semaphore is opened and `value` is **ignored**! Use `O_CREAT | O_EXCL` if you want to fail when it already exists.

---

## 3. `sem_close()` vs `sem_unlink()` (Common Exam Confusion!)

| Function | What It Does | Destroys Kernel Semaphore Value? |
|---|---|---|
| `sem_close(sem)` | Detaches/closes the semaphore handle in **this process only** (kernel calls it implicitly on `exit`, too) | **No** — stays alive in kernel with its current count! |
| `sem_unlink("/name")` | **Removes the name** from the system immediately; actual kernel object is destroyed once **all** open processes call `sem_close()` | **Yes** (once last process closes) |

> **Important Linux Correction (`ipcs -s` vs `/dev/shm`):**  
> POSIX named semaphores (`sem_open`) are **NOT** listed by `ipcs -s` and cannot be removed with `ipcrm -s`! (`ipcs -s` is strictly for **System V** semaphores created with `semget()`.) On Linux, POSIX named semaphores live as files under **`/dev/shm/sem.<name>`** and can be inspected with `ls /dev/shm` or removed with `rm /dev/shm/sem.my_sem` if a program crashed before calling `sem_unlink()`.

---

## 4. Complete Two-Process Example (Run in Separate Terminals)

### Program 1: `worker_a.c` (Creates & Holds Lock)
```c
#include <stdio.h>
#include <fcntl.h>
#include <semaphore.h>
#include <unistd.h>

#define SEM_NAME "/demo_named_sem"

int main(void) {
    sem_t *sem = sem_open(SEM_NAME, O_CREAT, 0666, 1);
    if (sem == SEM_FAILED) {
        perror("sem_open");
        return 1;
    }

    printf("[Worker A] Waiting for lock...\n");
    sem_wait(sem);
    printf("[Worker A] Acquired lock! Working for 4 seconds...\n");
    sleep(4);
    printf("[Worker A] Releasing lock.\n");
    sem_post(sem);

    sem_close(sem);
    // Note: Keep name alive if Worker B hasn't opened it yet, or unlink once both finish!
    return 0;
}
```

### Program 2: `worker_b.c` (Opens Existing & Waits for A)
```c
#include <stdio.h>
#include <fcntl.h>
#include <semaphore.h>
#include <unistd.h>

#define SEM_NAME "/demo_named_sem"

int main(void) {
    // O_CREAT here too so whichever starts first succeeds safely!
    sem_t *sem = sem_open(SEM_NAME, O_CREAT, 0666, 1);
    if (sem == SEM_FAILED) {
        perror("sem_open");
        return 1;
    }

    printf("[Worker B] Waiting for lock...\n");
    sem_wait(sem);   // Blocks if Worker A currently holds it!
    printf("[Worker B] Acquired lock! Working for 2 seconds...\n");
    sleep(2);
    printf("[Worker B] Releasing lock & cleaning up.\n");
    sem_post(sem);

    sem_close(sem);
    sem_unlink(SEM_NAME);   // Remove named semaphore from /dev/shm
    return 0;
}
```

### Compile & Test in Two Terminals
```bash
gcc -Wall -Wextra worker_a.c -o worker_a -pthread
gcc -Wall -Wextra worker_b.c -o worker_b -pthread

# Terminal 1: ./worker_a
# Terminal 2 (within 4s): ./worker_b
```

---

## 5. Unnamed vs Named Semaphores (Exam Comparison Table)

| Feature | Unnamed Semaphore | Named Semaphore |
|---|---|---|
| **Creation / Cleanup** | `sem_init()` / `sem_destroy()` | `sem_open()` / `sem_close()` + `sem_unlink()` |
| **Identifier** | Memory address (`sem_t *`) | Kernel name string starting with `/` (`"/lock"`) |
| **Error Sentinel** | Returns `-1` | Returns **`SEM_FAILED`** |
| **Who can share it?** | Threads (`pshared=0`), or related/shared-mem processes (`pshared=1`) | **Any process** (related or completely unrelated) |
| **Persistence** | Dies when process/shared memory ends | **Kernel-persistent** until `sem_unlink()` or reboot |

---

## 6. Viva Questions & Answers

1. **What must the name of a POSIX named semaphore start with, and why?**  
   It must start with a forward slash `/` (e.g., `"/mysem"`), because POSIX specifies portable semaphore names as `/name` without embedded slashes.

2. **What happens if a process calls `sem_open()` and forgets `sem_unlink()` on exit?**  
   The semaphore persists in the kernel (`/dev/shm/sem.*`) with whatever count it last had until explicitly removed via `sem_unlink()` (or system reboot).

3. **What is the difference between `sem_close()` and `sem_unlink()`?**  
   `sem_close()` only closes the calling process's reference to the semaphore. `sem_unlink()` deletes the global name so future `sem_open()` calls won't find it, and frees the underlying semaphore once all open processes close it.

4. **Why should you NOT call `sem_destroy()` on a semaphore created with `sem_open()`?**  
   `sem_destroy()` is strictly for unnamed semaphores created via `sem_init()`. Calling it on a named semaphore results in Undefined Behavior; always use `sem_close()` + `sem_unlink()`.

5. **Can `ipcs -s` inspect POSIX named semaphores?**  
   No. `ipcs -s` displays System V semaphores (`semget`). POSIX named semaphores appear in `/dev/shm/` on Linux.

---

## 7. Quick Revision Cheat Sheet

- **Headers:** `<semaphore.h>` + `<fcntl.h>`.
- **Create/Open:** `sem_open("/name", O_CREAT, 0666, 1)` → check `== SEM_FAILED`.
- **Use:** `sem_wait(sem)` → CS → `sem_post(sem)`.
- **Cleanup:** `sem_close(sem);` (per process) + `sem_unlink("/name");` (system-wide).
- **Compile:** `-pthread`.
