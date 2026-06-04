---
name: windows-binary-analysis
description: Use when analyzing Windows PE executables, DLLs, packed malware, or Windows-specific execution flows. Covers DLL sideloading, IAT hooking, process hollowing/memory dumping, and MSYS2/MinGW cross-environment instrumentation.
---

# Windows Binary and Execution Analysis

This skill defines methodologies for analyzing and instrumenting Windows Portable Executables (PE), DLLs, and their execution environments, bridging native Win32 analysis with cross-environment tools like MSYS2.

## 1. Cross-Environment Instrumentation (MSYS2 / MinGW)
**Description:** Leveraging POSIX-like environments (MSYS2, Cygwin, WSL) on Windows to apply Linux-centric dynamic analysis techniques to native Windows binaries.
**Methodology:**
- **GDB on Windows:** MSYS2 provides native Windows builds of `gdb`. You can attach `gdb` to a running Windows `.exe` to inspect memory, set breakpoints, and trace execution.
- **Limitation Awareness:** Windows uses the PE format, not ELF. While MSYS2 `gdb` understands PE debug symbols (PDB/DWARF if compiled with MinGW), it cannot natively utilize Linux specific kernel tracing like `strace` for system calls, because the Windows kernel (NTOSKRNL) does not use POSIX syscalls. 
- **Strace Alternative:** Use `strace` provided by MSYS2 *only* for binaries compiled within the MSYS2 environment. For native Win32 binaries, MSYS2 `strace` will fail. You must pivot to Windows native API monitoring (e.g., API Monitor, Procmon).

## 2. DLL Search Order Hijacking (DLL Sideloading)
**Description:** The Windows equivalent to Shared-Object (SO) hijacking. Exploiting the predictable order in which the Windows Loader searches for imported DLLs.
**Methodology:**
- Identify a target PE that imports a DLL without specifying an absolute path (e.g., `LoadLibrary("config.dll")` instead of `LoadLibrary("C:\\App\\config.dll")`).
- Observe the search order: Application Directory -> System32 -> System -> Windows -> Current Directory -> PATH.
- Compile a malicious/instrumentation DLL exporting the exact same functions as the target DLL.
- Place the crafted DLL in a directory higher in the search order (usually the Application Directory) than the legitimate DLL.
- Upon execution, the Windows Loader will load the crafted DLL, granting execution context within the target process.

## 3. Import Address Table (IAT) Hooking
**Description:** Intercepting calls between a Windows application and its loaded DLLs (like `kernel32.dll` or `user32.dll`), analogous to intercepting the Python C-API.
**Methodology:**
- Instead of OS-level hooking, modify the PE's memory structures. 
- Locate the IAT in the PE header. The IAT contains function pointers to imported APIs.
- Overwrite the function pointer in the IAT to point to a custom hook function within your injected DLL.
- The hook function executes, logs/modifies parameters, and then optionally jumps back to the original, legitimate API function.
**Utility:** Highly effective for capturing plaintext network traffic (hooking `ws2_32.dll!send`), file operations, or memory allocations before they are obfuscated.

## 4. Unpacking via Memory Dumping (Process Hollowing Context)
**Description:** Dumping decrypted payloads from packed Windows executables, mirroring the logic of dumping `PyCodeObject`s from memory.
**Methodology:**
- Identify execution of packed malware (e.g., UPX, custom packers). Packers typically allocate memory, decrypt the true payload into that memory, and transfer execution.
- Use a debugger (e.g., `x64dbg`, or MSYS2 `gdb` if applicable) to attach to the process.
- Set breakpoints on memory allocation and thread execution APIs: `VirtualAlloc`, `VirtualAllocEx`, `CreateProcessInternalW`, `ResumeThread`.
- When the breakpoint is hit (specifically before execution is handed over to the new memory region), dump the allocated memory segment to disk.
- Analyze the dumped segment as a raw PE file to uncover the original, unpacked logic.
