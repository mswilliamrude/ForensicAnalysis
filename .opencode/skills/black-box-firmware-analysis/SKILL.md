---
name: black-box-firmware-analysis
description: Use when analyzing raw binary blobs, embedded firmware, IoT devices, or RTOS environments without an underlying OS. Covers emulation, parameter injection, and heuristic architecture reconstruction.
---

# Black Box Firmware Analysis

This skill defines methodologies for analyzing raw, unstructured firmware blobs extracted from embedded devices where standard OS-level debugging and filesystem analysis are impossible.

## 1. Execution Emulation (QEMU / Unicorn Engine)
**Description:** Dynamically analyzing firmware blobs without physical hardware by emulating the target CPU architecture.
**Methodology:**
- Identify the target architecture (ARM, MIPS, PowerPC) using heuristic analysis or hardware reconnaissance.
- Load the raw binary blob into an emulator framework like QEMU (System mode) or Unicorn Engine.
- **MMIO Hooking:** Because there is no OS API, you must hook Memory Mapped I/O (MMIO) addresses. Map peripheral memory ranges (e.g., UART, SPI flash controllers) and intercept read/write operations to simulate hardware responses, tricking the firmware's main loop into executing.

## 2. NVRAM / Flash Parameter Injection
**Description:** The hardware equivalent of SO Hijacking or environment variable manipulation. Modifying the physical or emulated storage to hijack the boot process.
**Methodology:**
- Firmware often relies on an NVRAM chip or specific SPI flash sectors for configuration (e.g., U-Boot environment blocks).
- Extract the parameter block and parse its structure (often key-value pairs with a CRC32 header).
- Inject malicious parameters or modify existing ones (e.g., altering `bootargs` to drop into a root shell: `init=/bin/sh`).
- Recalculate the necessary checksums and rewrite the block to the emulated environment or physical flash chip to alter the execution flow on the next boot.

## 3. Heuristic Architecture Reconstruction
**Description:** Deducing the memory map and operational structure of a raw binary blob lacking ELF/PE headers.
**Methodology:**
- **Base Address Discovery:** Search the binary for architecture-specific initialization vectors. For example, in ARM Cortex-M, locate the Vector Table (a contiguous list of pointers starting with the initial stack pointer and reset handler address) to mathematically calculate the RAM and ROM base addresses.
- **RTOS Fingerprinting:** Scan the binary for string signatures, task names, or structural layouts indicative of specific Real-Time Operating Systems (e.g., FreeRTOS, VxWorks, ThreadX).
- Identifying the RTOS provides immediate context regarding task scheduling, memory management, and network stack implementations, allowing for targeted reverse engineering of the application logic.
