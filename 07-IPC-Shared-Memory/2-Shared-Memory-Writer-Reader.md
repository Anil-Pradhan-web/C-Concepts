# 2. Shared Memory Writer & Reader (Complete Working Example)

## 1. Avoiding Common Pitfalls in Writer–Reader Programs

Two classic bugs break textbook Writer–Reader shared-memory code:
1. **`ftok("shmfile", 65)` fails immediately (`ENOENT`)** if `shmfile` doesn't already exist on disk! Fix: use an existing path like `"/tmp"` (or ensure `shmfile` is created first via `open(..., O_CREAT, 0666)`).
2. **Deleting too early:** If the Writer calls `shmctl(shmid, IPC_RMID, NULL)` *before* the Reader runs `shmget()`, the key is unlinked and the Reader fails! Usually the **Reader** cleans up (`IPC_RMID`) after finishing reading (or both synchronize via a semaphore / ready flag).

Below, we share a structured **`struct SharedPacket`** (instead of raw magic byte offsets) between two separate programs using `"/tmp"` for `ftok()`.

---

## 2. Shared Header (`shm_common.h`)

Put shared definitions in one header so Writer and Reader always agree on the key path, `proj_id`, and struct layout:

```c
// shm_common.h
#ifndef SHM_COMMON_H
#define SHM_COMMON_H

#define KEY_PATH "/tmp"   // Guaranteed to exist on Linux/UNIX (avoids ENOENT!)
#define PROJ_ID  65
#define MSG_MAX  256

struct SharedPacket {
    int ready;            // 0 = empty/writing, 1 = data ready for reader
    char message[MSG_MAX];
};

#endif
```

---

## 3. Writer Program (`writer.c`)

Creates the shared memory segment, writes a message into the struct, sets `ready = 1`, and detaches.

```c
#include <stdio.h>
#include <string.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include "shm_common.h"

int main(void) {
    key_t key = ftok(KEY_PATH, PROJ_ID);
    if (key == -1) { perror("ftok"); return 1; }

    int shmid = shmget(key, sizeof(struct SharedPacket), 0666 | IPC_CREAT);
    if (shmid == -1) { perror("shmget"); return 1; }

    struct SharedPacket *shm = shmat(shmid, NULL, 0);
    if (shm == (void *)-1) { perror("shmat"); return 1; }

    shm->ready = 0;
    printf("Writer: Enter a message: ");
    fgets(shm->message, MSG_MAX, stdin);
    shm->message[strcspn(shm->message, "\n")] = '\0';

    shm->ready = 1;   // Signal data is written
    printf("Writer: Wrote \"%s\" to shared memory (shmid=%d).\n", shm->message, shmid);

    if (shmdt(shm) == -1) { perror("shmdt"); return 1; }
    printf("Writer: Detached. Now run ./reader!\n");
    return 0;
}
```

---

## 4. Reader Program (`reader.c`)

Locates the existing segment using the same key, reads the message, detaches, and deletes the segment (`IPC_RMID`).

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include "shm_common.h"

int main(void) {
    key_t key = ftok(KEY_PATH, PROJ_ID);
    if (key == -1) { perror("ftok"); return 1; }

    // No IPC_CREAT: fails cleanly if Writer has not created the segment yet
    int shmid = shmget(key, sizeof(struct SharedPacket), 0666);
    if (shmid == -1) {
        perror("shmget (did you run ./writer first?)");
        return 1;
    }

    struct SharedPacket *shm = shmat(shmid, NULL, 0);
    if (shm == (void *)-1) { perror("shmat"); return 1; }

    if (shm->ready == 1) {
        printf("Reader (shmid=%d): Received \"%s\"\n", shmid, shm->message);
    } else {
        printf("Reader: Writer hasn't marked data ready yet.\n");
    }

    if (shmdt(shm) == -1) { perror("shmdt"); return 1; }

    // Reader is the final consumer -> mark segment for deletion!
    if (shmctl(shmid, IPC_RMID, NULL) == -1) { perror("shmctl IPC_RMID"); return 1; }
    printf("Reader: Detached and removed shared memory.\n");
    return 0;
}
```

### Compile & Run
```bash
gcc -Wall -Wextra writer.c -o writer
gcc -Wall -Wextra reader.c -o reader

./writer     # Step 1: Enter message -> creates & populates shm
./reader     # Step 2: Reads message & deletes shm
```

---

## 5. What If Writer and Reader Run Concurrently?

Notice `shm->ready` above works for sequential runs (`./writer` then `./reader`), **NOT** as a production lock between simultaneous processes (compiler optimizations or CPU reordering could break busy-waiting, and two writers would race). For true concurrent access, pair shared memory with a **Semaphore** (covered in Chapter 3!).

---

## 6. Viva Questions & Answers

1. **Why do both `writer.c` and `reader.c` need identical `ftok()` arguments?**  
   `ftok(path, proj_id)` deterministically hashes the file's inode/device and `proj_id` into a `key_t`. Different paths or `proj_id`s generate different keys, pointing to completely separate memory segments.

2. **What happens if you run `./reader` before `./writer`?**  
   Because `reader.c` omits `IPC_CREAT`, `shmget()` fails with `-1` (`ENOENT` — *No such file or directory*) since no segment exists for that key yet.

3. **Why shouldn't `writer.c` call `shmctl(shmid, IPC_RMID, NULL)` immediately before exiting if `reader.c` hasn't started yet?**  
   Calling `IPC_RMID` destroys the key association right away (`KEY` changes to `0x00000000` / `IPC_PRIVATE` internally), and once Writer detaches (`nattch == 0`), the segment is freed from RAM before Reader ever runs!

4. **Can you pass `size = 0` in the Reader's `shmget(key, 0, 0666)`?**  
   Yes! When opening an *existing* segment without `IPC_CREAT`, POSIX allows passing `size = 0` so the Reader doesn't even have to guess a larger size (though passing the exact struct size adds a safety check).

5. **If two processes attach to the same segment, will `printf("%p", (void*)shm)` print the exact same address?**  
   Not necessarily! Each process has its own virtual address layout (ASLR), so their virtual addresses may differ even though both map to the exact same physical RAM pages.

---

## 7. Quick Revision Cheat Sheet

- **Always make `ftok()` path exist** (`"/tmp"` or `touch shmfile`).
- **Writer:** `shmget(..., 0666 | IPC_CREAT)` → `shmat` → write → `shmdt`.
- **Reader:** `shmget(..., 0666)` → `shmat` → read → `shmdt` → `shmctl(IPC_RMID)`.
- **Check both `shmget == -1` and `shmat == (void *)-1`.**
