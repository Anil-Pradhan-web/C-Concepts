# 6. Undefined Behavior in C

## What is Undefined Behavior (UB)?

**Undefined Behavior** means the C standard does not define what should happen when your program does something illegal.  
The program might:
- Crash immediately.
- Seem to work correctly.
- Produce wrong output.
- Work on one computer but crash on another.
- Work today and crash tomorrow.

The compiler is allowed to assume UB never happens and may optimize your code in unexpected ways.

---

## Common Examples of UB

| Code | Why it is UB |
|------|--------------|
| `int *p = NULL; *p = 10;` | Dereferencing NULL pointer |
| `int a[5]; printf("%d", a[10]);` | Accessing array out of bounds |
| `int x; printf("%d", x);` | Using uninitialized local variable |
| `free(p); free(p);` | Double free |
| `free(p); printf("%d", *p);` | Use after free |
| `signed int x = 2147483647; x = x + 1;` | Signed integer overflow |
| `char *str = "hello"; str[0] = 'H';` | Modifying string literal |

---

## Example: Signed Integer Overflow

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int x = INT_MAX;   // 2147483647
    int y = x + 1;     // UB: signed overflow

    printf("x = %d\n", x);
    printf("y = %d\n", y);  // Might print -2147483648 or anything
    return 0;
}
```

Output is unpredictable. With some compiler optimizations, `y` might even equal `x` because the compiler assumes overflow cannot happen.

---

## Example: Use After Free

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *p = (int *) malloc(sizeof(int));
    *p = 42;
    free(p);
    printf("%d\n", *p);   // UB: reading freed memory
    return 0;
}
```

May print `42`, may crash, may print garbage — depends on memory allocator state.

---

## Why UB is Dangerous in Corporate/Systems

- **Security vulnerabilities:** Buffer overflows (UB) are exploited by hackers to run malicious code.
- **Hard to debug:** Bug may appear only in production with specific inputs or compiler versions.
- **Optimization traps:** Aggressive compiler optimizations (like `-O2`) may remove code that depends on UB assumptions.

---

## How to Avoid UB

1. Always initialize variables before use.
2. Check array bounds before accessing.
3. Check pointers for NULL before dereferencing.
4. Never `free()` twice; never use after `free`.
5. Use `unsigned` for modular arithmetic if overflow is expected.
6. Enable compiler warnings: `gcc -Wall -Wextra -Werror`
7. Use sanitizers: `gcc -fsanitize=address,undefined program.c`

---

## Example: Using Sanitizers

```bash
gcc -g -fsanitize=address,undefined program.c -o program
./program
```

If UB occurs, the program will print a detailed error message and stop.

---

## Key Points for Interview

- UB = C standard does not define behavior; result is unpredictable.
- Common UB: null dereference, out-of-bounds access, uninitialized variables, signed overflow.
- Compiler may optimize assuming UB doesn't exist.
- UB leads to security bugs and production crashes.
- Use `-Wall -Wextra -fsanitize=address,undefined` to catch UB during development.

---

## Common Mistakes

1. Ignoring compiler warnings — warnings often point to potential UB.
2. Assuming `malloc()` memory is initialized — it contains garbage.
3. Thinking `int overflow wraps around` — signed overflow is UB, not wraparound.
4. Modifying `const` objects through pointers — UB.

---

## Real World Use

- **Security:** Heartbleed and many vulnerabilities were caused by UB (out-of-bounds reads).
- **Embedded:** UB can cause silent failures in safety-critical systems (cars, medical devices).
- **Performance:** Compilers exploit UB assumptions to generate faster code; avoiding UB lets you trust optimization results.

---

## Viva Questions

1. What is undefined behavior?
2. Give two examples of UB in C.
3. Is signed integer overflow UB? Yes or No?
4. How can you detect UB during development?
5. Why is UB dangerous for security?

---

## Quick Revision

- UB = unpredictable program behavior.
- Examples: null pointer, array out-of-bounds, uninitialized variable, double free.
- Compiler may optimize assuming UB never happens.
- Catch UB with `-Wall -Wextra -fsanitize=undefined`.
- Always initialize and bounds-check.
