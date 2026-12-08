# Arrays in C

## 1. What is an Array, and How Does It Live in Memory?

An **array** is a fixed-size collection of elements of the **same data type** stored in **contiguous (back-to-back) memory locations**.

```
int arr[5] = {10, 20, 30, 40, 50};   // Suppose sizeof(int) = 4 bytes, base address = 1000

Index:      [0]       [1]       [2]       [3]       [4]
Value:   |  10   | |  20   | |  30   | |  40   | |  50   |
Address:  1000      1004      1008      1012      1016
```

### Why Indexing Starts at `0` (Address Formula — Exam Favorite!)
An index is actually an **offset** (how many elements away from the start). The CPU calculates any element's address in $O(1)$ constant time using:

$$\text{Address}(\text{arr}[i]) = \text{Base Address} + i \times \text{sizeof}(\text{data\_type})$$

So `arr[0]` is at `Base + 0`, `arr[3]` is at `1000 + 3 * 4 = 1012`.

---

## 2. Declaration & Initialization Rules

| Pattern | Result in Memory (`int a[5]`) | Exam Note |
|---|---|---|
| `int a[5];` (local/auto) | `[?, ?, ?, ?, ?]` (Garbage!) | Local uninitialized arrays hold garbage values |
| `int a[5] = {10, 20, 30, 40, 50};` | `[10, 20, 30, 40, 50]` | Full initialization |
| `int a[5] = {10, 20};` | `[10, 20, 0, 0, 0]` | **Partial init zeroes all remaining elements!** |
| `int a[5] = {0};` | `[0, 0, 0, 0, 0]` | Fast idiom to zero out an entire array |
| `int a[] = {10, 20, 30};` | Size automatically = `3` | Valid only when initialized immediately |
| `int a[5] = {[1] = 7, [4] = 9};` | `[0, 7, 0, 0, 9]` | C99 Designated Initializers |

- **Illegal:** `int a[5]; a = {1, 2, 3, 4, 5};` — you cannot assign an entire array after declaration. Also `a = b;` (copying one array to another with `=`) is illegal; copy element-by-element or use `memcpy()`.

---

## 3. Array Decay, `sizeof`, and `arr` vs `&arr`

### Finding Array Length Safely
```c
int arr[] = {10, 20, 30, 40, 50};
size_t len = sizeof(arr) / sizeof(arr[0]);   // 20 / 4 = 5
```
**Crucial Limitation:** This **only** works in the scope where the array was declared. When passed to a function, an array **decays into a pointer** to its first element (`int *`), so `sizeof(arr)` inside a function returns the pointer size (4 or 8 bytes), NOT the array size! Always pass `size` as a separate parameter.

### `arr` vs `&arr` (High-Value Interview & GATE Trap)
- `arr` has type `int *` (pointer to first element `arr[0]`). `arr + 1` advances by **`sizeof(int)`** (4 bytes).
- `&arr` has type `int (*)[5]` (pointer to the *whole* 5-element array). `&arr + 1` advances by **`5 * sizeof(int)`** (20 bytes)!
- Even though `printf("%p %p", (void*)arr, (void*)&arr)` prints the **same starting address**, their pointer arithmetic steps are completely different.

---

## 4. Passing 1D Arrays to Functions

Because arrays decay to pointers, modifying an array parameter inside a function modifies the **original array** in the caller:

```c
#include <stdio.h>

void doubleElements(int a[], int n) {   // identical to: void doubleElements(int *a, int n)
    for (int i = 0; i < n; i++) {
        a[i] *= 2;
    }
}

int main(void) {
    int nums[4] = {1, 2, 3, 4};
    doubleElements(nums, 4);

    for (int i = 0; i < 4; i++) {
        printf("%d ", nums[i]);   // Output: 2 4 6 8
    }
    return 0;
}
```

---

## 5. Two-Dimensional (2D) Arrays & Row-Major Order

In C, a 2D array `int m[2][3]` is an **array of 2 arrays, each of 3 `int`s**. Even though we visualize it as a grid, RAM is 1D, so C stores it **row-by-row (Row-Major Order)**:

```
Logical Grid:                   Physical RAM (Row-Major):
Col:  0   1   2                 [0][0] [0][1] [0][2] | [1][0] [1][1] [1][2]
Row 0: 1   2   3                  1      2      3       4      5      6
Row 1: 4   5   6                Base +0 +4     +8      +12    +16    +20
```

### Row-Major Address Formula (Exam Favorite!)
For `T m[R][C]` at `Base`:

$$\text{Address}(m[i][j]) = \text{Base} + (i \times C + j) \times \text{sizeof}(T)$$

**Why Passing a 2D Array Requires the Column Count `C`:**  
Look at the formula above — `i * C + j` needs `C` (number of columns) to know how many elements to skip to reach row `i`! That is why `void print(int m[][3], int rows)` compiles, while `void print(int m[][], int rows)` is a **compile error**.

---

## 6. Classic Exam Algorithms (With Dry Runs)

### Algorithm 1: Binary Search ($O(\log n)$ on Sorted Array)
```c
#include <stdio.h>

int binarySearch(const int arr[], int n, int target) {
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;   // avoids (low + high) integer overflow
        if (arr[mid] == target) return mid;
        if (arr[mid] < target)  low = mid + 1;
        else                    high = mid - 1;
    }
    return -1;
}

int main(void) {
    int arr[] = {10, 20, 30, 40, 50, 60};
    int idx = binarySearch(arr, 6, 40);
    printf("Found at index: %d\n", idx);    // Output: Found at index: 3
    return 0;
}
```
**Dry Run (`target = 40`, `n = 6`):**
- Pass 1: `low = 0, high = 5` → `mid = 2` (`arr[2] = 30 < 40`) → `low = 3`
- Pass 2: `low = 3, high = 5` → `mid = 4` (`arr[4] = 50 > 40`) → `high = 3`
- Pass 3: `low = 3, high = 3` → `mid = 3` (`arr[3] = 40 == 40`) → returns `3`!

### Algorithm 2: Matrix Transpose (In-Place Square Matrix / General Matrix)
```c
#include <stdio.h>

int main(void) {
    int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int t[3][2];

    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++) {
            t[j][i] = a[i][j];
        }
    }

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%d ", t[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```
**Output:**
```
1 4
2 5
3 6
```

---

## 7. Exam Output Prediction Traps

### Trap 1: `arr[i]` Commutativity (`i[arr]`)
```c
int a[4] = {10, 20, 30, 40};
printf("%d\n", 2[a]);
```
**Output:** `30`  
**Why:** In C, `a[i]` is purely syntactic sugar for `*(a + i)`. Since addition is commutative, `*(2 + a)` equals `2[a]`, which accesses element `2` (`30`)! *(Never write `2[a]` in real code, only know it for MCQs.)*

### Trap 2: Out-of-Bounds Access (No Bounds Checking in C)
`int a[5]; a[5] = 99;` compiles with zero errors (unless warnings are enabled), silently corrupting neighboring stack memory — classic **Undefined Behavior** and security vulnerability (buffer overflow).

### Trap 3: Variable Length Array (VLA) Initialization
`int n = 5; int a[n] = {0};` is a **compile error**! C99 VLAs cannot have an `= { ... }` initializer list — initialize them with a `for` loop instead.

---

## 8. Viva Questions & Answers

1. **Why is random access in an array $O(1)$?**  
   Because array elements are stored contiguously in memory, allowing direct address calculation via `Base + index * sizeof(element)` without traversing earlier elements.

2. **What happens if you partially initialize an array like `int a[5] = {1, 2};`?**  
   `a[0]` gets `1`, `a[1]` gets `2`, and all remaining elements (`a[2]` to `a[4]`) are automatically initialized to `0`.

3. **Why can't you compute array length using `sizeof(arr) / sizeof(arr[0])` inside a function?**  
   Because when passed to a function, an array decays into a pointer to its first element, so `sizeof(arr)` inside the function evaluates the pointer's size (4 or 8 bytes), not the array's total byte size.

4. **How are 2D arrays stored in C memory?**  
   In **Row-Major Order**: all elements of Row 0 are stored contiguously, followed immediately by Row 1, Row 2, and so on.

5. **Why is column size mandatory when passing a 2D array to a function?**  
   To compute `a[i][j]` (`Base + (i * COLS + j) * sizeof(T)`), the compiler must know `COLS` at compile time to know how many elements make up each row.

---

## 9. Quick Revision Cheat Sheet

- **1D Address:** `Base + i * sizeof(T)` | **2D Row-Major:** `Base + (i * C + j) * sizeof(T)`.
- **Zero-init idiom:** `int a[100] = {0};`.
- **Decay trap:** `arr` → `int *` (step = 4B); `&arr` → `int (*)[N]` (step = $4N$ bytes).
- **2D function param:** `void fn(int m[][COLS], int rows)` — columns fixed, rows optional.
- **No bounds check:** Valid indexes for size `N` are always `0` to `N - 1`.
