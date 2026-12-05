# 4. Advanced File I/O (lseek, stat, errno, perror, pipe)

## lseek() — Move File Position

`lseek()` is used to move the read/write position (offset) in a file without reading or writing data.

### Syntax:
```c
#include <unistd.h>
#include <sys/types.h>

off_t lseek(int fd, off_t offset, int whence);
```

### `whence` values:

| Value | Meaning |
|-------|---------|
| `SEEK_SET` | From beginning of file |
| `SEEK_CUR` | From current position |
| `SEEK_END` | From end of file |

### Return Value:
- New file position on success.
- `-1` on error.

---

## stat() and fstat() — Get File Information

`stat()` gives information about a file by name.  
`fstat()` gives information about an already open file descriptor.

### Syntax:
```c
#include <sys/stat.h>

int stat(const char *path, struct stat *buf);
int fstat(int fd, struct stat *buf);
```

### Common fields in `struct stat`:

| Field | Meaning |
|-------|---------|
| `st_size` | File size in bytes |
| `st_mode` | File type and permissions |
| `st_ino` | Inode number |
| `st_mtime` | Last modification time |
| `st_uid` | Owner user ID |
| `st_gid` | Owner group ID |

---

## errno and perror() — Error Handling

When a system call fails, it sets a global variable `errno` to indicate what went wrong.

`perror()` prints a human-readable error message based on `errno`.

### Syntax:
```c
#include <errno.h>
#include <stdio.h>

extern int errno;

void perror(const char *message);
```

### Example:
```c
fd = open("nonexistent.txt", O_RDONLY);
if (fd == -1) {
    perror("open");   // prints: open: No such file or directory
}
```

---

## pipe() — Inter-Process Communication

A **pipe** is a way for two related processes (usually parent and child) to communicate with each other.

### Syntax:
```c
#include <unistd.h>

int pipe(int fd[2]);
```

- `fd[0]`: read end of the pipe.
- `fd[1]`: write end of the pipe.

Data written to `fd[1]` can be read from `fd[0]`. It is FIFO (First In, First Out).

---

## Example Code: lseek + stat + pipe

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>
#include <errno.h>
#include <string.h>

int main() {
    int fd;
    struct stat file_info;
    char buffer[50];

    // Open file
    fd = open("demo.txt", O_RDONLY);
    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    // Get file info with fstat
    if (fstat(fd, &file_info) == -1) {
        perror("fstat failed");
        close(fd);
        return 1;
    }

    printf("File size: %ld bytes\n", (long)file_info.st_size);

    // Use lseek to move to end and find size
    off_t end = lseek(fd, 0, SEEK_END);
    printf("End position (file size via lseek): %ld\n", (long)end);

    // Move back to beginning
    lseek(fd, 0, SEEK_SET);

    // Read first 10 bytes
    ssize_t r = read(fd, buffer, 10);
    if (r == -1) {
        perror("read failed");
        close(fd);
        return 1;
    }
    buffer[r] = '\0';
    printf("First 10 bytes: %s\n", buffer);

    close(fd);

    // Example of pipe
    int pipefd[2];
    if (pipe(pipefd) == -1) {
        perror("pipe failed");
        return 1;
    }

    const char *msg = "Hello through pipe!";
    write(pipefd[1], msg, strlen(msg));

    char read_msg[50];
    read(pipefd[0], read_msg, sizeof(read_msg));
    printf("Received from pipe: %s\n", read_msg);

    close(pipefd[0]);
    close(pipefd[1]);

    return 0;
}
```

### Output:
```
File size: 35 bytes
End position (file size via lseek): 35
First 10 bytes: Hello, th
Received from pipe: Hello through pipe!
```
*(File size depends on what was written to demo.txt earlier)*

---

## Key Points for Exam

- `lseek()` moves file offset without reading/writing.
- `SEEK_SET`, `SEEK_CUR`, `SEEK_END` are position references.
- `stat()` by filename; `fstat()` by file descriptor.
- `st_size` gives file size in bytes.
- `errno` stores error code when system calls fail.
- `perror()` prints readable error message.
- `pipe()` creates one-way communication between processes.
- `pipefd[0]` = read end, `pipefd[1]` = write end.

---

## Common Mistakes by Beginners

1. Forgetting to include `<sys/stat.h>` for `stat`/`fstat`.
2. Not checking return value of `lseek()` — can be `-1`.
3. Using `perror()` without a meaningful message string.
4. Closing wrong end of pipe or closing both ends before reading/writing.
5. Thinking `stat()` works on an open fd — use `fstat()` for that.

---

## Real World Use in Software Engineering

- **lseek:** Database systems jump to specific records without reading whole file.
- **stat:** File managers show file size, permissions, modification date.
- **errno/perror:** Every professional C program checks errors and prints clear messages.
- **pipe:** Shell pipes (`ls | grep txt`) use pipes internally. Parent-child communication in servers.

---

## Viva Questions

1. What is the purpose of `lseek()`?
2. What is the difference between `stat()` and `fstat()`?
3. What does `errno` store?
4. What is the difference between read end and write end of a pipe?
5. Can a pipe be used between unrelated processes? (Generally no, unless using named pipes/FIFOs)

---

## Quick Revision

- `lseek(fd, offset, whence)` — move file position.
- `stat(path, &buf)` / `fstat(fd, &buf)` — file info.
- `errno` = error code; `perror(msg)` = print error.
- `pipe(fd[2])` — fd[0] read, fd[1] write.
- Headers: `<unistd.h>`, `<sys/stat.h>`, `<errno.h>`, `<fcntl.h>`.
