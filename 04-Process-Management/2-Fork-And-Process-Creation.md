# 2. Fork and Process Creation

## UNIX Process Creation and fork()

In UNIX/Linux, a new process is created using the `fork()` system call.

- The process that calls `fork()` is called the **parent process**.
- The newly created process is called the **child process**.
- The child process is an almost exact copy of the parent.

### Syntax:
```c
#include <unistd.h>
pid_t fork();
```

- Returns `0` in the **child** process.
- Returns the child's PID (positive number) in the **parent** process.
- Returns `-1` if fork fails.

---

## Parent Vs Child in fork()

| Feature | Parent Process | Child Process |
|---------|----------------|---------------|
| Return value of `fork()` | Child's PID (> 0) | `0` |
| Memory | Original | Copy of parent's memory |
| PID | Different | Different (new) |
| PPID | Its own parent | Becomes the parent's PID |

### Important:
After `fork()`, both processes continue execution from the **next line** after `fork()`. They run independently.

---

## Example Code: Basic fork()

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    pid_t pid;

    printf("Before fork: My PID = %d\n", getpid());

    pid = fork();

    if (pid < 0) {
        printf("Fork failed!\n");
    } else if (pid == 0) {
        // Child process
        printf("Child: My PID = %d, Parent PID = %d\n", getpid(), getppid());
    } else {
        // Parent process
        printf("Parent: My PID = %d, Child PID = %d\n", getpid(), pid);
    }

    return 0;
}
```

### Output (example):
```
Before fork: My PID = 1000
Child: My PID = 1001, Parent PID = 1000
Parent: My PID = 1000, Child PID = 1001
```
*(Order of child and parent lines may vary because they run simultaneously)*

---

## Creating a Fan of n Processes

A "fan of processes" means creating multiple child processes from one parent. We can use a loop with `fork()`.

### Example Code: Create n child processes

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main() {
    int n = 3;
    int i;
    pid_t pid;

    printf("Parent PID = %d\n", getpid());

    for (i = 0; i < n; i++) {
        pid = fork();

        if (pid == 0) {
            // Child process
            printf("Child %d: PID = %d, Parent PID = %d\n", i + 1, getpid(), getppid());
            break;  // Important: child should not continue the loop
        }
    }

    return 0;
}
```

### Output (example):
```
Parent PID = 1000
Child 1: PID = 1001, Parent PID = 1000
Child 2: PID = 1002, Parent PID = 1000
Child 3: PID = 1003, Parent PID = 1000
```

**Note:** The `break` statement is important so the child does not create its own children.

---

## Key Points for Exam

- `fork()` creates a child process that is a copy of the parent.
- `fork()` returns `0` to child, child's PID to parent, `-1` on failure.
- Both parent and child continue from the line after `fork()`.
- A fan of processes means creating many children from one parent using a loop.
- Child should `break` or `exit` after its work to avoid creating grandchildren unintentionally.

---

## Common Mistakes by Beginners

1. **Forgetting `break` in child** — child continues the loop and creates more processes (fork bomb risk).
2. **Not checking return value of `fork()`** — don't know if it's parent or child.
3. **Thinking parent and child run in order** — they run independently, order is not guaranteed.

---

## Real World Use in Software Engineering

- Web servers fork a child process to handle each client request.
- Shell (command line) forks a new process when you run a command.
- Parallel processing: fork multiple workers to do different tasks at the same time.

---

## Viva Questions

1. What does `fork()` return in parent and child?
2. What is the difference between parent and child after `fork()`?
3. Why is `break` needed in the child when creating a fan of processes?
4. Can `fork()` fail? When?

---

## Quick Revision

- `fork()` = creates child process.
- Parent gets child's PID; child gets `0`.
- Both continue from next line.
- Use `break` in child to stop loop.
- Fan of processes = multiple children from one parent.
