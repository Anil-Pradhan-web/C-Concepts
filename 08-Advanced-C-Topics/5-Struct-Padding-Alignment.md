# 5. Struct Padding and Alignment

## What is Struct Padding?

When you create a `struct` in C, the compiler may insert **extra unused bytes** between members to align them properly in memory. This is called **padding**.

The CPU reads data more efficiently from memory addresses that are multiples of the data type's size (e.g., 4-byte int at address divisible by 4). To achieve this, the compiler adds padding.

---

## Example: Surprising `sizeof`

```c
#include <stdio.h>

struct Example {
    char a;      // 1 byte
    int b;       // 4 bytes
    char c;      // 1 byte
};

int main() {
    printf("Size of struct Example: %zu bytes\n", sizeof(struct Example));
    return 0;
}
```

### Output:
```
Size of struct Example: 12 bytes
```

### Why 12 and not 6?

Memory layout:
```
Address 0:  char a     (1 byte)
Address 1-3: padding   (3 bytes)  <- inserted so 'b' starts at address 4
Address 4-7: int b     (4 bytes)
Address 8:   char c    (1 byte)
Address 9-11: padding  (3 bytes) <- added at end so struct size is multiple of largest member (4)
```

---

## Alignment Rules (Simplified)

| Data Type | Typical Alignment (32/64-bit) |
|-----------|-------------------------------|
| `char` | 1 byte |
| `short` | 2 bytes |
| `int` | 4 bytes |
| `float` | 4 bytes |
| `double` | 8 bytes |
| `pointer` | 8 bytes (64-bit), 4 bytes (32-bit) |

- Each member is placed at an offset that is a multiple of its alignment.
- The total struct size is a multiple of the **largest member's alignment**.

---

## How to Reduce Padding

Order members from **largest to smallest**:

```c
struct Optimized {
    int b;       // 4 bytes
    char a;      // 1 byte
    char c;      // 1 byte
    // 2 bytes padding at end to make size multiple of 4
};
// Size = 8 bytes (not 12)
```

Or use `#pragma pack` (compiler-specific, not portable):

```c
#pragma pack(push, 1)
struct Packed {
    char a;
    int b;
    char c;
};
#pragma pack(pop)
// Size = 6 bytes (no padding) — but may be slower on some CPUs
```

---

## Key Points for Interview

- Padding = extra bytes inserted by compiler for alignment.
- `sizeof(struct)` is often larger than sum of members.
- Order of members affects struct size (largest first reduces padding).
- Padding makes CPU access faster but uses more memory.
- `#pragma pack` removes padding but is non-portable and can cause unaligned access penalties.

---

## Common Mistakes

1. Assuming `sizeof(struct)` equals sum of `sizeof()` of members.
2. Sending structs over network or saving to file without considering padding — other systems may interpret bytes differently.
3. Using `#pragma pack` without understanding performance trade-offs.

---

## Real World Use

- **Network protocols:** Packet headers must match exact byte layout — padding matters.
- **Binary file formats:** Reading/writing structs to disk assumes consistent layout.
- **Embedded/hardware:** Registers mapped to structs must match hardware manual exactly.
- **Databases:** Fixed-size records use struct padding awareness.

---

## Viva Questions

1. Why does `sizeof(struct)` sometimes exceed sum of member sizes?
2. What is alignment?
3. How can you reduce padding in a struct?
4. What is `#pragma pack` used for?
5. Does struct member order affect size?

---

## Quick Revision

- Padding = compiler-inserted gaps for alignment.
- CPU accesses aligned memory faster.
- `sizeof(struct)` ≥ sum of members.
- Order largest members first to minimize padding.
- `#pragma pack(1)` removes padding (non-portable).
