# 4. wait, waitpid, and exec Family

## wait() and waitpid() System Calls

After a parent forks a child, the parent often needs to wait for the child to finish before continuing.

### wait()

`wait()` makes the parent pause until **any** child process terminates.

### Syntax:
```c
#include <sys/types.h>
#include <sys/wait.h>
pid_t wait(int *status);
```

- Returns the PID of the terminated child.
- Returns `-1` if there are no children.
- `status` can be `NULL` if you don't need exit details.

### waitpid()

`waitpid()` lets the parent wait for a **specific** child process by its PID.

### Syntax:
```c
pid_t waitpid(pid_t pid, int *status, int options);
```

- `pid`: specific child PID to wait for. `-1` means any child (like `wait()`).
- `options`: `0` means normal wait. `WNOHANG` means don't block (return immediately if child still running).

---

## Example Code: wait()

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        // Child
        printf("Child: I am working...\n");
        _exit(0);   // child exits quickly
    } else {
        // Parent
        printf("Parent: Waiting for child...\n");
        wait(NULL); // wait for child to finish
        printf("Parent: Child has finished.\n");
    }

    return 0;
}
```

### Output:
```
Parent: Waiting for child...
Child: I am working...
Parent: Child has finished.
```

---

## The exec Family of System Calls

The `exec` family replaces the **current process image** with a new program.  
Unlike `fork()` (which copies the process), `exec()` replaces it entirely.

After `exec()`, the original program is gone — the new program starts running in the same process (same PID).

### Why use exec?
- After fork, child often calls exec to run a different program.
- Common in shells: when you type `ls`, shell forks and child execs `/bin/ls`.

---

## Types of exec Functions

| Function | Full Name | Arguments Passed As |
|----------|-----------|---------------------|
| `execl()` | exec with list | Individual arguments (list) |
| `execle()` | exec with list + environment | Individual arguments + environment |
| `execlp()` | exec with list + path search | Individual arguments, searches PATH |
| `execv()` | exec with vector | Array of pointers (`char *argv[]`) |
| `execve()` | exec with vector + environment | Array + environment |
| `execvp()` | exec with vector + path search | Array, searches PATH |

### The "l" series: argument list (varargs)
You pass each argument separately, ending with `NULL`.

### The "v" series: vector (array)
You pass an array of strings (`char *argv[]`).

### The "p" series: path search
System searches for the program in directories listed in the `PATH` environment variable.

### The "e" series: environment
You can pass environment variables explicitly.

---

## Example Code: execl()

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("Before exec: PID = %d\n", getpid());

    // Replace current process with /bin/ls
    execl("/bin/ls", "ls", "-l", NULL);

    // If exec fails, this runs
    printf("exec failed!\n");
    return 0;
}
```

### Output:
```
Before exec: PID = 1234
(total 4
-rw-r--r-- 1 user user 123 Jan 1 10:00 file.c
...)
```
*(The "After exec" line never prints because the process was replaced by `ls`)*

---

## Example Code: fork() + exec() together

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        // Child: replace itself with date command
        printf("Child: Running date command...\n");
        execl("/bin/date", "date", NULL);
        printf("Child: exec failed!\n"); // only if exec fails
    } else {
        // Parent: wait for child
        wait(NULL);
        printf("Parent: Child finished.\n");
    }

    return 0;
}
```

### Output:
```
Child: Running date command...
Sat Dec  5 10:00:00 UTC 2026
Parent: Child finished.
```

---

## Key Points for Exam

- `wait()` pauses parent until any child finishes.
- `waitpid()` waits for a specific child.
- `exec` family replaces current process with a new program.
- After `exec()`, original program is gone; PID stays same.
- "l" functions take separate arguments; "v" functions take an array.
- "p" functions search the PATH; others need full path.
- `execl("/bin/ls", "ls", "-l", NULL)` — first argument after path is conventionally the program name.

---

## Common Mistakes by Beginners

1. **Forgetting `NULL` at end of execl argument list.**
2. **Not checking if exec failed** — if exec fails, the original code continues running.
3. **Thinking exec creates a new process** — it does not; fork creates, exec replaces.
4. **Not calling wait()** — parent may exit before child, creating orphan/zombie.

---

## Real World Use in Software Engineering

- **Shell (bash, zsh):** Every time you type a command, shell forks and child execs that command.
- **Web servers:** Fork a child, then exec a CGI script to handle the request.
- **Task schedulers:** Launch external programs from within your application.
- **Testing frameworks:** Run test binaries using exec.

---

## Viva Questions

1. What is the difference between `wait()` and `waitpid()`?
2. What does `exec` do to the current process?
3. What is the difference between `execl` and `execv`?
4. What is the difference between `execv` and `execvp`?
5. What happens if `exec` is called without `fork` first?

---

## Quick Revision

- `wait()` = parent pauses for any child.
- `waitpid()` = parent waits for specific child.
- `exec` family = replace current process with new program.
- `execl` = separate arguments; `execv` = array of arguments.
- `execp` variants = search PATH.
- After exec, PID remains same but program changes.
