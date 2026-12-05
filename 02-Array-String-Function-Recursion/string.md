# Strings in C

## What is a String?

In C, there is no separate `string` data type like in Java or Python.  
A **string** is simply an array of characters (`char`) that ends with a special null character `\0`.

The `\0` tells C where the string ends. Without it, C will keep reading memory until it finds a `\0` by chance.

---

## How to Declare a String

### Syntax:
```c
char stringName[size];
```

### Example:
```c
char name[20];           // can store string up to 19 characters + \0
char greeting[] = "Hello";  // size is automatically 6 (5 letters + \0)
```

---

## String Initialization

### Method 1: Character by character
```c
char name[6] = {'H', 'e', 'l', 'l', 'o', '\0'};
```

### Method 2: Using double quotes (C adds `\0` automatically)
```c
char name[] = "Hello";
```

---

## Input and Output of Strings

### Output: `printf()`
```c
printf("%s", name);
```

### Input: `scanf()`
```c
char name[20];
printf("Enter your name: ");
scanf("%s", name);
```

**Important:** `scanf("%s", name)` stops reading at the first space. It cannot read multi-word names like "Anil Kumar".

### Input with spaces: `gets()` or `fgets()`
```c
char name[50];
gets(name);         // reads until Enter key (unsafe, not recommended)
fgets(name, 50, stdin);  // safer, reads up to 49 characters or newline
```

---

## Important String Functions (`string.h`)

To use these functions, include `#include <string.h>`.

| Function | Purpose | Example |
|----------|---------|---------|
| `strlen()` | Returns length of string | `strlen("Hello")` = 5 |
| `strcpy()` | Copies one string to another | `strcpy(dest, src)` |
| `strcat()` | Joins two strings | `strcat(str1, str2)` |
| `strcmp()` | Compares two strings | returns 0 if equal |

---

## Example Code: String Operations

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[20] = "Hello";
    char str2[20] = "World";
    char str3[40];

    // Length
    printf("Length of str1: %d\n", strlen(str1));

    // Copy
    strcpy(str3, str1);
    printf("Copied string: %s\n", str3);

    // Concatenate (join)
    strcat(str1, " ");
    strcat(str1, str2);
    printf("Joined string: %s\n", str1);

    // Compare
    char a[] = "Apple";
    char b[] = "Apple";
    if (strcmp(a, b) == 0) {
        printf("Strings are equal.\n");
    } else {
        printf("Strings are not equal.\n");
    }

    return 0;
}
```

### Output:
```
Length of str1: 5
Copied string: Hello
Joined string: Hello World
Strings are equal.
```

---

## Key Points for Exam

- String in C = array of characters ending with `\0`.
- `\0` is called the null terminator.
- `"Hello"` occupies 6 bytes in memory (5 characters + 1 null).
- `scanf("%s")` cannot read strings with spaces.
- Use `string.h` for string functions like `strlen`, `strcpy`, `strcat`, `strcmp`.
- `strcmp` returns 0 if both strings are equal.

---

## Common Mistakes by Beginners

1. Forgetting `\0` at end when initializing character by character.
2. Using `scanf` to read names with spaces — it stops at space.
3. Not including `#include <string.h>` before using string functions.
4. Comparing strings with `==` — always use `strcmp()`.
5. Not giving enough size in char array — causes buffer overflow.

---

## Real World Use in Software Engineering

- Storing user names, passwords, addresses.
- Text processing: editors, word processors.
- Command-line tools: reading file names, user input messages.
- Data validation: checking if entered password matches stored password.

---

## Viva Questions

1. How is a string stored in C?
2. What is the purpose of `\0` in a string?
3. What is the difference between `scanf` and `gets` for strings?
4. Which header file is needed for string functions?
5. How do you compare two strings in C?

---

## Quick Revision

- String = char array + `\0` at end.
- Declare: `char name[20];`
- Input: `scanf("%s", name)` (no spaces) or `fgets()`.
- Header: `#include <string.h>`
- Functions: `strlen`, `strcpy`, `strcat`, `strcmp`.
- Never use `==` to compare strings; use `strcmp`.
