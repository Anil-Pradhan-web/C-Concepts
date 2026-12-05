# 4. Loops in C

Sometimes we need to run the same block of code many times. For example, printing numbers from 1 to 100.  
Writing `printf` 100 times is not practical.  
**Loops** solve this problem by repeating code automatically.

---

## 1. What is a Loop?

A loop is a control statement that executes a block of code repeatedly as long as a condition is true.

---

## 2. Types of Loops in C

C has three types of loops:

1. `for` loop
2. `while` loop
3. `do-while` loop

---

## 3. for Loop

Used when we know **how many times** we want to repeat the code.

### Syntax:
```c
for (initialization; condition; increment/decrement) {
    // code to repeat
}
```

### Parts:
- **Initialization:** Runs once at the start (e.g., `i = 1`).
- **Condition:** Checked before every round. If true, loop runs. If false, loop stops.
- **Increment/Decrement:** Runs after every round (e.g., `i++`).

### Example: Print 1 to 5
```c
#include <stdio.h>

int main() {
    int i;

    for (i = 1; i <= 5; i++) {
        printf("%d\n", i);
    }

    return 0;
}
```

### Output:
```
1
2
3
4
5
```

---

## 4. while Loop

Used when we **do not know exactly** how many times to repeat. The condition is checked before every round.

### Syntax:
```c
initialization;
while (condition) {
    // code to repeat
    increment/decrement;
}
```

### Example: Print 1 to 5 using while
```c
#include <stdio.h>

int main() {
    int i = 1;

    while (i <= 5) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

### Output:
```
1
2
3
4
5
```

---

## 5. do-while Loop

Similar to `while`, but **the condition is checked after the first round**.  
So the code inside `do` runs **at least once**, even if the condition is false.

### Syntax:
```c
initialization;
do {
    // code to repeat
    increment/decrement;
} while (condition);
```

### Example: Print 1 to 5 using do-while
```c
#include <stdio.h>

int main() {
    int i = 1;

    do {
        printf("%d\n", i);
        i++;
    } while (i <= 5);

    return 0;
}
```

### Output:
```
1
2
3
4
5
```

---

## 6. Difference between while and do-while

| while loop | do-while loop |
|------------|---------------|
| Condition checked first | Condition checked last |
| May run zero times if condition is false | Runs at least once |
| Entry-controlled loop | Exit-controlled loop |

### Example showing the difference:
```c
#include <stdio.h>

int main() {
    int i = 6;

    // while loop
    while (i <= 5) {
        printf("While loop runs\n");
        i++;
    }

    // do-while loop
    i = 6;
    do {
        printf("Do-while loop runs once\n");
        i++;
    } while (i <= 5);

    return 0;
}
```

### Output:
```
Do-while loop runs once
```

---

## 7. Nested Loops

A loop inside another loop is called a **nested loop**.  
Commonly used for printing patterns (like stars, tables, matrices).

### Example: Print a square of stars
```c
#include <stdio.h>

int main() {
    int i, j;

    for (i = 1; i <= 3; i++) {      // outer loop (rows)
        for (j = 1; j <= 3; j++) {  // inner loop (columns)
            printf("* ");
        }
        printf("\n");  // new line after each row
    }

    return 0;
}
```

### Output:
```
* * *
* * *
* * *
```

---

## 8. break and continue

### break
Stops the loop immediately, even if condition is still true.

```c
for (i = 1; i <= 10; i++) {
    if (i == 5) {
        break;  // loop stops when i becomes 5
    }
    printf("%d\n", i);
}
// Output: 1 2 3 4
```

### continue
Skips the rest of the current round and moves to the next round.

```c
for (i = 1; i <= 5; i++) {
    if (i == 3) {
        continue;  // skip 3
    }
    printf("%d\n", i);
}
// Output: 1 2 4 5
```

---

## 9. Example Code: Multiplication Table

```c
#include <stdio.h>

int main() {
    int num, i;

    printf("Enter a number: ");
    scanf("%d", &num);

    printf("Multiplication table of %d:\n", num);

    for (i = 1; i <= 10; i++) {
        printf("%d x %d = %d\n", num, i, num * i);
    }

    return 0;
}
```

### Output (if user enters 7):
```
Enter a number: 7
Multiplication table of 7:
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

---

## Key Points for Exam

- `for` loop: best when number of repetitions is known.
- `while` loop: condition checked before entering.
- `do-while` loop: runs at least once, condition checked at end.
- Nested loop: a loop inside another loop.
- `break`: exits the loop completely.
- `continue`: skips current iteration and goes to next.
- Infinite loop: when condition never becomes false (dangerous).

---

## Common Mistakes by Beginners

1. Forgetting to increment/decrement the loop variable — causes infinite loop.
2. Putting semicolon `;` after `for` or `while` — loop body becomes empty.
   ```c
   for (i = 1; i <= 5; i++);  // Wrong! This does nothing
   printf("%d", i);
   ```
3. Using `break` outside a loop or `switch` — causes error.
4. Confusing `while` and `do-while` — remember `do-while` runs at least once.

---

## Real World Use in Software Engineering

- **Billing software:** Loop through all items in a cart to calculate total.
- **Games:** Game loop runs continuously until player quits.
- **Data processing:** Loop through thousands of records in a file or database.
- **Menus:** `do-while` is perfect for showing a menu until user chooses exit.
- **Password retry:** Loop until user enters correct password (with max attempts).

---

## Viva Questions

1. What is the difference between `while` and `do-while`?
2. What is an infinite loop? How does it happen?
3. What is the use of `break` in a loop?
4. What is the use of `continue` in a loop?
5. What is a nested loop? Give one real example.
6. Which loop is best when you know the exact number of repetitions?

---

## Quick Revision

- `for` = known repetitions.
- `while` = condition first, may not run.
- `do-while` = runs at least once.
- `break` = stop loop.
- `continue` = skip current round.
- Nested loop = loop inside loop.
- Don't forget to update loop variable, else infinite loop.
