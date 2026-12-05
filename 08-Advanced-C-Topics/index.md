# Index — Advanced C Topics

This folder covers advanced C concepts that are **not always taught in college syllabus** but are **very important for understanding systems** and for corporate roles (backend, systems, embedded, DevOps, security).

## Files in this folder:

| File | Topic | Why it matters |
|------|-------|----------------|
| `1-Build-Process.md` | How `.c` becomes `.exe` | Understand compilation errors, linking, object files |
| `2-GDB-Debugging.md` | Debugging with GDB | Find segmentation faults quickly |
| `3-Memory-Leaks.md` | Dynamic memory and leaks | Prevent server crashes in long-running apps |
| `4-Signals.md` | Unix signals (SIGINT, SIGSEGV, etc.) | Handle Ctrl+C, crashes, process termination |
| `5-Struct-Padding.md` | Struct padding & alignment | Network packets, binary formats, hardware registers |
| `6-Undefined-Behavior.md` | Undefined behavior in C | Root cause of security bugs and crashes |
| `7-Endianness.md` | Little vs Big Endian | Networking, file formats, embedded systems |
| `8-Volatile-Keyword.md` | `volatile` keyword | Hardware registers, signal handlers, embedded |

## How to study:

1. Read `1-Build-Process.md` first — foundation of everything.
2. `2-GDB-Debugging.md` will help you fix crashes in real projects.
3. `3-Memory-Leaks.md` + `4-Signals.md` for writing robust system software.
4. `5`, `6`, `7`, `8` for low-level/system programming understanding.

All notes are in **simple English** with practical examples relevant to corporate/system roles.
