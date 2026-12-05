# 1. Unix Special Files and IPC (pipe, FIFO)

## What are Unix Special Files?

In Unix/Linux, **everything is a file**. Even things that are not regular files (like keyboard, screen, serial ports, pipes) are treated as files.

### Types of Special Files:

| Type | Description | Example |
|------|-------------|---------|
| **Regular File** | Normal text or binary file | `document.txt`, `program.c` |
| **Directory File** | Contains list of other files | `/home/user/` |
| **Device File** | Represents hardware devices | `/dev/sda`, `/dev/tty` |
| **FIFO / Named Pipe** | Special file for IPC | `myfifo` |
| **Socket File** | Network communication | `/tmp/socket.sock` |

Device files are usually inside `/dev/` directory.

---

## What is IPC?

**IPC (Inter-Process Communication)** is a way for two or more processes to talk to each other and share data.

Processes can run on the same computer and need to exchange messages, share memory, or synchronize their work.

### Why do we need IPC?

- One process may need data from another process.
- A parent process may need results from its child process.
- Multiple programs working together (like shell commands `ls | grep`).

---

## Common IPC Mechanisms in Unix

| Mechanism | Description |
|-----------|-------------|
| Pipe (`|`) | One-way communication between related processes |
| FIFO (Named Pipe) | One-way communication between any processes |
| Message Queue | Messages stored in a queue |
| Shared Memory | Fastest; processes share same memory area |
| Semaphore | Synchronization between processes |
| Socket | Communication over network |

---

## pipe() — Unnamed Pipe

A **pipe** is the simplest IPC mechanism. It allows one-way communication between two related processes (usually parent and child created by `fork()`).

### Syntax:
```c
#include <unistd.h>

int pipe(int fd[2]);
```

- `fd[0]`: Read end of the pipe.
- `fd[1]`: Write end of the pipe.

Data written to `fd[1]` can be read from `fd[0]`. It is FIFO (First In, First Out).

### Return Value:
- `0` on success.
- `-1` on failure.

---

## Example Code: pipe() between Parent and Child

```c
#include <stdio.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd[2];
    pid_t pid;
    char write_msg[] = "Hello from parent!";
    char read_msg[100];

    // Create pipe
    if (pipe(fd) == -1) {
        printf("Pipe failed!\n");
        return 1;
    }

    pid = fork();

    if (pid == 0) {
        // Child process: read from pipe
        close(fd[1]);  // close write end
        read(fd[0], read_msg, sizeof(read_msg));
        printf("Child received: %s\n", read_msg);
        close(fd[0]);
    } else {
        // Parent process: write to pipe
        close(fd[0]);  // close read end
        write(fd[1], write_msg, strlen(write_msg) + 1);
        printf("Parent sent: %s\n", write_msg);
        close(fd[1]);
    }

    return 0;
}
```

### Output:
```
Parent sent: Hello from parent!
Child received: Hello from parent!
```

---

## FIFO — Named Pipe

A **FIFO** (First In, First Out) is also called a **named pipe**.  
Unlike `pipe()`, which exists only in memory and works between related processes, a FIFO is a **special file on disk**. Any process can open it by name, even if they are not related (not parent-child).

---

## Creating a FIFO using mkfifo

### Command line:
```bash
mkfifo myfifo
```

### In C program:
```c
#include <sys/stat.h>
#include <sys/types.h>

int mkfifo(const char *pathname, mode_t mode);
```

### Example Code: FIFO Writer

```c
#include <stdio.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <sys/types.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd;
    char *fifo_path = "myfifo";
    char *msg = "Hello from FIFO writer!";

    // Create FIFO file
    mkfifo(fifo_path, 0666);

    // Open FIFO for writing
    fd = open(fifo_path, O_WRONLY);
    write(fd, msg, strlen(msg) + 1);
    printf("Writer sent: %s\n", msg);

    close(fd);
    unlink(fifo_path);  // remove FIFO file

    return 0;
}
```

### Example Code: FIFO Reader

```c
#include <stdio.h>
#include <fcntl.h>
#include <sys/stat.h>
#include <sys/types.h>
#include <unistd.h>

int main() {
    int fd;
    char *fifo_path = "myfifo";
    char buf[100];

    // Open FIFO for reading (blocks until writer opens)
    fd = open(fifo_path, O_RDONLY);
    read(fd, buf, sizeof(buf));
    printf("Reader received: %s\n", buf);

    close(fd);
    return 0;
}
```

**Note:** You must run the writer and reader in separate terminals. The reader blocks until a writer opens the FIFO, and vice versa.

---

## Difference between pipe() and FIFO

| pipe() | FIFO (Named Pipe) |
|--------|-------------------|
| No name on disk | Has a name on disk (special file) |
| Works between related processes | Works between unrelated processes |
| Created with `pipe()` system call | Created with `mkfifo()` command or call |
| Exists only while process runs | Exists until deleted with `unlink()` or `rm` |

---

## Key Points for Exam

- Unix treats everything as a file, including devices and pipes.
- IPC = processes talking to each other.
- `pipe()` creates an unnamed pipe for related processes.
- `fd[0]` = read end, `fd[1]` = write end.
- FIFO is a named pipe — works between unrelated processes.
- `mkfifo()` creates a FIFO file on disk.
- FIFO must be removed using `unlink()` or `rm`.

---

## Common Mistakes by Beginners

1. **Forgetting to close unused pipe ends** — causes deadlock or resource leak.
2. **Reading from write end or writing to read end** — causes error.
3. **Not using `fork()` before `pipe()`** — pipe won't work between unrelated processes (use FIFO instead).
4. **Forgetting to null-terminate string after `read()`.**
5. **Reader blocks forever if no writer opens the FIFO.**

---

## Real World Use in Software Engineering

- **Shell pipes:** `ls | grep ".c"` uses pipe internally.
- **Client-server communication:** Simple local messaging using FIFO.
- **Logging:** Multiple programs write logs to a named pipe, one logger reads them.
- **Data streaming:** Audio/video data passed between processes using pipes.

---

## Viva Questions

1. What is a file descriptor?
2. What is IPC and why is it needed?
3. What is the difference between `pipe()` and FIFO?
4. What are `fd[0]` and `fd[1]` in `pipe()`?
5. Can `pipe()` be used between unrelated processes?

---

## Quick Revision

- Everything is a file in Unix.
- IPC = inter-process communication.
- `pipe(fd[2])`: fd[0]=read, fd[1]=write.
- Pipe works between related processes (parent-child).
- FIFO = named pipe, works between unrelated processes.
- `mkfifo()` creates named pipe; `unlink()` removes it.
