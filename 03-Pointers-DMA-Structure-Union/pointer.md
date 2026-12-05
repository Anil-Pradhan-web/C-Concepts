# Pointers in C

## What is a Pointer?

A **pointer** is a variable that stores the **memory address** of another variable.  
Instead of storing the actual value, it stores where the value lives in computer memory.

Think of it like this:
- Normal variable: stores a value (e.g., `age = 25`)
- Pointer variable: stores the address where `25` is kept (e.g., `1005`)

---

## Why we need Pointers?

- Pointers let us work directly with memory, which makes programs fast.
- We can pass large data to functions without copying it.
- Pointers are used to create dynamic memory (DMA), linked lists, trees, etc.
- C gives us full control over memory because of pointers.

---

## Pointer Declaration and Initialization

### Syntax:
```c
dataType *pointerName;
```

The `*` tells C that this variable is a pointer.

### Example:
```c
int age = 25;
int *ptr;         // pointer declaration
ptr = &age;       // store address of age in ptr
```

### Important Operators:

| Operator | Name | Meaning |
|----------|------|---------|
| `&` | Address-of | Gives the memory address of a variable |
| `*` | Dereference / Value-at | Gives the value stored at the address |

### Example Code: Basic Pointer

```c
#include <stdio.h>

int main() {
    int age = 25;
    int *ptr;

    ptr = &age;   // store address of age

    printf("Value of age = %d\n", age);
    printf("Address of age = %p\n", &age);
    printf("Value stored in ptr = %p\n", ptr);
    printf("Value at address ptr = %d\n", *ptr);

    return 0;
}
```

### Output:
```
Value of age = 25
Address of age = 0061FF14
Value stored in ptr = 0061FF14
Value at address ptr = 25
```
*(Address will be different on your computer)*

---

## Pointer Initialization at Declaration

```c
int num = 10;
int *ptr = &num;   // declare and initialize together
```

---

## Null Pointer

If a pointer does not point to any valid address, we assign it `NULL`.

```c
int *ptr = NULL;
```

`NULL` is defined in `stdio.h` or `stddef.h`. It means the pointer points to address `0`.

---

## Pointer Arithmetic

We can do math on pointers. When we add or subtract, C moves by the size of the data type.

### Example:
```c
int arr[5] = {10, 20, 30, 40, 50};
int *ptr = arr;   // points to first element

printf("%d\n", *ptr);      // 10
printf("%d\n", *(ptr + 1)); // 20
printf("%d\n", *(ptr + 2)); // 30
```

If `ptr` is an `int *`, then `ptr + 1` moves to the next integer (usually 4 bytes ahead).

---

## Pointer to Pointer (Double Pointer)

A pointer that stores the address of another pointer.

### Syntax:
```c
dataType **pointerName;
```

### Example:
```c
int num = 100;
int *ptr1 = &num;
int **ptr2 = &ptr1;

printf("%d\n", **ptr2);   // 100
```

---

## Void Pointer

A `void *` pointer can store the address of **any** data type. But we cannot directly dereference it — we must cast it first.

```c
void *ptr;
int a = 10;
ptr = &a;
printf("%d", *(int *)ptr);   // cast to int* then dereference
```

---

## Pointers and Functions (Pass by Reference)

Normally C uses pass by value. With pointers, we can change the original variable inside a function.

### Example: Swap two numbers using pointers

```c
#include <stdio.h>

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 10, y = 20;

    printf("Before swap: x = %d, y = %d\n", x, y);
    swap(&x, &y);
    printf("After swap: x = %d, y = %d\n", x, y);

    return 0;
}
```

### Output:
```
Before swap: x = 10, y = 20
After swap: x = 20, y = 10
```

---

## Key Points for Exam

- Pointer stores memory address, not the value itself.
- `&` gives address of a variable.
- `*` gives value at the address (dereferencing).
- `int *ptr` means ptr is a pointer to integer.
- Pointer arithmetic moves by size of data type.
- `NULL` pointer points to nothing (address 0).
- Using pointers, we can change original values inside functions (pass by reference).
- `void *` can hold address of any type.

---

## Common Mistakes by Beginners

1. **Using pointer without initializing** — points to garbage address, program crashes.
2. **Forgetting `&` when passing address to pointer.**
3. **Dereferencing NULL pointer** — causes crash.
4. **Confusing `*ptr` and `ptr`** — `ptr` is address, `*ptr` is value.
5. **Pointer arithmetic on void pointer** — not allowed directly.

---

## Real World Use in Software Engineering

- **Dynamic memory allocation:** malloc, calloc use pointers internally.
- **Linked lists, trees, graphs:** Built using pointers to connect nodes.
- **Operating systems:** Manage memory addresses and hardware directly.
- **Device drivers:** Talk to hardware using memory addresses.
- **Large data passing:** Pass big structures by pointer instead of copying.

---

## Viva Questions

1. What is a pointer? Give an example.
2. What is the difference between `&` and `*` operators?
3. What is a NULL pointer?
4. What is pointer arithmetic?
5. What is a void pointer?
6. How does pass by reference using pointers differ from pass by value?

---

## Quick Revision

- Pointer = variable storing memory address.
- `&age` = address of age.
- `*ptr` = value at address stored in ptr.
- `int *ptr` = pointer to integer.
- `NULL` = pointer points to nowhere.
- Pointers enable pass by reference and dynamic memory.
