Hi, I'm Ravindu.

I spend most of my time looking at what happens beneath the abstraction layer—reading disassembly, inspecting kernel memory, and checking what the CPU actually does rather than relying on documentation.

**Focus:** Linux Kernel Internals · Reverse Engineering · Embedded & Firmware · Low-Level Security

[LinkedIn](https://www.linkedin.com/in/ravindu-priyankara-8b4449223) · [Hashnode](https://ravindu-priyankara.hashnode.dev/) · [YouTube](https://www.youtube.com/@BlackBoxReversing)

---

### Selected Work

* **Falco — eBPF Bytecode Optimization (`falcosecurity/libs`)**
  Traced redundant BPF instructions in syscall event handling to unaligned writes on a packed struct. Moving the struct to the stack and using `__builtin_memcpy` cut **32 eBPF instructions per syscall event** across 87 probe sites. ([Merged PR](https://github.com/falcosecurity/libs/pull/3022) · [Write-up](https://ravindu-priyankara.hashnode.dev/squeezing-bytes-how-i-optimised-an-ebpf-driver-in-falco))

* **Tetragon — Loader Error-Handling Fix (`cilium/tetragon`)**
  Found a failure path in `bpf/process/bpf_loader.c` where a negative return from `probe_read_str()` left the loader continuing with an invalid path length. Fixed upstream in commit [`c6e9216`](https://github.com/cilium/tetragon/commit/c6e92166fbdcc309e183c8ac600314f761908329).

* **Falco — Cross-Compiler eBPF Codegen Analysis**
  Benchmarked header-field store helpers across Clang 14 through Clang 20, cutting **34–43 BPF instructions** in the `shutdown_x` sensor. Left unmerged due to an older Fedora 5.8 kernel verifier constraint, with the compiler output documented separately. ([Discussion & benchmarks](https://github.com/falcosecurity/libs/pull/3026))

---

### What I Spend Time On

* **Linux Kernel & OS Internals:** Memory management (`SLUB` / `kmalloc`), loadable kernel modules, locking, and microkernels (`seL4`).
* **Reverse Engineering & Firmware:** Static/dynamic analysis of ELF binaries and bare-metal microcontroller firmware (ARM32/ARM64, x86-64) using `radare2`, `GDB`, `Ghidra`, `QEMU`, and `Renode`.
* **Low-Level Security & Tooling:** Failure-path analysis, kernel crypto internals, and source-to-machine-code tracing with `LLVM`, `objdump`, `pahole`, and `bpftool`.

Most of my case files and write-ups are in my repositories and on Hashnode—some finished, and plenty still sitting somewhere between "interesting idea" and "this needs another 20 hours."
