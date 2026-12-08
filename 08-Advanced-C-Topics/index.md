# Index — Advanced C & Systems Topics

This module bridges **college exams** and **real systems/interview engineering** (compilation internals, debugging, memory safety, signals, hardware data layout, and preprocessor pitfalls).

## Files in This Folder

| File | Topic | Why It Matters for Exams & Interviews |
|---|---|---|
| [1-Build-Process.md](1-Build-Process.md) | Preprocessing → Linking & Libraries | Explains linker errors (`undefined reference`), `-lm` order, static vs dynamic libs |
| [2-GDB-Debugging.md](2-GDB-Debugging.md) | Debugging with GDB | Trace `SIGSEGV`, stack frames (`bt`), watchpoints, and core dumps |
| [3-Memory-Leaks.md](3-Memory-Leaks.md) | Heap Safety, Valgrind & ASan | Catch leaks, double-free, and use-after-free (`-fsanitize=address`) |
| [4-Signals.md](4-Signals.md) | UNIX Signals (`signal` vs `sigaction`) | Async-signal safety, `volatile sig_atomic_t`, `SIGKILL`, `SIGCHLD` |
| [5-Struct-Padding-Alignment.md](5-Struct-Padding-Alignment.md) | Struct Padding & Alignment | Predict `sizeof(struct)` accurately in MCQs/GATE and optimize memory |
| [6-Undefined-Behavior.md](6-Undefined-Behavior.md) | Undefined Behavior (UB) | Sequence points, signed overflow, strict aliasing, UBSan |
| [7-Endianness.md](7-Endianness.md) | Little vs Big Endian | Byte-order memory diagrams, detection code, `htonl`/`ntohl` |
| [8-Volatile-Keyword.md](8-Volatile-Keyword.md) | The `volatile` Keyword | Compiler register caching, `const volatile`, why `volatile` ≠ thread-safe |
| [9-Preprocessor-And-Macros.md](9-Preprocessor-And-Macros.md) | Preprocessor, Macros & Include Guards | Macro expansion bugs (`SQUARE(x+1)`), `#ifdef`, header guards |

## Suggested Study Order
1. Read `9-Preprocessor-And-Macros.md` and `1-Build-Process.md` together to see how `.c` + `.h` files become executables.
2. Read `2-GDB-Debugging.md` and `3-Memory-Leaks.md` before writing lab programs (saves hours debugging segfaults!).
3. Read `5`, `6`, `7`, `8`, and `4` for systems/GATE/corporate interviews.
