# Structures and Unions in C

## What is a Structure?

A **structure** (keyword: `struct`) is a user-defined data type that groups together different types of variables under one name.

Example: A student has name (string), roll number (int), and marks (float). All are different types but belong to one student. A structure keeps them together.

---

## Declaring a Structure

### Syntax:
```c
struct structureName {
    dataType member1;
    dataType member2;
    ...
};
```

### Example:
```c
struct Student {
    char name[50];
    int roll;
    float marks;
};
```

---

## Declaring Structure Variables

After defining the structure, we create variables of that type:

```c
struct Student s1;       // variable s1
struct Student s2, s3;   // multiple variables
```

Or combine definition and declaration:

```c
struct Student {
    char name[50];
    int roll;
    float marks;
} s1, s2;
```

---

## Accessing Structure Members

We use the **dot operator (`.`)** to access members.

```c
s1.roll = 101;
s1.marks = 85.5;
strcpy(s1.name, "Anil");   // need string.h for strcpy
```

---

## Example Code: Structure

```c
#include <stdio.h>
#include <string.h>

struct Student {
    char name[50];
    int roll;
    float marks;
};

int main() {
    struct Student s1;

    printf("Enter name: ");
    gets(s1.name);

    printf("Enter roll number: ");
    scanf("%d", &s1.roll);

    printf("Enter marks: ");
    scanf("%f", &s1.marks);

    printf("\n--- Student Details ---\n");
    printf("Name: %s\n", s1.name);
    printf("Roll: %d\n", s1.roll);
    printf("Marks: %.2f\n", s1.marks);

    return 0;
}
```

### Output:
```
Enter name: Anil Kumar
Enter roll number: 101
Enter marks: 85.50

--- Student Details ---
Name: Anil Kumar
Roll: 101
Marks: 85.50
```

---

## Array of Structures

We can make an array of structures to store many records.

```c
struct Student s[5];   // array of 5 students
s[0].roll = 1;
s[1].roll = 2;
```

---

## Nested Structures

A structure inside another structure.

```c
struct Date {
    int day, month, year;
};

struct Student {
    char name[50];
    struct Date dob;   // nested structure
    int roll;
};
```

Access:
```c
s1.dob.day = 15;
```

---

## Pointer to Structure

We can create a pointer that points to a structure.

```c
struct Student s1;
struct Student *ptr = &s1;
```

To access members through pointer, use **arrow operator (`->`)**:

```c
ptr->roll = 101;      // same as (*ptr).roll = 101;
ptr->marks = 85.5;
```

---

## typedef with Structures

`typedef` gives a new name to a type, so we don't have to write `struct` every time.

```c
typedef struct {
    char name[50];
    int roll;
    float marks;
} Student;

// Now we can use directly:
Student s1;
```

---

## What is a Union?

A **union** (keyword: `union`) is similar to a structure, but **all members share the same memory location**.

Only one member can hold a value at a time. The size of a union is equal to the size of its **largest member**.

### Syntax:
```c
union unionName {
    dataType member1;
    dataType member2;
    ...
};
```

### Example:
```c
union Data {
    int i;
    float f;
    char c;
};
```

---

## Difference between Structure and Union

| Structure | Union |
|-----------|-------|
| Keyword: `struct` | Keyword: `union` |
| Each member has its own memory | All members share same memory |
| Size = sum of all members | Size = size of largest member |
| Can access all members at once | Only one member meaningful at a time |
| Used for records (student, employee) | Used when one value can be of different types |

---

## Example Code: Union

```c
#include <stdio.h>

union Data {
    int i;
    float f;
    char c;
};

int main() {
    union Data d;

    d.i = 10;
    printf("Integer: %d\n", d.i);

    d.f = 220.5;
    printf("Float: %.2f\n", d.f);   // overwrites integer

    d.c = 'A';
    printf("Character: %c\n", d.c); // overwrites float

    return 0;
}
```

### Output:
```
Integer: 10
Float: 220.50
Character: A
```
*(Note: When we assign `f`, the previous value of `i` is lost because they share memory)*

---

## Key Points for Exam

- `struct` groups different data types under one name.
- Use dot (`.`) operator to access structure members with variable.
- Use arrow (`->`) operator to access members with structure pointer.
- Size of structure = sum of sizes of all members (plus padding).
- `union` members share same memory — size = largest member.
- Only one union member can hold valid data at a time.
- `typedef` lets us create short names for structures.
- `struct` is used for records; `union` is used for memory saving / type mixing.

---

## Common Mistakes by Beginners

1. **Forgetting semicolon `;` after structure/union definition.**
2. **Using dot (`.`) with pointer instead of arrow (`->`).**
3. **Trying to access all union members at once** — only last assigned value is valid.
4. **Not initializing structure members** — garbage values.
5. **Forgetting `string.h`** when using `strcpy` with char arrays in structures.

---

## Real World Use in Software Engineering

- **Structure:** Student records, employee database, bank account, game player stats.
- **Union:** Handling different data types in same memory (e.g., a value that can be int, float, or char depending on situation).
- **Network programming:** Packet headers often use structures and unions.
- **Embedded systems:** Registers and hardware flags are often modeled using unions.
- **Compilers:** Symbol tables use structures to store variable names, types, addresses.

---

## Viva Questions

1. What is the difference between structure and union?
2. How do you access structure members using a pointer?
3. What is `typedef` and why is it used with structures?
4. What is the size of a union?
5. Can a structure contain another structure? (Nested structure)
6. Which operator is used to access structure members: `.` or `->`?

---

## Quick Revision

- `struct` = group of different data types, each has own memory.
- `.` operator for structure variable.
- `->` operator for structure pointer.
- `union` = members share memory, size = largest member.
- `typedef` = short name for struct.
- Nested structure = structure inside structure.
