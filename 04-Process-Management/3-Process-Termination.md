# 3. Process Termination

## Process Termination

A process ends when it finishes execution or is terminated. This is called **process termination**.

Ways a process can terminate:
1. Returns from `main()`.
2. Calls `exit()` function.
3. Calls `_Exit()` or `_exit()` function.
4. Receives a signal (like `SIGKILL`, `SIGTERM`).
5. Is killed by the operating system.

---

## Prototype of exit(), _Exit() and _exit()

All three are declared in `<stdlib.h>` (for `exit`) or `<unistd.h>` (for `_exit`, `_Exit`).

| Function | Header | Description |
|----------|--------|-------------|
| `exit(status)` | `<stdlib.h>` | Normal termination, runs cleanup functions registered with `atexit()` |
| `_Exit(status)` | `<stdlib.h>` | Quick termination, does NOT run `atexit` functions |
| `_exit(status)` | `<unistd.h>` | Quick termination (POSIX), does NOT run `atexit` functions |

### Syntax:
```c
exit(0);          // successful termination
exit(1);          // error termination
_Exit(0);         // immediate termination
_exit(0);         // immediate termination
```

---

## Difference between exit(), _Exit() and _exit()

| Feature | `exit()` | `_Exit()` / `_exit()` |
|---------|----------|----------------------|
| Runs `atexit` functions | Yes | No |
| Flushes stdio buffers | Yes | No |
| Speed | Slower (cleanup first) | Faster (immediate) |
| Use case | Normal program end | After `fork()` in child, or emergency exit |

---

## Example Code: exit() vs _exit()

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

void cleanup() {
    printf("Cleanup function ran!\n");
}

int main() {
    atexit(cleanup);   // register cleanup function

    printf("Before exit\n");
    exit(0);           // cleanup will run

    // This part won't run because of exit above
    // _exit(0);        // If used instead, cleanup would NOT run
    return 0;
}
```

### Output (with exit()):
```
Before exit
Cleanup function ran!
```

---

## atexit() Function

`atexit()` registers a function that will be called automatically when the program terminates normally via `exit()`.

### Syntax:
```c
int atexit(void (*func)(void));
```

It returns `0` on success, non-zero on failure.

You can register multiple functions — they run in **reverse order** of registration (LIFO).

### Example Code: atexit()

```c
#include <stdio.h>
#include <stdlib.h>

void bye1() {
    printf("Goodbye 1\n");
}

void bye2() {
    printf("Goodbye 2\n");
}

int main() {
    atexit(bye1);
    atexit(bye2);

    printf("Main function ending...\n");
    exit(0);

    return 0;
}
```

### Output:
```
Main function ending...
Goodbye 2
Goodbye 1
```
*(Notice: bye2 ran first because it was registered last — LIFO order)*

---

## ZOMBIE Process

A **Zombie process** is a process that has completed execution but still has an entry in the process table. This happens when:

- The child process has terminated.
- But the parent has not yet called `wait()` to read the child's exit status.

The child becomes a "zombie" — it is dead but not yet removed from the process table.

You can see zombies using `ps` command in Linux — they show state `Z`.

---

## ORPHAN Process

An **Orphan process** is a process whose parent has terminated before it.

- When a parent dies, the child is adopted by `init` process (PID 1) on Linux.
- The orphan continues running with `init` as its new parent.

---

## Difference between Zombie and Orphan

| Zombie | Orphan |
|--------|--------|
| Child is dead, parent not calling `wait()` | Parent is dead, child still alive |
| Entry remains in process table | Child is adopted by `init` |
| Can be removed by parent calling `wait()` | Runs normally with new parent |

---

## Key Points for Exam

- `exit()` does cleanup and runs `atexit` functions.
- `_Exit()` and `_exit()` terminate immediately without cleanup.
- `atexit()` registers functions to run on normal exit (LIFO order).
- Zombie = terminated but not yet waited by parent.
- Orphan = parent died, child adopted by `init`.
- A process can terminate by returning from `main()` or calling exit functions.

---

## Common Mistakes by Beginners

1. Thinking `_exit()` runs `atexit` functions — it does not.
2. Forgetting that `atexit` functions run in reverse order.
3. Not understanding zombie — child finished but still in `ps` output.
4. Calling `exit()` in child after `fork()` without flushing buffers — data loss.

---

## Real World Use in Software Engineering

- Daemon processes use `exit()` to shut down cleanly and close files.
- Servers use `_exit()` in child processes after `fork()` to avoid running parent's cleanup code.
- `atexit()` is used to close log files, database connections, or release resources before program ends.
- Monitoring tools detect zombie processes to find poorly written parent programs.

---

## Viva Questions

1. What is the difference between `exit()` and `_exit()`?
2. What does `atexit()` do?
3. What is a zombie process?
4. What is an orphan process?
5. In what order do `atexit` functions run?

---

## Quick Revision

- `exit()` = normal exit with cleanup.
- `_Exit()` / `_exit()` = immediate exit, no cleanup.
- `atexit()` = register cleanup functions (LIFO order).
- Zombie = dead but waiting to be reaped by parent.
- Orphan = parent dead, adopted by init (PID 1).
