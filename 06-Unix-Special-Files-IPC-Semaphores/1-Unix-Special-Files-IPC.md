# 1. Unix Special Files, Links & IPC (`pipe`, `FIFO`)

## 1. "Everything Is a File" & The 7 Unix File Types

In UNIX/Linux, regular files, directories, hardware devices, pipes, and sockets all appear in the filesystem/FD namespace and share `open()`, `read()`, `write()`, `close()`.

Run `ls -l` — the **very first character** identifies the file type (important for exams!):

| `ls -l` Char | File Type | `stat()` Macro | Description & Example |
|---|---|---|---|
| `-` | **Regular File** | `S_ISREG` | Text or binary (`main.c`, `a.out`) |
| `d` | **Directory** | `S_ISDIR` | Maps filenames → inode numbers (`/home/user`) |
| `l` | **Symbolic Link** | `S_ISLNK` | Pointer storing a path to another file (`ln -s`) |
| `c` | **Character Device** | `S_ISCHR` | Byte-stream hardware (`/dev/tty`, `/dev/null`) |
| `b` | **Block Device** | `S_ISBLK` | Fixed-block random-access hardware (`/dev/sda`) |
| `p` | **FIFO / Named Pipe** | `S_ISFIFO` | Persistent named IPC pipe (`mkfifo myfifo`) |
| `s` | **Unix Domain Socket** | `S_ISSOCK` | Bidirectional local IPC endpoint (`/var/run/docker.sock`) |

---

## 2. Hard Links vs Soft (Symbolic) Links (High Exam Weight!)

| Feature | Hard Link (`ln src dst` / `link()`) | Soft / Symbolic Link (`ln -s src dst` / `symlink()`) |
|---|---|---|
| **Inode Number** | **Same inode** as original file | **Different inode** (holds target's *path string*) |
| **If original is deleted (`unlink`)** | File data **stays intact** until link count hits `0` | Becomes a **broken / dangling link**! |
| **Can link directories?** | Generally **No** (risks cycles) | **Yes** |
| **Cross different filesystems?** | **No** (same partition only) | **Yes** |

---

## 3. IPC (Inter-Process Communication) Overview

Because processes have **isolated virtual address spaces**, they cannot read each other's variables directly. IPC provides OS-mediated channels:

| Mechanism | Related Only or Any Process? | Data Flow | Speed / Copy Overhead |
|---|---|---|---|
| **Unnamed Pipe (`pipe`)** | **Related** (parent-child / siblings) | One-way (half-duplex) | Kernel buffer copy |
| **FIFO (`mkfifo`)** | **Any** (even unrelated) | One-way per FIFO | Kernel buffer copy |
| **Message Queue** | Any | Structured messages w/ priority | Kernel buffer copy |
| **Shared Memory** | Any | Direct RAM read/write | **Fastest** (zero kernel copy per transfer; needs synchronization!) |
| **Semaphore** | Threads or Any Process | Synchronization only (no data payload) | Kernel / shared atomic ops |
| **Socket** | Any (same machine or network) | Two-way (full-duplex) | Kernel network/socket buffer |

---

## 4. Unnamed Pipe (`pipe()`) — Internals, 2-Pipe Duplex & Shell Pipeline

- `pipe(fd)` creates an in-kernel FIFO ring buffer (`PIPE_BUF` guaranteed atomic writes $\le 4096$ bytes on Linux).
- **One pipe is strictly half-duplex (one-way).** For two-way parent ↔ child chat, create **two pipes** (one for P→C, one for C→P) — using one pipe for both causes a process to read back its own messages!

### Real Shell Pipeline Example: Implementing `ls | wc -l` in C!
```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int pfd[2];
    if (pipe(pfd) == -1) { perror("pipe"); return 1; }

    if (fork() == 0) {
        // Child 1: runs `ls` with stdout -> pfd[1]
        close(pfd[0]);
        dup2(pfd[1], STDOUT_FILENO);
        close(pfd[1]);
        execlp("ls", "ls", (char *)NULL);
        perror("execlp ls");
        _exit(127);
    }

    if (fork() == 0) {
        // Child 2: runs `wc -l` with stdin <- pfd[0]
        close(pfd[1]);
        dup2(pfd[0], STDIN_FILENO);
        close(pfd[0]);
        execlp("wc", "wc", "-l", (char *)NULL);
        perror("execlp wc");
        _exit(127);
    }

    // Parent closes BOTH pipe ends so Child 2 actually receives EOF when `ls` finishes!
    close(pfd[0]);
    close(pfd[1]);
    wait(NULL);
    wait(NULL);
    return 0;
}
```

---

## 5. FIFO (Named Pipe) — `mkfifo()`

A **FIFO** creates a special directory entry on disk (`p` in `ls -l`), allowing **completely unrelated processes** to exchange byte streams via `open()`, `read()`, `write()`. (Data still flows through kernel RAM, NOT written to disk blocks!)

### Crucial FIFO Blocking Rules (Exam Favorite!)
- Calling `open(fifo, O_RDONLY)` **blocks** until another process opens the same FIFO for writing (`O_WRONLY`) — unless `O_NONBLOCK` is passed!
- Calling `open(fifo, O_WRONLY)` **blocks** until another process opens it for reading.
- Do **not** let the writer `unlink()` the FIFO before the reader opens it, or the reader gets `ENOENT`! Let the reader (or a cleanup step) `unlink()` after finishing.

### Fixed FIFO Writer (`fifo_writer.c`)
```c
#include <stdio.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <unistd.h>
#include <string.h>
#include <errno.h>

int main(void) {
    const char *fifo_path = "/tmp/myfifo";

    if (mkfifo(fifo_path, 0666) == -1 && errno != EEXIST) {
        perror("mkfifo");
        return 1;
    }

    printf("Writer: waiting for a reader to open FIFO...\n");
    int fd = open(fifo_path, O_WRONLY);
    if (fd == -1) { perror("open write"); return 1; }

    const char *msg = "Hello from FIFO writer!";
    if (write(fd, msg, strlen(msg)) == -1) {
        perror("write");
    } else {
        printf("Writer sent: %s\n", msg);
    }

    close(fd);   // Reader sees EOF after writer closes fd!
    return 0;
}
```

### Fixed FIFO Reader (`fifo_reader.c`)
```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    const char *fifo_path = "/tmp/myfifo";

    int fd = open(fifo_path, O_RDONLY);
    if (fd == -1) { perror("open read"); return 1; }

    char buf[128];
    ssize_t n = read(fd, buf, sizeof(buf) - 1);
    if (n > 0) {
        buf[n] = '\0';   // Safe null-termination!
        printf("Reader received: %s\n", buf);
    } else if (n == -1) {
        perror("read");
    }

    close(fd);
    unlink(fifo_path);   // Remove FIFO file after communication finishes
    return 0;
}
```

---

## 6. Viva Questions & Answers

1. **What is the difference between a hard link and a symbolic (soft) link?**  
   A hard link shares the exact same inode as the target file (so deleting one link leaves data accessible via remaining links, cannot cross filesystems). A symbolic link is a separate inode storing a path string to the target (becomes broken/dangling if the target is deleted, can link directories and cross filesystems).

2. **Why can't an unnamed `pipe()` connect two completely unrelated programs?**  
   Because an unnamed pipe exists only via open file descriptors in the kernel and has no filesystem pathname; only processes sharing ancestry (`fork()`) inherit those descriptors. Unrelated processes must use a Named Pipe (FIFO).

3. **Why does `open("myfifo", O_RDONLY)` appear to hang when you run the reader alone?**  
   By default, opening a FIFO for reading blocks until a writer opens the same FIFO for writing (and vice-versa), synchronizing the start of data transfer.

4. **How do you implement full-duplex (two-way) communication using unnamed pipes?**  
   By creating **two** separate pipes (`p1[2]` for Parent→Child, `p2[2]` for Child→Parent) and closing the unused ends in each process.

5. **In `ls | wc -l`, why MUST the parent shell close both `pfd[0]` and `pfd[1]`?**  
   If the parent keeps `pfd[1]` (write end) open, `wc -l` will never receive `EOF` even after `ls` finishes and exits, causing the pipeline to deadlock forever.

---

## 7. Quick Revision Cheat Sheet

- **`ls -l` types:** `-` file, `d` dir, `l` symlink, `c` char dev, `b` block dev, `p` FIFO, `s` socket.
- **Pipe vs FIFO:** `pipe()` = unnamed, related processes only; `mkfifo()` = named path on disk, unrelated processes OK.
- **Two-way IPC:** Requires **2 pipes** (1 pipe = 1 direction).
- **FIFO cleanup:** `unlink(fifo_path)` after reader finishes.
