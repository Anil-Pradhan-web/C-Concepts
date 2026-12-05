# 8. The `volatile` Keyword

## What is `volatile`?

The `volatile` keyword tells the compiler: **"The value of this variable can change at any time by something outside the current code."**  
So the compiler must **not optimize** reads or writes to this variable.

Without `volatile`, the compiler may cache the variable in a register and never re-read it from memory, assuming the code itself is the only thing changing it.

---

## Example: Without `volatile` (Infinite Loop Problem)

```c
#include <stdio.h>

int flag = 0;   // Changed by a signal handler or hardware

int main() {
    while (flag == 0) {
        // waiting for flag to become 1
    }
    printf("Flag changed!\n");
    return 0;
}
```

### Problem:
The compiler sees that `flag` is never changed inside `main()`. It may load `flag` into a register once and keep checking that register forever — even if a signal handler or hardware changes `flag` in memory. This creates an **infinite loop**.

### Fix:
```c
volatile int flag = 0;
```

Now the compiler reads `flag` from memory every time.

---

## Where `volatile` is Used

| Scenario | Why `volatile` |
|----------|----------------|
| **Signal handlers** | Variable changed by signal handler (e.g., `SIGINT`) |
| **Hardware registers** | Embedded: register changes when hardware event occurs |
| **Memory-mapped I/O** | Device status register changes independently |
| **Multi-threaded (legacy)** | Old code used `volatile` for shared flags (now use `atomic` in C11) |

---

## Example: Signal Handler with `volatile`

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

volatile sig_atomic_t stop = 0;

void handle_sigint(int sig) {
    stop = 1;
}

int main() {
    signal(SIGINT, handle_sigint);

    while (!stop) {
        printf("Running...\n");
        sleep(1);
    }

    printf("Stopped gracefully.\n");
    return 0;
}
```

Here, `stop` is changed by the signal handler. `volatile` ensures `main()` sees the update.

---

## `volatile` vs `const`

| Keyword | Meaning |
|---------|---------|
| `const` | Program promises **not to change** the variable. |
| `volatile` | Variable may change **outside the program's control**. |
| `const volatile` | Variable is read-only for this program but may change externally (e.g., hardware timer register). |

---

## What `volatile` Does NOT Do

- It does **not** make operations atomic.
- It does **not** provide synchronization between threads.
- It does **not** prevent compiler reordering completely in all cases.

For thread-safe code in modern C (C11+), use `<stdatomic.h>` (`atomic_int`) instead of `volatile`.

---

## Key Points for Interview

- `volatile` prevents compiler optimization on a variable.
- Used when variable changes outside normal code flow (signals, hardware).
- Without `volatile`, compiler may cache value in register and miss external changes.
- Common with signal handlers and embedded hardware registers.
- `volatile sig_atomic_t` is the safe type for signal flags.
- Does not replace atomics for multi-threading.

---

## Common Mistakes

1. Using `volatile` for thread synchronization — not sufficient; use mutexes or atomics.
2. Forgetting `volatile` in signal handler flags — infinite loop or missed signal.
3. Thinking `volatile` makes reads/writes atomic — it does not.

---

## Real World Use

- **Embedded systems:** Reading sensor registers that change when new data arrives.
- **Drivers:** Checking hardware status registers.
- **Signal handling:** Graceful shutdown flags set by `SIGINT`/`SIGTERM`.
- **Memory-mapped devices:** Device firmware updates status at specific memory addresses.

---

## Viva Questions

1. What does `volatile` tell the compiler?
2. Where is `volatile` commonly used?
3. Difference between `const` and `volatile`?
4. Can `volatile` replace mutexes for thread safety?
5. Which type is best for signal handler flags? (`volatile sig_atomic_t`)

---

## Quick Revision

- `volatile` = value may change externally; don't optimize/cache.
- Used in signal handlers, hardware registers, memory-mapped I/O.
- Not atomic; not a threading replacement.
- `volatile sig_atomic_t` for signal flags.
- `const volatile` = read-only locally but may change externally.
