# 3. Race Conditions & Critical Section Synchronization in Shared Memory

## 1. Why Shared Memory Alone Fails Under Concurrency

Because Shared Memory exposes raw RAM directly to multiple processes, concurrent updates cause **Lost Updates (Race Conditions)**:

Suppose `*counter = 0`, and two processes run `*counter = *counter + 1`:
```
Time   Process 1                         Process 2                     Shared RAM (*counter)
────   ───────────────────────────────   ───────────────────────────   ─────────────────────
t1     temp1 = *counter  (reads 0)                                     0
t2                                       temp2 = *counter (reads 0)    0
t3     temp1++           (1)                                           0
t4     *counter = temp1  (writes 1)                                    1
t5                                       temp2++          (1)          1
t6                                       *counter = temp2 (writes 1!)  1   <-- LOST UPDATE!
```
Both processes incremented once, yet `*counter` ends up `1` instead of `2`!

---

## 2. Two Ways to Protect Shared Memory with POSIX Semaphores

| Approach | When to Use | Key Detail |
|---|---|---|
| **Method A: Unnamed Semaphore *Inside* Shared Memory** | Parent & Child (via `fork()`) or shared-memory structs | Put `sem_t` inside the shared `struct`, call **`sem_init(&shm->sem, 1, 1)`** (`pshared = 1`!) |
| **Method B: Named Semaphore + Shared Memory** | Two **completely separate** programs (`writer.c` & `reader.c`) | Open **`sem_open("/shm_sem", O_CREAT, 0666, 1)`** (`<fcntl.h>` required!) |

---

## 3. Method A: Unnamed Semaphore Placed Inside Shared Memory (`fork()` Demo)

Notice how placing `sem_t lock;` **inside** the shared memory struct (`shmget(IPC_PRIVATE, ...)`) and passing `pshared = 1` lets both forked children share the *exact same* semaphore in physical RAM!

```c
#include <stdio.h>
#include <time.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>
#include <semaphore.h>

typedef struct {
    sem_t lock;       // Lives IN shared memory so both processes see the SAME sem_t!
    int counter;
} SharedState;

void increment_worker(SharedState *shm, const char *name, int times) {
    for (int i = 0; i < times; i++) {
        sem_wait(&shm->lock);     // ---- ENTER CRITICAL SECTION ----

        int temp = shm->counter;
        struct timespec ts = {0, 1000000L};
        nanosleep(&ts, NULL);     // 1 ms delay: exposes race if lock is removed!
        shm->counter = temp + 1;
        printf("%s -> counter = %d\n", name, shm->counter);

        sem_post(&shm->lock);     // ---- LEAVE CRITICAL SECTION ----
    }
}

int main(void) {
    // IPC_PRIVATE creates an anonymous shared segment for parent & forked children
    int shmid = shmget(IPC_PRIVATE, sizeof(SharedState), 0600 | IPC_CREAT);
    if (shmid == -1) { perror("shmget"); return 1; }

    SharedState *shm = shmat(shmid, NULL, 0);
    if (shm == (void *)-1) { perror("shmat"); return 1; }

    shm->counter = 0;
    // pshared = 1 (inter-process!), initial value = 1 (binary lock)
    if (sem_init(&shm->lock, 1, 1) == -1) {
        perror("sem_init");
        return 1;
    }

    if (fork() == 0) {
        increment_worker(shm, "Child-1", 5);
        shmdt(shm);
        _exit(0);
    }
    if (fork() == 0) {
        increment_worker(shm, "Child-2", 5);
        shmdt(shm);
        _exit(0);
    }

    while (wait(NULL) > 0);   // Wait for BOTH children to finish

    printf("Final counter = %d (guaranteed 10!)\n", shm->counter);

    sem_destroy(&shm->lock);
    shmdt(shm);
    shmctl(shmid, IPC_RMID, NULL);
    return 0;
}
```
Compile & run:
```bash
gcc -Wall -Wextra shm_unnamed_sem.c -o shm_unnamed_sem -pthread
./shm_unnamed_sem
```

---

## 4. Method B: Named Semaphore (`sem_open`) with Separate Processes

When two **unrelated** processes (`writer.c` and `reader.c`) share memory via `ftok("/tmp", 65)`, use a **Named Semaphore** (`<fcntl.h>` + `<semaphore.h>`):

```c
// Include <fcntl.h> for O_CREAT!
sem_t *sem = sem_open("/shm_counter_lock", O_CREAT, 0666, 1);
if (sem == SEM_FAILED) { perror("sem_open"); return 1; }

sem_wait(sem);
/* --- Safely read/update shared memory struct here --- */
sem_post(sem);

sem_close(sem);
sem_unlink("/shm_counter_lock");   // Only final cleanup process calls sem_unlink!
```
*(Remember: `sem_open` creates a **named** semaphore in `/dev/shm/`, while `sem_init` creates an **unnamed** semaphore in memory. Never mix `sem_open` with `sem_destroy`, or `sem_init` with `sem_close`!)*

---

## 5. What Happens If You Forget `sem_wait()` / `sem_post()`?

| Mistake | Result |
|---|---|
| Omit `sem_wait()` / `sem_post()` | **Race condition:** Final counter drops unpredictably below `10` (`6`, `7`, `8`...) |
| Call `sem_wait()` twice before `sem_post()` (or forget `sem_post()` on an early `return`) | **Deadlock:** All processes hang forever waiting for a token that never returns |
| Use `sem_init(&global_sem, 1, 1)` on a regular global (NOT in `shm`) | **Broken sync:** `fork()` separates global memory via Copy-on-Write, so each child locks its own private semaphore! |

---

## 6. Viva Questions & Answers

1. **Why did placing `sem_t` inside `SharedState` work across `fork()`, whereas a normal global `sem_t` fails?**  
   `fork()` gives each process private pages via Copy-on-Write; a normal global `sem_t` splits into separate copies on first `sem_wait()`. Placing `sem_t` inside `shmget()` shared memory ensures all processes operate on the exact same physical semaphore bytes.

2. **What must `pshared` be set to in `sem_init()` when synchronizing multiple processes via shared memory?**  
   Non-zero (e.g., `1`). Passing `0` tells POSIX the semaphore is thread-only within a single process.

3. **Why is `IPC_PRIVATE` useful with `shmget()` in `fork()` programs?**  
   `IPC_PRIVATE` creates a fresh anonymous shared-memory segment guaranteed not to collide with any existing `ftok()` key, ideal when parent and forked children share the returned `shmid`.

4. **Which header is mandatory for `O_CREAT` in `sem_open()`?**  
   `<fcntl.h>` (alongside `<semaphore.h>`).

5. **What happens if a process crashes (e.g., `SIGKILL`) while holding a POSIX semaphore lock inside its Critical Section?**  
   Unlike System V semaphores with `SEM_UNDO`, POSIX semaphores do **not** automatically release on crash — remaining processes will deadlock unless recovery/timeouts (`sem_timedwait`) are implemented.

---

## 7. Quick Revision Cheat Sheet

- **Race condition:** Concurrent R/W without lock → lost updates.
- **Unnamed sem + SHM:** Put `sem_t` inside shared struct + `sem_init(&shm->lock, 1, 1)`.
- **Named sem + SHM:** `sem_open("/name", O_CREAT, 0666, 1)` (`<fcntl.h>`) + `sem_close` + `sem_unlink`.
- **Compile:** `gcc file.c -o file -pthread`.
