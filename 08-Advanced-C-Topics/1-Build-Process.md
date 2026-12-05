# 1. Build Process of a C Program

When you run `gcc hello.c -o hello`, the compiler does **four major steps** behind the scenes before you get an executable file.

## The Four Stages

| Stage | Command (gcc flag) | Input | Output | What happens |
|-------|-------------------|-------|--------|--------------|
| **1. Preprocessing** | `-E` | `hello.c` | `hello.i` | Removes comments, expands macros (`#include`, `#define`) |
| **2. Compilation** | `-S` | `hello.i` | `hello.s` | Converts preprocessed code to **assembly language** |
| **3. Assembly** | `-c` | `hello.s` | `hello.o` | Converts assembly to **machine code** (object file) |
| **4. Linking** | (default) | `hello.o` + libraries | `hello` (exe) | Combines object files and library code into final executable |

---

## Example: See Each Stage

You can stop gcc at any stage using flags:

```bash
# Stage 1: Preprocessed output
gcc -E hello.c -o hello.i

# Stage 2: Assembly output
gcc -S hello.c -o hello.s

# Stage 3: Object file
gcc -c hello.c -o hello.o

# Stage 4: Final executable (default)
gcc hello.c -o hello
```

---

## What is an Object File (`.o`)?

- Contains machine code but **not a complete program**.
- Cannot run directly.
- Has "unresolved symbols" — functions like `printf` whose code lives in a library (`libc`).
- Linking resolves these symbols.

---

## Why This Matters in Corporate/Systems

- You will see errors like `undefined reference to 'printf'` — this is a **linking error**, not a syntax error.
- You will work with `.o` files and static libraries (`.a` or `.lib`) in large projects.
- Understanding build helps you write **Makefiles** and debug build pipelines.

---

## Example Code

```c
#include <stdio.h>

#define MESSAGE "Hello from Build Process"

int main() {
    printf("%s\n", MESSAGE);
    return 0;
}
```

After preprocessing (`gcc -E`), `#include <stdio.h>` is replaced by hundreds of lines of header code, and `MESSAGE` is replaced by the actual string.

---

## Key Points for Interview

- Preprocessor handles `#include` and `#define` before actual compilation.
- Compiler converts C code to assembly.
- Assembler converts assembly to machine code (`.o` file).
- Linker combines `.o` files and libraries into executable.
- `gcc -c` stops at object file; `gcc` (without `-c`) goes all the way to executable.

---

## Common Mistakes

1. Forgetting that `printf` is declared in `stdio.h` — compiler warning, but linker finds it in `libc`.
2. Trying to run a `.o` file directly — it is not executable.
3. Mixing object files compiled with different compilers/architectures — linking fails.

---

## Real World Use

- CI/CD pipelines compile C code using these same stages.
- Embedded engineers look at `.s` (assembly) to optimize critical code.
- Reverse engineers disassemble executables back to assembly to understand malware.

---

## Viva Questions

1. What is the output of the preprocessing stage?
2. Difference between compiler and assembler?
3. What does `gcc -c` do?
4. Why do we need the linking stage?
5. Which file contains machine code but cannot run directly?

---

## Quick Revision

- Preprocess → Compile → Assemble → Link.
- `.c` → `.i` → `.s` → `.o` → executable.
- Preprocessor handles macros and includes.
- Linker resolves external functions like `printf`.
- `gcc -E`, `-S`, `-c` let you stop at each stage.
