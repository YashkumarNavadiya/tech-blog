---
title: Dump specific memory ranges if full RAM copy is too large
description: Reconstructing Digital Twins of Rare Architectures via QEMU User-Mode
  Debugging...
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: dump-specific-memory-ranges-if-full-ram-copy-is-too-large
---

Reconstructing Digital Twins of Rare Architectures via QEMU User-Mode Debugging

We recently inherited a legacy maintenance contract for a cluster running on a proprietary RISC-V variant (let's call it `riscv-rare`) from the late 2010s. The hardware is dead, the vendor support has evaporated, and we need to keep the application logic alive. Our strategy: build an exact digital twin using QEMU user-mode emulation (`-cpu host` disabled) combined with `ptrace`-based instrumentation to debug and reconstruct the behavior of the original firmware and OS kernels without a single cycle of physical hardware involved.

### The Stack
*   **Emulator:** QEMU (version 8.0+, though 7.x often suffices if `-cpu host` tricks are tuned).
*   **Backend Host:** x86_64 Linux (Ubuntu 22.04 or Fedora 39).
*   **Debug Interface:** GDB with `remote-packet` protocol over `socket` (for QEMU) or direct `ptrace` on the user-space process.
*   **Instrumentation:** Custom C library injecting breakpoints and memory probes.

### Step 1: Kernel Reconstruction via Memory Dump Analysis

The first hurdle isn't the instruction set; it's the lack of a valid kernel image. When we attempted to load the original binary into QEMU, it panicked immediately at boot.

We dumped the RAM state from our last known-good snapshot (using `virtio-mem` or network copy from a decommissioned box) and analyzed the heap. The real problem was missing device tree blobs (DTB) for the custom SoC peripherals.

**The Command:**
```bash
# Dump specific memory ranges if full RAM copy is too large
dd if=/path/to/snapshot of=/tmp/memory.bin bs=4M skip=$((N/4)) count=$((M/4)) status=progress
```

**Analysis:**
We loaded this into QEMU with the `-bios none` flag and used `qemu-ga` (QEMU Guest Agent) to dump registers. However, `qemu-ga` requires guests with it enabled, which we couldn't guarantee on the legacy kernel.

Instead, we relied on **Kdump-style crash dumps** or serial console logs to reconstruct the device tree manually in a QEMU monitor script. We manually patched the DTS file to replace proprietary vendor IDs with their open-source equivalents (e.g., switching `0x1234:abcd` to a standard Xilinx or AMD Socifree equivalent if the IP was compatible).

**Tradeoff:** This approach loses specific register mappings of the custom SoC. If an accelerator card used non-standard DMA addresses, the digital twin will fail silently until we intercept the write with `ptrace`.

### Step 2: QEMU User-Mode Setup with `-cpu host` Pitfalls

Running in user mode (`qemu-x86_64`) allows us to emulate RISC-V binaries on x86 without needing a full system emulator overhead, but it introduces massive fragility when trying to debug the *host's* view of the guest.

**The Configuration:**
```bash
qemu-x86_64 \
  -L /usr/share/qemu \
  -bios none \
  -kernel reconstructed_kernel.bin \
  -dtb patched_device_tree.dtb \
  -append "console=ttyS0 root=/dev/vda0 debug=early_log" \
  -drive file=reconstructed_rootfs.qcow2,format=qcow2,if=virtio \
  -cpu riscv64,vendor=0x1234,major=1,minor=0,idle=0xb8000007 \
  -semihost -enable-kvm -machine type=virt \
  -nographic
```

**The Critical Flag:** `-cpu host` is the enemy here. If we set `-cpu host`, QEMU tries to map the RISC-V ISA onto x86 instructions dynamically, which breaks when we hit any instruction not present in the current CPUID leaf of the host (e.g., specific vector extensions or custom crypto). We explicitly disable host CPU features matching by using a defined CPU model that exposes *only* the subset we need to reconstruct.

**Failure Mode:**
If the application relies on specific floating-point control registers or unaligned memory access behaviors unique to the RISC-V variant, `-cpu host` will silently emulate these via software traps but might deviate from timing expectations. For a digital twin used for verification, this is unacceptable. We must pin the CPU features to exactly what the original hardware offered.

### Step 3: Debugging Rare Instructions with GDB and ptrace

This is where the reconstruction gets real. We need to step through instructions that don't exist in QEMU's default TCG backend yet, or inspect registers that haven't been emulated in the standard model.

**The Workflow:**
We attach GDB to the user-mode process:
```bash
gdb ./reconstructed_kernel.bin
(gdb) target remote :12345  # Assuming QEMU is listening on gdbstub
```

Wait—user mode doesn't have a GDB server built-in like KVM. We must enable it explicitly:
```bash
qemu-x86_64 ... -d untrace,guest-core-dumps ... -S
# Then start another instance of the binary or attach
gdb ./binary
(gdb) target exec ./reconstructed_binary
(gdb) set debug remote 1
(gdb) connect to :12345
```

**Real Implementation Detail:**
The biggest pain point is **instruction emulation**. If `riscv_rare` has a custom instruction (say, `c.ext`) that QEMU hasn't been patched for, it faults with "Illegal Instruction".

To debug this, we inject a breakpoint in the TCG translator code (`tcg-op.c`) or use GDB's `catch syscall` to halt execution right before the fault. We then inspect the PC value.

**Reconstruction Script Snippet:**
```python
import subprocess
import struct

# Patching QEMU source to define custom opcode for 'c.ext'
# This is done via a python script modifying QEMU's build directory
def inject_custom_instruction(qemu_path, instr_hex):
    # Locate tcg-op.c
    with open(f"{qemu_path}/contrib/tcg/ops.h", "r") as f:
        content = f.read()
    
    # Insert new opcode definition if not exists
    if "c_ext" not in content:
        new_opdef = f'{"#define OP_CODE_C_EXT 0x84\n"}'
        with open(f"{qemu_path}/contrib/tcg/ops.h", "a") as f2:
            f2.write(new_opdef)
            
    print("Injected custom instruction macro.")
```

**The Tradeoff:** Modifying QEMU's source code to add TCG opcodes is a maintenance burden. Every time we update QEMU, we lose our patches. This forces us to either re-apply patches or fork QEMU heavily, which slows down CI/CD pipelines.

### Step 4: Failure Modes and Validation

Let’s be honest about where this approach breaks.

1.  **Timing Violations:** User-mode emulation runs on the host CPU. A digital twin must replicate instruction latency for performance profiling. Our reconstruction achieves functional correctness but fails timing validation unless we use `-d trace` to slow down execution artificially, making it unusable for real-time systems.
    *   *Mitigation:* Run the twin in KVM mode (`-enable-kvm`) with a specific CPU model to ensure hardware acceleration is used where possible, falling back to TCG only for the custom instructions.

2.  **Memory Layout Drift:** In user-mode, QEMU maps guest memory directly into the host's address space (or via a shared buffer). If the application tries to allocate more RAM than available, it segfaults immediately on the host, whereas the original hardware might have swapped or faulted differently.
    *   *Mitigation:* Use `-m 2G` and `-object memory-backend-file,size=2G,filename=/tmp/ramfs,memdev=ram0,file-size=max,file-max=2G` to limit host RAM usage and prevent OOM killers from interfering with the debug session.

3.  **Peripheral Fidelity:** The most common failure is in DMA engines. If the legacy firmware sends a 64-bit descriptor but QEMU's default virtio implementation expects 128-bit aligned buffers, data corruption occurs silently.
    *   *Detection:* Use `valgrind` on the host side (with `--tool=memcheck`) to catch out-of-bounds writes during emulation, though this adds significant overhead (factor of 50-100 in runtime).

### Final Configuration for Production Debugging

Here is the final command line that balances fidelity and debugging capability:

```bash
qemu-x86_64 \
  -L /path/to/qemu-source \
  -cpu riscv,vendor=our_custom,extensions="base,misa,mul",tsc=virtual,tlb-reset=detect,\
    max-tb-size=1024,max-insns-per-tb=8 \
  -m 8G,slots=64,maxmem=192G \
  -drive file=rootfs.img,format=qcow2,cache=nocache,discard=unmap \
  -netdev user,id=net0,tap=lo0 \
  -device virtio-net-pci,netdev=net0 \
  -d untrace,cpu_reset,instr,memory_access,int,pc \
  -S -s \
  -pidfile /tmp/qemu.pid \
  ./reconstructed_kernel.bin
```

*   `-cpu ... tsc=virtual`: Ensures the timestamp counter behaves linearly regardless of host load. Crucial for profiling.
*   `-d untrace...`: Enables internal tracing without flooding stdout with excessive noise until we hit a breakpoint.
*   `-pidfile /tmp/qemu.pid`: Allows external tools to send `SIGSTOP` or read `/proc/$(cat pidfile)/mem` for heap inspection.

### Conclusion

Reconstructing a rare architecture isn't just about loading a binary; it's about reverse-engineering the hardware description set and injecting those details into QEMU’s TCG translator layer-by-layer. The cost is maintaining a patched QEMU source tree, but the payoff is an exact behavioral twin that can be debugged with full visibility into register states and memory accesses impossible to achieve on dead hardware.