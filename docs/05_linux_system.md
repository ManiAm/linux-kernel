# Linux System

A Linux system is an operating system built around the Linux kernel — the core component that manages hardware resources and system processes. This chapter covers the system's internal architecture: the separation between kernel and user space, the kernel's major subsystems, how applications interact with the kernel through system calls, and how device drivers connect software to hardware.

## Kernel vs. User Space

Kernel space and user space are two distinct memory regions in a Linux system. They define where code executes and what resources it can access.

**Kernel space** is the privileged region where the kernel runs. Code executing here has unrestricted access to hardware and system resources, and performs core tasks such as hardware management, process scheduling, and memory allocation.

**User space** is the restricted region where regular applications run. Programs in user space cannot access hardware directly — they must request services from the kernel through system calls.

This separation protects system stability and security by isolating critical kernel operations from application-level errors.

<img src="../pics/linux-system-new.png" alt="Linux System Architecture" width="450">

## Kernel Subsystems

The diagram above shows the major kernel subsystems — specialized components within the kernel, each responsible for managing a specific aspect of system functionality:

- **Process Scheduler** — allocates CPU time to running processes, ensuring fair and efficient CPU usage
- **Memory Manager** — handles RAM allocation, virtual memory, and page management
- **Virtual File System (VFS) / File System** — provides a unified interface for data storage and retrieval across different file system types
- **Network Stack** — handles network protocols and data transmission
- **Inter-Process Communication (IPC)** — enables communication between processes through mechanisms such as pipes, message queues, shared memory, and signals

These subsystems work together to provide the low-level services that applications depend on.

## System Calls

A system call is the mechanism that allows user-space applications to request services from the kernel. Since user-space programs cannot access hardware or kernel resources directly, system calls provide a controlled gateway between the two.

> For a comprehensive reference of system calls organized by category, see [System Calls](06_system_calls.md).

### How a System Call Works

Every system call follows the same basic steps, regardless of the programming language used:

1. **Prepare the request (user space).** The program places the system call number (which identifies the requested service, e.g., `1` = `write` on x86-64) and its arguments into specific CPU registers.

2. **Switch to kernel mode.** The program executes the `syscall` instruction, which transfers control from user space to the kernel.

3. **Handle the request (kernel space).** The kernel's **System Call Interface** — the kernel entry point shown in the diagram above — reads the system call number, dispatches it to the matching kernel handler (e.g., `sys_read`, `sys_write`), and places the result back in a register.

4. **Return to user space.** The CPU switches back to user mode, and the program continues with the result.

The rules for steps 1 and 2 — which registers to use and which instruction to execute — are called the **system call ABI** (Application Binary Interface). This ABI is the actual boundary between user space and the kernel. Any program that follows it can make system calls.

### The Role of the C Library (glibc)

Because the ABI is low-level and CPU-specific, most programs do not perform steps 1 and 2 themselves. Instead, they rely on the C library, shown on the user-space side of the diagram above. On most Linux distributions this is the **GNU C Library (glibc)**. Other C libraries, such as musl (used by Alpine Linux) and Bionic (used by Android), play the same role.

When a program calls a C function like `read()`, `write()`, or `open()`, glibc translates that function call into the system call ABI: it places the system call number and arguments into the correct registers and executes the `syscall` instruction. When the kernel returns, glibc converts any error code into the standard C convention (returning `-1` and setting `errno`) and passes the result back to the program.

glibc is a convenience, not a requirement. It is the most common path into the kernel, but some languages and programs bypass it and use the system call ABI directly.

### Ways to Invoke System Calls

The following approaches are ordered from the most common and high-level to the lowest-level. The first two go through the C library. The last two bypass it.

| Approach | Example | Goes Through glibc? |
|---|---|---|
| Standard library wrappers | C `read()`, Python `os.read()` | Yes |
| Foreign Function Interfaces (FFI) | Python `ctypes` | Yes |
| Languages with built-in system call support | Go `syscall` package | No |
| Direct invocation via assembly | `syscall` instruction | No |

#### 1. Standard Library Wrappers (via glibc)

The most common way to make system calls is through standard library functions. In C, the `read` function in `<unistd.h>` is a glibc wrapper around the `read` system call:

```c
#include <unistd.h>

int main() {
    char buffer[128];
    ssize_t bytes_read = read(0, buffer, 128); // read up to 128 bytes from stdin
    return 0;
}
```

> For how C programs use wrappers such as `open()`, `read()`, and `write()`, see [File Descriptors](https://github.com/ManiAm/c-programming/blob/master/docs/30_file_descriptor.md) in the C Programming project.

Many other languages build on top of these C wrappers. In Python, the `os.read` function wraps the same system call. Because the Python interpreter (CPython) is itself written in C, `os.read` internally calls glibc's `read()`:

```python
import os

buffer = os.read(0, 128)  # read up to 128 bytes from stdin
```

#### 2. Foreign Function Interfaces (via glibc)

A Foreign Function Interface (FFI) lets a program written in one language call functions written in another. Higher-level languages like Python, Ruby, or JavaScript can use FFI bindings to call C library functions directly, which in turn invoke the underlying system calls:

```python
import ctypes

libc = ctypes.CDLL(None)               # load the C library
libc.write(1, b"Hello, World!\n", 14)   # write to stdout
```

Rust's `libc` crate works the same way. Despite being a Rust package, it is a set of bindings to the system's C library, so its calls also go through glibc.

#### 3. Languages with Built-in System Call Support (bypassing glibc)

Some languages implement the system call ABI themselves, without requiring C wrappers or FFI. For example, on Linux, Go's runtime contains its own small assembly routines that load the registers and execute the `syscall` instruction directly, so Go's `syscall` package never touches glibc:

```go
package main

import "syscall"

func main() {
    syscall.Write(1, []byte("Hello, World!\n"))
}
```

> **Note:** Go still uses the C library in some cases — for example, when a program is built with cgo (Go's mechanism for calling C code), or on operating systems such as macOS and OpenBSD, which require all system calls to go through their C library.

#### 4. Direct Invocation via Inline Assembly (bypassing glibc)

For the lowest level of control, a program can perform the system call ABI steps by hand in assembly language, bypassing glibc entirely. On x86-64 Linux, this requires placing the system call number in `%rax`, arguments in `%rdi`, `%rsi`, `%rdx`, `%r10`, `%r8`, and `%r9`, then issuing the `syscall` instruction. The return value is placed in `%rax`. On failure, this is a negative error number (e.g., `-9` for `EBADF`), which glibc would normally convert into `-1` and `errno`.

For example, making a `write` system call (number 1) to print a string to standard output:

```asm
mov $1, %rax        # system call number (1 = write)
mov $1, %rdi        # first argument: file descriptor (1 = stdout)
mov $msg, %rsi      # second argument: address of the string
mov $len, %rdx      # third argument: length of the string
syscall             # invoke the system call
```

## Device Drivers

A device driver is kernel software that enables communication between the operating system and a hardware device. As shown at the bottom of the architecture diagram, drivers sit between the kernel subsystems and the physical hardware, translating high-level kernel requests into device-specific operations.

Device drivers fall into two categories based on how they are integrated with the kernel:

**Built-in drivers** are compiled directly into the kernel binary image. They are available immediately at boot time and are typically used for essential hardware that the system cannot start without, such as the root filesystem's disk controller.

**Loadable modules** are compiled as separate kernel modules (`.ko` files) that can be inserted or removed at runtime using commands like `insmod` and `rmmod`. This allows managing drivers for optional or peripheral hardware — such as USB devices or specialized network adapters — without rebuilding the kernel or rebooting the system.

During a Linux kernel build, you choose whether to include each driver directly in the kernel binary or build it as a loadable module. This choice is made in the kernel configuration stage (e.g., using `make menuconfig`), where each driver option is marked as built-in (`[*]`), module (`[M]`), or excluded (`[ ]`).

---

[← Previous: Linux Distributions](04_linux_distributions.md) | [Next: System Calls →](06_system_calls.md)
