# 1. File Descriptor, open() and close()

## What is a File Descriptor?

A **file descriptor** is just a number (integer) that the operating system gives to your program when you open a file.  
Your program uses this number to read, write, or close that file.

Think of it like a token number at a bank. You get a token, and you use that token for all your work. You don't carry the whole file around — you just carry the token (file descriptor).

---

## Standard File Descriptors

When any C program starts, the operating system already opens three file descriptors for you:

| File Descriptor | Name | What it is |
|-----------------|------|------------|
| `0` | Standard Input (stdin) | Keyboard input |
| `1` | Standard Output (stdout) | Screen output |
| `2` | Standard Error (stderr) | Error messages |

These are already open. You don't need to call `open()` for them.

---

## open() System Call

`open()` is used to open a file and get a file descriptor.

### Syntax:
```c
#include <fcntl.h>

int open(const char *filename, int flags, mode_t mode);
```

### Common Flags:

| Flag | Meaning |
|------|---------|
| `O_RDONLY` | Open for reading only |
| `O_WRONLY` | Open for writing only |
| `O_RDWR` | Open for both reading and writing |
| `O_CREAT` | Create the file if it doesn't exist |
| `O_APPEND` | Append to end of file |
| `O_TRUNC` | Truncate (empty) the file if it exists |

### Return Value:
- Returns a file descriptor (positive integer) on success.
- Returns `-1` if the file cannot be opened.

---

## close() System Call

`close()` is used to close a file descriptor when you are done with the file.

### Syntax:
```c
#include <unistd.h>

int close(int fd);
```

- Returns `0` on success.
- Returns `-1` on failure.

**Important:** Always close files after use. If you don't, the operating system may run out of file descriptors (resource leak).

---

## Example Code: Open, Write, and Close

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd;

    // Open file for writing, create if not exists
    fd = open("test.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);

    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    printf("File opened with file descriptor: %d\n", fd);

    // Close the file
    if (close(fd) == -1) {
        perror("close failed");
        return 1;
    }

    printf("File closed successfully.\n");

    return 0;
}
```

### Output:
```
File opened with file descriptor: 3
File closed successfully.
```
*(Note: File descriptor number starts from 3 because 0, 1, 2 are already taken by stdin, stdout, stderr)*

---

## Key Points for Exam

- File descriptor is an integer handle for an open file.
- Standard descriptors: 0 = stdin, 1 = stdout, 2 = stderr.
- `open()` returns a file descriptor or `-1` on failure.
- `close()` frees the file descriptor.
- Always check if `open()` returned `-1`.
- Header files: `<fcntl.h>` for `open()`, `<unistd.h>` for `close()`.

---

## Common Mistakes by Beginners

1. Forgetting to include `<fcntl.h>` for `open()`.
2. Not checking if `open()` returned `-1` (file not found or permission denied).
3. Forgetting to `close()` the file — causes file descriptor leak.
4. Using wrong flags like `O_RDONLY` when you want to write.

---

## Real World Use in Software Engineering

- Servers open log files using `open()` and write logs with file descriptors.
- Shell redirection (`>`, `<`, `2>`) works by manipulating file descriptors.
- Database systems open many data files simultaneously using descriptors.
- Daemon processes close stdin/stdout/stderr and use their own file descriptors.

---

## Viva Questions

1. What is a file descriptor?
2. What are standard file descriptors 0, 1, and 2?
3. What does `open()` return on success and on failure?
4. Why is it important to call `close()`?
5. Which header file is needed for `open()`?

---

## Quick Revision

- File descriptor = integer handle for open file.
- 0 = stdin, 1 = stdout, 2 = stderr.
- `open(filename, flags, mode)` opens and returns fd.
- `close(fd)` releases the fd.
- Check return value for `-1`.
- Headers: `<fcntl.h>`, `<unistd.h>`.
