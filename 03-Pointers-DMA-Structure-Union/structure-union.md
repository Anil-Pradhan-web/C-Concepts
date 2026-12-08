# Structures, Unions, Bit-Fields & Enums in C

## 1. Structures (`struct`) vs Arrays

- An **array** groups elements of the **same data type**.
- A **structure (`struct`)** is a user-defined type that groups **different data types** under one logical record (e.g., a Student has `name`, `roll`, `marks`).

```c
struct Student {
    char name[50];
    int roll;
    float marks;
};   // <-- Semicolon is MANDATORY!
```

---

## 2. How `struct` and `union` Differ in Memory (Byte Diagram!)

Suppose `char c` (1B), `int i` (4B), `double d` (8B):

```
struct S { char c; int i; double d; };
Memory: Each member gets its OWN space (+ alignment padding)
Offset:  0     1..3     4..7      8..15
        [c] | [pad]  | [  i  ] | [    d    ]    Total sizeof(struct S) = 16 bytes

union U { char c; int i; double d; };
Memory: ALL members OVERLAP at offset 0 (shared memory!)
Offset:  0................................7
        [c]
        [   i   ]
        [           d           ]               Total sizeof(union U) = 8 bytes (largest member)
```

| Feature | `struct` | `union` |
|---|---|---|
| **Memory layout** | Separate memory for each member | **All members share the same memory** (start at same address) |
| **Total size** | $\ge$ Sum of all members (includes padding) | Size of **largest member** (plus tail alignment if needed) |
| **Active members** | All members hold valid values simultaneously | **Only one member** holds valid data at a time (writing one overwrites the others!) |
| **Primary use** | Records (`Student`, `Node`, `Packet`) | Memory-saving variant types, hardware registers, tagged unions |

---

## 3. Working with `struct`: `.` vs `->`, `typedef`, and Safe Input

### `.` (Dot) vs `->` (Arrow)
- Use `.` with a **structure variable**: `s1.roll = 101;`
- Use `->` with a **structure pointer**: `ptr->roll = 101;`
  - Note: `ptr->roll` is shorthand for `(*ptr).roll`. **Parentheses are required** if using `*` + `.`, because `.` has higher precedence than `*` (`*ptr.roll` parses as `*(ptr.roll)` → error!).

### `typedef` Idiom
`typedef` creates a clean alias so you don't have to repeat `struct`:
```c
typedef struct {
    char name[50];
    int roll;
    float marks;
} Student;

Student s1;   // No need to write `struct Student`
```

### Complete Fixed Example (No `gets()`, Handles `scanf` + `fgets` Cleanly!)
```c
#include <stdio.h>
#include <string.h>

typedef struct {
    char name[50];
    int roll;
    float marks;
} Student;

void printStudent(const Student *s) {   // Pass by const pointer (fast: no copy!)
    printf("\n--- Student Details ---\n");
    printf("Name : %s\n", s->name);
    printf("Roll : %d\n", s->roll);
    printf("Marks: %.2f\n", s->marks);
}

int main(void) {
    Student s1;

    printf("Enter name: ");
    fgets(s1.name, sizeof(s1.name), stdin);
    s1.name[strcspn(s1.name, "\n")] = '\0';   // remove trailing newline

    printf("Enter roll number: ");
    scanf("%d", &s1.roll);

    printf("Enter marks: ");
    scanf("%f", &s1.marks);

    printStudent(&s1);
    return 0;
}
```
> **Why pass `&s1` (`const Student *`) instead of `s1` by value?** Passing a large struct by value copies all 58+ bytes onto the stack on every call; passing a pointer copies only 4/8 bytes, and `const` guarantees the function won't modify `s1`.

---

## 4. Nested & Self-Referential Structures

### A. Nested Structure
```c
struct Date { int day, month, year; };
struct Employee {
    int id;
    struct Date joinDate;
};
struct Employee e = {101, {15, 8, 2026}};
// Access: e.joinDate.year == 2026
```

### B. Self-Referential Structure (Foundation of Linked Lists & Trees!)
A struct **cannot contain an instance of itself** (`struct Node next;` is an infinite-size error!), **but it CAN contain a pointer to itself**:
```c
struct Node {
    int data;
    struct Node *next;   // Valid! Pointer size is fixed (4 or 8 bytes)
};
```
*(Notice: Inside a `typedef struct Node { int data; struct Node *next; } Node;`, you MUST write `struct Node *next;` because the `Node` alias isn't finished yet at that line!)*

---

## 5. Tagged Unions, Bit-Fields, and `enum` (High Exam & Systems Value)

### A. Tagged Union (How Real Systems Use `union` Safely)
Because a `union` doesn't remember which member was written last, wrap it in a `struct` with a type tag (`enum`):
```c
#include <stdio.h>

enum DataType { INT_TYPE, FLOAT_TYPE, CHAR_TYPE };

struct Variant {
    enum DataType type;
    union {
        int i;
        float f;
        char c;
    } val;
};

int main(void) {
    struct Variant v;
    v.type = FLOAT_TYPE;
    v.val.f = 3.14f;

    if (v.type == FLOAT_TYPE) {
        printf("Float = %.2f\n", v.val.f);
    }
    return 0;
}
```

### B. Bit-Fields (Memory Compression for Flags / Embedded Registers)
Specify exact bit widths inside a `struct`:
```c
struct Flags {
    unsigned int isAdmin  : 1;   // 1 bit  (values 0 or 1)
    unsigned int isActive : 1;   // 1 bit
    unsigned int mode     : 3;   // 3 bits (values 0..7)
};
```
**Exam Trap:** You **cannot take the address `&f.isAdmin`** of a bit-field because addresses point to bytes, not individual bits!

### C. `enum` (Enumerations)
Assigns readable names to integer constants (starts at `0`, increments by `1` unless specified):
```c
enum Status { OK = 0, PENDING = 5, ERROR };   // ERROR automatically becomes 6!
```

---

## 6. Exam Traps & Output Prediction

### Trap 1: Struct Assignment with `=` vs Comparison with `==`
- `s2 = s1;` is **VALID** in C (performs a shallow byte-for-byte copy of all members, even embedded arrays!).
- `if (s1 == s2)` is a **COMPILE ERROR**! Because structs may contain padding bytes with garbage, C forbids comparing structs with `==`. Compare field-by-field instead.

### Trap 2: Union Overwrite & Endianness Inspection
```c
union Test {
    int x;
    char ch[4];
};
union Test t;
t.x = 0x12345678;
printf("0x%x\n", t.ch[0]);
```
On a Little-Endian PC, `t.ch[0]` shares the lowest address byte of `t.x` and prints **`0x78`**!

### Trap 3: Partial Struct Initialization
`struct Point { int x, y; }; struct Point p = {10};` sets `p.x = 10` and **`p.y = 0`** (not garbage!).

---

## 7. Viva Questions & Answers

1. **What is the fundamental difference between `struct` and `union`?**  
   In a `struct`, each member has its own separate memory space and all members can be used simultaneously. In a `union`, all members share the exact same starting memory address, so only one member is valid at any given time and its size equals the largest member.

2. **Why can't we compare two structs using `s1 == s2`?**  
   Structures can contain invisible alignment padding bytes whose contents are indeterminate, so C does not define `==` on structs. You must compare individual members explicitly.

3. **What is a self-referential structure, and why must it hold a pointer rather than a direct member?**  
   A struct containing a pointer to its own struct type (used in linked lists, trees). It must be a pointer because a direct member of the same type would require infinite memory size.

4. **What is the difference between `.` and `->`?**  
   `.` accesses a member from a structure/union value (`s.roll`), while `->` accesses a member through a pointer (`ptr->roll`, equivalent to `(*ptr).roll`).

5. **Why can't you apply `&` to a struct bit-field?**  
   Memory addresses in C are byte-addressable, whereas bit-fields can start/end mid-byte and have sub-byte widths.

---

## 8. Quick Revision Cheat Sheet

- **`struct`:** Separate memory per field; size $\ge$ sum of fields (padding); `=` works, `==` illegal.
- **`union`:** Shared memory; size = largest member; last write wins.
- **Access:** `.` for variable; `->` for pointer (`(*p).field`).
- **Self-referential:** `struct Node *next;` (linked lists/trees).
- **Safe string input in struct:** `fgets` + `strcspn`, NEVER `gets()`.
