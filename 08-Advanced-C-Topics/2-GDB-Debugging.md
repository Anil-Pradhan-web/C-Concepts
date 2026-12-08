# 2. Debugging C Programs with GDB

## 1. Compiling for GDB (`-g -O0`)

To inspect variable names, source lines, and stack frames inside **GDB (GNU Debugger)**, compile with `-g` (embeds DWARF debug symbols) and `-O0` (disables optimizations so variables aren't optimized away):

```bash
gcc -g -O0 -Wall -Wextra crash.c -o crash
gdb ./crash
```

---

## 2. Essential GDB Commands Cheat Sheet

| Command (Short) | Action |
|---|---|
| `run [args]` (`r`) | Start execution (optionally passing command-line arguments to `argv`) |
| `break 15` (`b 15`) / `b func` | Set breakpoint at line 15 or function entry |
| `info breakpoints` (`i b`) | List all active breakpoints |
| `delete 1` (`d 1`) | Delete breakpoint #1 |
| `next` (`n`) | **Step Over** (runs whole function call as 1 step) |
| `step` (`s`) | **Step Into** (enters inside the called function) |
| `finish` | Run until the current function returns |
| `continue` (`c`) | Resume until next breakpoint or crash |
| `print expr` (`p x`) | Print variable/expression value (`p/x x` in hex, `p *arr@5` prints 5 array items!) |
| `watch var` | **Watchpoint:** Pause automatically whenever `var` changes value! |
| `info locals` | Show all local variables in the current stack frame |
| `backtrace` (`bt`) | Print the full **Call Stack** showing how execution reached the current line/crash |
| `frame N` (`f N`) | Switch to stack frame `#N` from `bt` to inspect caller variables |
| `quit` (`q`) | Exit GDB |

---

## 3. Walkthrough: Catching a Segmentation Fault + Examining Stack Frames

```c
// segfault_demo.c
#include <stdio.h>

void write_val(int *p) {
    *p = 99;   // Line 5: CRASH when p == NULL!
}

void helper(int *ptr) {
    write_val(ptr);
}

int main(void) {
    int *p = NULL;
    helper(p);
    return 0;
}
```
Inside GDB:
```
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x000055555555513d in write_val (p=0x0) at segfault_demo.c:5
5           *p = 99;
(gdb) backtrace
#0  0x000055555555513d in write_val (p=0x0) at segfault_demo.c:5
#1  0x0000555555555159 in helper (ptr=0x0) at segfault_demo.c:9
#2  0x0000555555555175 in main () at segfault_demo.c:14
(gdb) print p
$1 = (int *) 0x0
```
In 3 seconds, `bt` shows the exact crash line (`segfault_demo.c:5`), the pointer value (`0x0` = `NULL`), AND the exact call chain (`main` → `helper` → `write_val`)!

---

## 4. Two High-Value Pro Tips (Interview & Lab Savers)

1. **GDB TUI Mode (`layout src` or `gdb -tui ./prog`):** Splits the terminal into a live source-code viewer above and GDB command prompt below!
2. **Debugging Crashes Post-Mortem with Core Dumps:**
   If a server crashes in production, enable core dumps (`ulimit -c unlimited`), then inspect the exact crash snapshot without re-running:
   ```bash
   gdb ./server core
   (gdb) bt
   ```

---

## 5. Viva Questions & Answers

1. **What does the `-g` flag do during `gcc` compilation?**  
   It embeds debugging symbol tables (mapping machine addresses back to source filenames, line numbers, and variable names/types) inside the binary so GDB can inspect them.

2. **What is the difference between `next` (`n`) and `step` (`s`) in GDB?**  
   `next` executes the current line *over* any function calls (stepping straight to the next line in the current function). `step` enters *inside* the called function line-by-line.

3. **Which GDB command immediately shows the chain of function calls leading to a crash?**  
   `backtrace` (`bt`), which prints every stack frame currently on the call stack from the crash site back to `main()`.

4. **What is a watchpoint (`watch x`) vs a breakpoint (`break line`)?**  
   A breakpoint pauses when execution reaches a specific *code location*. A watchpoint pauses whenever a specific *memory variable's value is modified* (invaluable for hunting down unexpected memory corruption!).

5. **Why is `-O0` helpful alongside `-g` when debugging?**  
   Higher optimization flags (`-O2`) inline functions, reorder code, and keep variables only in registers, causing GDB to jump lines or display `<optimized out>` for variables.

---

## 6. Quick Revision Cheat Sheet

- **Compile:** `gcc -g -O0 file.c -o file`.
- **Crash diagnosis:** `gdb ./file` → `run` → `bt` → `frame N` → `print var`.
- **Navigation:** `b` (breakpoint), `n` (step over), `s` (step into), `c` (continue), `finish` (step out).
- **Watch value changes:** `watch my_var` | **Inspect array slice:** `p *arr@10`.
