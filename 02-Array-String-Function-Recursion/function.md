# Functions in C

## What is a Function?

A **function** is a block of code that performs a specific task.  
Instead of writing the same code again and again, you write it once in a function and call it whenever needed.

Think of a function like a machine: you give it input, it does some work, and gives you output.

---

## Why we need Functions?

- **Code reusability:** Write once, use many times.
- **Easy to debug:** Find errors in small blocks.
- **Better organization:** Big program is divided into small parts.
- **Teamwork:** Different people can write different functions.

---

## Parts of a Function

Every function has three parts:

1. **Function declaration (prototype):** Tells compiler about the function before it is used.
2. **Function definition:** Actual code of the function.
3. **Function call:** Using the function in the program.

---

## Function Syntax

### Declaration:
```c
returnType functionName(parameters);
```

### Definition:
```c
returnType functionName(parameters) {
    // code
    return value;
}
```

### Call:
```c
functionName(arguments);
```

---

## Example Code: Simple Function

This program calculates the square of a number using a function.

```c
#include <stdio.h>

// Function declaration
int square(int num);

int main() {
    int number, result;

    printf("Enter a number: ");
    scanf("%d", &number);

    // Function call
    result = square(number);

    printf("Square of %d is %d\n", number, result);

    return 0;
}

// Function definition
int square(int num) {
    return num * num;
}
```

### Output:
```
Enter a number: 7
Square of 7 is 49
```

---

## Types of Functions

### 1. Library Functions (Built-in)
Already written by C creators. You just use them.
Examples: `printf()`, `scanf()`, `sqrt()`, `strlen()`.

### 2. User-Defined Functions
Written by the programmer.
Example: `square()` function above.

---

## Function with No Return Value (`void`)

If a function does not return any value, its return type is `void`.

```c
void showMessage() {
    printf("Hello from function!\n");
}
```

Call it:
```c
showMessage();
```

---

## Function Parameters (Pass by Value)

When you call a function, you pass values to it. These are called **arguments**.  
Inside the function, they are received as **parameters**.

C uses **pass by value**, which means a copy of the value is sent. Changes inside the function do not affect the original variable.

### Example:
```c
#include <stdio.h>

void add(int a, int b) {
    int sum = a + b;
    printf("Sum = %d\n", sum);
}

int main() {
    int x = 10, y = 20;
    add(x, y);   // values 10 and 20 are copied to a and b
    return 0;
}
```

---

## Example Code: Function with Return and Parameters

This program checks if a number is even or odd using a function.

```c
#include <stdio.h>

// Function declaration
int isEven(int num);

int main() {
    int n;
    printf("Enter a number: ");
    scanf("%d", &n);

    if (isEven(n)) {
        printf("%d is Even\n", n);
    } else {
        printf("%d is Odd\n", n);
    }

    return 0;
}

// Function definition
int isEven(int num) {
    if (num % 2 == 0) {
        return 1;  // true
    } else {
        return 0;  // false
    }
}
```

---

## Key Points for Exam

- Function = reusable block of code.
- Three parts: declaration, definition, call.
- `main()` is also a function — program starts from there.
- `void` means no return value.
- C uses pass by value (copy is sent, original is safe).
- Every function must have a return type.
- A function can return only one value.

---

## Common Mistakes by Beginners

1. Forgetting function declaration before `main()`.
2. Mismatch between declaration, definition, and call (return type or parameters).
3. Forgetting `return` statement in non-void function.
4. Calling function with wrong number of arguments.
5. Confusing parameter (in definition) with argument (in call).

---

## Real World Use in Software Engineering

- **Calculator:** separate functions for add, subtract, multiply, divide.
- **Login system:** one function to validate password, another to show menu.
- **Games:** separate functions for move player, check collision, draw screen.
- **Banking:** separate functions for deposit, withdraw, check balance.

---

## Viva Questions

1. What is a function? Why is it used?
2. What is the difference between function declaration and definition?
3. What is `void` in a function?
4. What is pass by value?
5. Can a function return more than one value? How?

---

## Quick Revision

- Function = reusable code block.
- Declaration tells compiler; definition has actual code.
- `main()` starts the program.
- `void` = no return value.
- Pass by value = original variable is not changed.
- Break big program into small functions.
