# 6. Undefined, Unspecified & Implementation-Defined Behavior

## 1. Three Critical C Standard Categories (Exam & Interview Gold!)

| Category | Meaning | Classic C Example |
|---|---|---|
| **Implementation-Defined** | Behavior varies by compiler/CPU, **must be documented** and consistent | `sizeof(int)` (2 vs 4 bytes), `char` signedness, right-shifting negative `int` |
| **Unspecified** | Standard permits 2+ valid choices; compiler doesn't have to document which | Order of evaluating function arguments: `f(a(), b())` (`a()` or `b()` may run first!) |
| **Undefined Behavior (UB)** | **NO restrictions at all!** Code is invalid C — compiler assumes it *never* happens | Out-of-bounds access, NULL dereference, signed overflow, `i++ + ++i` |

---

## 2. Why UB Is Far Worse Than "Just Random Output" (Optimizer Trap!)

Many beginners think *"signed int overflow just wraps around on x86."* **Wrong under `-O2` optimization!**

Because the C standard says signed overflow is UB, optimizing compilers (GCC/Clang) legally assume **signed overflow never occurs** and optimize algebraically:

```c
// Compiler checks: "Is x + 1 > x?"
int check(int x) {
    return (x + 1) > x;   // Under -O2, compiler assumes signed overflow NEVER happens
}                         // and compiles this to: return 1; (ALWAYS TRUE, even for INT_MAX!)
```
Another famous real-world Linux kernel security bug (**Null Check Deletion**):
```c
int val = *ptr;           // Compiler sees *ptr -> assumes ptr CANNOT be NULL!
if (ptr == NULL) {        // Compiler DELETES this entire check as "dead code"!
    return -1;
}
```

---

## 3. Top 8 Undefined Behaviors Every Student Must Know

| # | Buggy Code | Why It Is UB | Safe Alternative |
|---|---|---|---|
| 1 | `int *p = NULL; *p = 5;` | Null pointer dereference | Always check `if (p != NULL)` before `*p` |
| 2 | `int a[5]; a[5] = 10;` | Array out-of-bounds access | Valid indices are `0 .. size - 1` |
| 3 | `int x; printf("%d", x);` | Reading uninitialized local (`auto`) variable | Always initialize locals at declaration |
| 4 | `free(p); *p = 1;` / `free(p); free(p);` | Use-after-free / Double free | Set `p = NULL;` right after `free(p);` |
| 5 | `int x = INT_MAX; x++;` | Signed integer overflow | Check bounds before adding, or use `unsigned` |
| 6 | `char *s = "abc"; s[0] = 'X';` | Modifying read-only string literal | Use `char s[] = "abc";` if mutation is needed |
| 7 | `printf("%d %d", i++, ++i);` | Modifying `i` twice between sequence points | Split into separate statements! |
| 8 | `1 << 32` (on 32-bit `int`) or `1 << -1` | Shifting $\ge$ bit-width or by negative count | Keep shift `0 <= shift < width` on `unsigned` |

---

## 4. Catching UB Automatically (`-Wall -Wextra` + UBSan)

Never rely on *"it worked on my laptop"* to prove there is no UB. Always compile tests with warnings + sanitizers:
```bash
gcc -g -Wall -Wextra -Werror -fsanitize=address,undefined prog.c -o prog
./prog
```
**UBSan (`-fsanitize=undefined`)** instruments arithmetic, shifts, null dereferences, and bounds at runtime and immediately prints the exact file, line, and UB reason if triggered!

---

## 5. Viva Questions & Answers

1. **What is the difference between Undefined Behavior and Implementation-Defined Behavior?**  
   **Implementation-defined** behavior has a valid, predictable behavior chosen and documented by the compiler/platform (like `sizeof(int)`). **Undefined Behavior** violates the C standard entirely — the program may crash, corrupt data, or be aggressively mis-optimized by the compiler.

2. **Why is `printf("%d %d", i++, i++);` invalid in C?**  
   Function arguments have no guaranteed evaluation order and lack a sequence point between them, so modifying `i` twice in the same expression without sequencing causes Undefined Behavior.

3. **Is unsigned integer overflow Undefined Behavior?**  
   **No!** Unsigned arithmetic in C is strictly defined to wrap modulo $2^n$ (e.g., `UINT_MAX + 1 == 0`). Only **signed** integer overflow is Undefined Behavior.

4. **Why might `gcc -O2` remove an `if (ptr == NULL)` check written after `int x = *ptr;`?**  
   Dereferencing `ptr` first implies (to the optimizer) that `ptr` cannot be `NULL`, because dereferencing `NULL` is UB and UB is assumed never to happen — so the compiler treats `ptr == NULL` as impossible and eliminates the check.

5. **Which GCC flags help catch Undefined Behavior and memory bugs during testing?**  
   `-Wall -Wextra` at compile time, and `-fsanitize=address,undefined` at runtime.

---

## 6. Quick Revision Cheat Sheet

- **Signed overflow** = **UB** | **Unsigned overflow** = wraps mod $2^n$ (well-defined).
- **Unspecified:** Argument evaluation order `f(a(), b())`.
- **Sequence point UB:** Never read & mutate (or mutate twice) the same variable in one expression (`a[i] = i++`).
- **Catch UB:** `gcc -g -Wall -Wextra -fsanitize=address,undefined`.
