# 2. `read()` and `write()` System Calls

## 1. Prototypes & Return Values (`<unistd.h>`)

`read()` and `write()` perform **unbuffered, byte-level kernel I/O** directly via file descriptors.

```c
#include <unistd.h>

ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

### Why `ssize_t` (Signed) Instead of `size_t` (Unsigned)?
Because `read()` and `write()` need to return **`-1` on error** alongside non-negative byte counts (`0..SSIZE_MAX`).

| Return Value | Meaning in `read()` | Meaning in `write()` |
|---|---|---|
| `> 0` | Actual bytes read (may be **less than `count`**!) | Actual bytes written (may be **less than `count`**!) |
| `0` | **End of File (EOF)** (or pipe write-end closed / 0 bytes requested) | `0` bytes written |
| `-1` | Error occurred (`errno` set, e.g., `EBADF`, `EINTR`, `EAGAIN`) | Error occurred (`errno` set, e.g., `EPIPE`, `ENOSPC`) |

---

## 2. Short Reads / Short Writes & Null-Termination Rule

**Exam Trap:** Never assume `read(fd, buf, 100)` always returns `100` bytes! It can return fewer bytes (called a **short read**) when:
- Less than `count` bytes remain before EOF.
- Reading from a terminal, pipe, or network socket (returns whatever arrived so far).
- Interrupted by a signal (`errno == EINTR`).

### Rule 1: Always Null-Terminate Text Manually
`read()` transfers **raw bytes** — it does **not** append `'\0'`!
```c
char buf[100];
ssize_t n = read(fd, buf, sizeof(buf) - 1);   // Reserve 1 byte for '\0'!
if (n > 0) {
    buf[n] = '\0';                            // Safe to print with %s now
    printf("%s", buf);
}
```

### Rule 2: Loop Pattern for Reliable File Copy (Write All / Read Until EOF)
```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>

int write_all(int fd, const char *buf, size_t len) {
    size_t sent = 0;
    while (sent < len) {
        ssize_t w = write(fd, buf + sent, len - sent);
        if (w == -1) {
            if (errno == EINTR) continue;   // Interrupted by signal; retry!
            return -1;
        }
        sent += (size_t)w;
    }
    return 0;
}

int main(void) {
    int in_fd = open("source.txt", O_RDONLY);
    if (in_fd == -1) { perror("open source"); return 1; }

    int out_fd = open("copy.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (out_fd == -1) { perror("open copy"); close(in_fd); return 1; }

    char buf[4096];   // 4 KB matches typical OS page/block size for speed!
    ssize_t n;
    while ((n = read(in_fd, buf, sizeof(buf))) > 0) {
        if (write_all(out_fd, buf, (size_t)n) == -1) {
            perror("write failed");
            break;
        }
    }
    if (n == -1) perror("read failed");

    close(in_fd);
    close(out_fd);
    return 0;
}
```

---

## 3. Atomic `O_APPEND` vs Race Condition (`lseek` + `write`)

Suppose two processes want to append log lines to the same file:
- **Broken Way:** `lseek(fd, 0, SEEK_END); write(fd, msg, len);`  
  If Process A finishes `lseek` to offset `100` and gets context-switched out, Process B writes 20 bytes at `100` (file ends at `120`). When Process A resumes `write`, its own offset is still `100` — **overwriting Process B's data!**
- **Atomic Way:** Open with `O_WRONLY | O_APPEND`. The kernel moves the offset to the current EOF and writes in **one uninterruptible atomic kernel step**.

---

## 4. `read()`/`write()` vs `fread()`/`fwrite()` & `fsync()`

| Dimension | `read()` / `write()` | `fread()` / `fwrite()` |
|---|---|---|
| **Category** | POSIX **System Calls** | C Library (`<stdio.h>`) functions |
| **Handle** | `int fd` | `FILE *stream` |
| **User-space buffer** | None (every call enters kernel mode) | Built-in 4KB/8KB user-space buffer (fewer syscalls!) |
| **Kernel cache note** | `write()` copies into **OS Kernel Page Cache** (disk write happens asynchronously unless `fsync(fd)` is called!) | `fflush()` pushes user buffer → kernel page cache |

---

## 5. Viva Questions & Answers

1. **What does `read()` return at End of File vs on error?**  
   `0` at EOF, and `-1` on error (with `errno` set).

2. **Why is the return type of `read()` and `write()` `ssize_t` instead of `size_t`?**  
   `size_t` is unsigned and cannot represent `-1`, whereas `ssize_t` is signed so the function can return `-1` to signal failure.

3. **Why should you reserve `sizeof(buf) - 1` when reading text with `read()`?**  
   `read()` reads raw bytes without adding a null terminator `'\0'`. Reserving 1 byte lets you safely set `buf[bytes_read] = '\0'` before passing `buf` to `printf("%s")` or `strlen()`.

4. **Why is `read()`/`write()` slower than `fread()`/`fwrite()` for 1-byte reads in a loop?**  
   Calling `read(fd, &c, 1)` 10,000 times performs 10,000 expensive user-to-kernel context switches. `fgetc`/`fread` makes one kernel `read()` of ~4 KB into a user-space buffer and serves subsequent reads purely in user memory.

5. **How does `O_APPEND` prevent data corruption when multiple processes write to the same log file?**  
   With `O_APPEND`, the kernel updates the file offset to EOF and performs the write atomically inside one syscall, avoiding races between `lseek(SEEK_END)` and `write()`.

---

## 6. Quick Revision Cheat Sheet

- **Prototypes (`<unistd.h>`):** `ssize_t read(int fd, void *buf, size_t n);` / `write(...)`.
- **Returns:** `> 0` bytes moved, `0` EOF (`read`), `-1` error.
- **Text trap:** `r = read(fd, buf, sizeof(buf) - 1); if (r >= 0) buf[r] = '\0';`.
- **Short transfers:** Loop until all bytes sent (`write_all`).
- **Force physical disk write:** `fsync(fd)`.
