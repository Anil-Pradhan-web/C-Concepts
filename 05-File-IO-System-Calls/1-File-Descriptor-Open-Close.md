# 1. File Descriptors, Kernel Tables, `open()` & `close()`

## 1. What is a File Descriptor?

A **file descriptor (`fd`)** is a non-negative integer (`0, 1, 2, 3, ...`) returned by the OS kernel when a process opens a file, pipe, device, or socket. Instead of holding the file in user memory, your program passes this small integer back to `read()`, `write()`, `lseek()`, and `close()`.

### Standard Pre-Opened Descriptors
Every POSIX process starts with 3 descriptors already open:

| FD | `<unistd.h>` Constant | `stdio.h` Stream | Default Target |
|---|---|---|---|
| `0` | `STDIN_FILENO` | `stdin` | Keyboard (terminal input) |
| `1` | `STDOUT_FILENO` | `stdout` | Screen (terminal output) |
| `2` | `STDERR_FILENO` | `stderr` | Screen (unbuffered errors) |

### Lowest-Available FD Rule (Crucial!)
The kernel **always assigns the lowest non-negative unused integer**.
- Normal first `open()` returns **`3`** (since `0, 1, 2` are taken).
- If you run `close(1);` and then `open("log.txt", ...)`, `open()` returns **`1`**! Now `printf()` writes into `log.txt`!

---

## 2. How the Kernel Tracks Open Files (The 3-Table Model — Exam Gold!)

Understanding these three kernel tables explains `dup()`, `fork()`, `lseek()`, and `O_APPEND` completely:

```
Per-Process FD Table        System-Wide Open File Table        Inode / v-node Table
+-----+-------------+       +--------------------------+       +--------------------+
| fd0 | ptr ──────┼──────▶| Terminal: O_RDWR, off=0  | ──┬──▶| Device /dev/tty    |
| fd1 | ptr ──────┼──────▶| (stdout/stderr also      | ──┘   +--------------------+
| fd2 | ptr ──────┼──────▶|  share terminal O_RDWR)  |
| fd3 | ptr ──────┼──────▶| Flags: O_WRONLY, off=42  | ─────▶| Regular file inode |
+-----+-------------+       +--------------------------+       | Size, Perms, Blks  |
                                                               +--------------------+
```
- **Independent `open()` calls** create **two separate Open File Table entries** (each process/call tracks its own independent file offset).
- **`dup()` and `fork()`** share the **same Open File Table entry** (so they share the exact same current file offset!).

---

## 3. `open()` and `creat()` System Calls (`<fcntl.h>`)

```c
#include <fcntl.h>

int open(const char *pathname, int flags);
int open(const char *pathname, int flags, mode_t mode);   // mode REQUIRED when O_CREAT is used!
```

### Access Mode Flags (Choose Exactly ONE)
- `O_RDONLY` — Read only
- `O_WRONLY` — Write only
- `O_RDWR` — Read and Write

### Behavioral Flags (Bitwise OR `|` with Access Mode)
| Flag | Effect |
|---|---|
| `O_CREAT` | Create the file if it does not exist (**must pass 3rd arg `mode`**, e.g. `0644`!) |
| `O_EXCL` | Used with `O_CREAT`: **fails atomically** if file already exists (prevents race conditions / lockfiles) |
| `O_TRUNC` | If file exists and is writable, erase its contents (truncate to 0 bytes) |
| `O_APPEND` | Before every `write()`, atomically move offset to end of file (safe for multi-process logs) |
| `O_NONBLOCK` | Do not block on FIFOs/devices/sockets if data isn't ready |

### File Permissions (`mode`) & `umask` Interaction
Octal `0644` = Owner `rw-` (`6`), Group `r--` (`4`), Others `r--` (`4`).  
Actual permissions on disk = **`mode & ~umask`** (e.g., if shell `umask` is `0022`, requesting `0666` creates `0644`).

---

## 4. `close()` System Call (`<unistd.h>`)

```c
#include <unistd.h>
int close(int fd);   // Returns 0 on success, -1 on error
```
Every process has a finite FD limit (`ulimit -n`, commonly 1024). Failing to `close()` files in long-running servers causes an **FD leak**, eventually making `open()` and `accept()` fail with `EMFILE` (*Too many open files*).

---

## 5. Complete Example: Safe `open()`, Lowest FD & `close()`

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    // Open for writing; create with 0644 if missing; truncate if existing
    int fd = open("test.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    printf("Opened test.txt with fd = %d\n", fd);   // Typically prints 3

    if (close(fd) == -1) {
        perror("close failed");
        return 1;
    }
    return 0;
}
```

---

## 6. Exam Traps

1. **Forgetting `mode` with `O_CREAT`:** `open("f.txt", O_WRONLY | O_CREAT);` passes a garbage stack value as file permissions! Always supply `0644` or `0666`.
2. **Writing `O_CREAT` without `O_WRONLY`/`O_RDWR`:** You must always specify one access mode (`O_RDONLY`, `O_WRONLY`, or `O_RDWR`).
3. **Confusing `0` return:** `open()` returns **`0` only if `stdin` (`fd 0`) was closed earlier** — `open()` returns `-1` on error, whereas `close()` returns `0` on success and `-1` on error!

---

## 7. Viva Questions & Answers

1. **What are the three standard file descriptors opened automatically for every C process?**  
   `0` (`STDIN_FILENO` / `stdin`), `1` (`STDOUT_FILENO` / `stdout`), and `2` (`STDERR_FILENO` / `stderr`).

2. **How does the kernel pick the integer value returned by `open()`?**  
   It always selects the **lowest currently unused** non-negative integer in the process's file descriptor table (normally `3` if `0, 1, 2` are still open).

3. **Why is the `mode` argument (like `0644`) only needed when `O_CREAT` is used?**  
   `mode` sets the initial permission bits (`rwxrwxrwx`) when creating a brand-new inode on disk; opening an existing file does not alter its permissions.

4. **What does `O_CREAT | O_EXCL` guarantee?**  
   Atomic file creation: if the file already exists, `open()` fails with `EEXIST` instead of opening it, preventing TOCTOU race conditions between processes.

5. **What is the difference between the Per-Process FD Table and the System-Wide Open File Table?**  
   The Per-Process FD table maps integers (`0, 1, 3...`) to entries in the kernel's Open File Table. The Open File Table stores the current read/write **file offset** and status flags (`O_APPEND`), pointing to the shared inode.

---

## 8. Quick Revision Cheat Sheet

- **Standard FDs:** `0` stdin, `1` stdout, `2` stderr; next free = `3`.
- **Headers:** `<fcntl.h>` for `open()`/`O_*`; `<unistd.h>` for `close()`/`*_FILENO`.
- **Return values:** `open()` → `>= 0` (FD) or `-1`; `close()` → `0` or `-1`.
- **Create safely:** `open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644)`.
- **Actual permissions:** `mode & ~umask`.
