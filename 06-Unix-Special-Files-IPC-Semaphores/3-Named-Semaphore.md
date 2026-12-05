# 3. Named Semaphore

## What is a Named Semaphore?

A **named semaphore** is a semaphore that is identified by a name (like a file path).  
It is stored by the operating system and can be accessed by **any process**, even unrelated ones (not parent-child).

Unlike unnamed semaphores (which live only in memory), named semaphores persist until explicitly unlinked.

---

## Header:
```c
#include <semaphore.h>
#include <fcntl.h>
```

---

## Named Semaphore Functions

| Function | Purpose |
|----------|---------|
| `sem_open()` | Create or open a named semaphore |
| `sem_wait()` | Wait (decrement) |
| `sem_post()` | Post (increment) |
| `sem_close()` | Close the semaphore in this process |
| `sem_unlink()` | Remove the named semaphore from system |

---

## sem_open() — Create or Open

### Syntax:
```c
sem_t *sem_open(const char *name, int flags, mode_t mode, unsigned int value);
```

- `name`: Semaphore name, must start with `/` (e.g., `/my_sem`).
- `flags`: `O_CREAT` to create if not exists.
- `mode`: File permissions (e.g., `0666`).
- `value`: Initial value of semaphore (e.g., `1` for binary semaphore).

Returns pointer to semaphore on success, `SEM_FAILED` on failure.

---

## Example Code: Named Semaphore (Two Separate Processes)

This example shows how two **unrelated** processes can synchronize using a named semaphore.

### Process 1: `writer.c`
```c
#include <stdio.h>
#include <semaphore.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    sem_t *sem = sem_open("/example_sem", O_CREAT, 0666, 1);

    if (sem == SEM_FAILED) {
        perror("sem_open");
        return 1;
    }

    printf("Process 1: Waiting to enter critical section...\n");
    sem_wait(sem);   // lock

    printf("Process 1: Inside critical section!\n");
    sleep(2);        // hold lock for 2 seconds

    printf("Process 1: Leaving critical section.\n");
    sem_post(sem);   // unlock

    sem_close(sem);
    return 0;
}
```

### Process 2: `reader.c`
```c
#include <stdio.h>
#include <semaphore.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    sem_t *sem = sem_open("/example_sem", 0);  // open existing semaphore

    if (sem == SEM_FAILED) {
        perror("sem_open");
        return 1;
    }

    printf("Process 2: Waiting to enter critical section...\n");
    sem_wait(sem);   // lock (will wait if Process 1 holds it)

    printf("Process 2: Inside critical section!\n");
    sleep(2);

    printf("Process 2: Leaving critical section.\n");
    sem_post(sem);   // unlock

    sem_close(sem);
    return 0;
}
```

**Compile each separately:**
```bash
gcc writer.c -o writer -lpthread
gcc reader.c -o reader -lpthread
```

Run them in different terminals. Process 2 will wait until Process 1 releases the semaphore.

---

## Cleaning Up Named Semaphore

After all processes are done, remove the named semaphore from the system:

```c
sem_unlink("/example_sem");
```

Or from command line:
```bash
ipcs -s       # list semaphores
ipcrm -s <id> # remove semaphore
```

---

## Difference between Named and Unnamed Semaphore

| Feature | Unnamed Semaphore | Named Semaphore |
|---------|------------------|-----------------|
| Storage | In memory (RAM) | In kernel (persisted by name) |
| Name | No name | Has name (starts with `/`) |
| Sharing | Threads or related processes (fork) | Any process (related or unrelated) |
| Created with | `sem_init()` | `sem_open()` |
| Removed with | `sem_destroy()` | `sem_unlink()` |
| Lifetime | Until program ends | Until `sem_unlink()` or system reboot |

---

## Key Points for Exam

- Named semaphore can be used by unrelated processes.
- Name must start with `/` (e.g., `/my_sem`).
- `sem_open()` creates or opens a named semaphore.
- `sem_close()` closes it in current process.
- `sem_unlink()` removes it from the system.
- Named semaphore persists until `sem_unlink()` is called.
- Use `-lpthread` when compiling semaphore programs.

---

## Common Mistakes by Beginners

1. Forgetting `/` at start of semaphore name.
2. Calling `sem_open()` without `O_CREAT` on first run — semaphore may not exist.
3. Forgetting `sem_unlink()` — semaphore stays in system after program ends.
4. Calling `sem_destroy()` on a named semaphore — wrong function (use `sem_close` + `sem_unlink`).
5. Not checking if `sem_open()` returned `SEM_FAILED`.

---

## Real World Use in Software Engineering

- **Print spooler:** Multiple unrelated programs send print jobs; named semaphore ensures only one prints at a time.
- **License server:** Controls how many users can use a licensed software simultaneously.
- **Resource manager:** Controls access to shared hardware (scanner, modem) across different programs.
- **Inter-app communication:** Two different applications coordinate using a named semaphore.

---

## Viva Questions

1. What is the difference between named and unnamed semaphore?
2. Which function creates a named semaphore?
3. What is `sem_unlink()` used for?
4. Can named semaphore be used between unrelated processes?
5. What should a semaphore name start with? (`/`)

---

## Quick Revision

- Named semaphore = accessible by any process via name.
- `sem_open("/name", O_CREAT, 0666, value)` creates/opens.
- `sem_close()` closes in current process.
- `sem_unlink("/name")` removes from system.
- Named persists; unnamed dies with program.
- Use `-lpthread` flag during compilation.
