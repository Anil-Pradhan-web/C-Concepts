# 4. Advanced File I/O: `lseek()`, `stat()`, `errno` & `pipe()`

## 1. `lseek()` — Repositioning File Offset (`<unistd.h>`)

Every open file in the Open File Table has a current byte offset. `lseek()` moves this offset without reading or writing data (for random access).

```c
#include <sys/types.h>
#include <unistd.h>

off_t lseek(int fd, off_t offset, int whence);
```

| `whence` | Reference Point | Common Exam Idiom |
|---|---|---|
| `SEEK_SET` | Start of file (`0 + offset`) | `lseek(fd, 0, SEEK_SET)` → rewind to start |
| `SEEK_CUR` | Current offset (`curr + offset`) | `lseek(fd, 0, SEEK_CUR)` → query current position |
| `SEEK_END` | End of file (`size + offset`) | `lseek(fd, 0, SEEK_END)` → get file size in bytes |

### Exam Facts about `lseek()`
1. **Cannot seek on pipes, FIFOs, or sockets:** Calling `lseek()` on a pipe returns `-1` and sets `errno = ESPIPE` (*Illegal seek*).
2. **File Holes (Sparse Files):** Seeking *past* the end of a file (`lseek(fd, 10000, SEEK_END)`) and calling `write()` creates a **hole** that reads back as zero bytes (`\0`) without necessarily consuming physical disk blocks!

---

## 2. `stat()`, `fstat()`, and `lstat()` — File Metadata (`<sys/stat.h>`)

```c
#include <sys/stat.h>

int stat(const char *path, struct stat *buf);     // By path; FOLLOWS symbolic links
int fstat(int fd, struct stat *buf);              // By already-open file descriptor
int lstat(const char *path, struct stat *buf);    // By path; inspects the SYMLINK ITSELF!
```

### Decoding `struct stat` (Especially `st_mode` Macros!)
| Field / Macro | What It Gives |
|---|---|
| `buf.st_size` | File size in bytes (`off_t` — cast to `(long long)` with `%lld` or `(long)` with `%ld`) |
| `buf.st_ino` | Inode number (unique per filesystem) |
| `buf.st_nlink` | Number of hard links pointing to this inode |
| `S_ISREG(buf.st_mode)` | Non-zero if **Regular file** |
| `S_ISDIR(buf.st_mode)` | Non-zero if **Directory** |
| `S_ISLNK(buf.st_mode)` | Non-zero if **Symbolic link** (from `lstat`) |
| `buf.st_mode & 0777` | Lower 9 permission bits (`rwxrwxrwx`), or check `S_IRUSR`, `S_IWUSR`, `S_IXUSR` |

---

## 3. `errno`, `perror()`, and `strerror()` — Proper Error Reporting

When a POSIX system call fails, it returns `-1` (or `NULL`/`SEM_FAILED`) and sets the thread-local variable **`errno`** (`<errno.h>`).

- `perror("context");` (`<stdio.h>`) prints `"context: <human error description>\n"` to `stderr`.
- `strerror(errno)` (`<string.h>`) returns the error string so you can use it with `fprintf(stderr, ...)`.

> **Critical Exam Rule:**
> 1. **Never check `errno` without checking the syscall return value first!** Successful syscalls do **NOT** reset `errno` back to `0` — it could hold a stale error from an earlier call!
> 2. Save `int saved = errno;` if you call anything else (like `close()` or `printf()`) before `perror()`, because those calls can overwrite `errno`!

---

## 4. `pipe()` — Unidirectional Parent-Child IPC (`<unistd.h>`)

`pipe(int fd[2])` creates an in-kernel FIFO buffer accessible via **two** descriptors:
- **`fd[0]`** = **Read end**
- **`fd[1]`** = **Write end**

```
Parent Process                        Child Process
  close(fd[0]);  (unused read end)      close(fd[1]);  (unused write end)
  write(fd[1], ...) ───▶ [ Kernel Pipe Buffer ] ───▶ read(fd[0], ...)
```

### Why Closing Unused Ends Is Mandatory!
If the Parent forgets `close(fd[1])` in a child-to-parent pipe (or vice-versa), the reader **never sees EOF (`0`)** and **blocks forever (deadlock)**, because the kernel only sends EOF when **ALL** copies of the write-end `fd[1]` across all processes are closed!

### Complete Working Example: `stat()` + `lseek()` + `pipe()` Across `fork()` (Fixed!)
```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>
#include <sys/wait.h>
#include <errno.h>
#include <string.h>

int main(void) {
    /* --- Part A: fstat() and lseek() on a regular file --- */
    int fd = open("demo.txt", O_RDWR | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) { perror("open"); return 1; }

    const char *sample = "Hello Systems Programming!";
    write(fd, sample, strlen(sample));

    struct stat info;
    if (fstat(fd, &info) == -1) { perror("fstat"); close(fd); return 1; }
    printf("Regular file? %s | Size via fstat = %ld bytes\n",
           S_ISREG(info.st_mode) ? "Yes" : "No", (long)info.st_size);

    off_t end = lseek(fd, 0, SEEK_END);
    printf("Size via lseek = %ld bytes\n", (long)end);

    lseek(fd, 0, SEEK_SET);   // rewind to beginning before reading!
    char fbuf[16];
    ssize_t n = read(fd, fbuf, 5);
    if (n > 0) {
        fbuf[n] = '\0';       // MUST null-terminate!
        printf("First 5 bytes: %s\n", fbuf);
    }
    close(fd);

    /* --- Part B: pipe() communication between Parent and Child --- */
    int pfd[2];
    if (pipe(pfd) == -1) { perror("pipe"); return 1; }

    pid_t pid = fork();
    if (pid == 0) {
        close(pfd[1]);        // Child only reads -> close write end!
        char rbuf[64];
        ssize_t r = read(pfd[0], rbuf, sizeof(rbuf) - 1);
        if (r > 0) {
            rbuf[r] = '\0';   // Safe null-termination!
            printf("Child received via pipe: %s\n", rbuf);
        }
        close(pfd[0]);
        _exit(0);
    } else if (pid > 0) {
        close(pfd[0]);        // Parent only writes -> close read end!
        const char *msg = "Message from Parent!";
        write(pfd[1], msg, strlen(msg));
        close(pfd[1]);        // Closing write end sends EOF to child!
        wait(NULL);
    }
    return 0;
}
```

---

## 5. Viva Questions & Answers

1. **What is the difference between `stat()`, `fstat()`, and `lstat()`?**  
   `stat()` inspects a file by path (following symlinks to their target). `fstat()` inspects an already-open file descriptor. `lstat()` inspects a symbolic link file itself instead of following it.

2. **Can `lseek()` be used on a pipe or FIFO?**  
   No. Pipes and FIFOs are sequential byte streams, not seekable files; `lseek()` fails with `-1` and sets `errno` to `ESPIPE`.

3. **Why should you never test `if (errno != 0)` to detect whether a syscall succeeded?**  
   Successful system calls do not reset `errno` to `0`, so `errno` might retain an error code from an earlier unrelated call. Always test the syscall return value (`== -1`) first.

4. **Why must you close the unused end of a `pipe()` in both parent and child?**  
   Because `read()` on a pipe only returns `0` (EOF) after *every* process holding a descriptor to the write end (`fd[1]`) closes it. Leaving unused write ends open causes readers to hang indefinitely.

5. **What happens if a process writes to a pipe whose read end (`fd[0]`) is completely closed?**  
   The kernel sends **`SIGPIPE`** to the writing process (which kills it by default), or if `SIGPIPE` is ignored/handled, `write()` returns `-1` with `errno = EPIPE`.

---

## 6. Quick Revision Cheat Sheet

- **`lseek(fd, off, SEEK_SET | SEEK_CUR | SEEK_END)`** — moves offset; fails on pipes (`ESPIPE`).
- **`stat`/`fstat`/`lstat`:** `st_size`, `S_ISREG(st_mode)`, `S_ISDIR(st_mode)`.
- **`errno` rule:** Check `ret == -1` FIRST, then call `perror()`.
- **`pipe(pfd)`:** `pfd[0]` read, `pfd[1]` write; always close unused ends & null-terminate `read()` buffer!
