# 2. Basics of C (Variables, Data Types, Operators)

In this chapter we will learn the building blocks of C: variables, data types, constants, operators, and input/output.

## What are Basics?

Basics are the smallest parts of a C program. Just like bricks are needed to build a house, variables and data types are needed to write any C program.

---

## 1. Variables

A **variable** is a name given to a memory location where we store data.  
The value inside a variable can change during the program.

### Rules for naming variables:
- Can contain letters (`a-z`, `A-Z`), digits (`0-9`), and underscore (`_`).
- Must start with a letter or underscore. Cannot start with a digit.
- No spaces or special characters like `@`, `#`, `$`, `%`.
- C is case-sensitive, so `age`, `Age`, and `AGE` are different variables.

### How to declare a variable:
```c
int age;
float marks;
char grade;
```

### How to assign a value:
```c
age = 20;
marks = 85.5;
grade = 'A';
```

### Declaration and initialization together:
```c
int age = 20;
float marks = 85.5;
char grade = 'A';
```

---

## 2. Data Types

Data types tell the compiler what kind of data a variable will store and how much memory to use.

| Data Type | Keyword | Size (approx) | Stores |
|-----------|---------|---------------|--------|
| Integer | `int` | 2 or 4 bytes | Whole numbers like `10`, `-5`, `100` |
| Character | `char` | 1 byte | Single character like `'A'`, `'z'`, `'5'` |
| Floating point | `float` | 4 bytes | Decimal numbers like `3.14`, `85.5` |
| Double precision | `double` | 8 bytes | Big decimal numbers with more accuracy |
| Void | `void` | — | No value (used in functions) |

### Example:
```c
int rollNumber = 101;
char section = 'B';
float percentage = 78.5;
double salary = 45000.75;
```

---

## 3. Constants

A **constant** is a value that cannot change during the program.

### Ways to create constants:

**1. Using `const` keyword:**
```c
const int MAX = 100;
```

**2. Using `#define`:**
```c
#define PI 3.14
```

---

## 4. Operators

Operators are symbols that perform operations on variables and values.

### A. Arithmetic Operators
Used for math calculations.

| Operator | Meaning | Example |
|----------|---------|---------|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus (remainder) | `a % b` |

### B. Relational Operators
Used to compare two values. Result is either `1` (true) or `0` (false).

| Operator | Meaning | Example |
|----------|---------|---------|
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal | `a >= b` |
| `<=` | Less than or equal | `a <= b` |

### C. Logical Operators
Used to combine conditions.

| Operator | Meaning | Example |
|----------|---------|---------|
| `&&` | Logical AND | `a > 0 && b > 0` |
| `\|\|` | Logical OR | `a > 0 \|\| b > 0` |
| `!` | Logical NOT | `!(a == b)` |

### D. Assignment Operators
Used to assign values to variables.

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Simple assignment | `a = 10;` |
| `+=` | Add and assign | `a += 5;` (same as `a = a + 5`) |
| `-=` | Subtract and assign | `a -= 5;` |
| `*=` | Multiply and assign | `a *= 5;` |
| `/=` | Divide and assign | `a /= 5;` |

### E. Increment and Decrement Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `++` | Increase by 1 | `a++` or `++a` |
| `--` | Decrease by 1 | `a--` or `--a` |

---

## 5. Input and Output

### Output: `printf()`
Used to show output on the screen.

```c
printf("Hello");
printf("Age is %d", age);
printf("Marks is %f", marks);
```

Common format specifiers:
- `%d` – for integer (`int`)
- `%f` – for float (`float`)
- `%c` – for character (`char`)
- `%lf` – for double (`double`)

### Input: `scanf()`
Used to take input from the user through keyboard.

```c
int age;
printf("Enter your age: ");
scanf("%d", &age);
```

**Important:** Always use `&` (address-of operator) before the variable in `scanf`.

---

## 6. Example Code

This program takes two numbers from the user and performs addition, subtraction, multiplication, and division.

```c
#include <stdio.h>

int main() {
    int a, b;
    float sum, sub, mul, div;

    printf("Enter first number: ");
    scanf("%d", &a);

    printf("Enter second number: ");
    scanf("%d", &b);

    sum  = a + b;
    sub  = a - b;
    mul  = a * b;
    div  = a / b;   // Note: integer division

    printf("Sum = %f\n", sum);
    printf("Subtraction = %f\n", sub);
    printf("Multiplication = %f\n", mul);
    printf("Division = %f\n", div);

    return 0;
}
```

## Output

```
Enter first number: 10
Enter second number: 5
Sum = 15.000000
Subtraction = 5.000000
Multiplication = 50.000000
Division = 2.000000
```

---

## Key Points for Exam

- Variable is a named memory location.
- Variable name cannot start with a digit.
- C is case-sensitive.
- Common data types: `int`, `char`, `float`, `double`.
- `const` keyword is used to create constants.
- `%d` for int, `%f` for float, `%c` for char, `%lf` for double.
- `scanf()` needs `&` before variable name.
- Every statement ends with semicolon `;`.

---

## Common Mistakes by Beginners

1. Forgetting `&` in `scanf("%d", age);` — should be `&age`.
2. Declaring variable after using it — declare at the start.
3. Using `=` instead of `==` in comparisons — `=` assigns, `==` compares.
4. Integer division gives integer result — `5 / 2 = 2`, not `2.5`. Use `float` for decimals.
5. Forgetting `#include <stdio.h>` before `printf` and `scanf`.

---

## Real World Use in Software Engineering

- Variables and data types are used in every software to store user data (age, salary, name, marks).
- Operators are used in calculators, billing software, games, and financial systems.
- `scanf` and `printf` are used in command-line tools and console applications.

---

## Viva Questions

1. What is a variable? Give an example.
2. What is the difference between `float` and `double`?
3. What is the output of `10 % 3`?
4. Why do we use `&` in `scanf`?
5. What is the difference between `=` and `==`?
6. What is a constant? How is it different from a variable?

---

## Quick Revision

- Variable = named box to store data.
- Data type = kind of data (`int`, `char`, `float`, `double`).
- Constant = value that does not change.
- Operators = symbols for math, comparison, logic.
- `printf` shows output; `scanf` takes input.
- Use `&` with `scanf`.
