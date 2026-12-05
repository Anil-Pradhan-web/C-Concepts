# 4. Signals in Unix/Linux

## What is a Signal?

A **signal** is a notification sent by the operating system (or another process) to a process, indicating that an event has occurred.

Signals are like interrupts for software. They can tell a process to terminate, pause, continue, or handle a specific event.

---

## Common Signals

| Signal | Number | Meaning | Default Action |
|--------|--------|---------|----------------|
| `SIGINT` | 2 | Interrupt from keyboard (Ctrl+C) | Terminate process |
| `SIGSEGV` | 11 | Segmentation fault (invalid memory access) | Terminate + core dump |
| `SIGTERM` | 15 | Termination request (gentle) | Terminate process |
| `SIGKILL` | 9 | Force kill (cannot be caught/ignored) | Terminate immediately |
| `SIGSTOP` | 19 | Stop process (cannot be caught/ignored) | Pause process |
| `SIGCONT` | 18 | Continue stopped process | Resume process |
| `SIGABRT` | 6 | Abort (from `abort()` function) | Terminate + core dump |

---

## Handling Signals in C

You can write a **signal handler** — a function that runs when a specific signal arrives.

### Header:
```c
#include <signal.h>
```

### Function:
```c
void (*signal(int signum, void (*handler)(int)))(int);
```

### Simple Example: Catch Ctrl+C

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void handle_sigint(int sig) {
    printf("\nCaught Ctrl+C! Exiting safely...\n");
    _exit(0);
}

int main() {
    signal(SIGINT, handle_sigint);  // register handler

    while (1) {
        printf("Running... (press Ctrl+C)\n");
        sleep(1);
    }

    return 0;
}
```

### Output:
```
Running... (press Ctrl+C)
Running... (press Ctrl+C)
^C
Caught Ctrl+C! Exiting safely...
```

---

## Important Rules

1. **`SIGKILL` and `SIGSTOP` cannot be caught or ignored.** The kernel handles them directly.
2. Signal handlers should be **simple and fast**. Do not call `printf()` or `malloc()` inside a handler (not async-signal-safe).
3. Use `_exit()` instead of `exit()` inside signal handlers to avoid issues with stdio buffers.
4. `volatile sig_atomic_t` is the safe type for variables shared between signal handler and main code.

---

## Example: Using sig_atomic_t Flag

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

volatile sig_atomic_t stop = 0;

void handle_sigint(int sig) {
    stop = 1;   // just set a flag
}

int main() {
    signal(SIGINT, handle_sigint);

    while (!stop) {
        printf("Working...\n");
        sleep(1);
    }

    printf("Graceful exit.\n");
    return 0;
}
```

---

## Key Points for Interview

- Signals are software interrupts.
- `SIGINT` = Ctrl+C, `SIGSEGV` = memory error, `SIGTERM` = kill command, `SIGKILL` = force kill.
- `SIGKILL` and `SIGSTOP` cannot be caught.
- `signal()` registers a handler.
- Signal handlers should be minimal; use flags (`volatile sig_atomic_t`) to communicate with main program.
- Header: `<signal.h>`.

---

## Common Mistakes

1. Calling `printf()` inside a signal handler — unsafe, can deadlock.
2. Trying to catch `SIGKILL` — not possible.
3. Using normal `int` variable shared with handler — compiler may optimize it away; use `volatile sig_atomic_t`.
4. Calling `exit()` inside handler — use `_exit()` instead.

---

## Real World Use

- **Servers:** Catch `SIGTERM` to close database connections and shut down gracefully.
- **Daemons:** Reload configuration on `SIGHUP` without restarting.
- **CLI tools:** Handle Ctrl+C to clean up temp files before exiting.
- **System programming:** Detect crashes (`SIGSEGV`) and log debug info.

---

## Viva Questions

1. What is a signal in Unix?
2. Which signals cannot be caught or ignored?
3. What is the difference between `SIGTERM` and `SIGKILL`?
4. Why use `_exit()` instead of `exit()` in a signal handler?
5. Which header file is needed for signals?

---

## Quick Revision

- Signal = OS notification to process.
- `SIGINT` = Ctrl+C, `SIGSEGV` = crash, `SIGKILL` = unblockable kill.
- `signal(sig, handler)` sets handler.
- `SIGKILL`/`SIGSTOP` cannot be caught.
- Use `volatile sig_atomic_t` for flags shared with handler.
- Header: `<signal.h>`.
