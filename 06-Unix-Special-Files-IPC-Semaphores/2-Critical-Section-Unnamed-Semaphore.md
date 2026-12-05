# 2. Critical Section and Unnamed Semaphore

## What is a Critical Section?

A **critical section** is a part of a program where shared resources (like variables, files, memory) are accessed.  
If multiple processes or threads enter the critical section at the same time, data can get corrupted.

### Example Problem:
Two processes want to increment a shared counter:
```c
counter = counter + 1;
```
If both read `counter = 5` at the same time, both write `6`, but the correct answer should be `7`.

---

## Race Condition

When the output of a program depends on the unpredictable order in which processes execute, it is called a **race condition**.  
This happens when there is no proper synchronization in the critical section.

---

## What is a Semaphore?

A **semaphore** is a synchronization tool used to control access to a shared resource.  
It is like a token or a key. A process must acquire the token before entering the critical section, and release it after leaving.

If the token is not available, the process waits.

---

## Semaphore Operations

There are two main operations:

| Operation | Other Name | What it does |
|-----------|------------|--------------|
| `wait()` | `P()`, `down()` | Decrements semaphore. If value < 0, process blocks (waits). |
| `post()` | `V()`, `up()` | Increments semaphore. Wakes up a waiting process if any. |

---

## Unnamed Semaphore

An **unnamed semaphore** (also called memory-based semaphore) exists in memory and is shared between threads or related processes (like parent-child after fork).

It is not stored as a file on disk.

### Header:
```c
#include <semaphore.h>
```

### Functions:

| Function | Purpose |
|----------|---------|
| `sem_init()` | Initialize the semaphore |
| `sem_wait()` | Wait (decrement) |
| `sem_post()` | Post (increment) |
| `sem_destroy()` | Destroy the semaphore |

---

## Example Code: Unnamed Semaphore (Protected Counter)

This program uses two threads (using `pthread`) to increment a shared counter safely using an unnamed semaphore.

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>
#include <unistd.h>

sem_t mutex;       // unnamed semaphore
int shared_counter = 0;

void *thread_function(void *arg) {
    int i;
    for (i = 0; i < 5; i++) {
        sem_wait(&mutex);    // enter critical section

        shared_counter++;
        printf("Thread %s: counter = %d\n", (char *)arg, shared_counter);

        sem_post(&mutex);    // leave critical section
        sleep(1);
    }
    return NULL;
}

int main() {
    pthread_t t1, t2;

    sem_init(&mutex, 0, 1);   // initialize semaphore with value 1

    pthread_create(&t1, NULL, thread_function, "A");
    pthread_create(&t2, NULL, thread_function, "B");

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    sem_destroy(&mutex);

    printf("Final counter = %d\n", shared_counter);
    return 0;
}
```

### Output:
```
Thread A: counter = 1
Thread B: counter = 2
Thread A: counter = 3
Thread B: counter = 4
Thread A: counter = 5
Thread B: counter = 6
Thread A: counter = 7
Thread B: counter = 8
Thread A: counter = 9
Thread B: counter = 10
Final counter = 10
```
*(Without semaphore, counter might be less than 10 due to race condition)*

---

## Compiling with Semaphore and Pthread

```bash
gcc program.c -o program -lpthread
```

---

## Key Points for Exam

- Critical section = part accessing shared resources.
- Race condition = output depends on execution order.
- Semaphore = synchronization tool (token/key system).
- `sem_wait()` = decrement, may block.
- `sem_post()` = increment, may wake waiting process.
- Unnamed semaphore lives in memory, shared between threads/related processes.
- `sem_init()` initializes, `sem_destroy()` cleans up.
- Binary semaphore has value 0 or 1 (acts like a lock).

---

## Common Mistakes by Beginners

1. Forgetting to call `sem_post()` after `sem_wait()` — causes deadlock.
2. Not initializing semaphore with `sem_init()` before use.
3. Using `sem_wait()` without protecting shared variable — race condition remains.
4. Forgetting to link `-lpthread` when compiling.
5. Destroying semaphore while threads are still using it.

---

## Real World Use in Software Engineering

- **Database systems:** Multiple users cannot write to same record at once.
- **Operating systems:** Printer spooler allows only one process to print at a time.
- **Banking systems:** Two people cannot withdraw from same account simultaneously.
- **Web servers:** Limit number of concurrent database connections using semaphore.

---

## Viva Questions

1. What is a critical section?
2. What is a race condition?
3. What is the difference between `sem_wait()` and `sem_post()`?
4. What is an unnamed semaphore?
5. What value should a binary semaphore be initialized with? (1)

---

## Quick Revision

- Critical section = shared resource access area.
- Semaphore = synchronization token.
- `sem_wait()` = P() = wait/decrement.
- `sem_post()` = V() = post/increment.
- Unnamed semaphore = in memory, for threads/related processes.
- `sem_init(&sem, 0, 1)` = binary semaphore (lock).
