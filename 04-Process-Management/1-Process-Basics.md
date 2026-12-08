# 1. Process Basics & Memory Layout

## 1. Program vs Process vs Thread

| Concept | What It Is | Where It Lives |
|---|---|---|
| **Program** | Passive executable file (`a.out`, `hello.exe`) with compiled code & metadata | On **Disk** (SSD/HDD) |
| **Process** | An active **running instance** of a program with its own private virtual address space, registers, and OS resources | In **RAM** + OS Kernel tables |
| **Thread** | Lightweight unit of execution *inside* a process; shares the process's Code, Data, and Heap, while keeping its own Stack & Registers | Inside a **Process** |

One program (e.g., `chrome`) can run as multiple separate **processes** simultaneously, and each process can contain multiple **threads**.

---

## 2. Virtual Memory Layout of a C Process (Exam Favorite!)

When the OS loads a C executable into memory, it sets up a standard address space layout:

```
High Address (e.g., 0x7fff...)
+---------------------------------------+
| Command-Line Args (argc/argv) & Env   |
+---------------------------------------+
| Stack                                 |  <-- Local variables, parameters, return addresses
|   │  (grows downward toward Heap)     |      (auto-managed per function call)
|   ▼                                   |
|                                       |
|   ▲                                   |
|   │  (grows upward toward Stack)      |
| Heap                                  |  <-- malloc(), calloc(), realloc()
+---------------------------------------+      (managed manually until free())
| BSS (Uninitialized Data)              |  <-- Uninitialized / 0-init globals & statics
+---------------------------------------+      (OS zeroes it before main(); takes NO space on disk!)
| Data (Initialized Data)               |  <-- Initialized globals & statics (int g = 5;)
+---------------------------------------+
| Text (Code) + Read-Only Data (.rodata)|  <-- Compiled machine instructions & string literals ("Hi")
+---------------------------------------+      (Read-Only; shared across processes)
Low Address (e.g., 0x00400000)
```

### Variable-to-Segment Mapping Table (Frequently Tested!)
Where does each C variable live?

| C Code Example | Memory Segment |
|---|---|
| `int g = 10;` (global) | **Initialized Data** |
| `int u;` (global, uninitialized) | **BSS** (automatically `0`) |
| `static int s1 = 5;` (local or global) | **Initialized Data** |
| `static int s2;` (local or global) | **BSS** (automatically `0`) |
| `int local = 3;` (inside a function) | **Stack** |
| `int *p = malloc(16);` | `p` is on **Stack**; allocated 16 bytes live on **Heap** |
| `char *str = "Hello";` | `str` is on **Stack**; `"Hello"` literal lives in **Read-Only Data (`.rodata` / Text)** |

---

## 3. The Process Control Block (PCB)

The OS kernel tracks every process using a data structure called the **Process Control Block (PCB)** (in Linux kernel: `struct task_struct`), which holds:
- **Process ID (`PID`)** and **Parent PID (`PPID`)**
- **Process State** (`Ready`, `Running`, `Blocked`, `Zombie`, etc.)
- **CPU State** (Program Counter, Stack Pointer, CPU Registers — saved during context switches!)
- **Memory Management Info** (Page tables / segment limits)
- **Open File Descriptor Table** (`0` stdin, `1` stdout, `2` stderr, opened files)
- **Credentials & Scheduling Priority** (`UID`, `GID`, nice value)

---

## 4. Process States & Context Switching

```
                admitted                  scheduled (CPU assigned)
  [ New ] ────────────────▶ [ Ready ] ◀───────────────────────────▶ [ Running ]
                               ▲         preempted / time quantum      │   │
                               │                                       │   │ exit() /
                   I/O or      │                                  I/O  │   │ signal
                   event done  └─────── [ Waiting / Blocked ] ◀────────┘   ▼
                                                                    [ Terminated ]
```
*(Plus Linux-specific states visible in `ps`: `R` Running/Runnable, `S` Interruptible Sleep, `D` Uninterruptible Sleep, `T` Stopped, `Z` Zombie.)*

**Context Switch:** When the OS switches the CPU from Process A to Process B, it saves Process A's registers and Program Counter into Process A's PCB, loads Process B's PCB state, and switches virtual memory mappings.

---

## 5. `getpid()`, `getppid()`, and Environment Variables (POSIX/UNIX)

On POSIX systems (Linux, macOS, WSL), `<unistd.h>` provides `pid_t getpid(void)` and `pid_t getppid(void)`.  
*(Note: Windows MSVC does not have `getppid()` or `<unistd.h>`; Windows uses `_getpid()` in `<process.h>` or Win32 `GetCurrentProcessId()`. All Process Management chapters in Modules 04–07 target POSIX/UNIX/Linux.)*

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    printf("My PID (pid_t)   = %d\n", (int)getpid());
    printf("Parent PPID      = %d\n", (int)getppid());   // usually your shell (bash/zsh)

    const char *user = getenv("USER");
    printf("Current USER env = %s\n", user ? user : "unknown");
    return 0;
}
```

---

## 6. Process vs Thread Comparison

| Dimension | Process | Thread |
|---|---|---|
| **Address Space** | Isolated (separate virtual memory) | **Shared** (same Text, Data, Heap, FDs) |
| **Stack** | Private stack | **Own private stack** & registers per thread |
| **Creation / Context Switch** | Slower (heavyweight — needs new page tables/PCB) | **Fast** (lightweight — same memory space) |
| **Communication** | Needs IPC (`pipe`, `shm`, `socket`) | Direct via shared global/heap variables (**needs mutex/semaphore!**) |
| **Fault Isolation** | High — one crash doesn't kill other processes | Low — a segfault in one thread kills the whole process |

---

## 7. Viva Questions & Answers

1. **What is the difference between a program and a process?**  
   A program is a passive binary executable stored on disk. A process is an active instance of that program loaded into RAM with its own virtual address space, execution context, and PCB.

2. **Why do uninitialized global/static variables go into the BSS segment instead of Data?**  
   Because all BSS variables start as zero, the executable file on disk only stores the *size* of BSS rather than wasting disk space storing thousands of zero bytes; the OS zero-fills BSS at load time.

3. **What does a Process Control Block (PCB) store?**  
   The kernel's per-process metadata: PID, PPID, process state, saved CPU registers/PC, memory page tables, scheduling priority, and open file descriptor table.

4. **Which segment stores `malloc()` memory vs local variables?**  
   `malloc()` allocates memory on the **Heap** (grows upward, manual `free`), while local variables live on the **Stack** (grows downward, auto-freed on return).

5. **Why is context switching faster between threads of the same process than between two processes?**  
   Threads share the same virtual address space (page tables/memory map), whereas switching processes requires updating memory-management mappings and flushing TLB entries.

---

## 8. Quick Revision Cheat Sheet

- **Memory Order (Low → High):** `Text (.rodata)` → `Data` → `BSS` → `Heap ↑` ... `Stack ↓` → `Args/Env`.
- **Globals/Statics:** Initialized → `Data`; Uninitialized → `BSS` (`0`).
- **Locals:** `Stack`; `malloc` → `Heap`; `"literal"` → `.rodata`.
- **`getpid()`** = own PID; **`getppid()`** = parent PID (from `<unistd.h>`).
- **Threads** share Heap/Globals/FDs, keep private Stack/Registers.
