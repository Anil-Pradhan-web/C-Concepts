# 2. Debugging with GDB

**GDB (GNU Debugger)** is a tool that lets you run your program step by step, pause it, inspect variables, and find exactly where it crashes.

It is essential when you get a **Segmentation Fault** and have no idea which line caused it.

---

## Compile with Debug Info

To use GDB effectively, compile with the `-g` flag:

```bash
gcc -g program.c -o program
```

The `-g` flag adds debugging information so GDB can show line numbers and variable names.

---

## Common GDB Commands

| Command | What it does |
|---------|--------------|
| `gdb ./program` | Start GDB with your program |
| `run` or `r` | Start running the program |
| `break 10` or `b 10` | Set breakpoint at line 10 |
| `break main` | Set breakpoint at `main()` function |
| `continue` or `c` | Continue running until next breakpoint |
| `next` or `n` | Execute next line (step over) |
| `step` or `s` | Step into a function |
| `print x` or `p x` | Print value of variable `x` |
| `info locals` | Show all local variables |
| `backtrace` or `bt` | Show function call stack (where crash happened) |
| `quit` or `q` | Exit GDB |

---

## Example Code: Segmentation Fault

```c
#include <stdio.h>

int main() {
    int *ptr = NULL;
    printf("Value: %d\n", *ptr);  // Crash here!
    return 0;
}
```

Compile and debug:

```bash
gcc -g crash.c -o crash
gdb ./crash
```

Inside GDB:
```
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x00000000 in main () at crash.c:6
6	        printf("Value: %d\n", *ptr);
(gdb) print ptr
$1 = (int *) 0x0
(gdb) quit
```

GDB tells you exactly: line 6, pointer is NULL.

---

## Debugging a Loop

```c
#include <stdio.h>

int main() {
    int i;
    for (i = 0; i <= 5; i++) {
        printf("i = %d\n", i);
    }
    return 0;
}
```

In GDB:
```
(gdb) break 6
(gdb) run
(gdb) print i
(gdb) next
(gdb) print i
(gdb) continue
```

---

## Key Points for Interview

- Compile with `-g` to enable GDB.
- `run` starts the program.
- `break` pauses at a specific line or function.
- `next` goes line by line; `step` enters functions.
- `print` shows variable values.
- `backtrace` shows which functions were called before crash.
- GDB works on Linux/Unix. Windows users can use Visual Studio debugger or GDB via MinGW.

---

## Common Mistakes

1. Running GDB on a program compiled without `-g` — line numbers won't show.
2. Setting breakpoint after `run` — program already finished.
3. Forgetting to remove breakpoints before `quit` — not a problem, but good practice.

---

## Real World Use

- Backend developers use GDB to debug server crashes in production-like environments.
- Embedded engineers use GDB with JTAG to debug hardware-target code.
- Security researchers use GDB to analyze buffer overflows and exploits.

---

## Viva Questions

1. What is the purpose of the `-g` flag in gcc?
2. Which GDB command shows the call stack at crash time?
3. Difference between `next` and `step`?
4. How do you set a breakpoint at `main()`?
5. What does `print` do in GDB?

---

## Quick Revision

- Compile: `gcc -g program.c -o program`
- Start: `gdb ./program`
- `run` = start, `break` = pause, `next` = next line, `print` = show variable, `backtrace` = call stack.
- GDB finds exact crash line for segmentation faults.
