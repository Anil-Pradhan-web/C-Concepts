# 7. Endianness (Little vs Big Endian)

## What is Endianness?

**Endianness** is the order in which bytes are stored in memory for multi-byte data types (like `int`, `float`, `double`).

- **Little Endian:** Least Significant Byte (LSB) stored at the lowest memory address.
- **Big Endian:** Most Significant Byte (MSB) stored at the lowest memory address.

---

## Example: Integer `0x12345678`

Suppose we have:
```c
unsigned int value = 0x12345678;
```

### In memory (4 bytes):

| Address | Little Endian | Big Endian |
|---------|---------------|------------|
| +0 | `0x78` (LSB) | `0x12` (MSB) |
| +1 | `0x56` | `0x34` |
| +2 | `0x34` | `0x56` |
| +3 | `0x12` (MSB) | `0x78` (LSB) |

---

## How to Check Endianness in C

```c
#include <stdio.h>

int main() {
    unsigned int x = 1;
    char *c = (char *)&x;

    if (*c == 1)
        printf("Little Endian\n");
    else
        printf("Big Endian\n");

    return 0;
}
```

### Output (on most PCs):
```
Little Endian
```

Most modern computers (x86, ARM, Apple M1) are **Little Endian**. Some network protocols and older systems use **Big Endian**.

---

## Why Endianness Matters

| Scenario | Why it matters |
|----------|----------------|
| **Networking** | TCP/IP, HTTP use Big Endian (called "network byte order"). If you send an int from a Little Endian machine, the receiver may read wrong value. |
| **File formats** | Binary files (images, executables) specify endianness. Reading them on wrong endianness corrupts data. |
| **Embedded** | Communicating with sensors/microcontrollers often requires specific byte order. |

---

## Conversion Functions (Network Byte Order)

```c
#include <arpa/inet.h>

// Host (Little Endian) → Network (Big Endian)
uint32_t net = htonl(host);   // host to network long
uint16_t net = htons(host);   // host to network short

// Network (Big Endian) → Host (Little Endian)
uint32_t host = ntohl(net);   // network to host long
uint16_t host = ntohs(net);   // network to host short
```

### Example:
```c
#include <stdio.h>
#include <arpa/inet.h>

int main() {
    unsigned int host = 0x12345678;
    unsigned int network = htonl(host);

    printf("Host:  0x%x\n", host);
    printf("Net:   0x%x\n", network);

    return 0;
}
```

---

## Key Points for Interview

- Little Endian: LSB at lowest address (common on PCs).
- Big Endian: MSB at lowest address (used in networking).
- Endianness matters when sharing binary data between different machines.
- `htonl()`, `htons()`, `ntohl()`, `ntohs()` convert between host and network byte order.
- Endianness is a property of the CPU architecture, not the programming language.

---

## Common Mistakes

1. Sending a struct over network directly — struct padding + endianness both break it.
2. Assuming your PC's endianness matches the server's.
3. Reading binary files created on another architecture without byte-swapping.

---

## Real World Use

- **Socket programming:** Convert port numbers and IP addresses to network byte order before sending.
- **File parsers:** PNG, JPEG, PDF headers specify endianness; must read accordingly.
- **Embedded/IoT:** Microcontrollers may use Big Endian while your PC uses Little Endian.

---

## Viva Questions

1. What is the difference between Little Endian and Big Endian?
2. Which endianness is used in networking?
3. What does `htonl()` do?
4. Is endianness same on all computers?
5. Why can't you just send a struct over a socket?

---

## Quick Revision

- Little Endian = LSB first; Big Endian = MSB first.
- Networking uses Big Endian.
- Use `htonl`/`ntohl` for conversion.
- Matters for binary data, files, sockets.
- Check with `*(char *)&x == 1`.
