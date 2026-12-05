# Arrays in C

## What is an Array?

An **array** is a collection of elements of the **same data type** stored together in memory.  
Instead of creating many separate variables like `num1`, `num2`, `num3`, you can create one array and store all values in it.

Think of an array like a row of lockers. Each locker has a number (called **index**) and holds one value.

---

## Why we need Arrays?

- If you want to store marks of 100 students, you don't need 100 variables.
- One array can hold all 100 marks.
- Easy to loop through and process all values.

---

## How to Declare an Array

### Syntax:
```c
dataType arrayName[size];
```

### Example:
```c
int marks[5];        // array of 5 integers
float price[10];     // array of 10 floats
char grade[3];       // array of 3 characters
```

---

## How to Initialize an Array

### At declaration:
```c
int marks[5] = {85, 90, 78, 92, 88};
```

### Without size (C counts automatically):
```c
int marks[] = {85, 90, 78, 92, 88};   // size becomes 5
```

---

## Array Index

- Index starts from **0**.
- First element is at index `0`.
- Last element is at index `size - 1`.

### Example:
```c
int marks[5] = {85, 90, 78, 92, 88};
// marks[0] = 85
// marks[1] = 90
// marks[2] = 78
// marks[3] = 92
// marks[4] = 88
```

---

## Accessing and Changing Array Elements

```c
marks[0] = 95;   // change first element to 95
printf("%d", marks[2]);   // print third element (78)
```

---

## Example Code: Sum and Average of Array

```c
#include <stdio.h>

int main() {
    int marks[5];
    int i, sum = 0;
    float avg;

    printf("Enter marks of 5 students:\n");
    for (i = 0; i < 5; i++) {
        scanf("%d", &marks[i]);
    }

    for (i = 0; i < 5; i++) {
        sum = sum + marks[i];
    }

    avg = sum / 5.0;

    printf("Total marks = %d\n", sum);
    printf("Average marks = %.2f\n", avg);

    return 0;
}
```

### Output:
```
Enter marks of 5 students:
85
90
78
92
88
Total marks = 433
Average marks = 86.60
```

---

## Two-Dimensional (2D) Array

A 2D array is like a table with rows and columns. It is an array of arrays.

### Syntax:
```c
dataType arrayName[rows][columns];
```

### Example:
```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

### Accessing 2D array:
```c
matrix[0][0] = 1;   // row 0, column 0
matrix[1][2] = 6;   // row 1, column 2
```

---

## Example Code: 2D Array (Matrix)

```c
#include <stdio.h>

int main() {
    int matrix[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };
    int i, j;

    printf("Matrix elements:\n");
    for (i = 0; i < 2; i++) {
        for (j = 0; j < 3; j++) {
            printf("%d ", matrix[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

### Output:
```
Matrix elements:
1 2 3
4 5 6
```

---

## Key Points for Exam

- Array stores elements of the **same data type**.
- Array index starts from **0**.
- If array size is 5, valid indexes are 0, 1, 2, 3, 4.
- Accessing index beyond size causes **undefined behavior** (garbage value or crash).
- 2D array needs two indexes: `[row][column]`.
- Arrays are stored in **contiguous memory** (one after another).

---

## Common Mistakes by Beginners

1. **Starting index from 1** — in C, it always starts from 0.
2. **Accessing marks[5] in a 5-element array** — valid indexes are 0 to 4 only.
3. **Forgetting to initialize array** — garbage values may be present.
4. **Using wrong size in loop** — use `i < size`, not `i <= size`.

---

## Real World Use in Software Engineering

- Storing lists of data: student marks, employee salaries, product prices.
- Game development: storing game board (chess, tic-tac-toe) using 2D arrays.
- Image processing: images are stored as 2D arrays of pixels.
- Data analysis: processing large datasets using arrays.

---

## Viva Questions

1. What is an array? Why is it used?
2. What is the starting index of an array in C?
3. What is the difference between 1D and 2D array?
4. What happens if you access an index outside the array size?
5. How do you calculate the last valid index of an array?

---

## Quick Revision

- Array = collection of same-type elements.
- Index starts at 0.
- Declare: `int arr[5];`
- Access: `arr[0]` is first element.
- 2D array = table with rows and columns.
- Loop through array using `for` loop.
