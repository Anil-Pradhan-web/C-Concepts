# Strings in C

## 1. What is a String in C?

C has **no built-in `string` data type**. A C string is a **1D `char` array terminated by the null character `'\0'`** (ASCII value `0`).

```
char word[] = "Hi!";

Index:     [0]    [1]    [2]    [3]
Char:     | 'H' || 'i' || '!' || '\0' |
ASCII:     72     105    33      0     <-- Stops printf("%s") / strlen() here!
```

- **Crucial Distinction (`'\0'` vs `'0'`):** `'\0'` has integer value `0` (end of string). `'0'` is the printable digit zero with ASCII value **`48`**!
- **Why `'\0'` is mandatory:** Functions like `printf("%s", s)` and `strlen(s)` keep reading byte-by-byte until they hit `'\0'`. Missing `'\0'` causes an out-of-bounds memory read (garbage output or crash).

---

## 2. `char s[]` vs `char *p` (Massive Exam & Crash Trap!)

```c
char s[] = "Hello";   // 1. Character array on the STACK (size = 6 bytes, MUTABLE)
char *p  = "Hello";   // 2. Pointer to a STRING LITERAL in READ-ONLY memory (.rodata)
```

| Feature | `char s[] = "Hello";` | `char *p = "Hello";` |
|---|---|---|
| **Where string lives** | Copied into writable stack array | Stored in read-only segment (`.rodata`) |
| `s[0] = 'M';` | **Valid!** Changes `"Hello"` → `"Mello"` | **Undefined Behavior / Segfault!** (`p[0] = 'M'` crashes) |
| `s = "World";` | **Compile Error** (array name isn't assignable) | **Valid!** Re-points `p` to another string literal |
| `sizeof(s)` vs `sizeof(p)` | `6` (includes `'\0'`) | `4` or `8` (size of a pointer on your CPU!) |

> **Best Practice:** Always write `const char *p = "Hello";` for string literals so the compiler catches accidental edits at compile time.

---

## 3. `sizeof` vs `strlen`

```c
char str[20] = "Hello";
printf("sizeof = %zu\n", sizeof(str));   // 20 (total buffer capacity in bytes)
printf("strlen = %zu\n", strlen(str));   // 5  (chars BEFORE '\0', ignores buffer capacity)
```
- Notice `strlen()` returns `size_t` — always print it with **`%zu`**, NOT `%d`.
- Note also: `strlen` is **$O(n)$** (scans for `'\0'`). Never put `strlen(s)` inside a `for` loop condition (`for (int i = 0; i < strlen(s); i++)`), because that turns an $O(n)$ loop into $O(n^2)$! Store `size_t len = strlen(s);` before the loop.

---

## 4. Safe String Input & Output (Why `gets()` is Banned)

| Function | Behavior with Spaces | Buffer Overflow Safe? | Verdict |
|---|---|---|---|
| `scanf("%s", buf)` | **Stops at first whitespace** | Only if width specified (`%19s`) | Good for single words |
| `gets(buf)` | Reads spaces until `\n` | **NO! Removed in C11!** | **NEVER use** (fails modern compilers + security flaw) |
| `fgets(buf, sizeof(buf), stdin)` | Reads spaces until `\n` or `size-1` | **YES** | **Recommended standard way** |

### Two Classic `fgets()` Pitfalls & Fixes

1. **`fgets()` keeps the trailing `'\n'` inside the string!**
   If you type `Anil` + Enter, `buf` holds `"Anil\n\0"` (length 5, not 4!). Strip it cleanly using `<string.h>`:
   ```c
   fgets(name, sizeof(name), stdin);
   name[strcspn(name, "\n")] = '\0';   // finds '\n' (or '\0') and replaces with '\0'
   ```
2. **Mixing `scanf("%d", &age)` before `fgets()` skips input!**
   `scanf("%d", &age)` reads the number and leaves `'\n'` in `stdin`. The next `fgets()` sees `'\n'` immediately and reads an empty string!  
   **Fix:** Clear the input buffer after `scanf`:
   ```c
   int ch;
   while ((ch = getchar()) != '\n' && ch != EOF) { }
   ```

---

## 5. Essential `<string.h>` Functions

| Function | Purpose | Exact Behavior & Return Value | Safe Bounded Alternative |
|---|---|---|---|
| `strlen(s)` | Length excluding `'\0'` | Returns `size_t` | `strnlen` (POSIX) |
| `strcpy(dst, src)` | Copies `src` (including `'\0'`) to `dst` | Returns `dst`; crashes if `dst` too small | `snprintf(dst, sizeof(dst), "%s", src)` |
| `strcat(dst, src)` | Appends `src` onto end of `dst` | `dst` must have room for both + `'\0'` | `strncat(dst, src, rem)` |
| `strcmp(s1, s2)` | Lexicographical (ASCII) compare | **`0`** if equal, **`< 0`** if `s1 < s2`, **`> 0`** if `s1 > s2` | `strncmp(s1, s2, n)` |
| `strchr(s, ch)` | Find first occurrence of char `ch` | Pointer to match, or `NULL` | — |
| `strstr(hay, needle)` | Find substring | Pointer to first match, or `NULL` | — |

> **Why `strcmp(a, b) == 0` (NOT `a == b`)?**  
> Comparing `a == b` compares **memory addresses** of the two arrays, which are always different even when contents match!

---

## 6. Classic Exam Coding: Manual String Functions (Without `<string.h>`)

University exams frequently forbid `<string.h>` and ask you to implement length, copy, reverse, or palindrome checks manually:

```c
#include <stdio.h>

size_t my_strlen(const char s[]) {
    size_t len = 0;
    while (s[len] != '\0') {
        len++;
    }
    return len;
}

void my_reverse(char s[]) {
    size_t left = 0;
    size_t right = my_strlen(s);
    if (right == 0) return;
    right--;

    while (left < right) {
        char tmp = s[left];
        s[left] = s[right];
        s[right] = tmp;
        left++;
        right--;
    }
}

int is_palindrome(const char s[]) {
    size_t left = 0, right = my_strlen(s);
    if (right == 0) return 1;
    right--;

    while (left < right) {
        if (s[left] != s[right]) return 0;
        left++;
        right--;
    }
    return 1;
}

int main(void) {
    char word[] = "radar";
    printf("Length = %zu\n", my_strlen(word));
    printf("Palindrome? %s\n", is_palindrome(word) ? "Yes" : "No");

    char text[] = "Hello";
    my_reverse(text);
    printf("Reversed = %s\n", text);
    return 0;
}
```
**Output:**
```
Length = 5
Palindrome? Yes
Reversed = olleH
```

---

## 7. Exam Output Prediction Traps

### Trap 1: Character Array Without `'\0'`
```c
char a[] = {'H', 'i'};
char b[] = "Hi";
printf("%zu %zu\n", sizeof(a), sizeof(b));
```
**Output:** `2 3`  
**Why:** `'H', 'i'` has no automatic `'\0'` (2 bytes, and calling `printf("%s", a)` is **UB**!). `"Hi"` automatically adds `'\0'` (3 bytes).

### Trap 2: Embedded `'\0'` Inside String
```c
char s[] = "AB\0CD";
printf("%s %zu %zu\n", s, strlen(s), sizeof(s));
```
**Output:** `AB 2 6`  
**Why:** `printf("%s")` and `strlen` stop at the first `'\0'` (index 2), while `sizeof` measures the whole array (`A`, `B`, `\0`, `C`, `D`, `\0` = 6 bytes).

### Trap 3: `strcmp` Non-Zero Return Values
`if (strcmp("cat", "dog"))` is **TRUE**! Because `"cat" != "dog"`, `strcmp` returns a negative non-zero integer, and in C any non-zero integer is true! Always explicitly write `if (strcmp(a, b) == 0)`.

---

## 8. Viva Questions & Answers

1. **Why was `gets()` removed in the C11 standard?**  
   Because `gets()` has no parameter to limit how many characters it reads, making buffer overflows trivial to exploit. Use `fgets(buf, sizeof(buf), stdin)` instead.

2. **What is the difference between `char s[] = "abc"` and `char *p = "abc"`?**  
   `s` creates a writable array copy on the stack (`sizeof(s) == 4`), so `s[0] = 'x'` works. `p` points to a string literal in read-only memory (`sizeof(p) == 4 or 8`), so modifying `p[0]` causes undefined behavior / segfault.

3. **How do you remove the newline stored by `fgets()`?**  
   Using `buf[strcspn(buf, "\n")] = '\0';`, which safely replaces `'\n'` with `'\0'` if present.

4. **Why does `str1 == str2` fail to compare string contents?**  
   Array names decay to pointers (memory addresses), so `==` checks whether both strings live at the same RAM address, not whether their characters match.

5. **What does `strcmp("apple", "banana")` return?**  
   A negative integer (`< 0`), because at the first mismatch `'a'` (ASCII 97) is less than `'b'` (ASCII 98).

---

## 9. Quick Revision Cheat Sheet

- **C String = `char[]` ending in `'\0'` (ASCII 0).**
- **`sizeof("Hi") == 3`** vs **`strlen("Hi") == 2`** (print `size_t` with `%zu`).
- **Safe input:** `fgets(s, sizeof(s), stdin); s[strcspn(s, "\n")] = '\0';`.
- **Compare:** `strcmp(a, b) == 0` (equal), `< 0` (`a < b`), `> 0` (`a > b`).
- **Never mutate string literals** via `char *p = "abc";`.
