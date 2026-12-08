# 1. IPC Overview & System V Shared Memory Basics

## 1. How Shared Memory Works (Virtual → Physical RAM Mapping)

Normally, OS virtual memory isolates every process so Process A cannot see Process B's RAM. **Shared Memory** maps the **exact same physical RAM frames** into the virtual address spaces of two or more processes simultaneously.

```
Process A Virtual Memory             Physical RAM              Process B Virtual Memory
+------------------------+         +--------------+          +------------------------+
| Stack / Heap / Data    |         |              |          | Stack / Heap / Data    |
+------------------------+         |   Shared     |          +------------------------+
| [ ptr_A ] ─────────────┼────────▶|   Physical   |◀─────────┼─ [ ptr_B ]             |
| (e.g. 0x7f10_0000)     |         |   Segment    |          | (e.g. 0x7f98_4000)     |
+------------------------+         +--------------+          +------------------------+
```
*(Notice: `ptr_A` and `ptr_B` may be **different virtual addresses** in each process, yet both point to the exact same bytes in physical RAM!)*

### Why Shared Memory Is the Fastest IPC
| IPC Method | Kernel Copies Per Message | Synchronization Built-In? |
|---|---|---|
| **Pipe / FIFO** | **2 copies** (User → Kernel buffer → User) | Yes (read blocks if empty) |
| **Message Queue** | **2 copies** (User → Kernel msg → User) | Yes |
| **Shared Memory** | **0 copies** (direct pointer load/store!) | **NO! You MUST add Semaphores!** |

---

## 2. System V Shared Memory Lifecycle (5-Step API)

All functions are declared in `<sys/ipc.h>` and `<sys/shm.h>`:

```
ftok() ──▶ shmget() ──▶ shmat() ──▶ [ read/write via pointer ] ──▶ shmdt() ──▶ shmctl(IPC_RMID)
 Key       Create/Get   Attach                                      Detach      Mark for Delete
```

### Step 1: `ftok()` — Generate a Shared Key
```c
#include <sys/ipc.h>
key_t ftok(const char *pathname, int proj_id);
```
- **`pathname` MUST already exist on disk** (e.g., `"/tmp"` or a created `"shmfile"`). If it doesn't exist, `ftok()` returns `-1` (`ENOENT`)!
- `proj_id`: Non-zero integer (uses its lowest 8 bits, e.g. `'A'` or `65`).
- Combines the file's **inode + device ID + `proj_id`** into a `key_t` so unrelated processes get the same key.
- *(Tip: For parent–child processes after `fork()`, you can pass `IPC_PRIVATE` directly to `shmget()` instead of `ftok()`!)*

### Step 2: `shmget()` — Create or Locate Segment
```c
#include <sys/shm.h>
int shmget(key_t key, size_t size, int shmflg);
```
- `size`: Requested size in bytes (rounded up to OS page size, e.g., 4096B, when creating).
- `shmflg`: Permissions + creation flags:
  - `0666 | IPC_CREAT` → create if missing, otherwise return existing `shmid`.
  - `0666 | IPC_CREAT | IPC_EXCL` → fail (`EEXIST`) if segment already exists.
  - `0666` (no `IPC_CREAT`) → attach to an already existing segment only (fails if missing).
- Returns `shmid >= 0` on success, **`-1`** on error.

### Step 3: `shmat()` — Attach to Process Address Space
```c
void *shmat(int shmid, const void *shmaddr, int shmflg);
```
- `shmaddr`: Pass `NULL` so the kernel chooses a safe virtual address.
- `shmflg`: `0` for Read+Write, or `SHM_RDONLY` for Read-only.
- **Error Trap:** Returns **`(void *) -1`** on failure — **NOT `NULL`!** Always check:
  `if (ptr == (void *)-1) { perror("shmat"); }`

### Step 4: `shmdt()` — Detach from Process
```c
int shmdt(const void *shmaddr);   // Returns 0 on success, -1 on error
```
Unmaps the shared memory from the calling process's virtual address space and decrements the kernel's attachment counter (`shm_nattch`). Does **not** destroy the segment!

### Step 5: `shmctl()` — Delete / Control Segment
```c
int shmctl(int shmid, int cmd, struct shmid_ds *buf);
```
- `shmctl(shmid, IPC_RMID, NULL);` marks the segment for destruction.
- **Important:** The kernel actually frees the RAM **only after the last attached process calls `shmdt()` (or exits)** (`shm_nattch == 0`).
- **Command-line inspection & cleanup:**
  ```bash
  ipcs -m          # List all System V shared memory segments
  ipcrm -m <shmid> # Manually remove a leaked segment by ID
  ```

---

## 3. System V vs POSIX Shared Memory (Interview Bonus)

| Aspect | System V (`shmget` / `shmat`) | POSIX (`shm_open` + `mmap`) |
|---|---|---|
| **Identifier** | `key_t` (via `ftok()`) | Pathname starting with `/` (e.g., `"/my_shm"`) |
| **API** | `shmget`, `shmat`, `shmdt`, `shmctl` | `shm_open` (`<sys/mman.h>`) + `ftruncate` + `mmap` + `shm_unlink` |
| **CLI Inspection** | `ipcs -m` / `ipcrm -m` | Files under `/dev/shm/` (`ls /dev/shm`) |
| **Syllabus Focus** | Classic UNIX / PPWC exam standard | Modern POSIX standard |

---

## 4. Viva Questions & Answers

1. **Why is Shared Memory faster than Pipes and Message Queues?**  
   Pipes and Message Queues copy data twice per transfer (sender user space → kernel buffer → receiver user space). Shared Memory maps the same physical RAM into both processes, so reading/writing requires zero kernel transitions or copying after `shmat()`.

2. **What is the #1 danger of using Shared Memory alone without Semaphores?**  
   Shared memory provides **no built-in synchronization** or blocking. Concurrent reads and writes cause race conditions and torn/corrupted data.

3. **Why does `ftok("shmfile", 65)` fail if `"shmfile"` does not exist?**  
   Because `ftok()` uses `stat()` on the path to read the file's inode and filesystem device number to construct the key. Missing files cause `ftok()` to return `-1` (`ENOENT`).

4. **What value does `shmat()` return on failure?**  
   `(void *) -1`, NOT `NULL`. Checking `if (ptr == NULL)` is a common bug!

5. **What happens if Process A calls `shmctl(shmid, IPC_RMID, NULL)` while Process B is still attached?**  
   The segment is marked for deletion (new `shmget()` calls won't find it by key), but Process B can keep using it safely until Process B calls `shmdt()` or exits, at which point the kernel frees the memory.

---

## 5. Quick Revision Cheat Sheet

- **5 Steps:** `ftok` → `shmget` → `shmat` → R/W → `shmdt` → `shmctl(IPC_RMID)`.
- **`shmat` failure check:** `ptr == (void *)-1`.
- **Delete:** `shmctl(shmid, IPC_RMID, NULL)` (actual free happens when `shm_nattch == 0`).
- **Debug tools:** `ipcs -m` and `ipcrm -m <shmid>`.
- **Golden rule:** Always pair Shared Memory with Semaphores!
