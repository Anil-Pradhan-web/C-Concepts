# 1. Introduction to C

## What is C?

C is a programming language. A programming language is a way to give instructions to a computer.  
C was created by **Dennis Ritchie** at **Bell Labs** in **1972**.

C is called a **middle-level language** because:
- It can do low-level work (talk directly to computer hardware/memory).
- It can do high-level work (build big software like operating systems).

## Why we need C?

- Computers only understand machine language (`0` and `1`). It is very hard for humans to write in `0` and `1`.
- C is easy to read and write, like English, but still very fast and powerful.
- Many popular languages like **C++, Java, Python, C#** are influenced by C. If you learn C, learning other languages becomes easier.

## History of C

| Year | What happened |
|------|---------------|
| 1972 | Dennis Ritchie created C at Bell Labs, USA. |
| Before C | There was a language called **B**. C came after B. |
| 1989 | **ANSI C** standard was made so C works the same on all computers. |

C was originally made to write the **UNIX operating system**.

## Features of C

1. **Simple and easy to learn** – Syntax is close to English.
2. **Fast** – Programs run quickly because C is close to hardware.
3. **Portable** – A C program written on one computer can run on another with little or no change.
4. **Rich library** – Comes with many built-in functions for common tasks.
5. **Pointers** – Can work directly with computer memory (very powerful).
6. **Middle-level** – Good for both system software and application software.

## Structure of a C Program

Every C program has a basic structure like this:

```c
#include <stdio.h>

int main() {
    // This is a comment. Computer ignores it.
    printf("Hello World");
    return 0;
}
```

### Explanation of each part:

| Part | What it means |
|------|---------------|
| `#include <stdio.h>` | Tells C to include the Standard Input Output library. Needed for `printf` and `scanf`. |
| `int main()` | The main function. Every C program starts running from here. |
| `{ }` | Curly braces show the start and end of the function. |
| `// comment` | Anything after `//` is ignored by the computer. Used for your own notes. |
| `printf("...")` | Prints text on the screen. |
| `return 0;` | Tells the computer the program finished successfully. |
| `;` | Every statement in C must end with a semicolon. |

## How to Write and Run a C Program

**Step 1:** Write the code in a text editor (Notepad, VS Code, etc.) and save the file with a `.c` extension.  
Example file name: `hello.c`

**Step 2:** Compile the code using a C compiler (like `gcc`).  
Command: `gcc hello.c -o hello`

**Step 3:** Run the program.  
- Windows: `hello.exe`  
- Linux/Mac: `./hello`

## Example Code: Hello World

```c
#include <stdio.h>

int main() {
    printf("Hello, Welcome to C Programming!");
    return 0;
}
```

## Output

```
Hello, Welcome to C Programming!
```

## Key Points for Exam

- C is a general-purpose programming language.
- C was developed by **Dennis Ritchie** in **1972** at **Bell Labs**.
- C is a **middle-level language**.
- Every C program starts execution from the `main()` function.
- `printf()` is used to print output on the screen.
- `#include <stdio.h>` is a preprocessor directive.
- Every statement in C ends with a semicolon (`;`).
- C is **case-sensitive** (means `main` and `Main` are different).
- File extension for C programs is `.c`.

## Common Mistakes by Beginners

1. **Forgetting semicolon `;`** at the end of a statement.
2. **Writing `Printf` instead of `printf`** – C is case-sensitive, so this will cause an error.
3. **Forgetting `#include <stdio.h>`** before using `printf`.
4. **Not writing `return 0;`** inside the `main()` function.
5. **Using single quotes for text** – `printf('hello');` is wrong. Use `printf("hello");` with double quotes.

## Real World Use in Software Engineering

- **Operating Systems:** Kernels of Windows, Linux, and macOS are written in C.
- **Embedded Systems:** Microwave, washing machine, car engine systems, and remote controls use C.
- **Compilers:** Many compilers for other languages are written in C.
- **Databases:** MySQL and PostgreSQL are partly written in C.
- **Drivers and Game Engines:** Used where speed and direct hardware access are needed.

## Viva Questions (Practical Exam)

1. Who developed C language and in which year?
2. Is C a high-level, low-level, or middle-level language? Why?
3. What is the use of `stdio.h`?
4. Why is the `main()` function important?
5. What happens if you forget the semicolon `;` at the end of a statement?
6. What is the file extension of a C program?
7. Is C case-sensitive? Give an example.

## Quick Revision (One-minute summary)

- C = Fast, powerful, and simple language.
- Made by Dennis Ritchie in 1972 at Bell Labs.
- Program starts running from `main()`.
- Use `printf()` to show output on screen.
- Every statement ends with `;`.
- Save C files with `.c` extension.
- C is the mother of many modern programming languages.
