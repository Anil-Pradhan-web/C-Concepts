# 3. dup(), dup2() and select()

## What is dup()?

`dup()` means **duplicate**. It creates a copy of an existing file descriptor.

The new file descriptor is a different number, but it refers to the **same open file** as the original. Both share the same file position (offset).

### Syntax:
```c
#include <unistd.h>

int dup(int oldfd);
```

- Returns the new file descriptor on success.
- Returns `-1` on failure.

The new descriptor is guaranteed to be the **lowest available** number.

---

## What is dup2()?

`dup2()` is like `dup()`, but lets you **choose** the number for the new file descriptor.

If `newfd` is already open, `dup2()` silently closes it first, then makes `newfd` point to the same file as `oldfd`.

### Syntax:
```c
#include <unistd.h>

int dup2(int oldfd, int newfd);
```

- Returns `newfd` on success.
- Returns `-1` on failure.

---

## Difference between dup() and dup2()

| dup() | dup2() |
|-------|--------|
| New fd is lowest available | You choose the fd number |
| Does not close any existing fd | Closes `newfd` if already open |
| Simpler | More control |

---

## Example Code: dup() and dup2()

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd, fd2, fd3;

    fd = open("test.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    printf("Original fd = %d\n", fd);

    // dup() - lowest available fd
    fd2 = dup(fd);
    printf("dup() new fd = %d\n", fd2);

    // dup2() - specific fd number (e.g., 10)
    fd3 = dup2(fd, 10);
    printf("dup2() new fd = %d\n", fd3);

    // Write through duplicated fd
    write(fd2, "Hello from dup!\n", 16);
    write(fd3, "Hello from dup2!\n", 17);

    close(fd);
    close(fd2);
    close(fd3);

    return 0;
}
```

### Output:
```
Original fd = 3
dup() new fd = 4
dup2() new fd = 10
```

---

## What is select()?

`select()` lets your program monitor **multiple file descriptors at the same time** and find out which one is ready for reading or writing.

This is called **I/O multiplexing**. It is very useful in servers and network programs where you handle many clients at once.

### Syntax:
```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

### fd_set Macros:

| Macro | Purpose |
|-------|---------|
| `FD_ZERO(&set)` | Clear the set |
| `FD_SET(fd, &set)` | Add fd to set |
| `FD_CLR(fd, &set)` | Remove fd from set |
| `FD_ISSET(fd, &set)` | Check if fd is in set |

---

## Example Code: select() on stdin

This program waits up to 5 seconds for you to type something.

```c
#include <stdio.h>
#include <sys/select.h>
#include <unistd.h>

int main() {
    fd_set readfds;
    struct timeval timeout;
    int ret;

    FD_ZERO(&readfds);
    FD_SET(0, &readfds);   // 0 = stdin

    timeout.tv_sec = 5;    // wait 5 seconds
    timeout.tv_usec = 0;

    printf("You have 5 seconds to type something...\n");

    ret = select(1, &readfds, NULL, NULL, &timeout);

    if (ret == -1) {
        perror("select failed");
    } else if (ret == 0) {
        printf("Timeout! No input received.\n");
    } else {
        if (FD_ISSET(0, &readfds)) {
            printf("Input is available on stdin.\n");
        }
    }

    return 0;
}
```

### Output (if you type within 5 seconds):
```
You have 5 seconds to type something...
hello
Input is available on stdin.
```

### Output (if you wait 5 seconds):
```
You have 5 seconds to type something...
Timeout! No input received.
```

---

## Key Points for Exam

- `dup()` duplicates a file descriptor with lowest available number.
- `dup2(oldfd, newfd)` duplicates with a specific number you choose.
- Duplicated fds share the same file position/offset.
- `select()` monitors multiple fds for readiness.
- `select()` can block with a timeout.
- Header: `<unistd.h>` for dup/dup2, `<sys/select.h>` for select.

---

## Common Mistakes by Beginners

1. Forgetting that `dup2()` closes `newfd` if it was already open.
2. Not initializing `fd_set` with `FD_ZERO()` before use.
3. Forgetting to pass `nfds` as `(highest_fd + 1)` in `select()`.
4. Thinking duplicated fds have independent file positions — they don't.

---

## Real World Use in Software Engineering

- **Shell redirection:** `2>&1` uses `dup2()` to make stderr point to stdout.
- **Servers:** `select()` is used to handle thousands of client connections in one process.
- **Daemons:** Duplicate stdout/stderr to log files using `dup2()`.
- **GUI applications:** Monitor multiple input sources (mouse, keyboard, network) with `select()`.

---

## Viva Questions

1. What is the difference between `dup()` and `dup2()`?
2. Do duplicated file descriptors share the same file position?
3. What is the purpose of `select()`?
4. What does `FD_ZERO()` do?
5. What happens if `newfd` is already open in `dup2()`?

---

## Quick Revision

- `dup(oldfd)` = copy fd, lowest available number.
- `dup2(oldfd, newfd)` = copy fd, you choose number.
- Both share same file position.
- `select()` = monitor multiple fds at once.
- `FD_ZERO`, `FD_SET`, `FD_ISSET` = fd_set macros.
- Headers: `<unistd.h>`, `<sys/select.h>`.
