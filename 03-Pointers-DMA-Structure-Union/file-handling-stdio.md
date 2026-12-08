# Standard C File Handling (`<stdio.h>` — `FILE *`)

*(Note: This chapter covers portable **Standard C library** file I/O using `FILE *`. Low-level POSIX/UNIX file descriptors (`open`, `read`, `write`) are covered in Module 05.)*

## 1. Why File Handling?

Variables in RAM vanish when your program exits. **Files** let programs persist data on disk across runs. Standard C accesses files through a buffered stream pointer `FILE *` defined in `<stdio.h>`.

```
Your C Code  ──fprintf / fwrite──▶  [ User-Space Stdio Buffer ]  ──OS write()──▶  Disk File
                                     (reduces slow syscalls!)
```

---

## 2. File Opening Modes (`fopen`) — Exam Cheat Table

```c
FILE *fp = fopen("data.txt", "r");
if (fp == NULL) {
    perror("fopen failed");
    return 1;
}
```

| Mode | Meaning | File Exists? | File Missing? | Read/Write Rules |
|---|---|---|---|---|
| `"r"` | Read text | Opens at start | Returns **`NULL`** | Read only |
| `"w"` | Write text | **Erases (truncates) existing content!** | **Creates** new file | Write only |
| `"a"` | Append text | Preserves content; writes at end | **Creates** new file | Write only (always appends at EOF) |
| `"r+"` | Read & Write | Opens at start (preserves content) | Returns **`NULL`** | Read & Write |
| `"w+"` | Write & Read | **Erases existing content!** | **Creates** new file | Read & Write |
| `"a+"` | Append & Read | Preserves content | **Creates** new file | Reads from start/seek, writes **always at EOF** |
| `"rb"`, `"wb"`, `"ab"` | Binary modes | Same as above, without `\n` ↔ `\r\n` text translation on Windows | Same | Required for `struct`s, images, raw data |

---

## 3. Text I/O Functions & The Classic `EOF` Bug

| Function | Purpose |
|---|---|
| `fgetc(fp)` / `fputc(ch, fp)` | Read / write a single character (`fgetc` returns `int`!) |
| `fgets(buf, n, fp)` / `fputs(s, fp)` | Read / write a whole line safely |
| `fprintf(fp, ...)` / `fscanf(fp, ...)` | Formatted text write / read (like `printf`/`scanf` into a file) |

### Two Huge Exam Traps in Text Reading

1. **Always store `fgetc(fp)` in an `int`, NEVER `char`!**
   ```c
   int ch;   // MUST be int! EOF is usually -1, which collides with char 0xFF (255) on unsigned/signed char!
   while ((ch = fgetc(fp)) != EOF) {
       putchar(ch);
   }
   ```
2. **Never write `while (!feof(fp))`!**
   `feof(fp)` only becomes true *after* a read operation actually tries and fails past EOF — so `while (!feof(fp))` runs **one extra garbage iteration** at the end! Always loop directly on the read function's return value (`fgetc != EOF`, `fgets != NULL`, `fscanf == expected_count`).

---

## 4. Binary File I/O (`fread` / `fwrite`) & Random Access (`fseek` / `ftell`)

Binary mode writes exact in-memory bytes (like a `struct` array) without converting numbers to ASCII text.

### Syntax
```c
size_t fwrite(const void *ptr, size_t size, size_t count, FILE *fp);
size_t fread(void *ptr, size_t size, size_t count, FILE *fp);
int fseek(FILE *fp, long offset, int whence);   // whence: SEEK_SET, SEEK_CUR, SEEK_END
long ftell(FILE *fp);                            // current byte offset from start
void rewind(FILE *fp);                           // jumps back to offset 0 and clears error flags
```

### Example: Save & Read Struct Records + Jump to 2nd Record with `fseek`
```c
#include <stdio.h>

typedef struct {
    int id;
    float marks;
} Record;

int main(void) {
    Record list[2] = {{101, 88.5f}, {102, 94.0f}};

    // 1. Write 2 structs in binary mode
    FILE *fp = fopen("records.dat", "wb");
    if (!fp) { perror("fopen wb"); return 1; }
    fwrite(list, sizeof(Record), 2, fp);
    fclose(fp);

    // 2. Random access: jump straight to index 1 (2nd record)
    fp = fopen("records.dat", "rb");
    if (!fp) { perror("fopen rb"); return 1; }

    fseek(fp, 1 * (long)sizeof(Record), SEEK_SET);   // skip 1st struct
    Record r;
    if (fread(&r, sizeof(Record), 1, fp) == 1) {
        printf("2nd Record -> ID: %d, Marks: %.2f\n", r.id, r.marks);
    }

    // 3. Check total file size using SEEK_END + ftell
    fseek(fp, 0, SEEK_END);
    printf("File size = %ld bytes\n", ftell(fp));

    fclose(fp);
    return 0;
}
```

---

## 5. Standard `FILE *` vs POSIX System Calls (`open`/`read`/`write`)

| Feature | Standard C (`fopen`, `fread`, `fprintf`) | POSIX Syscalls (`open`, `read`, `write`) |
|---|---|---|
| **Portability** | Works everywhere (Windows, Linux, macOS, Embedded) | UNIX / Linux / POSIX only |
| **Handle Type** | `FILE *` stream pointer | `int` file descriptor (`fd`) |
| **Buffering** | **Buffered in user space** (faster for small reads/writes) | **Unbuffered** (direct kernel transition each call) |
| **Formatting** | Built-in (`fprintf`, `fscanf`, `fgets`) | Raw bytes only |
| **OS Control** | Limited | Full (`fcntl`, `dup2`, `select`, permissions `0644`, `O_NONBLOCK`) |

---

## 6. Viva Questions & Answers

1. **What is the difference between `"w"` and `"a"` modes in `fopen()`?**  
   Both create the file if missing, but `"w"` erases all existing contents (truncates to 0 bytes), while `"a"` keeps existing contents and writes new data at the end.

2. **Why must `fgetc()` return value be stored in `int` instead of `char`?**  
   `fgetc()` returns every possible `unsigned char` (`0..255`) plus `EOF` (`-1`). A `char` cannot distinguish `-1` (`EOF`) from valid byte `0xFF` (255), causing premature loop exit or infinite loops.

3. **Why is `while (!feof(fp))` considered a bug in C?**  
   Because `feof()` only becomes non-zero *after* an attempted read fails at EOF, causing the loop body to execute one extra time on stale/unmodified data. Always test the return value of `fgetc`, `fgets`, or `fscanf` directly.

4. **What do `fseek(fp, 0, SEEK_END)` followed by `ftell(fp)` compute?**  
   In binary mode (`"rb"`), moving to `SEEK_END` and calling `ftell()` gives the exact size of the file in bytes.

5. **What is the difference between `fprintf` and `fwrite`?**  
   `fprintf` formats data into human-readable ASCII text (e.g., `101` takes 3 text bytes `'1','0','1'`). `fwrite` dumps raw binary memory bytes (e.g., `int 101` always takes `sizeof(int) == 4` bytes).

---

## 7. Quick Revision Cheat Sheet

- **Check open:** `if (fp == NULL)` → always `fclose(fp);`.
- **Safe read loop:** `while ((ch = fgetc(fp)) != EOF)` (use `int ch`, NOT `while (!feof(fp))`).
- **Modes:** `"r"` (must exist), `"w"` (wipes!), `"a"` (appends), add `b` (`"rb"`, `"wb"`) for binary.
- **Random access:** `fseek(fp, offset, SEEK_SET | SEEK_CUR | SEEK_END)`, `ftell(fp)`, `rewind(fp)`.
- **Remember:** `fflush(fp)` forces buffered output to disk immediately.
