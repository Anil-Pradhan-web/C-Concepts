# 3. Conditions in C (Decision Making)

In real life we make decisions: "If it rains, I will take an umbrella."  
In C programming, we also make decisions using **control statements**. These are called conditional statements.

---

## 1. Why we need Conditions?

Conditions allow the program to choose between different paths.  
Without conditions, a program would run the same way every time, which is not useful for real software.

---

## 2. Types of Conditional Statements

C provides the following decision-making statements:

1. `if` statement
2. `if-else` statement
3. `else-if` ladder
4. Nested `if`
5. `switch` statement

---

## 3. if Statement

The `if` statement runs a block of code only if the condition is true.

### Syntax:
```c
if (condition) {
    // code runs if condition is true
}
```

### Example:
```c
#include <stdio.h>

int main() {
    int age = 18;

    if (age >= 18) {
        printf("You are eligible to vote.");
    }

    return 0;
}
```

### Output:
```
You are eligible to vote.
```

---

## 4. if-else Statement

The `if-else` statement provides two paths: one if condition is true, another if condition is false.

### Syntax:
```c
if (condition) {
    // code if true
} else {
    // code if false
}
```

### Example:
```c
#include <stdio.h>

int main() {
    int marks = 75;

    if (marks >= 40) {
        printf("You are passed.");
    } else {
        printf("You are failed.");
    }

    return 0;
}
```

### Output:
```
You are passed.
```

---

## 5. else-if Ladder

Used when there are more than two conditions to check.

### Syntax:
```c
if (condition1) {
    // code for condition 1
} else if (condition2) {
    // code for condition 2
} else {
    // code if none of the above is true
}
```

### Example: Grade Calculation
```c
#include <stdio.h>

int main() {
    int marks = 85;

    if (marks >= 90) {
        printf("Grade: A");
    } else if (marks >= 80) {
        printf("Grade: B");
    } else if (marks >= 70) {
        printf("Grade: C");
    } else if (marks >= 60) {
        printf("Grade: D");
    } else {
        printf("Grade: F");
    }

    return 0;
}
```

### Output:
```
Grade: B
```

---

## 6. Nested if

An `if` statement inside another `if` statement is called nested `if`.

### Example:
```c
#include <stdio.h>

int main() {
    int age = 25;
    int hasLicense = 1;  // 1 means yes, 0 means no

    if (age >= 18) {
        if (hasLicense == 1) {
            print("You can drive.");
        } else {
            printf("You need a license to drive.");
        }
    } else {
        printf("You are too young to drive.");
    }

    return 0;
}
```

### Output:
```
You can drive.
```

---

## 7. switch Statement

The `switch` statement is used when one variable can have many fixed values. It is cleaner than a long `else-if` ladder.

### Syntax:
```c
switch (variable) {
    case value1:
        // code
        break;
    case value2:
        // code
        break;
    default:
        // code if no case matches
}
```

### Example: Day of Week
```c
#include <stdio.h>

int main() {
    int day = 3;

    switch (day) {
        case 1:
            printf("Monday");
            break;
        case 2:
            printf("Tuesday");
            break;
        case 3:
            printf("Wednesday");
            break;
        case 4:
            printf("Thursday");
            break;
        case 5:
            printf("Friday");
            break;
        default:
            printf("Invalid day");
    }

    return 0;
}
```

### Output:
```
Wednesday
```

---

## 8. Difference between if-else and switch

| if-else | switch |
|---------|--------|
| Checks conditions (true/false) | Checks equality of a variable |
| Good for ranges (like `marks >= 60`) | Good for fixed values (like `day == 3`) |
| Can use logical operators (`&&`, `\|\|`) | Cannot use logical operators directly |
| More flexible | Faster for many fixed values |

---

## 9. Example Code: Voting Eligibility with Nested if

```c
#include <stdio.h>

int main() {
    int age;
    char hasVoterID;

    printf("Enter your age: ");
    scanf("%d", &age);

    printf("Do you have Voter ID? (y/n): ");
    scanf(" %c", &hasVoterID);

    if (age >= 18) {
        if (hasVoterID == 'y') {
            printf("You can vote.");
        } else {
            printf("You are eligible but need Voter ID.");
        }
    } else {
        printf("You are not eligible to vote.");
    }

    return 0;
}
```

---

## Key Points for Exam

- `if` runs code when condition is true.
- `if-else` gives two paths: true or false.
- `else-if` ladder is used for multiple conditions.
- Nested `if` is an `if` inside another `if`.
- `switch` is used for fixed values of one variable.
- `break` is important in `switch` to stop checking further cases.
- `default` runs when no `case` matches in `switch`.

---

## Common Mistakes by Beginners

1. Forgetting `break` in `switch` — all cases after the matched case will also run.
2. Using `=` instead of `==` inside `if` — `=` assigns, `==` compares.
3. Not putting condition inside parentheses `()` after `if`.
4. Forgetting `{ }` around multiple statements in `if` or `else`.
5. `switch` works with `int` and `char`, not with `float` or `double`.

---

## Real World Use in Software Engineering

- **Login systems:** If password is correct, allow access; else show error.
- **E-commerce:** If amount is greater than 500, give free shipping.
- **Games:** If player health is zero, game over.
- **ATM machines:** If pin is correct, show menu; else block card.
- **Grading systems:** `switch` or `if-else` to assign grades based on marks.

---

## Viva Questions

1. What is the difference between `if` and `if-else`?
2. When should we use `switch` instead of `if-else`?
3. What is the purpose of `break` in `switch`?
4. What is nested `if`? Give an example.
5. Can we use `float` in `switch`? Why or why not?
6. What happens if we forget `break` in a `switch` case?

---

## Quick Revision

- `if` = one path (true only).
- `if-else` = two paths (true or false).
- `else-if` = multiple paths.
- `switch` = fixed values of one variable.
- `break` stops `switch` from falling through.
- Condition goes inside `()` after `if` or `switch`.
