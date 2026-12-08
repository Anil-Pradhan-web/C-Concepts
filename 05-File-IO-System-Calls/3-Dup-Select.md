# 3. `dup()`, `dup2()`, I/O Redirection & `select()`

## 1. `dup()` and `dup2()` — Duplicating File Descriptors (`<unistd.h>`)

Both `dup()` and `dup2()` make a second file descriptor in your process point to the **same System-Wide Open File Table entry** as `oldfd`.

```
Per-Process FD Table            System-Wide Open File Table
+-----+-----------+             +---------------------------+
| fd3 | ptr ──────┼───────┬────▶| Flags: O_WRONLY           |
| fd4 | ptr ──────┼───────┘     | Current Offset: 16        |  ◀-- SHARED offset!
+-----+-----------+             | Inode ptr ────────────────┼──▶ [ output.txt ]
                                +---------------------------+
```
Because `fd3` and `fd4` share the **same Open File Table entry**, advancing one with `write()` or `lseek()` advances the other!

### Prototypes & Behavior
```c
#include <unistd.h>

int dup(int oldfd);              // Uses LOWEST available FD number; -1 on error
int dup2(int oldfd, int newfd);  // Lets YOU specify newfd; -1 on error
```

| Feature | `dup(oldfd)` | `dup2(oldfd, newfd)` |
|---|---|---|
| **Target FD number** | Lowest unused integer | Exact integer `newfd` chosen by caller |
| **If `newfd` is already open** | N/A | **Atomically closes `newfd` first**, then redirects it |
| **If `oldfd == newfd`** | Allocates a new lowest FD | Does nothing (does NOT close `newfd`!) and returns `newfd` if `oldfd` is valid |

---

## 2. Real-World Exam Example: Shell Output Redirection (`>` via `dup2`)

How does `./myprog > out.txt` work inside a shell? Redirect FD `1` (`STDOUT_FILENO`) to `out.txt`!
```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("out.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) { perror("open"); return 1; }

    // Redirect stdout (FD 1) to out.txt (atomically closes old stdout & points FD 1 -> out.txt)
    if (dup2(fd, STDOUT_FILENO) == -1) {
        perror("dup2");
        close(fd);
        return 1;
    }
    close(fd);   // FD 3 is no longer needed; FD 1 now points to out.txt!

    // printf writes to FD 1 -> goes directly into out.txt instead of screen!
    printf("This line goes straight into out.txt!\n");
    return 0;
}
```
> **Exam Detail (`2>&1` vs `1>file 2>&1`):** In shells, `cmd > file 2>&1` runs `dup2(file_fd, 1)` first, then `dup2(1, 2)` — so both `stdout` and `stderr` go to `file`!

---

## 3. `select()` — Synchronous I/O Multiplexing (`<sys/select.h>`)

### The Problem `select()` Solves
Suppose a server handles `stdin` AND 50 client sockets. Calling blocking `read(client1)` freezes the server while waiting for `client1`, even if `client2` already sent data! **`select()` watches multiple FDs simultaneously** and sleeps until at least one is ready (or a timeout expires).

### Syntax
```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

| Macro / Parameter | Purpose |
|---|---|
| `nfds` | **MUST be `(highest_fd + 1)`!** (e.g., if watching FD `0` and FD `5`, pass `6`, NOT `2`!) |
| `FD_ZERO(&set)` | Clears all FDs from the bitmask `fd_set` |
| `FD_SET(fd, &set)` | Adds `fd` to `set` |
| `FD_CLR(fd, &set)` | Removes `fd` from `set` |
| `FD_ISSET(fd, &set)` | After `select()` returns, checks if `fd` is ready |
| `timeout` | `NULL` = block forever; `{0, 0}` = poll without blocking; `{5, 0}` = wait up to 5 sec |

### Return Values of `select()`
- **`> 0`:** Total number of ready file descriptors across all sets.
- **`0`:** Timeout expired with no ready FDs.
- **`-1`:** Error (`errno` set, e.g., `EINTR` or `EBADF`).

### CRITICAL `select()` Loop Bug (Modified In-Place!)
`select()` **overwrites `readfds` (and on Linux, `timeout` too)**! After `select()` returns, any FD that was *not* ready is **cleared** out of `readfds`. Therefore, inside a `while (1)` loop you must:
1. Keep a `master_set` backup and copy `working_set = master_set;` before EVERY `select()` call.
2. Re-initialize `timeout` before EVERY `select()` call.

### Complete Working `select()` Example (With Proper Buffer Read + Loop)
```c
#include <stdio.h>
#include <sys/select.h>
#include <unistd.h>

int main(void) {
    fd_set master, readfds;
    FD_ZERO(&master);
    FD_SET(STDIN_FILENO, &master);   // watch FD 0 (stdin)
    int max_fd = STDIN_FILENO;

    for (int round = 1; round <= 2; round++) {
        readfds = master;            // MUST copy fresh set each iteration!
        struct timeval tv = {.tv_sec = 5, .tv_usec = 0};   // MUST reset timeout each time!

        printf("[Round %d] Type something within 5s: ", round);
        fflush(stdout);

        int ret = select(max_fd + 1, &readfds, NULL, NULL, &tv);
        if (ret == -1) {
            perror("select");
            break;
        } else if (ret == 0) {
            printf("\nTimeout!\n");
        } else if (FD_ISSET(STDIN_FILENO, &readfds)) {
            char buf[128];
            ssize_t n = read(STDIN_FILENO, buf, sizeof(buf) - 1);
            if (n > 0) {
                buf[n] = '\0';
                printf("Received: %s", buf);
            }
        }
    }
    return 0;
}
```

### Limitations of `select()` (Interview Bonus)
- `fd_set` is a fixed bitmask limited to **`FD_SETSIZE`** (typically **1024** FDs max).
- $O(N)$ kernel scan + copying `fd_set` every call. Modern high-scale Linux servers use **`poll()`** (no 1024 limit) or **`epoll()`** ($O(1)$ per ready event).

---

## 4. Viva Questions & Answers

1. **Do `oldfd` and the descriptor returned by `dup(oldfd)` share the same file offset?**  
   **Yes.** Both point to the exact same entry in the kernel's System-Wide Open File Table, so `read()`, `write()`, or `lseek()` on either updates the shared offset.

2. **What happens in `dup2(oldfd, newfd)` if `newfd` is already open?**  
   `dup2()` atomically closes `newfd` first (unless `oldfd == newfd`) and immediately makes `newfd` point to the same open file description as `oldfd`.

3. **If you monitor only FDs `3` and `7` with `select()`, what value must you pass as `nfds`?**  
   **`8`** (`highest_fd + 1 = 7 + 1`), NOT `2`! Passing `2` causes `select()` to ignore both FDs `3` and `7`.

4. **Why must you re-initialize `readfds` and `timeout` inside a `select()` loop?**  
   Because `select()` modifies `fd_set`s in-place to indicate *only* which FDs are currently ready (clearing the rest), and on Linux updates `timeout` with remaining time.

5. **What is the main scalability limitation of `select()` compared to `poll()` / `epoll()`?**  
   `select()` is capped at `FD_SETSIZE` (typically 1024) and must linearly scan all bits up to `nfds` on every invocation.

---

## 5. Quick Revision Cheat Sheet

- **`dup(old)`** → lowest free FD; **`dup2(old, new)`** → exact FD `new` (auto-closes old `new`).
- **Redirection:** `dup2(file_fd, STDOUT_FILENO); close(file_fd);`.
- **`select(max_fd + 1, &readfds, ...)`**:
  - `FD_ZERO` → `FD_SET` → `select` → `FD_ISSET`.
  - Always reset `readfds` and `timeout` on every loop iteration!
  - `> 0` ready, `0` timeout, `-1` error.
