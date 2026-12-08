# 1. Build Process, Multi-File Compilation & Linking

## 1. The 4 Stages of `gcc` Compilation

Running `gcc hello.c -o hello` invokes four tools sequentially:

```
hello.c  ──(cpp: -E)──▶  hello.i  ──(cc1: -S)──▶  hello.s  ──(as: -c)──▶  hello.o  ──(ld)──▶  hello
Source                  Expanded C               Assembly                 Object File          Executable
                        (no #include/#define)    (CPU instructions)       (machine code,       (all symbols
                                                                           unresolved calls)    resolved)
```

| Stage | Flag | Input → Output | What Happens |
|---|---|---|---|
| **1. Preprocessing** | `gcc -E` | `.c` → `.i` | Strips comments, pastes header files (`#include`), expands `#define` macros, handles `#ifdef` |
| **2. Compilation** | `gcc -S` | `.i` → `.s` | Lexing, parsing, type checking, optimization → emits CPU assembly |
| **3. Assembly** | `gcc -c` | `.s` → `.o` | Translates assembly into binary **relocatable object code** (ELF/COFF) |
| **4. Linking** | *(default)* | `.o` + libs → exe | Resolves external symbols (`printf` in `libc`), merges sections, produces runnable executable |

---

## 2. Multi-File Projects & Incremental Builds

In real projects, code is split across multiple `.c` and `.h` files:
```bash
# Compile each module separately to object files (-c skips linking)
gcc -Wall -Wextra -c math_utils.c -o math_utils.o
gcc -Wall -Wextra -c main.c -o main.o

# Link all .o files together into final executable
gcc math_utils.o main.o -o app
```
**Why compile to `.o` separately?** If you edit only `main.c`, you only recompile `main.c` → `main.o` and re-link (`make` automates this!). `math_utils.c` doesn't need recompiling.

---

## 3. Compiler Error vs Linker Error (Essential Debugging & Viva Skill!)

| Error Message | Stage | Root Cause | Fix |
|---|---|---|---|
| `expected ';' before 'return'` | **Compiler** | Syntax error | Fix C syntax |
| `implicit declaration of function 'foo'` | **Compiler** | Missing header or prototype above call | `#include` header or declare prototype |
| `undefined reference to 'sqrt'` | **Linker (`ld`)** | Prototype existed in `<math.h>`, but `libm` library wasn't linked! | Add **`-lm` AFTER the `.c`/`.o` file**: `gcc app.c -lm` |
| `undefined reference to 'WinMain' / 'main'` | **Linker** | No `main()` entry point defined | Add `int main(void)` |
| `multiple definition of 'count'` | **Linker** | Same global variable/function defined in two `.c` files | Put `extern int count;` in `.h`, define in ONE `.c` file! |

> **Why `-lm` Order Matters:** `gcc -lm app.c` can **fail** while `gcc app.c -lm` succeeds! Static/traditional Unix linkers scan files left-to-right; `-lm` must appear *after* the `.o`/`.c` file that needs `sqrt()`.

---

## 4. Static Libraries (`.a`) vs Dynamic / Shared Libraries (`.so` / `.dll`)

| Feature | Static Library (`libfoo.a`) | Dynamic / Shared Library (`libfoo.so` / `.dll`) |
|---|---|---|
| **When linked** | Copied **directly inside** executable at compile time | Loaded into RAM at **runtime** by dynamic linker (`ld.so`) |
| **Executable size** | Larger | Smaller |
| **RAM sharing** | Each process keeps its own copy | **One shared copy in RAM** across all running processes |
| **Updating library** | Must recompile/relink every app | Replace `.so` file; apps get bugfix/security update immediately |
| **Dependency risk** | Zero external runtime deps (portable single binary) | Fails if `.so` is missing on target machine (`error while loading shared libraries`) |

---

## 5. Viva Questions & Answers

1. **What does `gcc -c main.c` produce, and why can't you execute it directly?**  
   It stops after assembly and produces a relocatable **object file (`main.o`)**. It cannot execute because external library calls (like `printf`) have unresolved addresses and no startup runtime (`crt0` / `libc`) is linked yet.

2. **What is the difference between a compiler error and a linker error?**  
   Compiler errors happen inside a single `.c` translation unit due to invalid syntax or mismatched types. Linker errors (`undefined reference`, `multiple definition`) occur afterward when combining `.o` files and libraries into a single binary.

3. **Why does `#include <math.h>` still require `-lm` during `gcc` compilation?**  
   `<math.h>` only provides function *declarations* (prototypes) for the compiler. The actual compiled machine code for `sqrt()`, `pow()`, etc. resides in `libm` (`libm.so`/`libm.a`), which `-lm` instructs the linker to attach.

4. **Why should you never define a global variable inside a `.h` header file included by two `.c` files?**  
   Both `.c` files will compile their own copy of that variable into their `.o` files, causing a linker `multiple definition` error. Put `extern int var;` in `.h` and `int var;` in one `.c` file.

5. **Name one advantage of dynamic linking (`.so`) over static linking (`.a`).**  
   Multiple running processes share a single read-only copy of the library code in physical RAM, saving memory and disk space, and security patches to the `.so` take effect without recompiling applications.

---

## 6. Quick Revision Cheat Sheet

- **4 Stages:** `.c` (`-E`) → `.i` (`-S`) → `.s` (`-c`) → `.o` (link) → exe.
- **Warning flags:** `gcc -Wall -Wextra -std=c11 file.c -o file`.
- **`undefined reference`** = **Linker error** (missing `.o` or `-l<lib>`).
- **Library order:** Put `-lm` / `-pthread` **after** source/object filenames.
- **Static (`.a`)** = embedded copy; **Dynamic (`.so`)** = loaded at runtime.
