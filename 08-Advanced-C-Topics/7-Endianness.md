# 7. Endianness (Little Endian vs Big Endian)

## 1. What is Endianness?

**Endianness** is the byte order a CPU architecture uses to store a **multi-byte** integer (like a 2-byte `short` or 4-byte `int`) in byte-addressable RAM.

Consider the 32-bit hex number `0x12345678`:
- **MSB (Most Significant Byte):** `0x12` (the "big" end — highest value bits)
- **LSB (Least Significant Byte):** `0x78` (the "little" end — lowest value bits)

```
Suppose uint32_t x = 0x12345678; stored at addresses 0x1000..0x1003

Address      Little Endian (x86, ARM, Apple Silicon)      Big Endian (Network Byte Order)
───────      ───────────────────────────────────────      ───────────────────────────────
0x1000  ──▶  [ 0x78 ]  (LSB first!)                       [ 0x12 ]  (MSB first!)
0x1001  ──▶  [ 0x56 ]                                     [ 0x34 ]
0x1002  ──▶  [ 0x34 ]                                     [ 0x56 ]
0x1003  ──▶  [ 0x12 ]  (MSB last!)                        [ 0x78 ]  (LSB last!)
```
**Memory Trick:**
- **Little** Endian → **L**ittle end (**L**SB) goes at the **L**owest address!
- **Big** Endian → **B**ig end (**M**SB) goes at the **L**owest address (reads left-to-right just like humans write hex!).

---

## 2. Two Huge Exam Traps About Endianness

1. **Does Endianness reverse `char` arrays / Strings?**
   **NO!** `"ABCD"` consists of four **1-byte** `char` elements (`arr[0]='A', arr[1]='B', arr[2]='C', arr[3]='D'`). Each character is a single byte, so `"ABCD"` is stored in the **exact same order** `'A', 'B', 'C', 'D', '\0'` on BOTH Little and Big Endian systems!
2. **Does Bitwise Shifting (`>>`, `<<`) depend on Endianness?**
   **NO!** C bitwise operators work on the *logical value* of an integer (`0x12345678 >> 8` always equals `0x00123456` regardless of CPU endianness). Endianness only shows up when inspecting raw bytes in memory (`char *`, `union`, files, or network packets).

---

## 3. Detecting Endianness in C (2 Classic Exam Programs)

### Method 1: Pointer Cast (`unsigned char *`)
```c
#include <stdio.h>
#include <stdint.h>

int main(void) {
    uint32_t x = 1;                  // 0x00000001 -> LSB is 0x01, MSB is 0x00
    unsigned char *byte = (unsigned char *)&x;

    if (byte[0] == 1)
        printf("Little Endian\n");   // Lowest byte holds LSB (1)
    else
        printf("Big Endian\n");      // Lowest byte holds MSB (0)
    return 0;
}
```

### Method 2: Using a `union`
```c
#include <stdio.h>
#include <stdint.h>

union EndianCheck {
    uint32_t val;
    unsigned char bytes[4];
};

int main(void) {
    union EndianCheck u;
    u.val = 0x12345678;
    printf("Lowest address byte = 0x%02x (%s)\n",
           u.bytes[0], (u.bytes[0] == 0x78) ? "Little Endian" : "Big Endian");
    return 0;
}
```

---

## 4. Network Byte Order & Conversion Functions (`<arpa/inet.h>`)

TCP/IP protocols standardize on **Big Endian ("Network Byte Order")** so Little-Endian x86 laptops and Big-Endian routers agree on port numbers and IP addresses.

| Function | Converts | Size |
|---|---|---|
| `htons(host16)` | Host → Network Short | 16-bit (`uint16_t`, e.g., TCP ports) |
| `htonl(host32)` | Host → Network Long | 32-bit (`uint32_t`, e.g., IPv4 addresses) |
| `ntohs(net16)` | Network → Host Short | 16-bit |
| `ntohl(net32)` | Network → Host Long | 32-bit |

### Manual 32-Bit Endian Swap Formula (Interview Favorite!)
```c
uint32_t swap32(uint32_t x) {
    return ((x & 0x000000FFu) << 24) |
           ((x & 0x0000FF00u) <<  8) |
           ((x & 0x00FF0000u) >>  8) |
           ((x & 0xFF000000u) >> 24);
}
```

---

## 5. Viva Questions & Answers

1. **Where is `0x78` stored in memory for `uint32_t x = 0x12345678` on a Little-Endian vs Big-Endian machine?**  
   On Little Endian, `0x78` (LSB) is stored at the **lowest** memory address (`+0`). On Big Endian, `0x78` is stored at the **highest** memory address (`+3`), while `0x12` (MSB) is at `+0`.

2. **Which byte order do TCP/IP network protocols use?**  
   **Big Endian**, officially called **Network Byte Order**.

3. **If you send the string `"HELLO"` from a Little-Endian PC to a Big-Endian server, do the characters arrive reversed?**  
   No. Each `char` is 1 byte, and array elements are always ordered sequentially from index `0` to `4` in memory regardless of CPU endianness. Endianness affects multi-byte numbers (`int`, `short`, `float`).

4. **What does `htons(8080)` do on a Big-Endian machine vs a Little-Endian machine?**  
   On Little Endian, it byte-swaps `8080` (`0x1F90` → `0x901F`) to Big Endian. On a Big-Endian machine, host order already equals network order, so `htons()` is a no-op returning `8080` unchanged!

5. **Why is using `*(unsigned char *)&x` valid in C despite strict aliasing rules?**  
   The C standard explicitly grants an exception allowing `char *` / `unsigned char *` pointers to inspect the underlying object representation bytes of any data type.

---

## 6. Quick Revision Cheat Sheet

- **Little Endian:** LSB at lowest address (x86/x64, modern ARM).
- **Big Endian:** MSB at lowest address (Network Byte Order).
- **Strings unaffected:** 1-byte `char` arrays never flip order.
- **Check in C:** `uint32_t x = 1; (*(unsigned char *)&x == 1) -> Little`.
- **Network helpers:** `htons` / `htonl` / `ntohs` / `ntohl` (`<arpa/inet.h>`).
