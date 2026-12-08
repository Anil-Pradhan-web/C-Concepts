# 5. Struct Padding, Memory Alignment & `sizeof(struct)`

## 1. Why Does Padding Exist?

Modern CPUs read RAM in **word-sized chunks** (4 or 8 bytes at aligned boundaries like `0x00, 0x04, 0x08`).
- Reading a 4-byte `int` at address `4` takes **1 CPU memory cycle**.
- Reading a 4-byte `int` at unaligned address `1` could require **2 memory cycles + bit shifting** (or even crash with **`SIGBUS`** on strict RISC/ARM processors!).

To keep every member naturally aligned, the compiler silently inserts unused **padding bytes** between members and at the end of a `struct`.

---

## 2. The Two Golden Rules for Calculating `sizeof(struct)` (GATE & Exam Must-Know!)

Assuming typical 64-bit/32-bit x86 alignment (`char` = 1, `short` = 2, `int`/`float` = 4, `double`/pointer = 8 on 64-bit):

1. **Member Alignment Rule:** Every member begins at a byte offset that is an **exact multiple of its own alignment requirement** (usually `sizeof(member)` for primitives). Insert padding before the member if needed.
2. **Trailing Padding Rule:** The **total `sizeof(struct)`** must be an **exact multiple of the largest alignment** of any member inside that struct (so elements inside an array `struct S arr[10];` also stay aligned!).

### Worked Example 1: Naive Order (`12` bytes instead of `6`!)
```c
struct Bad {
    char a;    // offset 0 (1 byte)
               // offsets 1, 2, 3: 3 bytes PADDING (so 'b' starts at multiple of 4!)
    int b;     // offsets 4..7 (4 bytes)
    char c;    // offset 8 (1 byte)
               // offsets 9, 10, 11: 3 bytes TAIL PADDING (total 9 -> rounded up to multiple of 4 = 12!)
};
// sizeof(struct Bad) == 12 bytes! (6 bytes wasted as padding!)
```

### Worked Example 2: Optimized Order — Largest Alignment First (`8` bytes!)
```c
struct Good {
    int b;     // offsets 0..3 (4 bytes)
    char a;    // offset 4 (1 byte)
    char c;    // offset 5 (1 byte)
               // offsets 6, 7: 2 bytes TAIL PADDING (6 -> multiple of 4 = 8!)
};
// sizeof(struct Good) == 8 bytes! (33% memory saved just by reordering!)
```

### Worked Example 3: Nested Struct Alignment Trap!
Suppose `struct Inner { char c; int x; };` (`sizeof = 8`, **max member alignment = 4**).
```c
struct Outer {
    char flag;          // offset 0 (1 byte)
                        // offsets 1..3: 3 bytes padding (align to Inner's MAX member alignment = 4, NOT 8!)
    struct Inner in;    // offsets 4..11 (8 bytes)
};
// sizeof(struct Outer) == 12 bytes (NOT 16!)
```
**Key Rule:** A nested struct aligns to its **largest internal primitive's alignment** (here `4`), NOT its total `sizeof` (`8`)!

---

## 3. Checking Exact Offsets with `offsetof()` (`<stddef.h>`)

```c
#include <stdio.h>
#include <stddef.h>

struct Demo {
    char a;
    double d;
    int b;
};

int main(void) {
    printf("sizeof(Demo) = %zu\n", sizeof(struct Demo));            // 24
    printf("offset a = %zu\n", offsetof(struct Demo, a));           // 0
    printf("offset d = %zu\n", offsetof(struct Demo, d));           // 8 (7 bytes pad!)
    printf("offset b = %zu\n", offsetof(struct Demo, b));           // 16 (4 bytes tail pad -> 24)
    return 0;
}
```

---

## 4. Packing Structs (`#pragma pack`) & Network Serialization Warning

```c
#pragma pack(push, 1)
struct PackedPacket {
    char type;     // offset 0
    int length;    // offset 1 (unaligned!)
};                 // sizeof == 5 bytes
#pragma pack(pop)
```
**Warning:** `#pragma pack` is compiler-specific (GCC/MSVC/Clang support it, though not ISO standard C) and slows down or faults unaligned reads on strict CPUs. Never transmit raw `struct`s directly over sockets or binary files — serialize field-by-field in explicit network byte order!

---

## 5. Viva Questions & Answers

1. **Why can `sizeof(struct)` be larger than the sum of its members?**  
   Because the compiler inserts padding bytes between members (to align each member at a multiple of its alignment) and at the end of the struct (to make total size a multiple of the largest member alignment).

2. **How can you minimize struct padding without compiler extensions?**  
   Sort struct members in **descending order of size/alignment** (e.g., `double`/pointers first, then `int`/`float`, then `short`, then `char`), packing smaller types together cleanly.

3. **Why does the compiler add trailing padding at the *end* of a struct?**  
   So that in an array of structs (`struct S arr[5]`), the second element `arr[1]` starts at an address properly aligned for its largest-aligned member.

4. **How do you check the exact byte offset of a struct member programmatically?**  
   Using the standard macro `offsetof(struct_type, member_name)` from `<stddef.h>`.

5. **Does `#pragma pack(1)` have any downside?**  
   Yes: it causes unaligned memory accesses, hurting CPU performance and risking hardware alignment traps (`SIGBUS`) on strict RISC/ARM architectures if accessed via pointers.

---

## 6. Quick Revision Cheat Sheet

- **Rule 1:** Member offset = multiple of member alignment.
- **Rule 2:** Total `sizeof` = multiple of largest member alignment.
- **Nested struct alignment** = largest primitive alignment *inside* the nested struct.
- **Save RAM:** Order fields **largest → smallest**.
- **Check offsets:** `offsetof(Type, field)` in `<stddef.h>`.
