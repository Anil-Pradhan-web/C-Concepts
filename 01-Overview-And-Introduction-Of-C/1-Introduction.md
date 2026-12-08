# 1. Introduction to C Programming

## 1. What is C, and Why Does It Still Matter?

**C** is a general-purpose, procedural, compiled programming language created by **Dennis Ritchie** at **Bell Laboratories** in **1972** to build the **UNIX operating system**.

C is often called a **middle-level language** because it sits right between human-friendly high-level languages and raw hardware instructions:

| Layer | Examples | What C Gives You |
|---|---|---|
| **High-Level Features** | `if`, `for`, functions, `struct` | Structured, readable, portable logic |
| **Low-Level Features** | Pointers, `sizeof`, bitwise ops, direct memory addresses | Speed and direct hardware/OS control without writing Assembly |

### Why Learn C for Exams and Systems Engineering?
- **Foundation of Operating Systems & Tooling:** Linux, Windows, and macOS kernels, Git, Python's runtime (CPython), SQLite, and embedded firmware are written in C.
- **No Hidden Magic:** C does not have automatic garbage collection, hidden object allocations, or runtime type checks. You learn exactly how memory (Stack, Heap, addresses) and the CPU work.
- **Portability via Standards:** Before C, OS code was written in assembly for one specific CPU. Writing UNIX in C made it portable across different hardware architectures.

---

## 2. Evolution & C Standards (Important for Viva/MCQs)

| Year | Standard | Key Milestone |
|---|---|---|
| 1969–1972 | Pre-ANSI / K&R C | Evolved from **BCPL** → **B** (Ken Thompson) → **C** (Dennis Ritchie). Book *The C Programming Language* (1978). |
| **1989 / 1990** | **ANSI C (C89) / ISO C90** | First official standard; standardized headers (`<stdio.h>`, `<stdlib.h>`), function prototypes, `void`, `const`. |
| **1999** | **C99** | Added `//` single-line comments, `long long int`, `<stdbool.h>`, Variable Length Arrays (VLAs), mixed declarations. |
| **2011** | **C11** | Added `_Static_assert`, `<stdatomic.h>`, `<threads.h>`, **removed `gets()`** due to buffer overflow security risks. |
| **2017 / 2023** | **C17 / C23** | Bug fixes (`C17`); modern additions (`bool`, `nullptr`, `constexpr` in `C23`). |

---

## 3. C Tokens (Building Blocks of a Program)

Every C source file is broken by the compiler into **6 types of tokens** (the smallest meaningful units):

1. **Keywords:** Reserved words with fixed meaning (32 in C89, e.g., `int`, `return`, `if`, `while`, `struct`, `volatile`). All keywords are lowercase.
2. **Identifiers:** Names you choose for variables, functions, arrays, and structs (e.g., `age`, `total_marks`).
3. **Constants / Literals:** Fixed values (`42`, `3.14`, `'A'`, `0xFF`).
4. **String Literals:** Text inside double quotes (`"Hello"`). Stored with a hidden `'\0'` terminator.
5. **Operators:** Symbols that compute values (`+`, `-`, `*`, `==`, `&&`, `&`, `->`).
6. **Punctuators / Separators:** `;`, `,`, `{ }`, `( )`, `[ ]`.

---

## 4. Anatomy of a C Program

```c
#include <stdio.h>          // 1. Preprocessor directive

#define MAX_ATTEMPTS 3      // 2. Macro constant (text replacement)

int add(int a, int b);      // 3. Function prototype (declaration)

int main(void) {            // 4. Entry point of the program
    int x = 10, y = 20;     // 5. Local variable declaration + initialization
    int sum = add(x, y);    // 6. Function call

    printf("Sum = %d\n", sum);
    return 0;               // 7. Exit status sent to OS (0 = success)
}

int add(int a, int b) {     // 8. Function definition
    return a + b;
}
```

### Key Details Often Tested in Exams
- **`#include <stdio.h>`:** Handled *before* compilation by the **Preprocessor**. It pastes the declarations of `printf`, `scanf`, etc. into your file. Notice it does **not** end with a semicolon (`;`).
- **`int main(void)` vs `void main()`:** The C standard requires `main` to return `int`. Returning `0` tells the operating system the program succeeded; returning non-zero (e.g., `1`) signals an error. `void main()` is non-standard and may fail under strict compilers.
- **Comments:**
  - Single-line (C99+): `// ignored by compiler`
  - Multi-line (C89+): `/* ignored across lines */`
  - **Exam Trap:** Multi-line comments **cannot be nested**. `/* outer /* inner */ still outer? */` causes a syntax error because the first `*/` closes the comment!

---

## 5. How a C Program Runs (The 4-Stage Build Pipeline)

Running `gcc hello.c -o hello` triggers four distinct stages under the hood:

```
hello.c  ──(-E)──▶  hello.i  ──(-S)──▶  hello.s  ──(-c)──▶  hello.o  ──(link)──▶  hello (.exe)
Source             Preprocessed         Assembly           Object File             Executable
Code               (headers expanded)   (CPU mnemonics)    (machine code,          (linked with libc)
                                                            unresolved symbols)
```

| Stage | Tool | What Happens | Typical Error You See Here |
|---|---|---|---|
| **1. Preprocessing** | Preprocessor (`cpp`) | Strips comments, expands `#include` and `#define` macros | `fatal error: stdio.h: No such file` |
| **2. Compilation** | Compiler (`cc1`) | Checks syntax/types, converts `.i` → Assembly (`.s`) | `error: expected ';' before 'return'` |
| **3. Assembly** | Assembler (`as`) | Converts assembly mnemonics → binary object code (`.o`) | Rare (invalid inline assembly) |
| **4. Linking** | Linker (`ld`) | Combines `.o` files + library functions (`printf` from `libc`) | `undefined reference to 'printf'` or `'main'` |

### Recommended Compilation Command for Practice
Always turn on warnings so the compiler catches subtle bugs before runtime:
```bash
gcc -Wall -Wextra -std=c11 hello.c -o hello
./hello          # Linux / macOS
hello.exe        # Windows
```

---

## 6. Exam Traps & Output Prediction

### Trap 1: Return Value of `printf()`
What does this print?
```c
#include <stdio.h>

int main(void) {
    int count = printf("Hello");
    printf(" %d\n", count);
    return 0;
}
```
**Answer:** `Hello 5`  
**Why:** `printf()` prints `"Hello"` first, and **returns the number of characters successfully printed** (`5`). Nested `printf("%d", printf("Hi"))` prints `Hi2`!

### Trap 2: Single Quotes vs Double Quotes
- `'A'` is a **character constant** with integer ASCII value `65`. *(Fun C exam fact: in C, `'A'` has type **`int`**, so `sizeof('A')` is `sizeof(int)` = 4 bytes on most systems, unlike C++ where `'A'` is `char` = 1 byte! A `char` variable still takes 1 byte.)*
- `"A"` is a **string literal** (`char[2]` containing `'A'` and `'\0'`). Passing `'A'` to `printf("%s", 'A')` causes undefined behavior / crash because `printf` treats `65` as a memory address!

### Trap 3: Nested Multi-line Comment
```c
/* outer /* inner */ printf("Hi"); */
```
**Result:** Compile error! The first `*/` terminates the comment, leaving the trailing `*/` as a syntax error.

---

## 7. Viva Questions & Answers

1. **Why is C called a middle-level language?**  
   Because it supports high-level constructs (functions, loops, structs) for application development while also allowing low-level memory/hardware access via pointers and bitwise operations.

2. **What is the difference between a compiler error and a linker error?**  
   A compiler error happens during translation to assembly (e.g., missing `;`, undeclared identifier). A linker error happens after compilation when an external symbol or function (like `main` or a function declared in a header) has no compiled definition.

3. **Why does `#include <stdio.h>` not have a semicolon at the end?**  
   Because `#include` is a preprocessor directive processed before compilation, not a C language statement.

4. **What does `return 0;` in `main()` signify?**  
   It returns exit status `0` to the operating system / parent shell, indicating successful termination (`EXIT_SUCCESS`). Non-zero indicates failure.

5. **How many keywords does ANSI C (C89) have, and are they case-sensitive?**  
   C89 defines 32 keywords (C99 adds 5, C11 adds 7). C is strictly case-sensitive (`int` is a keyword; `Int` or `INT` are identifiers).

---

## 8. Quick Revision Cheat Sheet

- **Creator & Year:** Dennis Ritchie, 1972, Bell Labs (built for UNIX).
- **Entry Point:** `int main(void)` — execution always begins here.
- **4 Build Stages:** Preprocess (`-E`) → Compile (`-S`) → Assemble (`-c`) → Link.
- **Standard Output:** `printf()` returns count of printed characters.
- **Comments:** `//` (C99+) and `/* ... */` (cannot be nested).
- **Safe Compile Flag:** `gcc -Wall -Wextra -std=c11 file.c -o file`.
