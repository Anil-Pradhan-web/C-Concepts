# 3. Race Condition and Critical Section in Shared Memory

When multiple processes read and write the same shared memory at the same time, problems can occur. This chapter explains **race condition** and **critical section** in the context of shared memory, and how to protect shared memory using **semaphores**.

---

## What is a Race Condition in Shared Memory?

A **race condition** happens when two or more processes access shared memory at the same time, and at least one of them is writing. The final result depends on which process runs first — which is unpredictable.

### Example Problem:
Two processes increment a shared counter in shared memory:
```c
(*counter)++;
```

If both read `counter = 10` at the same time, both write `11`. But the correct result should be `12`.

---

## What is a Critical Section?

The **critical section** is the part of code where a process accesses shared memory (shared resource).  
Only **one process** should be in the critical section at a time.

---

## Protecting Shared Memory with Semaphores

We use a **semaphore** as a lock. A process must:
1. Call `sem_wait()` before entering the critical section.
2. Do its work in shared memory.
3. Call `sem_post()` after leaving the critical section.

---

## Example Code: Shared Memory with Semaphore Protection

This program has two parts in one file (you can split into two processes):
- Creates shared memory for a counter.
- Uses an **unnamed semaphore** to protect the critical section.
- Two child processes increment the counter safely.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>
#include <semaphore.h>
#include <sys/types.h>

sem_t *sem;       // semaphore pointer
int *counter;     // shared memory counter

void increment_counter(const char *name, int times) {
    int i;
    for (i = 0; i < times; i++) {
        sem_wait(sem);          // enter critical section

        int temp = *counter;    // read
        temp++;                 // increment locally
        usleep(100);            // simulate delay to make race visible if unprotected
        *counter = temp;        // write back

        printf("%s: counter = %d\n", name, *counter);

        sem_post(sem);          // leave critical section
    }
}

int main() {
    key_t key = ftok("shmfile", 65);
    int shmid = shmget(key, 1024, 0666 | IPC_CREAT);
    counter = (int *) shmat(shmid, NULL, 0);
    *counter = 0;

    // Initialize unnamed semaphore in shared memory (value = 1)
    sem = sem_open("/shm_sem", O_CREAT, 0666, 1);
    if (sem == SEM_FAILED) {
        perror("sem_open");
        return 1;
    }

    pid_t pid1 = fork();
    if (pid1 == 0) {
        increment_counter("Child-1", 5);
        exit(0);
    }

    pid_t pid2 = fork();
    if (pid2 == 0) {
        increment_counter("Child-2", 5);
        exit(0);
    }

    waitpid(pid1, NULL, 0);
    waitpid(pid2, NULL, 0);

    printf("Final counter value = %d (should be 10)\n", *counter);

    // Cleanup
    shmdt(counter);
    shmctl(shmid, IPC_RMID, NULL);
    sem_close(sem);
    sem_unlink("/shm_sem");

    return 0;
}
```

### Compile:
```bash
gcc shm_semaphore.c -o shm_semaphore -lpthread
```

### Output:
```
Child-1: counter = 1
Child-2: counter = 2
Child-1: counter = 3
Child-2: counter = 4
...
Final counter value = 10 (should be 10)
```

**Without semaphore protection**, the final value would often be less than 10 due to race condition.

---

## Without Semaphore (Race Condition Example)

If you remove `sem_wait()` and `sem_post()`, the output becomes unpredictable:
```
Child-1: counter = 1
Child-1: counter = 2
Child-2: counter = 2   <-- lost update!
Child-1: counter = 3
...
Final counter value = 7 (wrong! should be 10)
```

---

## Key Points for Exam

- Race condition = result depends on unpredictable execution order.
- Critical section = code accessing shared memory.
- Only one process should be in critical section at a time.
- Semaphore acts as a lock: `sem_wait()` before, `sem_post()` after.
- Shared memory + semaphore = safe IPC between processes.
- Unnamed semaphore or named semaphore can protect shared memory.

---

## Common Mistakes by Beginners

1. Forgetting `sem_post()` after `sem_wait()` — causes deadlock.
2. Accessing shared memory without semaphore — race condition.
3. Using same semaphore name but different processes without coordination.
4. Not initializing shared memory counter to 0 before use.
5. Forgetting to unlink named semaphore (`sem_unlink`) — it stays in system.

---

## Real World Use in Software Engineering

- **Banking:** Account balance in shared memory; semaphore ensures only one transaction updates at a time.
- **Operating System:** Kernel data structures protected by semaphores/spinlocks.
- **Multiplayer games:** Shared game state protected so multiple clients don't corrupt it.
- **Embedded systems:** Sensor data shared between tasks; semaphore prevents inconsistent reads.

---

## Viva Questions

1. What is race condition in shared memory?
2. What is a critical section?
3. How does a semaphore protect shared memory?
4. What is the correct order: sem_wait, work, sem_post — or sem_post, work, sem_wait?
5. What happens if two processes write to shared memory simultaneously without semaphore?

---

## Quick Revision

- Race condition = unpredictable result due to simultaneous access.
- Critical section = shared memory access code.
- `sem_wait()` = lock before entering.
- `sem_post()` = unlock after leaving.
- Protected shared memory = consistent, correct results.
- Compile with `-lpthread` for semaphore support.
