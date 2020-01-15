This page is a list of project ideas for the Manticore operating system.

## Machine architecture

### RISC-V architecture support ([#11](https://github.com/manticoreos/manticore/issues/11))

The purpose of this project is to port the kernel to run on the [RISC-V](https://riscv.org/) machine architecture.

**Complexity:** high

**Required skills**: C, Rust, RISC-V architecture

### ARM64 architecture support ([#10](https://github.com/manticoreos/manticore/issues/10))

The purpose of this project is to port the kernel to run on the [ARM64](https://developer.arm.com/docs/ddi0487/latest/arm-architecture-reference-manual-armv8-for-armv8-a-architecture-profile) machine architecture.

**Complexity:** high

**Required skills**: C, Rust, ARM64 architecture

## Networking

### QUIC protocol support

[QUIC](https://www.chromium.org/quic) is a stream transport protocol (similar to TCP) overlayed on top of UDP, which is becoming more widespread. The purpose of this project is to port the QUIC protocol stack to run on Manticore.

**Complexity:** medium

**Required skills**: C, Rust, network protocols

### Flow Director support with VirtIO network devices

The purpose of this project is to augment the VirtIO network devices with [flow director](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/intel-ethernet-flow-director.pdf) interface, and use that to partition VirtIO NIC queues between processes. For this project, you might need to modify QEMU and Linux and QEMU VirtIO device emulation and drivers.

**Complexity:** hard

**Required skills**: C, Rust, Linux, VirtIO, QEMU

## Userspace

### musl libc support ([#19](https://github.com/manticoreos/manticore/issues/19))

Right now, Manticore has its own implementation of the C standard library (`libc`) as part of the [`liblinux`](https://github.com/manticoreos/manticore/tree/master/usr/liblinux) compatibility layer. The purpose of this project is to port the [musl libc](https://www.musl-libc.org/) implementation to Manticore. Motivation for this is to reduce effort of porting applications to Manticore by having a more complete and compatible libc implementation. However, please note that Manticore does not implement many of the traditional kernel services (for example, kernel threads), so 

**Complexity:** medium

**Required skills**: C

## Formal verification

### Formal verification with Serval

[Serval](https://unsat.cs.washington.edu/projects/serval/) is a framework for automated verifiers of systems software such as operating systems. Let's apply Serval to the project to see how much of it can be verified for correctness and safety.

**Complexity:** hard

**Require skills:** C, Rust, Serval or equivalent tooling