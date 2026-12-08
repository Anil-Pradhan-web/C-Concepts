# 2. Critical Section, Race Conditions & Unnamed Semaphores

## 1. Race Condition & Critical Section Problem

When two threads or processes access **shared mutable data** concurrently and at least one is writing, the final outcome depends on arbitrary CPU scheduling — this bug is a **Race Condition**.

```
Why `counter++` is NOT atomic (3 separate CPU instructions):
  Thread A: LOAD counter (5)  ──▶  [context switch!]
                                     Thread B: LOAD counter (5) -> ADD 1 -> STORE (6)
  Thread A: ADD 1 -> STORE (6)  <-- OVERWRITES B's update! Expected 7, got 6!
```

The segment of code accessing the shared resource is called the **Critical Section (CS)**.

### The 3 Mandatory Criteria for Any Valid Critical Section Solution (OS Exam Must-Know!)
1. **Mutual Exclusion:** At most **one** thread/process may execute inside the Critical Section at any instant.
2. **Progress:** If no thread is in the CS and some threads want to enter, only threads outside the CS may decide who enters next, and this selection cannot be postponed indefinitely.
3. **Bounded Waiting:** There must be an upper bound on how many times other threads can enter the CS after a thread has requested entry (prevents **starvation**).

---

## 2. Semaphores: Theory & Operations

Invented by **Edsger Dijkstra**, a **semaphore** is an integer synchronization variable accessed strictly through two **atomic** operations:

| Operation | Classic Names | POSIX Function | Atomic Effect |
|---|---|---|---|
| **Wait / Lock** | `P()`, `down()` | `sem_wait(&sem)` | If `value > 0`, decrements `value` and proceeds. If `value == 0`, **blocks** until `value > 0`. |
| **Signal / Unlock** | `V()`, `up()` | `sem_post(&sem)` | Increments `value` and **wakes up** a waiting thread/process (if any). |

### Binary Semaphore vs Counting Semaphore vs Mutex
- **Binary Semaphore:** Initialized to `1` (`0` or `1` states) — enforces **Mutual Exclusion** (acts like a lock).
- **Counting Semaphore:** Initialized to `N > 1` — tracks **`N` identical resources** (e.g., 5 empty buffer slots, 10 DB connections).
- **Semaphore vs Mutex (Important Viva Trap!):**
  - A **Mutex** has **strict ownership**: only the thread that locked it may unlock it.
  - A **Semaphore** has **no ownership**: Thread/Process A can call `sem_wait()` and Thread/Process B can call `sem_post()` (crucial for signaling/Producer-Consumer!).

---

## 3. POSIX Unnamed Semaphores (`<semaphore.h>`)

```c
#include <semaphore.h>

int sem_init(sem_t *sem, int pshared, unsigned int value);
int sem_wait(sem_t *sem);
int sem_trywait(sem_t *sem);   // Non-blocking: returns -1 (errno = EAGAIN) if 0
int sem_post(sem_t *sem);
int sem_destroy(sem_t *sem);
```

### CRITICAL Exam Trap: The `pshared` Argument in `sem_init()`!
| `pshared` Value | Where Used | Where `sem_t` Must Live in Memory |
|---|---|---|
| **`0`** | Between **threads** of the SAME process | Global variable or `malloc` heap |
| **`!= 0` (e.g., `1`)** | Between **different processes** (parent & child after `fork()`) | **MUST live in Shared Memory (`shmget`/`mmap`)!** Putting `sem_t` in a normal global fails after `fork()` because Copy-on-Write separates parent and child memory! |

---

## 4. Example 1: Protecting Shared Counter Between Threads (`pshared = 0`)

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

sem_t lock;
int shared_counter = 0;

void *worker(void *arg) {
    (void)arg;
    for (int i = 0; i < 100000; i++) {
        sem_wait(&lock);       // Enter Critical Section
        shared_counter++;
        sem_post(&lock);       // Leave Critical Section
    }
    return NULL;
}

int main(void) {
    pthread_t t1, t2;
    sem_init(&lock, 0, 1);     // pshared = 0 (threads), initial value = 1 (binary)

    pthread_create(&t1, NULL, worker, NULL);
    pthread_create(&t2, NULL, worker, NULL);

    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    sem_destroy(&lock);
    printf("Final counter = %d (guaranteed 200000!)\n", shared_counter);
    return 0;
}
```
Compile with:
```bash
gcc -Wall -Wextra counter.c -o counter -pthread
```

---

## 5. Example 2: Producer–Consumer Bounded Buffer (Classic Exam Problem!)

Shows **both** types of semaphores working together:
- `empty` (**Counting**, init = `BUF_SIZE`): counts free slots; blocks Producer when buffer is full.
- `full` (**Counting**, init = `0`): counts filled slots; blocks Consumer when buffer is empty.
- `mutex` (**Binary**, init = `1`): protects the buffer array itself.

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

#define BUF_SIZE 5
#define ITEMS    8

int buffer[BUF_SIZE];
int in = 0, out = 0;

sem_t empty_slots, full_slots, buf_mutex;

void *producer(void *arg) {
    (void)arg;
    for (int item = 1; item <= ITEMS; item++) {
        sem_wait(&empty_slots);   // Wait for an empty slot (ORDER MATTERS!)
        sem_wait(&buf_mutex);     // Lock buffer

        buffer[in] = item;
        printf("Produced %d at index %d\n", item, in);
        in = (in + 1) % BUF_SIZE;

        sem_post(&buf_mutex);     // Unlock buffer
        sem_post(&full_slots);    // Signal 1 more full item
    }
    return NULL;
}

void *consumer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS; i++) {
        sem_wait(&full_slots);    // Wait for an item
        sem_wait(&buf_mutex);     // Lock buffer

        int item = buffer[out];
        printf("  Consumed %d from index %d\n", item, out);
        out = (out + 1) % BUF_SIZE;

        sem_post(&buf_mutex);     // Unlock buffer
        sem_post(&empty_slots);   // Signal 1 more empty slot
    }
    return NULL;
}

int main(void) {
    pthread_t p, c;
    sem_init(&empty_slots, 0, BUF_SIZE);
    sem_init(&full_slots, 0, 0);
    sem_init(&buf_mutex, 0, 1);

    pthread_create(&p, NULL, producer, NULL);
    pthread_create(&c, NULL, consumer, NULL);
    pthread_join(p, NULL);
    pthread_join(c, NULL);

    sem_destroy(&empty_slots);
    sem_destroy(&full_slots);
    sem_destroy(&buf_mutex);
    return 0;
}
```
> **Deadlock Trap in Producer–Consumer:** Never put `sem_wait(&buf_mutex)` *before* `sem_wait(&empty_slots)`! If the buffer is full and Producer grabs `buf_mutex` first then blocks on `empty_slots`, Consumer can never grab `buf_mutex` to empty a slot — instant **deadlock**!

---

## 6. Viva Questions & Answers

1. **What are the three requirements a valid Critical Section solution must satisfy?**  
   **Mutual Exclusion** (one at a time), **Progress** (no indefinite delay when CS is free), and **Bounded Waiting** (no starvation).

2. **What happens if you pass `pshared = 1` to `sem_init(&s, 1, 1)` on a regular global variable `sem_t s` across `fork()`?**  
   It will **fail to synchronize**! Because `fork()` gives parent and child separate virtual pages (Copy-on-Write), each modifies its own copy of `s`. For inter-process sharing, `sem_t` *must* be allocated in shared memory (`shmget`/`mmap`).

3. **What is the difference between a binary semaphore and a mutex?**  
   A mutex enforces **ownership** (the same thread that locks it must unlock it, and supports priority inheritance), whereas a semaphore is a signaling counter without ownership (one thread/process can wait and another can post).

4. **In Producer–Consumer, why does swapping `sem_wait(&empty)` and `sem_wait(&mutex)` cause a deadlock?**  
   If the producer locks `mutex` while the buffer is full and then blocks waiting on `empty`, the consumer cannot acquire `mutex` to remove an item and signal `empty`, freezing both threads permanently.

5. **What does `sem_trywait()` do compared to `sem_wait()`?**  
   `sem_wait()` puts the caller to sleep if the semaphore value is `0`, whereas `sem_trywait()` returns `-1` immediately with `errno = EAGAIN`.

---

## 7. Quick Revision Cheat Sheet

- **3 CS Rules:** Mutual Exclusion, Progress, Bounded Waiting.
- **Ops:** `sem_wait()` = `P()`/`down()` (decrement/block); `sem_post()` = `V()`/`up()` (increment/wake).
- **Unnamed Semaphore API:** `sem_init(&s, pshared, val)` → `sem_wait` / `sem_post` → `sem_destroy`.
- **`pshared = 0`:** threads; **`pshared = 1`:** processes (must live in shared memory!).
- **Compile:** `gcc file.c -o file -pthread`.
