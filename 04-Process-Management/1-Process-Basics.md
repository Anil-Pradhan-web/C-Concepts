# 1. Process Basics

## What is a Process?

A **process** is a program in execution. When you run a C program, the operating system loads it into memory and starts executing it. That running instance is called a process.

A program is just a file on disk. A process is that same program running in memory with its own space, resources, and state.

---

## Layout of a Program Image in Main Memory

When a C program runs, its memory is divided into different parts. This is called the **memory layout of a process**.

### Memory Layout (from bottom to top):

| Section | What it stores |
|---------|----------------|
| **Text (Code) Segment** | The compiled machine code of your program. It is read-only. |
| **Data Segment** | Global and static variables that are initialized. |
| **BSS Segment** | Global and static variables that are **not initialized** (start as zero). |
| **Heap** | Memory allocated dynamically using `malloc`, `calloc`, `realloc`. Grows upward. |
| **Stack** | Local variables, function parameters, return addresses. Grows downward. |

### Simple Diagram:

```
High Address
+-------------------+
| Stack             |  <-- Local variables, function calls
| (grows downward)  |
+-------------------+
|                   |
|                   |
|                   |
+-------------------+
| Heap              |  <-- Dynamic memory (malloc/calloc)
| (grows upward)    |
+-------------------+
| BSS               |  <-- Uninitialized global/static
+-------------------+
| Data              |  <-- Initialized global/static
+-------------------+
| Text (Code)       |  <-- Your compiled program code
+-------------------+
Low Address
```

---

## Process State

A process can be in different states during its life:

| State | Meaning |
|-------|---------|
| **New** | Process is being created. |
| **Ready** | Process is waiting to be assigned to CPU. |
| **Running** | Process is being executed by CPU. |
| **Waiting (Blocked)** | Process is waiting for some event (like I/O). |
| **Terminated** | Process has finished execution. |

### Process State Transition:

```
New --> Ready --> Running --> Waiting --> Ready --> Running --> Terminated
```

---

## getpid() and getppid()

Every process has a unique ID called **Process ID (PID)**.

- `getpid()` returns the PID of the **current** process.
- `getppid()` returns the PID of the **parent** process.

Both are declared in `<unistd.h>` (Unix/Linux) or `<process.h>` (Windows).

### Example Code:

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    printf("My Process ID (PID) = %d\n", getpid());
    printf("My Parent Process ID (PPID) = %d\n", getppid());
    return 0;
}
```

### Output:
```
My Process ID (PID) = 1234
My Parent Process ID (PPID) = 567
```
*(PIDs will be different on your computer)*

---

## Thread

A **thread** is a lightweight process. A single process can have multiple threads running at the same time.

| Process | Thread |
|---------|--------|
| Heavy weight | Light weight |
| Has its own memory space | Shares memory with other threads in same process |
| Context switching is slow | Context switching is fast |
| If one process crashes, others are safe | If one thread crashes, whole process may crash |

### Example: Think of a process as a factory, and threads as workers inside that factory. All workers share the same factory building (memory), but each does different work.

---

## Key Points for Exam

- Process = program in execution.
- Memory layout: Text, Data, BSS, Heap, Stack.
- `getpid()` = current process ID.
- `getppid()` = parent process ID.
- Thread = lightweight process, shares memory with other threads.
- Process states: New, Ready, Running, Waiting, Terminated.

---

## Common Mistakes by Beginners

1. Confusing program with process — program is on disk, process is in RAM.
2. Thinking `getpid()` returns parent ID — it returns own ID.
3. Using `getpid()` without including `<unistd.h>` on Linux/Unix.

---

## Real World Use in Software Engineering

- Task Manager / Activity Monitor shows running processes.
- Web servers create a new process or thread for each user request.
- Operating systems manage multiple processes running at the same time.
- Multi-threaded applications (like browsers, video editors) do many tasks at once.

---

## Viva Questions

1. What is the difference between a program and a process?
2. What are the different sections of process memory layout?
3. What is the use of `getpid()` and `getppid()`?
4. What is a thread? How is it different from a process?
5. Name the five states of a process.

---

## Quick Revision

- Process = running program.
- Memory: Text → Data → BSS → Heap → Stack.
- `getpid()` = my ID, `getppid()` = parent's ID.
- Thread = lightweight process sharing memory.
- Process states: New, Ready, Running, Waiting, Terminated.
