# 2. read() and write() System Calls

## What are read() and write()?

These are **low-level system calls** to read data from or write data to a file using a file descriptor.

Unlike `fread()`/`fwrite()` (which are library functions with buffering), `read()` and `write()` talk directly to the operating system kernel.

---

## read() System Call

Reads data from a file descriptor into a buffer.

### Syntax:
```c
#include <unistd.h>

ssize_t read(int fd, void *buffer, size_t count);
```

- `fd`: file descriptor returned by `open()`.
- `buffer`: memory where data will be stored.
- `count`: maximum number of bytes to read.

### Return Value:
- Number of bytes actually read (positive).
- `0` if end of file (EOF) reached.
- `-1` if error occurred.

---

## write() System Call

Writes data from a buffer to a file descriptor.

### Syntax:
```c
#include <unistd.h>

ssize_t write(int fd, const void *buffer, size_t count);
```

- `fd`: file descriptor.
- `buffer`: data to write.
- `count`: number of bytes to write.

### Return Value:
- Number of bytes actually written (positive).
- `-1` if error occurred.

---

## Example Code: Write and Read a File

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>

int main() {
    int fd;
    char write_buf[] = "Hello, this is low-level file I/O!";
    char read_buf[100];

    // Open file for writing and reading
    fd = open("demo.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    // Write to file
    ssize_t w = write(fd, write_buf, strlen(write_buf));
    printf("Written %ld bytes\n", (long)w);

    close(fd);

    // Open again for reading
    fd = open("demo.txt", O_RDONLY);
    if (fd == -1) {
        perror("open failed");
        return 1;
    }

    // Read from file
    ssize_t r = read(fd, read_buf, sizeof(read_buf) - 1);
    if (r == -1) {
        perror("read failed");
        close(fd);
        return 1;
    }

    read_buf[r] = '\0';   // null terminate
    printf("Read %ld bytes: %s\n", (long)r, read_buf);

    close(fd);
    return 0;
}
```

### Output:
```
Written 35 bytes
Read 35 bytes: Hello, this is low-level file I/O!
```

---

## Difference between read()/write() and fread()/fwrite()

| read()/write() | fread()/fwrite() |
|----------------|------------------|
| System calls (talk to kernel) | Library functions (stdio) |
| Work with file descriptors | Work with FILE* pointers |
| No built-in buffering | Have built-in buffering |
| Return bytes read/written | Return items read/written |
| Lower level, faster | Higher level, easier |

---

## Key Points for Exam

- `read()` reads bytes from a file descriptor into a buffer.
- `write()` writes bytes from a buffer to a file descriptor.
- Both return number of bytes transferred, `0` for EOF (read), or `-1` for error.
- `read()` returns `0` when end of file is reached.
- Always check return values for errors.
- Header: `<unistd.h>`.

---

## Common Mistakes by Beginners

1. Not leaving space for null terminator `\0` when reading text.
2. Assuming `read()` always reads the full requested count — it may return fewer bytes.
3. Forgetting to check if `read()` returned `-1`.
4. Using `read()`/`write()` on a closed file descriptor.

---

## Real World Use in Software Engineering

- Network programming: `read()`/`write()` are used on socket file descriptors.
- File copying utilities: read chunks from one file, write to another.
- Device drivers: read/write to hardware devices through file descriptors.
- Loggers: write log entries directly to file descriptors for speed.

---

## Viva Questions

1. What is the difference between `read()` and `fread()`?
2. What does `read()` return when end of file is reached?
3. Can `write()` write fewer bytes than requested? Yes or No?
4. Which header file is needed for `read()` and `write()`?
5. What is a buffer in context of `read()`?

---

## Quick Revision

- `read(fd, buffer, count)` — read bytes from file.
- `write(fd, buffer, count)` — write bytes to file.
- Return: bytes transferred, `0` = EOF, `-1` = error.
- Low-level, direct kernel access.
- Header: `<unistd.h>`.
