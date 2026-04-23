# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About xv6

xv6 is a teaching operating system - a re-implementation of Unix Version 6 for modern x86 multiprocessors. It is used in MIT's 6.828 course. The codebase is intentionally simple and minimal, making it excellent for learning OS concepts.

## Build and Run Commands

```bash
make                # Build kernel, user programs, and disk images
make clean          # Remove all build artifacts
make qemu           # Run xv6 in QEMU with serial console
make qemu-nox       # Run QEMU without graphics (for SSH/CI)
make qemu-gdb       # Start QEMU paused with gdb stub (run 'gdb' to connect)
```

**Cross-compilation**: On macOS or non-ELF hosts, install the i386-jos-elf toolchain and use:
```bash
make TOOLPREFIX=i386-jos-elf-
```

**CPU configuration**: Default is 2 CPUs. Override with `CPUS=1 make qemu` for single-core debugging.

## Architecture Overview

### Boot Sequence
1. `bootasm.S` - BIOS loads bootblock from first sector of xv6.img
2. `bootmain.c` - Loads kernel from disk into memory
3. `entry.S` - Enables paging, jumps to kernel entry
4. `main.c` - Initializes subsystems and starts first process

### Key Subsystems

**Process Management** (`proc.c`, `proc.h`):
- Processes have states: UNUSED, EMBRYO, SLEEPING, RUNNABLE, RUNNING, ZOMBIE
- Each process has kernel stack (`kstack`), page table (`pgdir`), and trapframe (`tf`)
- Scheduler (`scheduler()`) switches between runnable processes using `swtch()`

**Memory Management** (`vm.c`, `kalloc.c`):
- `kalloc()`/`kfree()` manage physical memory pages
- `setupkvm()` creates kernel page table
- `allocuvm()`/`deallocuvm()` manage process virtual memory
- `copyuvm()` copies page tables for fork()

**File System** (`fs.c`, `file.c`, `bio.c`, `log.c`):
- Inode-based filesystem with block cache (`buf` structures in `bio.c`)
- Logging layer (`log.c`) provides transactional writes for crash recovery
- Files abstracted as `struct file` (can be pipe, inode, or none)
- Device switch (`devsw[]`) maps device majors to read/write functions

**System Calls** (`syscall.c`, `sysproc.c`, `sysfile.c`):
- System call numbers defined in `syscall.h`
- User code invokes via `usys.S` stubs → trap → `syscall()` → handler function
- Arguments parsed with `argint()`, `argptr()`, `argstr()`

**Traps and Interrupts** (`trap.c`, `trapasm.S`, `vectors.S`):
- `vectors.pl` generates interrupt vector entries
- `trap()` dispatches to handlers based on trap number
- System calls arrive via `T_SYSCALL` (interrupt 64)

**Locking** (`spinlock.c`, `sleeplock.h`):
- Spinlocks for short critical sections, sleep locks for longer holds
- Always use `pushcli()`/`popcli()` to manage interrupt state in locks
- Lock ordering is critical to avoid deadlocks

**Multiprocessor** (`mp.c`, `lapic.c`, `ioapic.c`):
- APIC (Local/IO) drivers for CPU startup and interrupt routing
- Each CPU has `struct cpu` with its own scheduler state

### Adding System Calls

To add a new system call:
1. Add number to `syscall.h`
2. Add entry to `syscalls[]` array in `syscall.c`
3. Implement handler in `sysproc.c` or `sysfile.c`
4. Add user-space stub to `user.h`
5. Add syscall invocation to `usys.S`
6. Rebuild kernel and user programs

### Adding User Programs

User programs live at repository root (`ls.c`, `sh.c`, etc.). To add one:
1. Create `.c` file with `main()` function
2. Add to `UPROGS` in Makefile (prefixed with underscore: `_myprog`)
3. Use `ulib.c` and `user.h` library functions

## Key Constraints

- **Memory limits**: `NPROC=64` processes, `NOFILE=16` files per process, `NBUF=30` disk blocks (defined in `param.h`)
- **No floating point** in kernel (not saved in context switches)
- **Interrupt safety**: Always check `mycpu()` and `myproc()` validity in interrupt handlers
- **Single address space**: Kernel mapped at high addresses in each process's page table

## Testing

Run `usertests` inside xv6 shell after `make qemu`:
```
$ usertests
```

For interactive debugging, use `make qemu-gdb` with the generated `.gdbinit` file.

## Code Style

- 2-space indentation, no tabs
- Braces on new line for functions: `int foo() {`
- Compact conditionals: `if(lock)`, not `if (lock)`
- Short names: `proc`, `p`, `lock`, `ip` (following Unix tradition)
