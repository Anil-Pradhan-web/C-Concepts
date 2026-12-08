# 4. `wait()`, `waitpid()`, Exit Status Macros & `exec` Family

## 1. `wait()` and `waitpid()` (`<sys/wait.h>`)

Parent processes call `wait()` or `waitpid()` for two reasons:
1. **Synchronization:** Pause until a child finishes work.
2. **Reaping:** Read the child's termination status and remove its Zombie entry from the process table.

### Prototypes
```c
#include <sys/types.h>
#include <sys/wait.h>

pid_t wait(int *wstatus);
pid_t waitpid(pid_t pid, int *wstatus, int options);
```

### `waitpid()` Parameters (Exam Essential!)
| Parameter | Common Values & Meaning |
|---|---|
| `pid` | `> 0`: Wait for **exact** child with that PID<br>`-1`: Wait for **any** child (same as `wait()`)<br>`0`: Any child in same process group |
| `wstatus` | Address of `int status` to store termination info (or `NULL` if ignored) |
| `options` | `0`: Blocking wait<br>`WNOHANG`: **Non-blocking** — returns `0` immediately if child is still running! |

- **Reaping ALL children cleanly:** `while (wait(NULL) > 0);` loops until `wait()` returns `-1` (`ECHILD`, no remaining children).

---

## 2. Decoding Child Exit Status (`WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED`)

Never inspect `status` directly (e.g., `if (status == 5)` is **WRONG**, because the exit byte is packed into bits 8–15 of `status`!). Always use the standard `<sys/wait.h>` macros:

| Macro | Meaning |
|---|---|
| `WIFEXITED(status)` | True (non-zero) if child terminated normally (`return`, `exit`, `_exit`) |
| `WEXITSTATUS(status)` | Extracts the child's 8-bit exit code (`0–255`). **Only valid if `WIFEXITED(status)` is true!** |
| `WIFSIGNALED(status)` | True if child was killed by an uncaught signal (e.g., `SIGSEGV`, `SIGKILL`) |
| `WTERMSIG(status)` | Returns the signal number that killed the child. **Only valid if `WIFSIGNALED` is true!** |

### Complete Example: Inspecting Child Exit Code
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();

    if (pid == 0) {
        printf("Child (%d) doing work and exiting with code 42...\n", (int)getpid());
        _exit(42);
    } else if (pid > 0) {
        int status;
        pid_t done = waitpid(pid, &status, 0);

        if (done > 0 && WIFEXITED(status)) {
            printf("Parent: Child %d exited normally with status = %d\n",
                   (int)done, WEXITSTATUS(status));   // prints 42!
        } else if (done > 0 && WIFSIGNALED(status)) {
            printf("Parent: Child killed by signal %d\n", WTERMSIG(status));
        }
    }
    return 0;
}
```

---

## 3. The `exec` Family — Replacing the Process Image

Unlike `fork()` (which **creates** a new process), `exec*()` **replaces the current process's Text, Data, BSS, Heap, and Stack with a brand-new program** — keeping the **same PID**!

- **If `exec()` succeeds:** It **NEVER returns** (the old code is wiped out!).
- **If `exec()` fails:** It returns `-1`, sets `errno`, and execution falls through to the line below.

### Naming Mnemonic: `exec` + `[l | v]` + `[p]` + `[e]`

| Letter | Meaning | How Arguments Are Passed |
|---|---|---|
| **`l`** (list) | Separate `const char *` arguments ending with `(char *)NULL` | `execl("/bin/ls", "ls", "-l", (char *)NULL);` |
| **`v`** (vector) | Array of strings `char *const argv[]` ending with `NULL` | `execv("/bin/ls", argv);` |
| **`p`** (PATH) | Searches `$PATH` directories if filename has no `/` | `execlp("ls", "ls", "-l", (char *)NULL);` |
| **`e`** (env) | Explicitly supplies custom environment array `envp[]` | `execle(...)`, `execve(...)` |

| Function | Argument Style | Searches `$PATH`? | Custom `envp`? |
|---|---|---|---|
| `execl` | List | No (needs full path) | Inherits `environ` |
| `execlp` | List | **Yes** | Inherits `environ` |
| `execle` | List | No | **Yes** |
| `execv` | Vector (`argv[]`) | No (needs full path) | Inherits `environ` |
| `execvp` | Vector (`argv[]`) | **Yes** | Inherits `environ` |
| `execve` | Vector (`argv[]`) | No | **Yes** (**true Linux kernel syscall**; all others wrap it!) |

### What Is Preserved vs Replaced Across `exec()`?
- **Replaced:** Machine code (Text), global/static variables (Data/BSS), Heap, Stack, signal handlers reset to `SIG_DFL`.
- **Preserved:** **`PID`**, `PPID`, Current Working Directory, UID/GID, and **Open File Descriptors** (unless marked `FD_CLOEXEC`) — *this is how shell redirection (`ls > out.txt`) works!*

---

## 4. Putting It Together: Mini Shell Pattern (`fork` + `execvp` + `wait`)

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>

int main(void) {
    char *args[] = {"ls", "-la", NULL};   // argv[0] = program name, last = NULL!

    pid_t pid = fork();
    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        execvp("ls", args);          // Searches PATH for "ls"
        perror("execvp failed");     // Runs ONLY if execvp fails!
        _exit(127);                  // Use _exit, NOT exit!
    } else {
        int status;
        waitpid(pid, &status, 0);
        if (WIFEXITED(status)) {
            printf("Shell: command finished with exit code %d\n", WEXITSTATUS(status));
        }
    }
    return 0;
}
```

---

## 5. Exam Traps

1. **Forgetting `NULL` terminator in `execl` / `argv[]`:** Causes Undefined Behavior / `EFAULT` because `exec` keeps reading stack pointers until `NULL`.
2. **Forgetting `argv[0]`:** Writing `execl("/bin/ls", "-l", NULL)` passes `"-l"` as the program name (`argv[0]`) and drops the flag! Always repeat the command name as `argv[0]`.
3. **Writing `exit(1)` instead of `_exit(127)` after failed `exec`:** Flushes parent's buffered `stdio` twice.

---

## 6. Viva Questions & Answers

1. **What is the difference between `fork()` and `exec()`?**  
   `fork()` creates a brand-new child process (new PID) as a clone of the parent. `exec()` replaces the *current* process's memory image (Text/Data/Heap/Stack) with another program while keeping the **same PID**.

2. **Why shouldn't you check `if (status == 0)` directly after `wait(&status)`?**  
   `status` encodes multiple bit fields (exit code, signal number, core-dump flag). Even exit code `1` makes `status == 256` (`0x0100`), not `1`! Always use `WIFEXITED(status)` and `WEXITSTATUS(status)`.

3. **What does `WNOHANG` do in `waitpid()`?**  
   Makes `waitpid()` non-blocking: if no specified child has exited yet, it returns `0` immediately instead of suspending the parent.

4. **Which `exec` function is the actual kernel system call in Linux?**  
   `execve()`. The other 5 (`execl`, `execlp`, `execle`, `execv`, `execvp`) are C library wrappers in `libc` that build arguments/PATH and invoke `execve()`.

5. **Does `exec()` close open file descriptors?**  
   By default, **no** — open file descriptors remain open across `exec()` (which enables `dup2()` + `exec()` shell redirection), unless `FD_CLOEXEC` / `O_CLOEXEC` was set on the descriptor.

---

## 7. Quick Revision Cheat Sheet

- **`wait(&st)`** = any child; **`waitpid(pid, &st, opts)`** = specific child (`WNOHANG` = non-blocking).
- **Status macros:** `WIFEXITED(st)` → `WEXITSTATUS(st)`; `WIFSIGNALED(st)` → `WTERMSIG(st)`.
- **Exec mnemonic:** `l` = list + `NULL`, `v` = `char *argv[]`, `p` = `$PATH` search, `e` = custom `envp`.
- **Exec success:** Never returns; keeps **same PID** and open FDs.
- **Exec failure:** Returns `-1` → `perror` + `_exit(127)`.
