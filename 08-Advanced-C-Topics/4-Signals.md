# 4. Signals in UNIX/Linux (`signal`, `sigaction` & Async-Signal Safety)

## 1. What is a Signal?

A **signal** is an asynchronous software notification sent by the OS kernel, hardware exception, or another process (`kill()`) to interrupt a process and inform it of an event.

---

## 2. Essential Signals Table (Exam & Viva Must-Know)

| Signal | Number (Linux x86) | Trigger / Meaning | Default Action | Can Be Caught / Ignored? |
|---|---|---|---|---|
| `SIGINT` | 2 | Keyboard interrupt (`Ctrl+C`) | Terminate | Yes |
| `SIGQUIT` | 3 | Keyboard quit (`Ctrl+\`) | Terminate + **core dump** | Yes |
| `SIGABRT` | 6 | `abort()` called / failed `assert()` | Terminate + **core dump** | Yes |
| **`SIGKILL`** | **9** | Force kill (`kill -9`) | Terminate immediately | **NO! Uncatchable & Unblockable** |
| `SIGSEGV` | 11 | Invalid memory access (Segfault) | Terminate + **core dump** | Yes (though unsafe to resume) |
| `SIGPIPE` | 13 | Write to broken pipe/socket (no reader) | Terminate | Yes |
| `SIGTERM` | 15 | Polite termination request (`kill pid`) | Terminate | Yes (allows graceful shutdown!) |
| `SIGCHLD` | 17 | Child process stopped or terminated | Ignore | Yes (used to reap Zombies!) |
| **`SIGSTOP`** | **19** | Pause/suspend process (`Ctrl+Z` sends `SIGTSTP`) | Stop (pause) | **NO! Uncatchable & Unblockable** |
| `SIGCONT` | 18 | Resume a stopped process | Continue | Yes |

> **Exam #1 Fact:** **`SIGKILL` (9)** and **`SIGSTOP` (19)** can **NEVER** be caught, blocked, or ignored — ensuring the OS/admin can always terminate or pause a misbehaving process.

---

## 3. Async-Signal Safety — Why You Should NOT Call `printf()` or `malloc()` in Handlers!

A signal can interrupt your program at **any random CPU instruction** — even while `main()` is halfway inside `printf()` or `malloc()` holding an internal `stdio`/heap lock!

If your signal handler also calls `printf()` or `malloc()`, it tries to grab the **same lock** that `main()` is holding → **instant self-deadlock** or heap corruption!

### Safe Pattern Rules for Signal Handlers
1. Only call **async-signal-safe** functions inside a handler (e.g., `write()`, `_exit()`, `waitpid()`). **Never call `printf()`, `malloc()`, `free()`, or `exit()`.**
2. Best practice: Keep the handler tiny — just set a **`volatile sig_atomic_t`** flag, and let the main loop check the flag and print/clean up safely!

### Safe Example 1: Graceful Shutdown Flag (`sigaction` + `volatile sig_atomic_t`)
*(Prefer `sigaction()` over legacy `signal()` because `sigaction()` has portable, consistent behavior across all UNIX systems and blocks the same signal while the handler runs.)*

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

volatile sig_atomic_t stop_requested = 0;

void handle_sigint(int sig) {
    (void)sig;
    stop_requested = 1;   // Atomic write! Safe inside signal handler.
    // If you MUST print inside a handler, use write() — NOT printf():
    const char msg[] = "\n[Handler] Caught SIGINT!\n";
    write(STDOUT_FILENO, msg, sizeof(msg) - 1);
}

int main(void) {
    struct sigaction sa = {0};
    sa.sa_handler = handle_sigint;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = 0;

    if (sigaction(SIGINT, &sa, NULL) == -1) {
        perror("sigaction");
        return 1;
    }

    while (!stop_requested) {
        printf("Server running... (press Ctrl+C)\n");
        sleep(1);
    }

    printf("Main loop shutting down gracefully!\n");
    return 0;
}
```

---

## 4. Sending Signals (`kill()` & `raise()`) & Reaping Zombies (`SIGCHLD`)

- **Send signal to another process (`<signal.h>`):** `kill(pid, SIGTERM);` (`pid > 0` targets process; `kill(pid, 0)` checks if process exists without sending a signal!).
- **Send signal to yourself:** `raise(SIGUSR1);`.
- **Automatic Zombie Prevention (`SIGCHLD`, requires `<sys/wait.h>`):**
  ```c
  #include <sys/wait.h>

  void reap_children(int sig) {
      (void)sig;
      // Loop with WNOHANG because multiple simultaneous children produce ONE coalesced SIGCHLD!
      while (waitpid(-1, NULL, WNOHANG) > 0) { }
  }
  ```

---

## 5. Viva Questions & Answers

1. **Which two signals can never be caught, blocked, or ignored?**  
   `SIGKILL` (9) and `SIGSTOP` (19).

2. **What is the difference between `SIGTERM` (15) and `SIGKILL` (9)?**  
   `SIGTERM` is a polite termination request that a process can catch via a signal handler to close files/DBs and clean up before exiting. `SIGKILL` is handled directly by the kernel and terminates the process instantly without running any cleanup code.

3. **Why is calling `printf()` or `malloc()` inside a signal handler unsafe?**  
   `printf()` and `malloc()` use global internal locks and shared buffers (non-reentrant). If a signal arrives while `main()` holds that lock, calling `printf()`/`malloc()` inside the handler causes a deadlock or data corruption. Use `write()`, `_exit()`, or set a `volatile sig_atomic_t` flag instead.

4. **Why is `sigaction()` preferred over `signal()`?**  
   Historical UNIX `signal()` semantics vary across OSes (e.g., some reset the handler back to `SIG_DFL` after one signal). `sigaction()` provides standardized POSIX behavior, lets you block extra signals via `sa_mask`, and supports restart flags (`SA_RESTART`).

5. **What is `sig_atomic_t`, and why combine it with `volatile`?**  
   `sig_atomic_t` is an integer type guaranteed to be read/written atomically in a single uninterruptible instruction (no half-updated torn values). `volatile` stops the compiler from caching it in a CPU register inside loops like `while (!stop)`.

---

## 6. Quick Revision Cheat Sheet

- **Uncatchable:** `SIGKILL` (9) & `SIGSTOP` (19).
- **Safe in handler:** `volatile sig_atomic_t` flag, `write()`, `_exit()`, `waitpid()`.
- **UNSAFE in handler:** `printf()`, `malloc()`, `free()`, `exit()`.
- **Modern registration:** `sigaction()` (`<signal.h>`).
- **Reap zombies automatically:** `SIGCHLD` handler running `while (waitpid(-1, NULL, WNOHANG) > 0);`.
