# Functions

- `SafePointer mem_reserve(usize size)` - Reserves a virtual memory block of length `size`.
- `SafePointer mem_rescommit(usize size)` - Reserves a virtual memory block of length `size` and maps it to memory.
- `bool mem_commit(void *ptr, usize size)` - Maps the given range of virtual memory to memory.
    - Returns `true` if unsuccessful.
- `bool mem_decommit(void *ptr, usize size)` - Unmaps the given range of virtual memory.
    - Returns `true` if unsuccessful.
- `bool mem_release(void *ptr, usize size)` - Frees the given range of virtual memory.
    - Returns `true` if unsuccessful.

