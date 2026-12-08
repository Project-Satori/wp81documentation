# WDK_MemCon

## Brief

WDK Kernel Mode does not provide the standard C runtime `malloc()` / `free()` interface. Kernel drivers should use Windows kernel pool allocation APIs.

### Memory Allocation

| Standard C | WDK Kernel |
|---|---|
| `malloc()` | `ExAllocatePool2()` |
| `free()` | `ExFreePool()` |

```c
PVOID buffer = ExAllocatePool2(
    POOL_FLAG_NON_PAGED,
    size,
    'TspC'
);

if (buffer == NULL) {
    return STATUS_INSUFFICIENT_RESOURCES;
}

ExFreePool(buffer);
```

- `POOL_FLAG_NON_PAGED`: Memory can be accessed at elevated IRQL, subject to API-specific restrictions.
- `POOL_FLAG_PAGED`: Only access at IRQL <= APC_LEVEL.
- Use a meaningful Pool Tag for allocation tracking.
- Match allocation and release operations.

### Memory Operations

| Standard C | WDK |
|---|---|
| `memcpy()` | `RtlCopyMemory()` |
| `memmove()` | `RtlMoveMemory()` |
| `memset()` | `RtlFillMemory()` |
| Zero initialization | `RtlZeroMemory()` |
| `memcmp()` | `RtlCompareMemory()` |

**Important:** `RtlCompareMemory()` is not equivalent to `memcmp()`. It returns the number of consecutive matching bytes, not a negative/zero/positive comparison result.

### Porting Notes

When porting Linux kernel code:

| Linux Kernel | WDK |
|---|---|
| `kmalloc()` | `ExAllocatePool2()` |
| `kfree()` | `ExFreePool()` |
| `kmemdup()` | Allocate + `RtlCopyMemory()` |
| `memcpy()` | `RtlCopyMemory()` |
| `memmove()` | `RtlMoveMemory()` |
| `memset()` | `RtlFillMemory()` / `RtlZeroMemory()` |

Keep allocation and memory-operation abstractions separate. Pool allocation has IRQL, lifetime, and pool-type constraints that ordinary C heap allocation does not express.
