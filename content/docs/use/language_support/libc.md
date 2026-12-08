---
weight: 1
bookFlatSection: false
title: "libc"
---


# libc

This page explains the LionsOS libc implementation and how to configure and
build it using the provided Makefile snippet.

## Overview

LionsOS uses a custom libc setup based on our
[fork](https://github.com/au-ts/musllibc/tree/lionsos) of
[musllibc](https://musl.libc.org/). We also provide implementations of a POSIX
subset and vendored compiler runtime helpers. This setup is compatible with the
sDDF build system.

The final `libc.a` is built from three main sources:

1. musllibc (our fork): Provides core libc functionality, with system calls
redirected to a general dispatcher.
2. Syscall implementations: Functionality found in `lib/libc/posix/`.
3. Compiler runtime helpers: Low-level arithmetic and runtime support from
`lib/libc/compiler_rt/`.

### Available Functionality

Syscall implementation covers a subset of POSIX sufficient for many embedded
applications. Below is a summary of available functionality.

- Standard I/O: `STDOUT` and `STDERR` are opened by default on the expected file
descriptors and output to a connected serial subsystem, enabling `printf`.
- File System: Standard operations `openat`, `read`/`readv`, `write`/`writev`,
`lseek`, `close`, `fstat`/`fstatat`, `mkdirat`, and `unlinkat` are available.
Symbolic links are not supported.
- Networking: TCP sockets (IPv4 only) are supported for both client and server
applications, including `socket`, `bind`, `listen`, `accept`, `connect`,
`sendto`, `recvfrom`, `getsockname`, `getpeername`, and `ppoll` (timeout and
sigmask are ignored). UDP is not supported.
- Time: `clock_gettime` (monotonic) and `nanosleep` are available.
- Memory: Heap allocation via `brk` and anonymous `mmap`, drawing from a memory
region that the component provides at initialisation. Memory cannot be freed.
- Other: `getrandom` provides pseudo-random data (insecure, uses `rand`).
`fcntl` supports `F_GETFL`/`F_SETFL` for non-blocking I/O.

## musllibc Fork: Syscall Redirection

Our musllibc fork replaces architecture-specific inline assembly syscall traps
(like `svc 0` on AArch64) with a generic function call mechanism. Instead of
invoking syscalls directly with assembly, musl's internal `__syscallN` functions
now call a dispatcher function via `__sysinfo`.

In upstream musl, `__sysinfo` is normally a hook for vDSO (Virtual Dynamic
Shared Object) support on Linux systems, letting musl call kernel-provided
user-space functions without a full syscall. We've repurposed it as a *general*
syscall dispatcher, since all our syscalls are provided in a user-space library.

As a result, all libc syscall invocations are routed through the LionsOS POSIX
syscall handler, which is implemented in the `lib/libc/posix/` layer.
For example:

```c
#define CALL_SYSINFO(n, ...) ((long(*)(long,...))__sysinfo)(n, ##__VA_ARGS__)

static inline long __syscall3(long n, long a1, long a2, long a3) {
    return CALL_SYSINFO(n, a1, a2, a3);
}
```

LionsOS provides the `__sysinfo` implementation in `libc_init()`:

```c
void libc_init(lions_libc_options_t *options) {
    /* Syscall table init */
    __sysinfo = (size_t)sel4_vsyscall;
    ...
}
```

## Usage

To build the LionsOS libc, idepend on `$(LIONS_LIBC)/lib/libc.a`. The `libc`
makefile snippets are automatically included as part of the `lionsos.mk` snippet.

```make
include $(LIONSOS)/lib/libc/libc.mk
```

This snippet defines and builds the following targets:

- `$(LIONS_LIBC)`: The absolute path to the libc build directory.
- `$(LIONS_LIBC)/include`: The installed musl headers for components requiring
libc. This is also a build target for musllibc, allowing you to specify the
headers as a build prerequisite.
- `$(LIONS_LIBC)/lib/libc.a`: The final static libc archive combining musl,
syscalls, and compiler runtime objects. This must be linked into your final
binary. Please note that libmath (`libm.a`) is bundled with our `libc.a`, so
there is no need to link to this explicitly.

For sDDF components, **do not** set `SDDF_CUSTOM_LIBC`. Instead, define the
following:

```
SDDF_LIBC_INCLUDE := $(LIONS_LIBC)/include
include <path_to_sddf_snippet.mk>
```

More information on `SDDF_LIBC_INCLUDE` can be found in the
[sDDF docs](https://github.com/au-ts/sddf/blob/main/docs/libc.md#external-libc-os-provided).
Note that the LionsOS `libc.mk` automatically adds the headers to `CFLAGS` as an
include path so there is no need to do this explicitly.

This ensures sDDF components use the LionsOS library headers instead of falling
back to sDDF's internal, vendored libc. Since sDDF components list this as a
prerequisite, it also guarantees the headers are available *before* compilation
begins.

## Initialisation

Before using any libc functionality, the component must call `libc_init()`:

```c
#include <lions/posix/posix.h>

static char libc_heap[0x100000];

void init(void) {
    libc_init(&(lions_libc_options_t){
        .version = LIONS_LIBC_OPTIONS_V1,
        .socket_config = &socket_config,
        .heap = libc_heap,
        .heap_size = sizeof(libc_heap),
        .timer_config = &timer_config,
        .fs_connection = &fs_config.server,
        .serial_tx_queue = &serial_tx_queue_handle,
        .serial_config = &serial_config,
    });
    ...
}
```

Most of the arguments are optional. Leave them out, or pass `NULL`/`0` if you
want to disable them. `version` is used to allow us to add new fields to the
`lions_libc_options_t` and fail loudly for consumers.

The `heap` and `heap_size` describe the memory region used for `brk` and anonymous
`mmap`. The component owns this region, so how much memory it gets is up to the
component rather than the library. Pass `NULL` and `0` if it does not need heap
allocation.

The `socket_config` argument describes the socket operations that the component provides,
since the library itself does not talk to the network sub-system. It may be
`NULL` for components that do not use sockets; see `libc_socket_config_t` in
`include/lions/posix/posix.h` for the operations required to be implemented.

The `timer_config` enables use of `gettimeofday` and `nanosleep` syscalls, as
libc needs to know how to communicate with our timer subsystem.

`fs_connection` describes how to talk to a filesystem server. Passing `NULL`
leaves these syscalls defined, but they are stubbed out to mostly return `ENOENT`
as if no files existed.

The `serial_tx_queue` and `serial_config` allow us to hook up the STDOUT/STDERR
file descriptors up to the sDDF serial subsystem. If you leave these as zero,
components are able to print in debug mode via the `seL4_DebugPutString` mechanism.
Note that this is very slow and not recommended.

## POSIX Implementations and Compiler Runtime Support

The extra functionality is provided via:
- `lib/libc/posix/*.c`: POSIX wrappers and syscall implementations.
- `lib/libc/compiler_rt/*.c`: Arithmetic helpers and low-level runtime support.

These files are compiled into objects and simply bundled into the final `libc.a`
archive.
